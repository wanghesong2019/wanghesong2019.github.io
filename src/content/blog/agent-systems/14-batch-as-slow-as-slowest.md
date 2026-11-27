---
title: "一个 batch 只能跟它最慢的成员一样快"
column: "agent-systems"
date: 2026-11-26
order: 14
description: "静态 batch 的死穴：一个 batch 只能跟它最慢的成员一样快。continuous batching 把调度单位从「一个请求」降到「一步 decode」，让长文和短请求谁都不等谁。"
---

> 这是「AI Agent 系统底层」系列的第14篇。前面几篇我把 LLM 服务端拆到了 GPU 和 kernel 层。这一篇往上抬一层，讲调度——怎么把成百上千个请求塞进同一批 GPU，还让谁都不等谁。结论先撂这：**静态 batch 的死穴，是一个 batch 只能跟它最慢的成员一样快；continuous batching 的解法，是把调度的单位从"一个请求"降到"一步 decode"。**

先讲个你上线后一定会撞上的场景。

你把 LLM 服务部署好，把请求攒成一批一起喂 GPU，心想这样省。结果发现：只要有一个人让模型写一篇 2000 字长文，其他几十个"帮我查下天气""翻译一句话"的短请求，全得陪着等——GPU 就在那儿干坐着，等那篇长文一个字一个字吐完。你看着监控里的 GPU 利用率，陷入了沉默。

问题出在哪？出在"攒批"这个动作本身。

---

## LLM 服务和网页服务，压根不是一回事

先明白一个前提：LLM 服务跟传统的网页服务，是两种活。

网页请求几毫秒跑完、无状态、一次返回。LLM 请求呢？第10篇讲过，它分两段：**prefill（读题，算力密集）+ decode（写字，带宽密集）**，decode 要一个字一个字往外蹦。而更麻烦的是——**输出长度是未知的**。你发进来一个 prompt，它要吐 10 个 token 还是 1000 个，只有跑到 stop token 那一刻才知道。

这几个"不一样"，是后面所有坑的根：**输出长度未知，意味着你没法预先给每个请求"排好队"，因为压根不知道它要占多久。** 而传统的 batching 恰恰是"排好队、一起跑、一起结束"的逻辑——它跟 LLM 天生犯冲。

---

## 静态 batch 的死穴：一个 batch 只能跟最慢的一样快

看三种 batching 的差别，你就明白问题在哪了。

**静态 batching（static）**：客户端自己攒一批，服务器把这批**整个跑完**，再收下一批。死穴很明显——batch 里最长的那个请求，拖住所有人。它没跑完，谁也别想走，GPU 空转等着。

**动态 batching（dynamic）**：服务器收到请求先攒着，攒够了再组一批。比静态好一点，但**"等攒够"本身就是等待**，而且组好的批还是得一起跑完。

**continuous batching**：**每生成一个 token，就重新调度一次。** 这步 decode 结束，哪个请求吐出了 stop token、哪个立刻滚蛋，空出来的位子马上塞进新请求。没有"一批跑完"这个概念了。

<p align="center"><img src="/images/d14-batching.png" alt="静态 batch 与 continuous batching" width="60%" /></p>
<p align="center"><small>▲ 静态 batch 让快请求陪慢请求等、GPU 空转；continuous batching 一步一调度，完成的走、新的进</small></p>

一句话抓住它：**静态 batch 的浪费不在算力，在"等待"。** 一个 batch 只能跟它最慢的成员一样快——这就是题眼。而 continuous batching 干的，就是让快请求不用等慢请求。

---

## Orca 的两个洞察

continuous batching 不是拍脑袋想出来的，是 Orca 这篇 OSDI 2022 论文正式提出来的。它有两个洞察，第二个特别漂亮。

**洞察一：iteration-level scheduling（按步调度）。** 之前那些服务系统，调度单位是"一个完整请求"——一批请求进来，跑完整个生成过程才放走。Orca 说不对，**生成模型是"一次跑模型、出一个 token"，你每一步其实只需要跑模型一次。** 所以调度器应该把单位降到"一步 decode"：每步只跑一次模型，跑完立刻回来重新看这批里有谁完成了、有谁该进。这样新请求不用等整批结束，完成的也不用赖着。

**洞察二：selective batching（选择性 batching）。** 这个是全篇最漂亮的地方。Orca 问了一个别人没问的问题：**为什么要把所有算子都用同一个 batch？**

答案藏在第10篇讲过的东西里。看一个 Transformer 里两种算子的差别：

