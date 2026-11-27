---
title: "工具设计就是上下文设计：为什么\"多接工具\"反而让 agent 变笨"
column: "agent-systems"
date: 2026-11-19
order: 6
description: "工具不是接得越多越好——多接工具反而让 agent 变笨。工具设计的本质是上下文设计：每个工具的 schema 都是花在上下文里的 token。"
---

> 这是「AI Agent 系统底层」系列的第6篇。前面几篇我讲了 harness、上下文加载、多 agent、上下文腐烂。这一篇，钻进 agent 真正"出手"的那一层——工具（tool）——看它到底该怎么被设计，以及为什么大部分人的工具都写反了。

先说一个几乎每个做过 agent 的人都会干的事。

你给 agent 接了一堆工具：20 个 MCP server、上百个工具，schema 把上下文窗口塞得满满当当。跑起来之后，它一会儿选错工具，一会儿用错参数，一会儿把整份日志原封不动读回来把窗口撑爆。你心里想："这模型不行，工具都摆它面前了还不会用。"

我要泼的冷水是：**大概率不是模型不会用，是你的工具写反了。** 你把工具当成了"给人用的 API"，却没想过 agent 是**用 token 一行行读世界**的——它和你、和传统软件，感知工具的方式根本不一样。

这一篇回答三件事：工具到底是给 agent 加能力还是加负担；为什么"多接工具"是个陷阱；以及，好的工具设计到底长什么样。

---

## 工具是 agent 的眼和手，但它用 token 读世界

先立一个认知。工具是 agent 和外部世界交互的接口：读数据、发请求、改文件、跑命令。Toolformer 那篇论文（arXiv:2302.04761）开篇就说了一个反直觉的事实：**LLM 反而在算数、查事实这种"该由小模型干的活"上很烂**，所以让模型"自己教自己调用工具"，能两头都占——模型负责推理，工具负责它不擅长的精确计算和检索。

但这里藏着一个绝大多数人忽略的细节：**工具把结果"吐回上下文"的那一刻，它的输出就变成了上下文的一部分。** 而 agent 读上下文的方式，是 token 一行行地读。

这就是 Anthropic 那篇《Writing effective tools for agents》里反复强调的"affordance（可供性）"差异：**agent 感知工具的方式，和人、和传统软件都不一样。** 传统软件内存便宜、可以瞬间遍历一万条记录；agent 的上下文有限，它只能一条条 token 地"读"。

举个他们给的、我觉得最传神的例子。你要让 agent 在通讯录里找一个人。传统软件可以高效地一条条比对；但如果你给 agent 一个 `list_contacts` 工具，它返回**全部**联系人，agent 就得 token 一行行地把几百个联系人读过去——**这等于让它用"从头翻电话本每一页"的笨办法做暴力搜索。**

<p align="center"><img src="/images/d6-affordance.png" alt="list_contacts vs search_contacts" width="85%" /></p>
<p align="center"><small>▲ 工具是给 agent 用的，不是给人用的：list_contacts 让 agent 逐 token 暴力读，search_contacts 把搜索收进工具内部一次命中</small></p>

正确的做法，是给一个 `search_contacts` 工具，让工具**内部**去搜索、只返回命中的那个人。**搜索这个动作，发生在工具内部，而不是 agent 的上下文里。**

这就是我要你记住的第一层：**工具是给 agent 用的，不是给人用的。** 一个"对人友好"的工具（返回所有结果、让人自己扫），对 agent 往往是灾难——它会把宝贵的 token 浪费在"遍历"这种本不该它干的活上。

---

## "多接工具"的三个代价

理解了"工具输出就是上下文"，你就明白为什么"多接工具"是个陷阱。多接工具，你同时付了三笔账：

**第一笔，上下文常驻税。** 每一个工具的 schema 都躺在系统提示里，用不用都占 token——这正是第3篇讲过的"常驻税"，课程里那句"every schema costs tokens, used or not"就是为这个说的。上百个工具 = 上百份 schema 常驻。

**第二笔，选择混淆。** Anthropic 原话：**"工具太多或重叠，会让 agent 分心，偏离高效策略。"** 当 `list_users` 和 `search_users` 同时存在，模型就得犹豫该用哪个，而犹豫本身就是浪费推理、就是在犯错。它可能选错工具、用错参数、少调了工具、或者把返回结果理解错——这些全是"工具重叠"引出来的。

**第三笔，误用率。** 课程里列了 agent 调用工具的典型翻车：调错工具、调对工具但参数错、调得太少、把返回结果处理错。工具越多、越像，这种误用就越频繁。

所以"多接工具"不是"能力变强"，是"噪音变多"。这和第5篇讲"上下文越长越烂"是同一件事——**你塞进窗口的每一个 schema，既是能力，也是干扰。**

---

## 好工具的本质：把"该 agent 算的活"收进工具内部

那怎么破？Anthropic 和课程给了同一个方向：**把多个散的、底层的工具，聚合成少数几个"目的专用"的工具，让工具内部去完成那些本会消耗 agent token 的中间步骤。**

课程里的五条原则我直接列在这，这是本篇最该抄走的东西：

<p align="center"><img src="/images/d6-principles.png" alt="工具设计五原则" width="85%" /></p>
<p align="center"><small>▲ 工具设计的五条原则：少而正交、目的专用、token 省、报错要教、默认幂等</small></p>

- **少而正交（few, orthogonal tools）**：工具之间别重叠，重叠会让模型在两个工具间来回犹豫。
- **目的专用（purpose-built, not generic）**：`search_orders(customer_id)` 好过给它一个裸的 `run_sql`。前者把"怎么查"封装好了，后者把 SQL 怎么写的锅甩给模型。
- **token 省的输出（token-cheap output）**：截断、分页、摘要。课程那句"**tool design is context design**（工具设计就是上下文设计）"就出自这里。
- **报错要教（errors that teach）**：返回修复提示，别只回一个"invalid argument"。让 agent 能从错误里学到下一步怎么改。
- **默认幂等（idempotent by default）**：能安全重试，别让一次网络抖动就搞出双份副作用。

