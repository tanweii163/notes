# 论文阅读笔记：Letting Models Manage Their Own Context — Where We Stand

> **论文：** Letting Models Manage Their Own Context: Where We Stand
> **作者：** A. Devoto, A. Vem, T. Safavi, S. Kariyappa, Y.-H. Tseng, P. Furgale, R. S. Cabral（NVIDIA）
> **arXiv：** [2611.34147](http://arxiv.org/abs/2611.34147)（cs.AI，2026-11-25）
> **载体：** NVIDIA 技术报告体例（单栏，15 页）｜ [HTML 全文](https://arxiv.org/html/2611.34147v1) ｜ [PDF](https://arxiv.org/pdf/2611.34147)
> **实验平台：** NOOA / NVIDIA labs OO-Agents（arXiv:2607.20709，NVIDIA 开源 agent harness）
> **阅读日期：** 2026-12-02

---

## 0. 摘要

这篇论文问的是一个**所有 harness 都在做、但几乎没人量化过**的决定：**上下文压缩这件事，该由 harness 触发，还是由模型自己决定？**

今天的主流做法（论文称之为 **harness-driven context management**）：上下文用量越过阈值，harness 让模型把历史总结一遍。策略是 harness 的启发式定的，模型只负责生成摘要文本。问题是这个过程**有损**——关键信息可能在摘要里丢掉了。

论文研究的替代方案是 **model-driven context management**：模型通过一个 **context API**（NOOA 里的 `collapse` 调用）自己决定**何时压缩、压缩哪一段、压缩成什么**。被压缩掉的事件不是删除，而是**归档**，模型可以按原始 tag 再取回来。

在两个 benchmark（OfficeQA Pro v2 / MLE-bench Lite）、四个模型（GPT-6.1 Sol、Kimi K3、DeepSeek V4 Pro、Claude Opus 5.5）、8K–512K 上下文预算的扫描下，四个结论：

1. **模型驱动的上下文管理能把准确率-效率前沿往外推**，尤其在预算紧的时候：GPT-6.1 Sol 在 32K 预算上 OfficeQA Pro v2 从 21% 提到 56%（接近三倍）。
2. **模型之间的差异极大**：DeepSeek 53% / Kimi 45% / GPT 42% 的任务里至少调用过一次压缩 API；**Opus 5.5 只有 4%**。压缩力度、起始时机、prompt 一改就变。
3. **推理引擎能让"模型改上下文"变便宜**：现在的引擎只复用 prompt 前缀的 KV cache，一次编辑会让其后所有内容（包括没变过的）重新 prefill。复用**未改变后缀**的 KV cache，每请求 prefill 计算降低最多 15%，准确率无可测变化。
4. **这是模型 × harness × 推理引擎的协同设计前沿**：要让这件事变成通用能力，需要"被训练过会管自己上下文的模型"+"支持上下文编辑的推理引擎"。

---

## 1. 引言：为什么这件事值得单独做一篇

论文的起点是 NOOA 这个开源 harness 的六个设计想法之一：**把 harness 的控制权通过 API 交给模型**，上下文压缩是其中一项。动机一句话：

> *"An agent should be able to decide which parts of its history to keep in context, which to summarize, and which to retrieve when needed."*

这不是孤例。同期有三条线在往同一方向走：

- **SideQuest**（arXiv:2602.22603，NVIDIA）—— 用辅助推理任务挑选要移除的 KV cache 内容；
- **Context Language Models**（arXiv:2609.37725）—— 把活的上下文暴露成一个**可编辑文件**；
- **Codex 也有实验性上下文管理模式**（`openai/codex` PR #42385 "Add experimental context management activation"，随 rust-v0.153.0 发布）：history + notes 配合一个 `new_context` 工具开新窗口。

所以论文提的三个问题是实打实的工程问题，不是学术装饰：

> *"Can current models manage their own context effectively? Does it improve task performance? And can inference engines turn model-managed context into cheaper inference?"*

⭐ 注意这三个问题的顺序：**先问"能不能"，再问"有没有用"，最后才问"便不便宜"**。绝大多数 harness 论文停在第二问，serving 侧的第三问几乎没人碰。

---

## 2. 两种上下文管理模式（§2）

![harness-driven vs model-driven](assets/model_managed_context/fig1_context_modes.png)

任务进行中，工具调用、输出、模型轮次不断堆积，历史越来越难检索（context rot），最终撑爆窗口。

**harness-driven（今天的主流）**

- 触发条件：用量越过阈值（本文实验里是预算的 80%）；
- 决策者：harness 的启发式策略，决定**何时压、压哪段**；
- 模型的角色：只生成摘要文本。

论文的批评很直接：*"While simple, this approach can be lossy and lead to loss of key task-relevant information in the model's context."*

**model-driven（本文研究的）**

模型拿到两件事：

```python
# 把事件 3..17 换成一段摘要；返回摘要的 tag "3..17"
summary_tag = self.events.collapse(
    "3", "17", summary_text="Explored the repo layout; tests live in tests/unit."
)

# 原文是归档，不是删除：可以按原始 tag 取回
original = self.events["9"]
```

两个关键设计：

- **区间替换**（collapse(start, end, summary)）——不是"只保留最近 N 条"这种固定策略，模型自己选范围；
- **归档可回取**（按 tag 取回原文）——⭐ 这把压缩从**不可逆的信息损失**变成**可逆的信息搬运**。模型知道自己丢了什么、可以回头找。

> **我补的**：这一点是本文最被低估的贡献。harness-driven 的摘要是单向的：一旦摘要写坏了，那段历史在上下文里就永远没了。model-driven 保留了"原文仍在某处"这个不变量，等于给压缩加了**保险丝**。工程上这比"压缩得好不好"更可靠——它把"摘要质量"的依赖降级成了"回取成本"的依赖。

### 2.1 决策权的三种归属（我补的归纳）

论文只对比了两种极端。把它放进一张完整的表里，其实是三种形态：

![上下文压缩的决策权归属](assets/model_managed_context/fig_decision_rights.svg)

| 形态 | 谁决定何时压 / 压哪段 | 模型能力要求 | 失败表现 |
|---|---|---|---|
| **harness 独占** | harness 启发式（本文基线 80%） | 只需会写摘要 | 有损、单向，模型没得选 |
| **模型独占**（本文所测） | 模型自己（collapse 区间 + 摘要） | 要会用 API、会挑区间、知道回头取 | 模型不会用 → 退化成"没有压缩" |
| **混合**（我的建议） | 模型优先，harness 保底 | 同上，但 harness 兜底 | 不会因模型不会用而退化 |

⭐ **第三种是本文数据逼出来的、但论文没做的**：Opus 在 model-driven 下**低于基线**，最自然的解释是——采纳率只有 4%，等于**几乎从不压缩**，于是撞上硬上限，fallback 删最老事件，反而比"harness 主动压缩"更糟。也就是说，**"把决策权交出去"这个动作本身有风险敞口**：harness 把责任交出去，却没给自己留后手。

工程上的解法不复杂，但论文没写：**模型优先 + harness 保底**——到硬上限、模型仍未压缩时，harness 强制压缩一次（用与模型看到的同一个阈值）。这样"交权"变成一个**带安全网的开关**，而不是一次单向的移交。

另外注意图底座那一栏：**活的用量指示器、pressure warning、归档存储**这三样与"谁决策"无关，是共享设施。先把这三样做好，决策权给谁都还能收场；决策权只是最后一层开关。

---

## 3. 实验设置（§3）

**两个 benchmark**

| Benchmark | 规模 | 为什么选它 |
|---|---|---|
| **OfficeQA Pro v2** | 90 道题，关于美国联邦收据与支出 | agent 要在大规模预解析文档语料里检索+阅读，**读文档会很快填满上下文**，适合研究"跨研究任务保留证据" |
| **MLE-bench Lite** | 22 个 Kaggle 竞赛 | agent 要看数据集、写调试代码、评估结果、提交预测，**要跟踪实验、实现选择、执行反馈** |

**两种策略的对照（这是全文的实验骨架）**

| | harness-driven | model-driven |
|---|---|---|
| 触发 | 用量到预算 **80%** | 模型自己决定 |
| 压缩范围 | 早期历史（**保留初始指令 + 最近 10 个事件**） | 模型选区间（`collapse`） |
| 摘要 | harness 让模型生成 | 模型自己写 |
| 额外信号 | 无 | **活的上下文用量指示器** + "**只在用量达 85% 时才考虑压缩**"的指令 + 逼近上限时的 **context-pressure warning** |
| 原文保留 | 无 | 归档，可按 tag 取回 |

**上下文预算扫描**：8K → 512K。缩小预算 = 抬高 **context pressure**（任务需要量 / 窗口容量），**用来模拟更长任务的效果**。每个预算是请求大小的硬上限；超限时 fallback 删掉最老的事件重试，**连续失败三次该 run 计为答错**。

**四个模型**：GPT-6.1 Sol、Kimi K3、DeepSeek V4 Pro、Claude Opus 5.5。

**度量口径**（细节在图注里，容易忽略）：

- OfficeQA Pro v2 的 score = 通过题数 / 90 次 trial（**含错误 trial**）；
- MLE-bench Lite 的 score = **leaderboard 百分位**，缺失分数记 0；
- 图上的点是**等权 replicate 均值**，误差棒跨 replicate 的 min–max；
- "score vs token usage" 图里**排除 trace 覆盖率 < 95% 的 run**。

---

## 4. 收益：模型驱动的上下文管理能把前沿往外推（§4）

![score vs context budget, OfficeQA Pro v2](assets/model_managed_context/score_budget_gpt.png)

*GPT-6.1 Sol：实线=model-driven，虚线=harness-driven。8K→64K 区间 model-driven 全面领先，128K 之后两条线汇合。*

**最强的收益出现在最紧的预算上**——那里 agent 必须反复处理历史才能推进，而预算一大，两种策略就趋同了。

| 模型 | 32K 预算 OfficeQA Pro v2 | 说明 |
|---|---|---|
| **GPT-6.1 Sol** | **21% → 56%**（≈3×） | 论文最亮的数字 |
| Kimi K3 | 41% → 43% | 分数变化小，但 token 少得多（见 §6） |
| DeepSeek V4 Pro | 提升有限 | — |
| Claude Opus 5.5 | **低于 harness 基线**，直到预算大到两者收敛 | 因为它几乎不用这个 API（见 §5） |

**MLE-bench Lite 上效果小得多，且只在最紧的预算上出现**。论文给的理由是：*"probably because its tasks need far less context."* ⭐ 这句话其实是全文最重要的**方法论警告**：

> **上下文管理的价值 = 任务需要量 ÷ 窗口容量的比值。** 任务本来就用不满窗口时，给模型压缩权只是多给了一把用不上的锤子。判断要不要上这套东西，先量**任务实际占用了多少上下文**，不要凭"长任务"的直觉。

论文也说这与 SideQuest / CLM / MEMENTO 的发现一致：**窗口相对任务长度越紧，上下文管理越有用。**

### 4.1 逐模型读图（读图估计，数值为目测）

论文正文只点名了 GPT 和 Opus，中间两个模型只在图里。下面是从 Fig.2 / Fig.3 读出的形状（**读图估计，非论文原文数值**）：

| 模型 | OfficeQA Pro v2：model-driven vs harness-driven | 读图结论 |
|---|---|---|
| **GPT-6.1 Sol** | 8K–64K 全段 model-driven 在上，差距随预算收窄；128K 之后基本重合 | 收益最大，且**随预算增大而消失** |
| **Kimi K3** | 全段 model-driven 略高，差距不大 | 分数收益小，但 token 收益大（§6） |
| **DeepSeek V4 Pro** | 两条曲线**几乎重合**，中段 model-driven 甚至略低 | ⭐ 采纳率最高（53%）却**收益≈0** |
| **Claude Opus 5.5** | 8K–64K model-driven **明显低于**基线（16K 约 20 vs 45、32K 约 44 vs 61）；128K 后汇合 | ⭐ 交权后**不如不交** |

⭐ **DeepSeek 与 Opus 这两行放在一起，才是这篇论文真正的信息量所在**：

- **DeepSeek：会用，但用不出收益**——采纳率 53%（最高），但压缩倍数只有 1.8×、回取率 3%（最低）。它把 API 当成"清屏按钮"，压得浅、不回头找，结果**跟不压缩没区别**。
- **Opus：不会用，交权即倒退**——采纳率 4%，model-driven 退化成"几乎不压缩"，撞硬上限后 fallback 删最老事件，分数反而掉 15 分以上。

> **我补的**：这说明 **model-driven 的失败有两种完全不同的形态**，而论文把它们混在"收益依赖模型"这一句话里：
> ① **压得不好**（DeepSeek 型）——分数不涨，但也没怎么掉，因为 harness 的信号还在，模型至少偶尔压一压；
> ② **根本不压**（Opus 型）——分数**倒退**，因为交权后没有任何东西兜底。
> 工程上这两种要用完全不同的对策：①要教（换模型/加提示词/加训练），②要兜底（harness 保底）。**如果只盯分数不看采纳率，就会把"模型不会用"误判成"这条路没收益"。**

---

## 5. 模型之间差得很远（§5）

同一个 API、同一套指令，四个模型用得完全不同。

![adoption](assets/model_managed_context/adoption.png)

*至少发生过一次压缩调用的任务占比（model-driven，全部预算）：DeepSeek 53%、Kimi 45%、GPT 42%、Opus 4%。*

**压缩力度**（每次压缩把请求缩小多少倍，对数轴）：

| 模型 | 每次压缩的中位压缩倍数 | 压缩后**回取归档内容**的比例 |
|---|---|---|
| GPT-6.1 Sol | **3.7×** | **19%** |
| Kimi K3 | 2.1× | 7% |
| DeepSeek V4 Pro | 1.8× | 3% |
| Claude Opus 5.5 | 1.5× | 14%（压缩太少，样本噪声大） |

⭐ GPT 压得最狠、回头找得也最勤。论文的解读是"GPT 最适应 context API"——**压得狠说明它知道压什么，回取频繁说明它清楚自己压掉了什么**。这两件事成对出现才叫会用；只会压不会找的模型（DeepSeek 3%）是把 API 当成了"清屏"按钮。

**上下文压力下的第一反应**（64K 预算，追踪从第一次 pressure warning 到 episode 结束）：

![pressure](assets/model_managed_context/pressure_gpt.png)

*首次 warning 后模型如何收场：GPT 69% 的 episode 先读 API 文档再压；DeepSeek 46% 先翻事件历史；Kimi 49% 直接压；Opus 大多直接收尾给答案。*

**这直接引出训练问题**：在"自动压缩历史"的 harness 里工作，**并不教会模型何时压、压什么、怎么保住有用信息**。论文猜测 GPT 的训练里包含了类似 Codex 实验模式的上下文管理能力——但明确标注这是 **conjecture，不是 tested claim**（作者自己在 §8 也承认）。

### 5.1 「会用 API」的画像：采纳率单独看会骗人（我补的二次分析）

![四个模型的 API 使用画像](assets/model_managed_context/fig_api_fluency.svg)

把论文散在 Fig.4 / Fig.5 的三个行为指标拼在一起，能看出一个清晰的**两维画像**：

| 模型 | 采纳率 | 压缩力度 | 回取率 | 类型 | 收益（§4 读图） |
|---|---|---|---|---|---|
| **GPT-6.1 Sol** | 42% | **3.7×** | **19%** | 会用：压得狠、且知道回头找 | **最大（32K 21%→56%）** |
| **Kimi K3** | 45% | 2.1× | 7% | 半会用：省 token，但时机不对 | 分数小涨、token −41% |
| **DeepSeek V4 Pro** | **53%** | 1.8× | **3%** | 会用但没用好：清屏不查找 | **≈0** |
| **Claude Opus 5.5** | **4%** | 1.5× | 14%* | 不会用 | **倒退** |

⭐ **三个反直觉的读法**（论文没有这样表述，是我的二次推断）：

1. **采纳率最高的是收益最低的**。DeepSeek 53% 的任务用压缩 API，但收益≈0——因为它压得浅（1.8×）且几乎不回取（3%）。**"用 API"不等于"用好 API"。**
2. **采纳率最低的是倒退最多的**。Opus 4%，model-driven 反而低于基线。**只看采纳率会以为 Opus"中规中矩"，实际它是四者中最差的一个。**
3. **真正的熟练度信号是"压得狠 + 回取勤"这一对**。GPT 之所以最好，不是因为它更频繁地压缩（42% 其实低于 DeepSeek），而是因为**它每次压得最多、而且压完知道回去找**。回取率高说明模型清楚自己丢了什么——这是"摘要写得好"的行为侧证据。

> **我补的**：这三个数字合起来可以直接做成一个**上线前自检**：先跑一小批任务，测「采纳率 × 压缩倍数 × 回取率」三项。三项都好 → 交权；三项里"采纳率高但回取率低" → 模型在乱压，先别交；采纳率极低 → 模型不会用，交权前必须先上 harness 保底（§2.1）。

---

## 6. Context anxiety：会压缩，但压得太早（§6）

![anxiety](assets/model_managed_context/anxiety_gpt.png)

*首次压缩时上下文已用百分比（中位数），有/无"85% 才考虑压缩"这条指令对比。*

术语来自 **Lost in Context: Addressing Context Anxiety in LLMs**（arXiv:2607.21616）——模型误判自己剩余预算的毛病。

度量方式：**一个任务里模型第一次调用压缩时，已用预算的百分比**。

| 模型 | 有 85% 指令 | 无指令 | 变化 |
|---|---|---|---|
| Kimi K3 | ~84% | **29%**（128K） | 提前了一大截 |
| DeepSeek V4 Pro | ~83% | **40%**（256K） | 同上 |
| Opus 5.5 | 几乎不压 | **16%**（128K） | 反向：没指令才压 |
| GPT-6.1 Sol | 不敏感 | 变化小 | 可能反映训练差异 |

**token 侧的证据**（Kimi K3，32K 预算，两种策略最大上下文一样）：

![kimi input tokens](assets/model_managed_context/kimi_input.png)

*Kimi K3：分数 vs 累计输入 token（每个点标着上下文预算）。同一预算不等于同样的用度。*

- model-driven 累计输入 **36M**，harness-driven **62M**——**少 41%**；
- 分数还略高（43% vs 41%）。

**但压早是有代价的**：在 128K 及以上预算，去掉那条 85% 指令后，Kimi 和 DeepSeek 的分数比 harness 基线**低约 8 分**。GPT 和 Opus 没有对应变化。

> **我补的**：这构成一个清晰的**三段式权衡**——压太晚 → 撞硬上限 → fallback 删最老事件（计错）；压太早 → 浪费预算、丢掉仍有用的细节 → 分数掉；恰到好处 → 既省 token 又不掉分（甚至涨分）。**"给一条明确的阈值指令"是把模型从两头拉回中间的低成本手段**，比换模型或改 harness 结构便宜得多。注意代价方向：去掉指令后 128K+ 才掉 8 分，说明**在紧预算下压早反而是好事**——这与"context pressure 越高，压缩越有价值"是同一件事的两面。

论文给了一个可能的解释：Kimi K3 训练时**对过长 rollout 有 RL 惩罚**，所以学会了"省 token"的习惯，即使还有空间。

### 6.1 三段式权衡与提示词旋钮

![压缩时机的三段式权衡](assets/model_managed_context/fig_anxiety_tradeoff.svg)

把论文 §6 的数据摊平，压缩时机其实是一个**三段式**而不是一个"该不该早点压"的二元问题：

| 区段 | 表现 | 机制 | 后果 |
|---|---|---|---|
| **压太早**（低于 40%） | Kimi 29%、Opus 16% | 模型误判剩余预算（context anxiety）；Kimi 另有 RL 惩罚养成省 token 习惯 | 预算闲置 + 细节提前丢弃 → **128K+ 比基线低 ≈8 分** |
| **恰到好处**（约 83–84%） | 有 85% 指令时所有模型收敛到此 | 指令把时机钉在阈值附近 | **既省 token 又不掉分**（GPT 32K 21%→56%） |
| **压太晚**（高于 95%） | 撞硬上限 | fallback 删最老事件重试 | **连续 3 次失败 = 答错**，且分数被 fallback 污染 |

⭐ **所以"85% 阈值指令"是本文最可抄的一条**：它把一个不可控的模型行为（模型自己估的剩余预算）换成了一个**外部可读的旋钮**。代价明确写在论文里——紧预算下会少压一点；收益是行为可预期、可复现。

> **我补的**：把这个旋钮做成**随任务自适应**的参数，比固定 85% 更合理：
> - 预算紧（context pressure 高）→ 阈值**下调**（早压），因为"撞上限"的代价（答错）远大于"压早丢细节"的代价；
> - 预算松 → 阈值可上调，甚至允许模型自由判断（Opus 无指令时压得早、Kimi 无指令时压得早，反而都有害）；
> - 无论怎么调，**"首次压缩占用率"都该是一条常规监控指标**——它是这条曲线上最直接的可观测量，比最终分数早得多地暴露问题。

---

## 7. 从"更少 token"到"更便宜推理"（§7）

少用 input token ≠ 便宜。中间的坎是 **KV cache**：

![KV cache 与编辑](assets/model_managed_context/fig12_kv_cache.png)

*压缩 B 之后：前缀 A 仍然命中缓存，但摘要 + 其后一切（包括没变的 C）都要重新计算。*

推理引擎为了不在每轮重算 prompt，会复用**未变化前缀**的 KV cache（vLLM prefix caching、SGLang）。但**上下文编辑会打断这个不变量**：把一段历史换成摘要，缓存只对编辑点之前有效，**之后全部重算**——哪怕那些文字一个字都没变。所以"上下文变短"自动等于"更便宜"是错的。

**解法：复用未改变后缀的 KV cache**（论文列了三条同源工作：SideQuest、Context Language Models 的 Suffix Cache Reuse、Cache Engineering for Agents）。论文在 **SGLang** 里做了一个 suffix KV reuse 原型，模型用 **Qwen3.6-27B**，32K 上下文，在 MLE-bench Lite / OfficeQA Pro / DeepSWE 上测：

![suffix reuse 效果](assets/model_managed_context/suffix_prefill.png)

*每请求 prefill token 的削减（相对标准 prefix caching，越高越好）。深色=model-driven，浅色=harness-driven。*

| Benchmark | model-driven | harness-driven |
|---|---|---|
| OfficeQA Pro | **+15.1% ± 0.8** | +12.6% ± 0.7 |
| MLE-bench Lite | +5.6% ± 1.1 | +5.3% ± 1.2 |
| DeepSWE | +4.3% ± 0.3 | +1.0% ± 0.2 |

**准确率无可测变化**（Figure 13 右）。论文口径很克制：*"cut prefill compute by up to 15% per request"*，且在 §8 承认**测的是 prefill 计算，不是端到端延迟或成本**。

> **我补的**：DeepSWE 上 model-driven 与 harness-driven 的差距（4.3% vs 1.0%）是这组数字里最值得注意的一条——**收益大小取决于这个任务有多少"编辑历史"的动作**。编辑越频繁，suffix reuse 的价值越大；一轮都不编辑的短任务，它等于零收益。这也解释了为什么 MLE-bench Lite 上只有 ~5%：那类任务上下文变动少。

⭐ 论文给的两个未来方向，实质是把这三层的分工摆开：

1. **补模型能力**：训练模型正确、高效地使用 context API（本文测的模型都是"没被训过就用上了"）；
2. **把 harness 接到推理引擎**：让上下文编辑**保留可复用的计算**，并且**释放不再需要的 KV cache 条目**。

### 7.1 三层分工：本文真正的贡献

![上下文管理的三层分工](assets/model_managed_context/fig_three_layers.svg)

把论文的四个实验章节按"谁负责"重新归位，会看到一张比论文本身更整齐的图：

| 层 | 位置 | 本文对应的章节 | 本文测了什么 | 本文没测什么 |
|---|---|---|---|---|
| **决策层** | 在模型 | §4 §5 §6 | 采纳率、压缩力度、回取率、时机、四个模型的行为差异 | 摘要写得**好不好**（只有行为侧证据） |
| **执行层** | 在 harness | §2 §3 | context API、归档、用量指示器、pressure warning、阈值指令 | 模型不接手时的**兜底策略**（论文没有保底机制） |
| **成本层** | 在推理引擎 | §7 | suffix KV reuse 的 prefill 削减（−4~15%） | 端到端延迟与成本、KV 误差累积、多引擎验证 |

⭐ 这张图解释了为什么这篇论文值得被当成 harness 论文读：**它不是在讨论"harness 该怎么做"，而是在说 harness 只是三层里的一层**。本系列其他笔记（What makes a harness、Code as Agent Harness、LoopsBench）都在 harness 这一层打转——本文往上（模型）和往下（引擎）各伸了一层。

> **我补的**：这张图还暴露了一个**顺序问题**：三层不能同时推进，但有依赖关系。
> - 决策层不动（模型不学会用 API），执行层给多少信号都是空转；
> - 决策层动了但成本层不动（引擎不支持 suffix 复用），"省 token"就只是账面数字；
> - 执行层不动（没有归档、没有用量指示器），决策层再聪明也没有信息做决策。
> 也就是说，**自建 harness 的合理顺序是：执行层（归档 + 用量指示器 + warning）→ 决策层（交权 + 阈值指令）→ 成本层（suffix 复用）**。论文的顺序恰好相反（先讲收益，再讲成本），照着做容易在第三步才发现前两步的前提没满足。

---

## 8. 局限（§8，原文自曝）

- **benchmark 小**：OfficeQA Pro v2 只有 90 题、MLE-bench Lite 只有 22 个竞赛，**策略或模型之间的微小差异可能不显著**。
- **上下文压力是模拟的**：靠缩小预算来模拟长任务，这是代理指标，**抓不到真正长周期任务的全部性质**；而且超限时的 fallback（删最老事件）本身会影响分数。
- **四个模型，训练细节未知**：对 GPT 更强的解释是 **conjecture 而非 tested claim**。
- **KV 复用只测了一个开源模型、一个引擎**：Qwen3.6-27B + SGLang；suffix 复用本身是**对完整重算的近似**；且只测了 prefill 计算，不是端到端延迟/成本。

> **我补的**：还有一条论文没列但必须自己补的——**没有测"模型自己写摘要"的摘要质量**。所有收益都依赖模型能写出好摘要，而摘要质量没有独立度量（比如人工或 LLM-judge 打分）。把 "collapse 区间选得好" 和 "摘要写得好" 这两件事分开测，本文没做。自建 harness 复现时建议补这个消融。

### 8.1 论文没做的六项消融（复现时必须自己补）

把"论文没回答的问题"整理成一份可直接执行的消融清单。前三项是最要紧的——**不补这三项，读到的分数没法归因**。

| # | 缺失的消融 | 为什么关键 | 怎么做（我的设计） |
|---|---|---|---|
| **1** ⭐ | **摘要质量** | 全部收益都建立在"模型写的摘要够好"上；摘要差 → 压缩即信息丢失 | 固定压缩区间，只换摘要来源（模型自写 / harness 写 / 抽取式摘要）三组对比；用 LLM-judge 打"关键信息是否保留" |
| **2** ⭐ | **压缩区间的选择质量** | 模型"压得狠"可能只是压得多，不是压得对 | 固定摘要，只换区间选择者（模型自选 / 按事件类型规则选 / 随机等长区间）；对齐后比较分数 |
| **3** ⭐ | **无阈值指令 + 无 pressure warning** | 论文同时给了指令和 warning，两个信号的作用没分开 | 做 2×2：{指令 on/off} × {warning on/off}，看采纳率、首次压缩时机、分数三个指标的交互 |
| 4 | **真实长任务**（而非缩预算模拟） | 论文自曝的第二个局限；收益完全由 context pressure 决定，而真实长任务的 pressure 未知 | 固定 128K/256K 预算 + 真实长周期任务（如 DeepSWE 全量、多轮代码库理解），报告"任务实际占用了多少上下文"作为基线量 |
| 5 | **端到端延迟与成本** | 论文只测了 prefill 计算；suffix 复用是近似，可能把 prefill 的活挪到别处 | 同一硬件下测端到端 P50/P99 与每请求美元成本，对比 prefix caching / suffix reuse / 无缓存 |
| 6 | **KV 复用的误差累积** | suffix 复用是对完整重算的近似，多轮编辑后误差可能累积 | 跑长 episode，逐轮对比"复用后的 logits 分布"与"完整重算"的偏差，看是否随轮次放大 |

⭐ 补 1–3 的成本并不高（都是配置开关），但没有它们，本文的所有数字都只能读成"**这套配置在这两个 benchmark 上有效**"，读不成"**模型驱动的上下文管理有效**"。这个区分正是 2607.07663 讨论的 claim 校准问题（见 §13.2）。

---

## 9. 相关工作（§9）

**自己管上下文的模型**

| 工作 | 做什么 |
|---|---|
| MemGPT (2023) | 分层记忆管理 |
| Recursive Language Models (2025) | 长输入放进外部编程环境，模型递归调用处理 |
| MEMENTO / AgentFold / Context-Folding | 学习式的保留、压缩、重构过去计算的机制 |
| SelfCompact (2026) | 模型触发式压缩，用提示词 rubric，不微调 |
| Context Language Models (2026) | 把活上下文暴露为**可编辑文件**，既评现成模型也评学习到的策略 |
| SideQuest (2026) | 用辅助推理任务挑选要移除的 **KV cache 内容** |

本文的定位：**在统一 context-management API 下对现成模型的横向实证**，聚焦"行为与任务表现如何随上下文压力变化，以及这些变化如何与 serving 效率相互作用"。

**被编辑上下文的高效 serving**

- 标准 prefix caching 只复用**匹配前缀**的缓存状态，历史中的编辑会要求重新 prefill 保留下来的后缀；
- **Context Language Models** 引入 Suffix Cache Reuse；
- **SideQuest** 直接操作活跃 KV cache、移除选定内容；
- **Cache Engineering for Agents**（arXiv:2610.28577）把 cache 操作与引擎协同设计，避免重新 prefill。

本文的增量：**把"支持 suffix 复用的原型"和"模型驱动的 context API"接在一起，测它对 prefill 计算与准确率的实际影响**。

---

## 10. 结论与未来（§10）

> *"Giving models control over their own context can improve accuracy and often reduces input tokens, especially at tight budgets, but the benefit depends heavily on the model."*

两个方向：

1. **改进底层能力**：有些模型在没被专门训练的情况下就能用 context API，GPT 在紧预算下收益显著 → 训练会让这个能力**可靠地跨模型**。
2. **把 harness 连到推理引擎**：设计 serving 使上下文编辑**保留可复用计算**，并**释放不再需要的 KV cache 条目**。

⭐ 这两句合起来是一句完整的架构判断：**上下文管理的"决策层"在模型，"执行层"在 harness，"成本层"在引擎**。三层分开设计、各自优化——这是本文真正的贡献，比任何一个数字都重要。

---

## 11. 全文结构速览

```
§1 Introduction — 模型驱动的动机；Codex/CLM/SideQuest 同期趋势；三个问题
§2 From Harness-Driven to Model-Driven — 两种模式；collapse API（区间替换 + 归档可回取）
§3 Experimental Setup — OfficeQA Pro v2(90题) / MLE-bench Lite(22竞赛)；80% vs 85% 两种策略；
                       8K–512K 预算扫描（预算=context pressure 代理）；四模型
§4 The Promise — score vs budget：GPT 32K 21%→56%；收益随预算变紧而放大；
                MLE 上几乎无效（任务用不满窗口）；Opus 反而落后
§5 Some Models Get It More Than Others — 采纳率 42–53% vs Opus 4%；压缩倍数 3.7×/2.1×/1.8×/1.5×；
                回取率 GPT 19% vs Kimi 7% / DS 3%；压力下第一反应（GPT 先读文档 69%）
§6 Context Anxiety — 首次压缩时机；去掉 85% 指令后 Kimi 84%→29%、DS 83%→40%、Opus 16%；
                   Kimi 32K 少 41% 输入 token（36M vs 62M）且分数更高；
                   代价：128K+ 无指令比 harness 基线低 ~8 分
§7 From Fewer Tokens to Cheaper Inference — KV cache 编辑失效原理；suffix KV reuse 原型（SGLang + Qwen3.6-27B）；
                                        prefill -4~15%/请求，准确率无可测变化
§8 Limitations — benchmark 小 / 压力是模拟的 / 训练未知 / KV 复用只测一个模型一个引擎
§9 Related Work — 自管上下文一族；编辑上下文的 serving 一族
§10 Discussion and Conclusion — 两个方向：训练模型 + 连通 harness 与引擎
```

---

## 12. 主线速览

### 12.1 骨架句

> **今天的 harness 在模型背后替它管上下文（80% 阈值自动压缩，有损、单向）；把压缩权通过 context API 交给模型后，"何时压、压哪段、压成什么"变成模型决策、原文可按 tag 回取，收益在紧预算下最大（GPT 32K：21%→56%）、代价是模型差异巨大（Opus 4% 采纳）与过早压缩（context anxiety）；而"上下文变短"要真变成"推理变便宜"，还得靠推理引擎复用未改变后缀的 KV cache（prefill -4~15%）——三层分工：决策在模型、执行在 harness、成本在引擎。**

### 12.2 逻辑主线

| 层 | 追问 | 答案 | 对应章节 |
|---|---|---|---|
| 现状 | harness 怎么管上下文？ | 80% 阈值触发 → 摘要早期历史，保留初始指令 + 最近 10 条；**有损、单向、模型没得选** | §2 |
| 替代 | 把决策权交出去会怎样？ | context API：`collapse(start,end,summary)` 区间替换 + **归档可回取**（信息损失变信息搬运） | §2 |
| 测量 | 有用吗？ | **有用，但强依赖模型与预算紧度**：GPT 32K 21%→56%；任务用不满窗口时（MLE）几乎无效 | §3–§4 |
| 差异 | 为什么模型之间差这么多？ | 采纳率（42–53% vs Opus 4%）、压缩力度（3.7× vs 1.5×）、回取率（GPT 19%）；**给了 API 不等于会用** | §5 |
| 副作用 | 会有新失败模式吗？ | **context anxiety**：压得太早（Kimi 29% vs 84%），无阈值指令时 128K+ 掉 8 分 | §6 |
| 成本 | 省 token 等于省钱吗？ | 不等于——编辑打断 prefix cache；**suffix KV reuse** 才能吃到（-4~15% prefill），且是近似 | §7 |
| 结论 | 下一步做什么？ | 训练模型学会用 API；让 serving 支持可编辑上下文与 KV 释放 | §10 |

### 12.3 层间依赖

- 没有"现状是无损可选"这个前提（§2），就没有换机制的动机；
- 没有 §4 的收益，§5 的模型差异就没有解释价值（差异恰恰解释了收益为什么不均匀）；
- §5 解释了 §6：会用 API 的模型（GPT）反而不焦虑，焦虑的是"半会不会"（Kimi 压太早、Opus 压根不压）；
- §7 依赖 §2 的"编辑"这个动作——没有模型发起的编辑，suffix reuse 无从谈起；
- ⭐ 三层的分工（决策 / 执行 / 成本）只有在 §4–§7 全跑完才成立。

### 12.4 收束图

```
现状：harness 越权替模型管上下文
  80% 阈值 → 摘要早期历史 → 有损、单向、模型没得选
        ↓ 提出替代：context API
模型自己决定：何时压 / 压哪段 / 压成什么
  └─ collapse(区间, 摘要)；原文归档，可按 tag 回取
        ↓ 测量（8K–512K × 4 模型 × 2 benchmark）
收益紧预算下最大：GPT 32K 21%→56%；MLE（用不满窗口）几乎无效
        ↓ 追问：为什么模型之间差这么多？
采纳率 42–53% vs Opus 4%；压缩 3.7× vs 1.5×；回取 GPT 19%
        ↓ 追问：会有新失败模式？
context anxiety：压太早（Kimi 29% vs 84%）；去掉阈值指令 → 128K+ 掉 8 分
        ↓ 追问：省 token 是不是省钱？
不等于：编辑打断 prefix cache → suffix KV reuse → prefill -4~15%
        ↓ 落点
决策在模型 · 执行在 harness · 成本在引擎（三层协同设计）
```

### 12.5 一句话总纲

> **给模型压缩自己上下文的权限，在紧预算下能换到接近三倍的准确率、还能省四成输入 token，但前提是模型真的会用——会压、会压狠、也会回头找；而要让这件事真的便宜，得让推理引擎支持"编辑后不重算"。**

### 12.6 本笔记的补充小节导读（哪些是论文、哪些是我加的）

| 小节 | 性质 | 内容 |
|---|---|---|
| §2.1 决策权的三种归属 | **我补的归纳** | 论文只测两种形态，我补了「模型优先 + harness 保底」的混合形态 |
| §4.1 逐模型读图 | **读图估计** | 从 Fig.2/3 读出 DeepSeek 收益≈0、Opus 倒退，以及两种失败形态之分 |
| §5.1 API 使用画像 | **二次分析** | 采纳率 × 力度 × 回取率三指标组合，判断"会不会用" |
| §6.1 三段式权衡 | **我补的归纳** | 压太早 / 恰到好处 / 压太晚，以及阈值旋钮该做成自适应参数 |
| §7.1 三层分工 | **我补的归纳** | 决策 / 执行 / 成本三层归位，并给出落地顺序 |
| §8.1 六项缺失消融 | **我的实验设计** | 论文没做的消融，各自怎么做 |
| §13.2 逐篇对话 | **我与其它笔记的对读** | 与 7 篇已有笔记逐条对照，含与 T4 的真实张力 |
| §14 复现清单 | **我的实验设计** | 最小可行版本 + 读数判读表 |

---

## 13. 与本系列其它笔记的关系

| 维度 | What makes a harness (2606.10106) | Code as Agent Harness (2605.18747) | LoopsBench (2608.00267) | 本文 (2611.34147) |
|---|---|---|---|---|
| 视角 | 给 harness 下定义（T1–T4） | 代码作为 harness 统一介质 | harness 之上还有 loop 一层 | **上下文压缩的决策权归属**，并推到 serving 层 |
| 核心产出 | T3 = 内容驱动的上下文管理 | 代码让环境可检查可编程 | 第一个 loop engineering 基准 | 两种压缩策略的横向实证 + suffix KV reuse |
| 与本文的交叉点 | **T3 被本文拆成两个正交问题：谁决定（harness/模型）、何时决定** | **context API = 把上下文变成可编程对象，是 §2.3 Code for Environment 的又一个实例** | 本文在 harness 与 loop 之间又插入一层：**serving/engine 层** | — |

三处值得单独指出：

1. **T3 的及格线被本文重新定义了一次，而 T4 则被真正挑战了**。2606.10106 说 T3 必须是"内容驱动而非长度驱动"，但默认**决策者还是 harness**（harness 按内容规则挑，模型只写摘要）。本文给出第二种满足 T3 的形态：**决策者也交给模型**——所以 T3 这条判据是**变宽了**。但 T4（控制不依赖模型配合）在完全交权、又不留兜底时是**被破坏**的（Opus 反例）。这两件事必须分开说：**T3 变宽，T4 变窄**，详见 §13.2 ①。
2. **本文是本系列里第一篇把"成本"画到 harness 之外的论文**。其余笔记讨论的都是"harness 层能做什么"，本文的 §7 明确要求**harness 与推理引擎协同**。这与 LoopsBench 的"harness 之上还有一层"是同一种分层直觉，只是那一层不是 loop 而是 engine。
3. **RSI 系列的读者可以借用它的度量口径**：本文对"模型有没有学会新能力"的判定方式（采纳率 + 行为分布 + 干预敏感度）正是 2607.07663 讨论的验证层级——**没有因果干预的对比只是相关性**。本文的"去掉 85% 指令"是一个 prompt 级干预，能看到行为位移，但没做能力训练，不能读成"模型学会了管理上下文"。

### 13.1 可实操启发（自建 harness 时可直接抄）

1. **先测采纳率，再决定要不要把压缩权交出去**。给模型一个 context API 不等于模型会用——本文四个模型的采纳率是 53% / 45% / 42% / **4%**。最小验证成本极低：跑一批任务，统计"至少调用过一次压缩 API 的任务占比"。低于 ~30% 时，交权基本是给噪声。
2. **把"首次压缩时机"作为一条常规监控指标**。它是 context anxiety 的直接读数，也是本文最有操作价值的发现：在 prompt 里给一条明确的阈值指令（85%）能把 Kimi 从 29% 拉回 84%，代价是紧预算下少压一点、128K+ 上少 8 分。**建议默认给阈值指令，并把它当成可调参数而不是常量。**
3. **压缩点尽量靠近 prompt 尾部**，别动长前缀。前缀命中 prefix cache 是免费的，编辑前缀会让其后全部重算；而 suffix KV reuse 能否吃到，取决于你有没有支持它的引擎——自建 harness 若用 vLLM/SGLang 默认配置，这 4–15% 是拿不到的。
4. **别把"上下文变短"当成省钱**。本文用一整节说明编辑会让 KV cache 失效；任何"缩短上下文"的优化，都应该同时报**prefill 计算量**而不只是 token 数。

> **我补的（第 5 条，未验证）**：本文所有结论都建立在"缩小预算模拟长任务"之上。真正值得做的下一步实验是**固定大预算 + 真实长任务**（比如 LoopsBench 那种长周期开发史），看模型驱动的压缩在**真实**长任务里是否还有同样的收益幅度。本文的代理指标没有回答"真实长任务里 context pressure 是多少"这个前置问题，而 §4 已经证明收益完全由这个比值决定。

### 13.2 逐篇对话（本文 vs 本系列其它笔记）

**① [What makes a harness a harness](../reading-notes-what-makes-a-harness/)（T1–T4）—— 真正的张力在 T4**

那篇的 T4 判据是：控制机制**不依赖模型是否配合**（"打个 log 或调 prompt 软约束"都不算）。

- 本文说：把"何时压缩"交给模型，就是把一部分控制权交给了模型。
- **冲突点**：严格按 T4 的字面标准，model-driven 的"何时压缩"这一环**依赖模型配合**，控制从确定性变成了概率性。
- 但另一面：harness 仍然握着**硬上限 + fallback + 归档保留**——这些是**模型不配合也照样生效**的确定性控制。

> **我补的**：所以 T4 其实应该拆成两层：**"会不会越界"（确定性，harness 说了算）** 与 **"什么时候优化"（概率性，可以交给模型）**。本文的 Opus 反例正好说明：**丢掉确定性那一层（完全交权且不兜底），T4 就真的破了**——而 §2.1 提的"模型优先 + harness 保底"恰好是把 T4 保住的设计。这也解释了为什么那篇的定义不用推翻，但需要加一层细化。

**② [Code as Agent Harness](../reading-notes-code-as-agent-harness/)—— context API 是"代码即运行介质"的一个新用法**

那篇的核心主张：harness 的统一介质是**代码**（可执行 / 可检查 / 有状态 / 受治理），其中 §2.3「Code for Environment」讲环境要**可检查、可追踪**。

- 本文的 `collapse(start, end, summary)` + 按 tag 回取，正是**把上下文变成一段模型可读写的代码操作**——环境的一部分（自己的历史）被模型用 API 改写。
- 合起来：Code as Agent Harness 说"用代码当介质"，本文给出一个具体的介质用法：**代码不只描述环境，还能改写环境本身**。

**③ [LoopsBench](../reading-notes-loopsbench-loop-engineering/)—— 三层结构：harness / loop / engine**

那篇说 harness 之上还有一层 **loop**（长周期执行），并且批评终局式 benchmark 看不到过程。

- 本文在 **harness 之下**又加了一层 **engine**（prefix/suffix caching、prefill 计算）。
- 合起来就是三层：**engine（算得便宜）→ harness（管得住）→ loop（跑得久）**。
- 而且 LoopsBench 抱怨的"看不到过程"，本文的四个行为指标（采纳率 / 压缩倍数 / 回取率 / 首次压缩时机）**正是可复用的过程指标模板**——不用重做 trace 分析，直接从 harness 侧埋点就能拿到。

**④ [Graph Engineering in the Era of LLM Agents](../reading-notes-graph-engineering/)—— 给「运行时状态管理」一个可编程原语**

那篇的 §4.4 Runtime State Management 谈的是**结构化"系统怎么运转"**，其中包含状态怎么存、怎么流转。

- 本文给了一个**具体的、可编程的、可回滚的**状态压缩原语（区间替换 + 归档 + tag 取回）。
- 合起来：Graph Engineering 那节是抽象层（该管什么），本文是实现层（怎么管）。两者对读时，Graph Engineering 给框架、本文给最小可用原语。

**⑤ [Applying Anthropic Primitives at Large Enterprises](../reading-notes-anthropic-primitives-harness/)—— 企业治理与"模型自己删自己上下文"的张力**

那篇的企业方案里有一条硬要求：**审计要能重建"agent 决策时已知什么"**，靠 git 镜像知识底座 + 每次同步一个 commit 实现。

- 本文的"归档可回取"看起来更审计友好，但**归档的是模型自己写的摘要**，不保证覆盖原文；而且模型**取回什么、取回多少不可预测**（GPT 19% 的压缩后回头找）。
- **结论**：企业场景不能直接把压缩权交出去。要么走 §2.1 的**混合形态**（harness 保底），要么保持 harness-driven 压缩、但**把原文也归档**（不是只存摘要），让审计重建的是原文而非模型的转述。

**⑥ [Recursive Self-Improvement in AI（验证层级）](../reading-notes-rsi-verification-hierarchy/)—— 给本文的结论定级**

那篇的核心工具是 **claim 强度 ↔ 证据需求**的校准。按它的标准给本文分两级：

| 能 claim 的 | 不能 claim 的 |
|---|---|
| ✅ "在受控的紧预算条件下，**会用 context API 的模型**能靠模型驱动压缩提高准确率"（有基线对照、有重复、有行为指标、有一次 prompt 级干预） | ❌ "模型驱动的上下文管理普遍优于 harness 驱动"（Opus 反例、DeepSeek 零收益、两个小 benchmark、压力是模拟的） |
| ✅ "采纳率/力度/回取率/时机是可用的过程指标"（行为侧证据，与结果方向一致） | ❌ "模型学会了管理上下文"（论文自己说是 conjecture；本文只是"没被训过也会用"） |

**⑦ [Agent Harness Engineering 综述报告](../reading-notes-agent-harness-engineering/)—— 给 ETCLOVG 的 C 层补上可测量性**

那篇的 **C 层（上下文与记忆管理）**在综述里是一份**清单**（有哪些做法）。本文把它变成了一个**可测量、可调参、有成本侧**的子系统：三个行为指标 + 一个阈值旋钮 + 一条 KV cache 账。读那篇的 C 层时，可以直接用本文的指标体系去验收。

---

## 14. 复现清单（自己搭 harness 时照着做）

![复现矩阵](assets/model_managed_context/fig_repro_matrix.svg)

### 14.1 最小可行版本（一天能跑起来的规模）

| 步骤 | 做什么 | 产出 |
|---|---|---|
| 1 | 在 harness 里加一个 context API：`collapse(start, end, summary)` + 按 tag 取回归档 | 决策层可交权 |
| 2 | 加三样信号：活的用量指示器、context-pressure warning、85% 阈值指令 | 执行层就位 |
| 3 | 埋四个行为指标：采纳率、压缩倍数、回取率、首次压缩占用率 | ⭐ 没有这四个数，后面什么都判断不了 |
| 4 | 跑两个策略 × 一个预算（如 32K）× 一个模型，各 ≥3 次 replicate | 第一张对照表 |
| 5 | 加"无阈值指令"这一组，看首次压缩占用率怎么变 | 判断是"模型不会"还是"模型乱来" |
| 6 | 查引擎是否支持 suffix KV 复用；不支持就至少把"压缩点靠近 prompt 尾部"这条做掉 | 成本侧兜底 |

### 14.2 读数判读表

跑完之后对着这张表看，**别只看分数**：

| 现象 | 大概率原因 | 下一步 |
|---|---|---|
| 采纳率 < 10%，分数低于基线 | 模型不会用 API（Opus 型） | **先上 harness 保底**，别急着交权 |
| 采纳率 > 40%，分数与基线持平 | 模型在乱压（DeepSeek 型） | 查回取率与摘要质量；考虑加训练或换模型 |
| 首次压缩占用率 < 50% | context anxiety | 调阈值指令；紧预算下早压是对的 |
| 首次压缩占用率 > 95% | 压太晚，会撞上限 | 阈值指令下调；检查 fallback 触发次数 |
| 分数涨了但输入 token 没降 | 压缩换成了更长的摘要 | 直接量"压缩后 token 数 vs 压缩前" |
| token 降了但端到端延迟没降 | KV cache 被编辑打断 | 看引擎是否支持 suffix 复用；压缩点往后挪 |

### 14.3 一条纪律

> **别在没埋行为指标之前就比较分数。** 本文最硬的结论是"收益高度依赖模型"，而这个依赖在分数上表现为"有的涨有的跌"，在行为指标上才表现为"采纳率/力度/回取"三组不同的形状。没有行为指标，你只能得到"这条路对我们没用"这种无法定位的结论。

---

## 附：图片清单

页面内图片全部放在 `assets/model_managed_context/`。论文原图取自 arXiv PDF 与 TeX 源码中的矢量图（两张 TikZ 图从 PDF 页面裁切）；归纳图为自绘 SVG。

| 文件 | 内容 | 用在哪 |
|---|---|---|
| `fig1_context_modes.png` | 两种上下文管理模式的对照（论文 Fig.1，TikZ） | §2 |
| `fig12_kv_cache.png` | 压缩后 KV cache 哪些能复用（论文 Fig.12，TikZ） | §7 |
| `adoption.png` | 至少一次压缩调用的任务占比（论文 Fig.4） | §5 |
| `compression.png` | 每次压缩的压缩倍数分布（论文 Fig.5 左） | §5 |
| `reopened.png` | 压缩后回取归档内容的比例（论文 Fig.5 右） | §5 |
| `pressure_gpt.png` | 上下文压力下模型的第一反应（论文 Fig.6，GPT 一例） | §5 |
| `score_budget_gpt.png` | OfficeQA Pro v2 分数 vs 上下文预算（论文 Fig.2，GPT 一例） | §4 |
| `mle_budget_gpt.png` | MLE-bench Lite 分数 vs 上下文预算（论文 Fig.3，GPT 一例） | §4 |
| `anxiety_gpt.png` | 首次压缩时的上下文占用率（论文 Fig.7，GPT 一例） | §6 |
| `kimi_input.png` | Kimi K3 分数 vs 累计输入 token（论文 Fig.8） | §6 |
| `suffix_prefill.png` | suffix KV reuse 的 prefill 削减（论文 Fig.13 左） | §7 |
| `suffix_reward.png` | suffix KV reuse 的 reward 变化（论文 Fig.13 右） | §7 |
| `fig_decision_rights.svg` | 压缩决策权的三种归属（harness 独占 / 模型独占 / 混合） | §2.1 |
| `fig_api_fluency.svg` | 四模型的 API 使用画像：采纳率 × 力度 × 回取 | §5.1 |
| `fig_anxiety_tradeoff.svg` | 压缩时机的三段式权衡 + 阈值旋钮 | §6.1 |
| `fig_three_layers.svg` | 决策层 / 执行层 / 成本层的分工与落地顺序 | §7.1 |
| `fig_repro_matrix.svg` | 复现实验矩阵与三处容易踩空的地方 | §14 |

> 论文另有多张按模型分列的曲线图（Fig.2/3/6/7/9/10 各 4 张），本文只放了被正文引用到的那一张，需要完整版可查 arXiv 原文。

---

## 附：我的评分

| 维度 | 评价 |
|---|---|
| 问题价值 | ⭐⭐⭐⭐⭐ 把 harness 的一个默认行为拿出来做受控对比，方向对 |
| 证据强度 | ⭐⭐⭐ 两个小 benchmark（90 题 / 22 竞赛）、模拟压力、训练未知，结论只能当方向性证据 |
| 工程可用性 | ⭐⭐⭐⭐ 采纳率、压缩时机、prefix/suffix 缓存三条都可直接落地成监控项 |
| 新颖度 | ⭐⭐⭐⭐ 压缩权归属不是新概念（CLM/SideQuest 已在做），但**横向四模型同接口对比**是新的 |
| 可信度 | ⭐⭐⭐⭐ NVIDIA 自家 harness，自评自家 API 是利益相关方，但负面结果（Opus 4%、焦虑代价）也照报了 |
