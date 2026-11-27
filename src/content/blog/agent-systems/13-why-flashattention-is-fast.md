---
title: "FlashAttention 为什么快：它多算了 FLOPs，却快了 7.6 倍"
column: "agent-systems"
date: 2026-11-26
order: 13
description: "attention 的瓶颈从来不是「算」，是「读写中间结果」。FlashAttention 宁可多算一遍，也不把 N×N 的注意力矩阵写进显存，反而快了 7.6 倍。"
---

> 这是「AI Agent 系统底层」系列的第13篇。上一篇我讲了 roofline 模型——算清一个 kernel 是卡在算力还是带宽。这一篇讲它的第一个经典案例：FlashAttention。结论先撂这：**attention 的瓶颈从来不是"算"，是"读写中间结果"——所以 FlashAttention 宁可多算一遍，也绝不把那个 N×N 的注意力矩阵写进显存，结果反而快了 7.6 倍。**

先问你一个你大概率没想过的问题。

attention 的伪代码你看过一百遍：`softmax(QKᵀ/√d)·V`。QKᵀ 得到一个 N×N 的分数矩阵，softmax 一下，再乘 V。看着挺简单。但你有没有想过：**这个 N×N 的矩阵，一个 8192 长度的序列，就是 6700 万个分数，存下来要 690GB——比你的显卡显存还大好几倍。**

attention 慢，就慢在这张表上。而 FlashAttention 的答案，是干脆别存它。

---

## attention 的账：那个你从没见过的 690GB

先算账。attention 的 FLOPs，上一轮（第10篇）讲过，是 4n²d——n 个 token 两两算一遍分数。但真正要命的不是这个算力，是**中间那个 S = QKᵀ 矩阵**。

它有多大？N×N，每个元素存下来要占字节。课程拿 Llama 3 70B 算过一笔：**n² × heads × layers × 2 字节 = 8192² × 64 × 80 × 2 ≈ 690GB。** 一张 H200 的显存才 141GB——这个中间矩阵比显存大 5 倍。

所以标准的 attention 实现是怎么干的？它把 S 算出来，**整个写进 HBM**，再读出来做 softmax，再乘 V，再把结果写回去。这一来一回，读写量是 O(n²) 的——n 每翻一倍，读写翻四倍。

看出来没？**这个 690GB，就是 attention 慢的根——但它慢的原因不是"要算 690GB 的算术"，是"要把 690GB 的表搬来搬去"。** 这就是题眼的第一层。

---

## 瓶颈不是算，是读写

这一层，是 FlashAttention 论文里最值钱的一句话。作者原话：**"很多近似 attention 方法想砍 FLOPs，结果根本没有 wall-clock 加速——因为它们忽略了内存访问（IO）的开销。"**

什么意思？那些稀疏 attention、低秩 attention，一个劲地减 FLOPs，以为算得少了就快了。结果呢？**FLOPs 是少了，但 IO 没少——它们还是得读写那堆中间结果。** 而 attention 恰恰是内存受限的（memory-bound），不是算力受限的——这正是第12篇 roofline 讲的：算术强度低，卡在带宽上。结果是，这些方法连 wall-clock 加速都没拿到，自然也没被行业采用。论文里那句"focus on FLOP reduction (which may not correlate with wall-clock speed)"翻译过来就一句：**你以为减了 FLOPs 就快了，其实 FLOPs 压根不是瓶颈。**

论文给的那个数字我印象极深：**attention 的瓶颈在 IO，而 IO 的瓶颈在 HBM 太慢。** A100 上，HBM 带宽只有 1.5–2.0 TB/s，而片上 SRAM 有 19 TB/s——**快了一个数量级**，但 SRAM 每个 SM 只有 192KB，小得可怜。

<p align="center"><img src="/images/d13-memory.png" alt="HBM 与 SRAM 的差距" width="35%" /></p>
<p align="center"><small>▲ SRAM 比 HBM 快一个数量级，但小好几个数量级——所以关键是想办法用那块快的小内存</small></p>

于是 FlashAttention 的思路就清晰了：**快的太小，大的太慢。那就把活切成小块，让每块都在那块快的小内存里算完，别往慢的大内存写大中间结果。** 这就是题眼：attention 的问题从来不是算得太慢，是读写得太多。

---

## 两个招：分块 + 重算

具体怎么干？两个招，一个目的——**别把那张 N×N 的表写进 HBM。**

<p align="center"><img src="/images/d13-flash.png" alt="朴素 attention 与 FlashAttention 的对比" width="55%" /></p>
<p align="center"><small>▲ 朴素 attention 把 N×N 的 S 写进 HBM 再读出来（读写 O(n²)、690GB 来回搬）；FlashAttention 分块、让 S 只活在 SRAM 里、只写 O 回 HBM（读写 O(n)）</small></p>

**第一招，分块（tiling）。** 把 Q、K、V 切成一块一块的，每次把一小块 K、V 载入 SRAM，在片上算这一块对应的分数、做 softmax、乘 V，算完只把结果 O 写回 HBM。**S 矩阵从头到尾活在 SRAM 里，从来没落过 HBM。**

但这里有个坑：softmax 的分母要对一整行求和，你只看到一块，怎么算？这就引出第二招——**在线 softmax（online softmax）**。做法是：每算一块，就用"当前块的最大值"去重新缩放之前累积的结果，一步步把 softmax 拼完整。数学上等价，但全程不需要看到整行。这个"重缩放"的技巧，是 FlashAttention 里最漂亮的一步。