而 Anthropic 给的"聚合"例子，把这件事讲得最透。别再实现 `list_users` + `list_events` + `create_event` 三个工具了，直接做一个 `schedule_event`，让它内部完成"查空档 + 排日程"；别再给 `read_logs`（读全量日志），给 `search_logs`（只返回相关日志行 + 上下文）；别再给 `get_customer_by_id` + `list_transactions` + `list_notes` 三个，给一个 `get_customer_context`，一次把客户的相关信息全拼好。

<p align="center"><img src="/images/d6-consolidate.png" alt="聚合工具 vs 散工具" width="65%" /></p>
<p align="center"><small>▲ 把三个散工具聚合成一个 schedule_event：中间步骤收进工具内部，agent 一次调用就命中</small></p>

看出来了吗？这些例子的共同点是：**把"多步中间操作"从 agent 的上下文里，下沉到工具内部去。** agent 只发一个意图（"帮我排个日程"），工具把"查空档、找时间、建事件"这几步都做完，只吐一个结果。这就是"好工具"的本质。

---

## 三个反直觉点

**反直觉点一：工具输出就是上下文，所以"返回什么"比"能调什么"更重要。**

Anthropic 给了一组很具体的数。同一个工具的返回，有"详细版"（206 token）和"简洁版"（72 token）两种，**简洁版只用约 1/3 的 token**。而且他们还发现：**把工具返回里的 UUID、`256px_image_url`、`mime_type` 这些底层标识符，换成 `name`、`image_url` 这种有语义的字段，能显著减少 Claude 的幻觉**——模型对自然语言的处理能力，远好过对一串随机 UUID 的处理能力。

所以别以为"工具能返回数据就行"。**返回的数据长什么样，直接决定 agent 会不会用、会不会错。**

**反直觉点二：工具描述的 prompt 工程，能换来 benchmark 登顶。**

这是最让我意外的一条。Anthropic 说，**"即使对工具描述做很小的改动，也能带来巨大的提升"**——Claude Sonnet 3.5 之所以在 SWE-bench Verified 上拿了当时的 SOTA，一个重要动作就是"对工具描述做了精确的打磨，大幅降低了错误率"。写工具描述的时候，他们说"想象你在给一个刚入职的新人介绍这个工具"：把你自己脑子里默认懂的那些（特殊查询格式、术语定义、资源之间的关系）**显式写出来**；参数命名别用 `user`，用 `user_id`。

**反直觉点三：光给 shell 工具，是最懒、也最差的选择。**

课程里引了 SWE-agent 的一组数（GPT-4）：**只给一个 shell 工具，准确率约 11%；给它配上一套专用编辑接口，能到约 18%。** 从 11% 到 18%，模型没换，只换了"工具接口"。

所以别问"能不能只给它一个 shell，让它自己看着办"。**能，但这是把全部负担甩给模型，让它在一个 token 一行行读的、它天生不擅长的接口里裸奔。** 工具接口设计得好不好，直接决定 agent 的上限。

---

## 放进系列脉络

这一篇拆的是六层栈第 2 层（harness）里的"工具"。它和上下文管理（第3、5篇）是一体两面——工具设计就是上下文设计：

| 工具设计里的决策 | 背后的系统问题 | 对应篇目 |
|---|---|---|
| schema 常驻窗口 | 上下文常驻税 | 第3篇 |
| 工具输出灌满窗口 | 上下文腐烂 / 提前放弃 | 第5篇 |
| 工具重叠让模型犹豫 | 选择混淆 | 本篇 |
| 聚合工具省中间 token | 上下文工程 | 本篇 + 第5篇 |
| 工具输出进上下文 | prefill / 前缀缓存 | 第15篇 |
| 并发调多个工具 | 异步执行 | 第14篇 |

一个规律又浮出来了：**工具、上下文、harness，从来不是三个独立的东西。你写的每一个工具，最终都变成 token 进上下文，又最终变成 serving 层的成本。** 这就是这门课反复说的"co-design"——从工具设计到 GPU，是一条线。

---

## 一个可带走的结论

> **工具是给 agent 用的，不是给人用的。它用 token 一行行读世界，所以好工具的本质，是把"本会消耗它 token 的搜索、遍历、筛选"，收进工具内部一次做完，只把命中结果吐回来。这就是"工具设计就是上下文设计"——多接工具不是变强，是加税加噪。下次你给 agent 加工具前，先问一句：这个工具，是在替 agent 省 token，还是在让它多读一万个无关 token？**

---

## 延伸阅读（也供你溯源）

- **CS2680 Lecture 4 课件**（本地 `slides/4_agent_design_1.pdf`）：工具设计的"五原则"、SWE-agent 的 shell vs 专用接口对比、搜索/编辑工具的多种实现都在这里。
- **Writing effective tools for agents**（Anthropic，本地 `articles/anthropic_writing_tools_for_agents.md`）：affordance、list_contacts vs search_contacts、聚合工具、UUID→语义、SWE-bench SOTA 的原始出处。
- **Toolformer**（Schick et al., Meta, arXiv:2302.04761，本地 `papers/2302.04761.pdf`）：让模型自监督学会调用工具的原始论文。
- **SWE-agent**（Yang et al., 2024，课程引用）："agent-computer interface"决定上限，shell-only 11% → 专用接口 18%。

---

*本文是系列第6篇。下一篇（第7篇）拆 Agent 记忆：从 RAG 到 MemGPT，分层记忆到底分几层。*

