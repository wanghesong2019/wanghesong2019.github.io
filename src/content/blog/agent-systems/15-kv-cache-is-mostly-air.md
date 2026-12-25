---
title: "KV cache 的显存，六到八成是空气"
column: "agent-systems"
date: 2026-11-28
order: 15
description: "KV cache 的浪费不是「算多了」，是「预留了不用」——老系统里 KV 显存只有 20–38% 装真 token，剩下全是给可能生成长 token 预留的空位。PagedAttention 借操作系统的分页，把六到八成的空气还回来。"
---

> 这是「AI Agent 系统底层」系列的第15篇。第10篇我说过 KV cache 是显存黑洞，第14篇讲了 continuous batching。这一篇讲怎么治这个黑洞——PagedAttention 和前缀缓存。结论先撂这：**KV cache 的浪费不是"算多了"，是"预留了不用"——老一代系统里，KV 显存只有 20–38% 装着真 token，剩下全是给"可能生成的长 token"预留的空位。PagedAttention 借了操作系统的分页，把这六到八成的空气还了回来。**

先讲个你八成撞过的场景。

你给 agent 服务配了张 H200，141GB 显存，结果还是 OOM。你一看监控：权重才占一半，KV cache 把剩下的吃满了。但你明明没几个并发请求在跑啊。你纳闷：显存去哪了？

答案很反直觉：**KV cache 不是"用到多少占多少"，它是"给每个请求按最大可能长度预留一大块"，大部分是空的。**

---

## KV cache 的浪费：六到八成是空气

先看这个浪费是怎么来的。第10篇讲过，KV cache 是每个 token 320KB、随生成长度线性涨的。但问题的关键不在"它大"，在**"输出长度未知"**——你在请求进来那一刻，根本不知道它最后要吐 10 个 token 还是 10 万个。

老一代系统（Orca 那代的连续分配器）怎么干的？它只能**按最大长度预留**。于是三笔浪费全来了：

<p align="center"><img src="/images/d15-waste.png" alt="KV 显存的三笔浪费" width="70%" /></p>
<p align="center"><small>▲ 预留、内部碎片、外部碎片三笔账，把 KV 显存利用率压到 20–38%</small></p>

- **预留（reserved）**：给"还没生成的长 token"提前占的位子。一个请求按 128K 上限预留 40GB，但它可能 10 个 token 就 EOS 了。
- **内部碎片（internal fragmentation）**：回复早于最大长度就停了，后面那截槽位白占。
- **外部碎片（external fragmentation）**：连续分配留下的边边角角，凑不成一整块。

vLLM 论文里那个数，我到现在都记得：**在 Orca 那代连续分配器里，KV 显存里只有 20–38% 是真正的 token，剩下 62–80% 全是空气。** 换句话说，你花大价钱买的显存，一大半在给"可能永远不会生成的长 token"当仓库。

**KV cache 的浪费不是"算多了"，是"预留了不用"——这就是题眼。** 你 batch 撑不上去，不是因为 GPU 算不动，是因为显存被这些空气占满了。

---

## PagedAttention：把 KV cache 当操作系统内存管

怎么治？vLLM 的答案，是从操作系统借一个老概念——**分页（paging）**。

操作系统几十年前就遇到过一模一样的问题：进程的内存大小是动态的、还带碎片。它的解法是**虚拟内存**——不给你连续的一大块物理内存，而是切成固定大小的"页"，用一张页表把"逻辑地址"映射到"物理页"。你要多少，按需分多少；几个进程共享同一页，就各自指向同一个物理页。

PagedAttention 把这个思路原样搬到了 KV cache 上：

<p align="center"><img src="/images/d15-paging.png" alt="PagedAttention 的一层间接" width="88%" /></p>
<p align="center"><small>▲ 逻辑块 → 块表 → 物理 KV 块：一层间接，换掉了"连续内存"这个前提</small></p>

- **固定大小的块**：KV cache 切成一块一块（vLLM 每块 16 个 token），不再按请求预留一整段连续空间。
- **块表（block table）**：每个请求持有一张"逻辑块 → 物理块"的表。**这一层间接，就是魔法**——请求不用再想"我的 KV 在哪一段连续内存"，块散在哪都行。
- **按需分配（demand paging）**：只有上一块写满了，才申请下一块。不提前预留，就没有"预留浪费"。
- **共享 + 写时复制（copy-on-write）**：几个请求共享同一个前缀（比如同一个 system prompt），就指向同一块物理 KV；谁要改，才复制一份。并行采样 n 个答案，prompt 的 KV 只存一份，而不是 n 份。
- **换出（swap）**：不活跃的块还能换到 CPU 内存去，GPU 显存腾给活跃请求。

一句人话：**PagedAttention 用"一层间接"，换掉了"必须连续"这个前提。** 于是"预留浪费"消失了，共享也成了可能——KV 显存利用率从 20–38% 干到了近乎 100%。这就是 vLLM 那句"near-zero waste"。

---

## 前缀缓存：agent 场景 90% 的前缀只算一次