**第二招，重算（recomputation）。** 这是最反直觉的地方。训练要反向传播，标准做法是把前向算出来的 S 存下来，反向时再读。FlashAttention 不存——**反向时，它把 S 重新算一遍。** 也就是说，它主动多做了一倍的 FLOPs。顺带一提，它把 attention 的所有步骤（matmul、softmax、dropout、matmul）融合成了**一个 CUDA kernel**——这也是第12篇说的 kernel fusion，省的是每个步骤之间写回显存再读出来的来回。论文还给了理论保证：FlashAttention 的 HBM 访问是 O(N²d²/M)（M 是 SRAM 大小），比标准 attention 的 Ω(Nd+N²) 少得多、最多 9×。注意那个 M——**SRAM 越大，访问越少，这正是它死磕那块快的小内存的原因。**

看到没？**这两个招，一个用"分块"省了前向的读写，一个用"重算"省了反向的读写——代价是多算 FLOPs，换来的是一张 N×N 的表再也不用碰 HBM。**

---

## 为什么"多算反而快"

这才是全篇最反直觉、也最该记住的一点。

FlashAttention 的 FLOPs 是**增加**的（因为重算）。但结果呢？论文原话：**"即使 FLOPs 因为重算变多了，FlashAttention 依然跑得更快（GPT-2 上 attention 快 7.6 倍），还更省内存。"**

为什么？因为 attention 是**内存受限**的。你多算一遍 FLOPs，花的算力时间几乎可以忽略；但你省掉的，是那个 690GB 的读写时间——**后者才是真正的大头。** 用第12篇的 roofline 语言说：attention 站在分界点左边（低算术强度），这时**加算力没用，省读写才有用**。FlashAttention 干的事，就是用廉价的算力，去换昂贵的读写。

结果就是这组数字：

| 指标 | 标准 attention | FlashAttention |
|---|---|---|
| HBM 读写复杂度 | O(n²) | O(n) |
| 内存占用 | O(n²) | O(n) |
| HBM 访问次数 | 基准 | 少 **9×** |
| GPT-2 上 attention 速度 | 1× | **7.6×** |

内存从 O(n²) 降到 O(n)，意味着序列长度能翻几倍，显存也终于装得下长序列了。**多算了一遍 FLOPs，反而快 7.6 倍——因为省掉的是更贵的读写。** 这就是题眼最硬的那一刀。

---

## 数字摆一摆：它到底快了多少

论文里那串 benchmark，我把关键的几个抄下来，都是实打实的 wall-clock 加速：

- **GPT-2（1K 长度）训练：3× 加速**（对比 HuggingFace / Megatron-LM）。
- **BERT-large（512 长度）：15% 端到端加速**（对比 MLPerf 1.1 的训练速度纪录）。
- **long-range arena（1K–4K）：2.4× 加速**。
- **attention 算子本身（GPT-2）：最多 7.6× 加速**。

更值钱的是它带来的新能力：因为内存线性了，**Transformer 第一次能跑 16K 长度的 Path-X（61.4% 准确率）、64K 的 Path-256（63.1%）——之前连"比瞎猜好"都做不到。** 长上下文这件事，一半是模型的事，一半就是 FlashAttention 这种"别乱写显存"的系统活。

顺带说一句现在的进展：Elistratov 那篇《FlashAttention-4 from Scratch》里有个很有意思的观察——**在 B200 这种新卡上，softmax 本身反而成了 kernel 的瓶颈，因为它跟那些超快的矩阵乘指令一样耗时了。** 换句话说，matmul 越来越快，连 softmax 这种"边角料"都开始显形。但那是 kernel 层的极致优化了，普通人记住"省 IO 比省算值"这一条就够。

---

## 一个可带走的结论

> **attention 的瓶颈不是算，是读写中间结果。那个 N×N 的注意力矩阵，8192 长度就要 690GB，比显存还大。FlashAttention 的答案是用两块招——分块（S 只活在 SRAM 里）+ 重算（反向时重算一遍，省掉存 S）——主动多做 FLOPs，去换 O(n²)→O(n) 的读写，结果反而快了 7.6 倍。这是 roofline 思维（省 IO 比省算值）在 attention 上的第一次胜利，也是长上下文成为可能的起点。**

---

## 延伸阅读（也供你溯源）

每一项都在正文里真用到了：

- **FlashAttention**（Dao et al., arXiv:2205.14135，本地 `papers/2205.14135.pdf`）：IO-aware 注意力原始论文，tiling + 在线 softmax + 重算、7.6×、9× 更少 HBM 访问、O(n²)→O(n) 全在这。
- **CS2680 Lecture 9 课件**（本地 `slides/9_llm_serving_basics_1.pdf`）：attention 的 4n²d FLOPs、690GB 的 S 矩阵、FlashAttention"分 tile 算 softmax 从不落盘"。
- **FlashAttention-4 from Scratch**（Elistratov，本地 `articles/elistratov_b200_attention.md`）：B200 上从零写 FA-4、tile 尺寸、softmax 成瓶颈的现代视角。
- **Making Deep Learning Go Brrrr**（Horace He，本地 `articles/horace_brrr_intro.md`）：memory-bound / compute-bound、kernel fusion 的底层直觉。
- **Roofline**（Williams, Waterman & Patterson, CACM 2009）：算术强度、ridge 分界点——第12篇的尺子，也是 FlashAttention 的理论基础。

---

*本文是系列第13篇。下一篇（第14篇）拆 continuous batching：为什么静态 batch 会浪费 GPU，iteration-level 调度才是吞吐量翻倍的分水岭。*