- **线性层**（QKV 投影、输出投影、FFN）：每个 token 都乘**同一个权重矩阵 W**。所以不管这些 token 来自哪个请求、长度一不一样，把它们拍平成一个矩阵，**一个 GEMM 就全算完了**。
- **attention**：每个请求要读**自己的 KV cache**，而且各自的历史长度参差不齐（一个 500、一个 1000）。这没法拍平成一个大矩阵，**必须按请求拆开算**。

<p align="center"><img src="/images/d14-selective.png" alt="选择性 batching" width="85%" /></p>
<p align="center"><small>▲ 线性层所有 token 共享一个 GEMM；只有 attention 因为各自 KV cache 不同，才按请求拆开</small></p>

Orca 那句结论我直接抄：**"不是所有 Transformer 算子都需要同一个 batching 策略。"** 于是它只对"能被共享"的那部分算子（线性层）做 batch，attention 按请求拆——这就是 selective batching。

顺带提一个它顺便解决的老问题：传统 batching 要**把所有请求 pad 到一样的长度**（一个 128、一个 1、一个 1，全 pad 到 128），127 个 pad 位子全在空转白算。selective batching 拍平后各算各的，**pad 基本不需要了。**

---

## 数字摆一摆：这招值多少

Orca 论文里那个数，我到现在还记得：**在 GPT-3 175B 上，同延迟下，Orca 比 NVIDIA FasterTransformer 吞吐高 36.9 倍。** 这不是小优化，是"能上线"和"烧不起"的区别。

再补一个更扎心的数，来自课件：**batch 从 1 加到 64，GPU 吞吐涨了 20 倍，但每个用户感觉到的速度（TPOT 的倒数）反而慢了 3 倍。** 这就是调度里最经典的一对矛盾——**GPU 吞吐 vs 用户体验**：

- **GPU 吞吐**：服务器一秒吐多少 token。batch 越大越高。
- **用户吞吐**：`1 ÷ TPOT`，一个人读起来快不快。batch 越大，每步要算的请求越多，TPOT 越长，单人反而越慢。

所以 batching 不是越大越好。你要的是**在保证每个人 TTFT（首 token 时间）和 TPOT（每 token 时间）不超线的同时，把 batch 尽量撑大**——课件里管这个叫 **goodput**（只有满足 SLO 的请求才算数的吞吐）。continuous batching 的价值就在这：它不靠"无脑加 batch"来提吞吐，而是靠"别让 GPU 空转"来提，**这两件事的差别，就是"让快请求陪跑"和"让快请求先走"的差别。**

这里还有个更细的坑，值得单独说。课件把延迟拆成三个指标：**TTFT（首 token 时间，卡在 prefill）、TPOT（平均每 token 时间）、TBT（相邻两个 token 的间隔）**。为什么平均还不够？因为**平均会骗人**：两个回复都是 100 token、5 秒出完，一个每 50ms 顺滑地蹦，另一个先卡 4.5 秒才往下走——**平均 TPOT 都是 50ms，但前者的 max TBT 是 50ms、后者是 4500ms。** 只有一个用户看得舒服，另一个盯着冻结的屏幕干等。这跟第8篇"平均成功率藏住回归"是同一个道理：**平均数掩盖波动，而用户感受到的恰恰是波动。**

---

## 一个可带走的结论

> **LLM 服务的浪费不在算力，在等待。静态 batch 的死穴是"一个 batch 只能跟它最慢的成员一样快"——因为输出长度未知，你没法提前排好队。continuous batching 的解法，是把调度单位从"一个请求"降到"一步 decode"，让完成的立刻滚蛋、新来的立刻顶上；再配上 Orca 的 selective batching——线性层共享一个 GEMM、只有 attention 按请求拆——才换来 GPT-3 175B 上 36.9× 的吞吐。记住那条：不是所有算子都要同一个 batch。**

---

## 延伸阅读（也供你溯源）

每一项都在正文里真用到了：

- **Orca**（Yu et al., OSDI 2022，本地 `papers/osdi22-yu_orca.pdf`）：iteration-level scheduling + selective batching 的原始论文，36.9× 吞吐、pad 浪费、线性层/attention 的拆分全在这。
- **CS2680 Lecture 11 课件**（本地 `slides/11_llm_serving_basics_3.pdf`）：三种 batching 对比、TTFT/TPOT/TBT/goodput 指标、batch 1→64 的 20×/3× 矛盾、以及 prefill/decode 两段的调度。
- 后面几篇的坑在这份课件里都埋好了：chunked prefill 和 PD disaggregation（第14篇的续集）、PagedAttention 和 prefix cache（第15篇）、TP/PP/EP/SP 并行（第16篇）。

---

*本文是系列第14篇。下一篇（第15篇）拆 PagedAttention 与前缀缓存：KV cache 复用的内存魔法，以及为什么 agent 场景里前缀高度重复、这招尤其值钱。*