PagedAttention 解决了"浪费"，但还有一笔更大的账——**重复计算**。这得从 agent 的工作方式说起。

第2篇讲过 Claude Code 怎么工作，第6篇讲过工具怎么来回调。你把这几篇串起来看：**agent 每一步，都要把 system prompt、工具 schema、以及前面所有的历史轨迹，重新塞进上下文，重新 prefill 一遍。** 而这些东西，从第一步到最后一步，几乎一字不差。

课件给过一个惊人的数：**agent 的多轮对话里，前缀重复率高达 90%。** 你每 turn 都在重算那 90% 一模一样的 KV——这不是浪费，这是重复劳动。

前缀缓存（prefix cache）就是干这个的：**同一段前缀的 KV，算一次，存下来，下次命中直接复用，跳过 prefill。**

<p align="center"><img src="/images/d15-prefix.png" alt="前缀缓存省下的 prefill" width="70%" /></p>
<p align="center"><small>▲ 三个请求共享同一段 1000 token 的系统提示词：没缓存要 prefill 3150 token，有缓存只要 1150</small></p>

课件那个例子很清楚：三个请求共享一段 1000 token 的 system prompt，各带 50 token 的问题。**没缓存：3 × 1050 = 3150 token 的 prefill。有前缀缓存：1050 + 50 + 50 = 1150 token。** 省了 2000 token 的 prefill——而这 2000 token 是算力密集的 prefill，不是便宜的 decode。

两种实现思路，正好对应两家：

- **vLLM 的 block hashing**：把每个满块哈希一下，查哈希表，命中就复用。精确到块（16 token），所以**只复用完整的块**。
- **SGLang 的 RadixAttention**：把每个请求的 KV 存进一棵**基数树（radix tree）**，新请求进来匹配最长的公共前缀，只 prefill 剩余部分。**精确到单个 token**，所以能复用"差一点点就对上的前缀"。

注意一个前提：**只能精确匹配。** 一个 token 的 KV 依赖它前面所有 token，所以前缀差一个 token，后面的 KV 全变。这是前缀缓存的天花板，也是为什么 agent 这种"前缀高度稳定"的场景才最赚。

**agent 场景 90% 前缀重复，前缀缓存让它们只算一次——这就是第二层，也是最值钱的一层。** 前面第9篇讲"省钱"，第10篇讲"prefill 是算力密集"，到这里它们汇成一条线：**前缀缓存省的不是便宜的那部分，是最贵的 prefill 算力。**

---

## 数字摆一摆

把账算清：

- **vLLM（PagedAttention）**：2–4× 吞吐提升（同延迟下，对比 FasterTransformer 和 Orca）。而且**序列越长、模型越大、解码越复杂（beam search、并行采样），提升越明显**——因为这几种情况 KV 碎片和重复最严重。
- **SGLang（RadixAttention）**：最高 6.4× 吞吐。它的测试场景就包括 agent control、多轮对话、JSON 解码、RAG——**全是前缀高度重复的场景**，所以基数树那套才发挥得淋漓尽致。

这两件事，一个治"预留浪费"（PagedAttention），一个治"重复计算"（前缀缓存），加起来就是现代 LLM 服务把显存和算力两头都吃干净的关键。而且别忘了，它们都建在第14篇 continuous batching 的基础上——**没有"随到随走"的调度，这些复用和分页都无从谈起。**

---

## 一个可带走的结论

> **KV cache 的浪费，从来不是"算多了"，是"预留了不用"——老系统里 KV 显存只有 20–38% 是真 token，六到八成是空气。PagedAttention 借操作系统的分页（块表 + 按需分配 + 写时复制 + 换出），用"一层间接"换掉了"必须连续"这个前提，把浪费干到近乎零。而 agent 场景前缀重复率 90%，前缀缓存（vLLM 的 block hashing、SGLang 的 radix tree）让这 90% 只算一次——省的是最贵的 prefill 算力。一句话：KV cache 是显存黑洞，分页堵住浪费，缓存堵住重复。**

---

## 延伸阅读（也供你溯源）

每一项都在正文里真用到了：

- **vLLM / PagedAttention**（Kwon et al., SOSP 2023，arXiv:2309.06180，本地 `papers/2309.06180.pdf`）：OS 分页思路、near-zero waste、2–4× 吞吐、20–38% 利用率全在这。
- **SGLang**（Zheng et al., NeurIPS 2024，arXiv:2312.07104，本地 `papers/2312.07104.pdf`）：RadixAttention 基数树、6.4× 吞吐、agent/多轮/JSON 场景。
- **CS2680 Lecture 11 课件**（本地 `slides/11_llm_serving_basics_3.pdf`）：三笔 KV 浪费、块表分页、block hashing vs radix tree、3150→1150、≈90% 前缀复用。
- 前情提要：第10篇（KV cache 320KB/token、显存黑洞）、第14篇（continuous batching）。

---

*本文是系列第15篇。下一篇（第16篇）拆模型并行：模型太大塞不进一张卡，张量/流水线/专家并行怎么拆。*

