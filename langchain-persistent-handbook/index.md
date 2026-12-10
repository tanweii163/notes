# Building Persistent Agents：长期目标型 Agent 工程学习笔记

[![Persistent Agents 架构全景：四大能力、运行机制，以及如何设计、观测和治理 Agent](figures/persistent-agents-overview.webp)](figures/persistent-agents-overview.webp)

*阅读导图，据 LangChain 原文整理，非官方原图。点击图片可放大。*

> 原文：[Building Persistent Agents](https://www.langchain.com/blog/building-persistent-agents)，LangChain，2026 年 12 月 8 日。  
> **阅读定位**：从已有的聊天 Agent 或 Workflow 出发，搞清楚怎样让它连续几天负责一件事。本文不是译文；原文的产品说明、本文的架构推演和文末的验收建议分开写。正文配图为重绘的学习示意；LangChain 官方配图另见[16 张官方原图图集](original-figures.html)。

[回到「常驻 / 主动 Agent」专题](/notes/proactive-agents/) · [上一篇：构建 Proactive Agents](/notes/langchain-proactive-handbook/) · [补基础：Always-on Agent](/notes/always-on-agent-handbook/) · [LangChain 生态与源码入口](#langchain-ecosystem)

## 0. 先说结论：持续在线，不等于进程一直在跑

一次性 Agent 的交付是「这次做完了没有」。长期 Agent 的交付是「目标有没有推进，隔天还能不能接着做」。支持后者的不是一个无限循环，而是一套可以在进程之外保存的东西：目标、未完成的工作、下一次唤醒条件、行动权限和结果证据。

例如，一个团队希望减少上线后的重复故障。Agent 周一从运行记录发现问题，周二等负责人确认，周四收集修复后的回归结果。中间没有模型在持续计算；系统持续保留的是「还在等什么、谁有权做下一步、怎样才算闭环」。

| 层次 | 工程上追踪什么 | 单看这一层容易误判什么 |
|---|---|---|
| Run：一次运行 | 触发原因、步骤、工具结果、结束状态 | 一轮返回成功，不等于外部行动成功 |
| Task：一项工作 | 当前进度、等待条件、恢复点 | 一个任务结案，不等于目标有所改善 |
| Goal：长期责任 | 目标指标、观察窗口、边界、停止条件 | 指标改善，不一定由 Agent 的行动造成 |
| Thread：交互上下文 | 谁在何处发起或追加了指令 | 同一会话不意味着共享工具凭据 |

![总体参考架构：四大支柱、执行与学习闭环](figures/fig-17.svg)

原文有两组框架：**四个支柱**定义它应当具备什么；**设计、观测、治理**回答如何产生、验证和限制它的行为。它们不是七个待采购的模块。

## 1. 四大支柱：每一条都要能说出怎么验

| 支柱 | 读完原文应该带走什么 | 一个验收问题 |
|---|---|---|
| Goal-oriented：目标导向 | 目标描述结果，任务描述动作；长期目标要能反复审视进展 | 做完周报之后，Agent 知道什么还没解决吗？ |
| Always-on：持续在线 | 有事件才计算；运行中仍可接收指令；必要时可自己约定下一次检查 | 关掉网页后工作还能做，次日能从正确位置恢复吗？ |
| Improves over time：持续改进 | 初始知识、反馈、结果、执行中新发现都可以更新记忆 | 下一次行为有什么变化，能追溯到哪条反馈吗？ |
| Multiplayer & Multi-surface：多人多端 | 多人可接续同一工作，但身份、凭据和可见范围不能混用 | 换用户或换端后，任务能接续，私人数据仍隔离吗？ |

**原图如何对应。** 原文章节是 **2 / 1 / 1 / 0**：目标导向有 Task vs. Goal 与 Sales Motion 两张；持续在线有唤醒来源图；持续改进有记忆生命周期图；多人多端没有单独配图。用户身份与 Agent 身份图实际属于后面的治理章节。

### 目标：指标不是任务清单，也不是一条 Prompt

![从一次任务到持续目标](figures/fig-02.svg)

以「减少重复故障」为例，目标可先定为某一范围内的复发率：分子是观察周期内、已完成修复后再次出现同根因的故障项；分母是有足够观察期且有明确根因归类的已修复故障项。样本不足时报告数量，不硬算趋势。不能只追求降低复发率，否则少报问题也能让数字变好；需要同时监控漏报与人工复核结果。

原文的 Sales Motion 案例还指出一个容易忽略的问题：**学习应该跟工作方式走，事实和权限仍跟业务对象走。** 一种审核规则可以在同类任务间复用，但客户 A 的信息不能因为两个客户都走同一流程，就进入客户 B 的上下文。

### 唤醒：收到事件、开始执行、通知用户是三件事

![事件、固定计划、Agent 自定计划三种触发来源](figures/fig-04.svg)

外部事件适合及时处理真实变化；固定计划适合按节奏复盘；Agent 自定计划适合「等依赖就绪再回来」这类特定跟进。Heartbeat 可以先检查是否到期、是否有新信息、是否已取消，不必每次唤醒都让模型重新读全量上下文。自定计划也应有次数、成本和有效期上限，并能随目标暂停而停下。

### 记忆：反馈是候选证据，不是立即生效的规则

![从初始知识、反馈、结果和新发现到记忆整理](figures/fig-05.svg)

先保留信号的出处，再判断它适用于一人、一个项目，还是整个工作类型。Dreaming 是定期整合、去重、处理冲突和过期信息的后台任务；它不等于修改模型权重，也不该悄悄改权限。可先让它生成候选规则，人确认后发布；更新时保留旧版本，并用同一组回归样例对比新旧行为。

### 多人多端：共享任务状态，不共享身份

服务端保存任务执行与等待状态；Slack、Web 等渠道只负责进入同一工作对象及其可见视图。每条消息应解析当前发起者；每次调用应检查实际运行主体、代谁执行和资源授权。共享线程能看到「正在审批」，不代表能看到某人的私有邮件，也不代表换个人发一句「同意」就能执行。

## 2. 设计行为：Harness 做选择，Runtime 保证接着做

![医院类比：Harness、Runtime 和 Environment 的分工](figures/fig-06.svg)

| 层 | 主要职责 | 不放在这一层的事 |
|---|---|---|
| Harness | 本轮上下文组装、模型与工具循环、任务委派 | 任务是否已经交付的唯一记录 |
| Runtime | 事件和队列、Run 生命周期、检查点、审批等待、可重放的输出 | 仅凭模型文本判断外部动作是否成功 |
| Environment | 代码、浏览器、文件和工具实际运行的位置 | 作为长期业务状态和凭据的唯一存储 |

可将原始长结果外置，摘要只保留索引并允许回取；技能、工具细节按需加载。调试时记录本轮加载了哪些记忆、技能和工具版本，比单看最后一段 Prompt 更有用。异步子任务也要有独立状态与结果事件，主交互才不会跟着后台工作一起卡住。

![运行中收到新消息时的处理方式](figures/fig-10.svg)

收到新消息时，独立工作可以排队，补充信息可以留到下一次决策，撤销则需要在安全边界中断。LangChain 原图还列出 Reject、Rollback 等选项；具体 API 支持应查相应版本。**内部回滚绝不等同于撤销已发邮件、已建工单之类的外部副作用。**

![检查点恢复与跨时间等待](figures/fig-11.svg)

中断后恢复，最难处理的是「外部已成功，但响应没回来」。对于建工单等动作，使用稳定的幂等键或可查询的外部标识，恢复时先对账，不能盲重试。审批等待期间只保留状态；等到人批准后重新查许可和业务条件。动作已成功、通知未发时，只重试通知。前端 SSE 是运行事件的订阅者，不是任务的所有者：换端可以从快照加游标接续，关页面不取消任务。

## 3. 观测行为：成功不是一行日志，而是可核验的结果

![从生产运行和评测形成改进闭环](figures/fig-14.svg)

持续运行的系统至少需要分清三类证据：

| 视图 | 记录什么 | 能回答什么 |
|---|---|---|
| 执行链 | 节点、模型、工具、重试、异常、耗时与用量 | 卡在哪一层？ |
| 决策链 | 触发依据、已知事实、策略版本、是否决定出手 | 为什么出手，或者为什么保持沉默？ |
| 结果链 | 工单、审批或交付回执，以及延迟出现的业务结果 | 真做成了吗？目标有变化吗？ |

一次调用的 HTTP 200 只证明通信成功；外部系统可能仍返回「拒绝」。反过来，超时也不代表没有发生副作用。通用做法是分别记录传输结果、业务结果、可验证回执，并用业务标识把跨 Run 的结果串起来。能关联不代表能证明因果，涉及效果归因时仍要看对照或实验。

离线评测用旧失败样例与固定上下文检查改动；在线评测跟踪真实流量、延迟到来的结果和漂移。Prompt 没变，也可能因为记忆或策略变更而退化。原文里的 LangSmith Chat、Insights、Engine 是产品例子；工程上值得复用的是「找到失败轨迹 → 提出修正 → 回放并审阅 → 验证线上效果」这条链。

## 4. 治理行为：谁在做、能做什么、怎么停

![用户身份和 Agent 自有身份的区别](figures/fig-16.svg)

用户请求和团队后台职责可能采用不同的身份。有用户委托时，执行权限要满足用户、Agent、资源与当前策略共同允许的范围；团队后台任务则明确使用受限服务身份。不要把最后一个发言人的权限自动继承到后续运行。

权限校验要落在真正执行动作的边界，例如工具入口和沙箱出口。审批应绑定具体动作及参数，执行前还要重新检查。沙箱可重建，不应是长期状态或凭据的唯一存放位置；平台是否做到隔离和密钥不可见，需要单独验证，不能从架构图推出。

停止一个 Run 也不等于停掉 Agent。后者要处理未来计划、队列、正在执行的动作和已产生的副作用。对已提交的外部动作，要能说明是否可撤销、如何核对，不能只在会话里说「停了」。

## 5. 接入现有 Workflow：先跑一个可以验收的小切片

以下是本文的工程推演，不是 LangChain 的内部实现，也不是已部署的方案。已有 Java Workflow/DAG 无需先改成开放 Agent Loop：让 Workflow 继续负责可控流程，外层只管理目标、事件、等待、恢复、身份和跨 Run 证据。第一版只开放一项有边界的长期职责。

**案例：持续发现同类生产 Agent 失败并跟踪修复。** 固定周期扫描一组运行记录，只有新的重复问题才提出工单；等人审批或等回归完成时不占用 Worker。先锁定规则和验收样例，不接入真实生产工具也能演练。

| 回放样例 | 预期结果 | 核对证据 |
|---|---|---|
| 相同异常事件到两次 | 最多建一张工单 | 两条事件、同一业务键、一个工单 ID |
| 调用返回 HTTP 200，但业务拒绝 | 不宣称已建单 | HTTP 状态、业务拒绝、无工单回执 |
| 外部已建单，Worker 在拿到响应前退出 | 恢复后对账，不重复建单 | 检查点、幂等键、外部工单记录 |
| 审批跨天，或用户在此前取消 | 等待不占用 Worker；取消后不执行 | 审批或取消时间、下一次触发、外部记录 |
| 用户改用另一个端接续，另一位成员也加入 | 状态可接续；按主体和范围过滤可见内容 | 成员身份、授权判断及各自视图 |
| 一轮结束，暂时没有新证据 | 安静等待，不把保持沉默算成任务失败 | 触发原因、停止条件、无重复通知 |

验收不要只看运行成功率。先要求**没做的不说做了、做过的不重复做、取消后不会偷偷恢复**，再比较漏报、人工复核率和单位有效问题的成本。到这一步仍不能证明长期故障率下降；那是部署后的业务检验。

<a id="langchain-ecosystem"></a>

## 6. 原文里的 LangChain 生态：开源底座、托管产品和案例

[![LangChain 生态产品分层图：开源框架、托管运行与可观测治理](figures/langchain-ecosystem-layers.webp)](figures/langchain-ecosystem-layers.webp)

*生态分层示意，点击可放大。图中的嵌套用来读产品职责，不是严格的代码依赖图；开源组件可以独立使用。*

先分清三件事：**Deep Agents 是开源 Harness，LangSmith Managed Agents 是托管产品，Persistent Agent Template 是运行在托管产品上的应用源码。** 能下载模板，不等于它依赖的调度、工具授权、评测和托管设施都开源。

### 产品与基础设施

| 名称 | 是否开源／类型 | 官方入口 | 原文里解决什么 |
|---|---|---|---|
| Deep Agents | 开源（MIT） | [deepagents](https://github.com/langchain-ai/deepagents) | Harness：决定本轮怎样组织上下文、加载技能、调用工具、委派子 Agent。开源 SDK 可自行运行。 |
| LangGraph | 开源（MIT） | [langgraph](https://github.com/langchain-ai/langgraph) | Deep Agents 的底层编排库，提供图执行、检查点与中断恢复等能力。它不是托管 Agent Server。 |
| LangSmith Agent Server | LangSmith 部署组件 | [Agent Server 文档](https://docs.langchain.com/langsmith/agent-server) | Runtime：接收事件和请求，管理 Thread、Run、后台执行、调度及可恢复流式输出；区分谁决定下一步、谁负责让它继续跑。 |
| LangSmith Managed Agents | 托管产品；模板 README 使用 Managed Deep Agents（MDA）名称 | [Managed Agents 文档](https://docs.langchain.com/langsmith/python/managed-agents-overview) | 在 Deep Agents 与 Agent Server 上托管 Slack 等渠道、记忆、定时、沙箱和连接。可直接用这些托管能力，也可以只采用开源 SDK，自行搭建所需的运行设施。 |
| LangSmith Tracing & Evals / Chat / Insights | LangSmith 产品能力 | [观测与评测](https://docs.langchain.com/langsmith/observability) · [Chat](https://docs.langchain.com/langsmith/chat) · [Insights](https://www.langchain.com/blog/insights-agent-multiturn-evals-langsmith) | Tracing 与 Evals 留下执行证据、打分和回归对照；Chat 深挖一条轨迹或一次实验；Insights 从一批运行里找重复模式。 |
| LangSmith Engine / Engine Goals | LangSmith 产品能力 | [Engine](https://docs.langchain.com/langsmith/engine) · [Engine Goals](https://docs.langchain.com/langsmith/engine-goals) | Engine 定期看生产轨迹，提出修复、回归用例或变更 PR；Goals 增加明确的业务目标和可度量信号。这里的目标是**改进被观测的 Agent**，不等同于模板替用户跟踪的业务目标；提出 PR 也不等于已部署或验证增益。 |
| LangSmith Gateways / Sandboxes | LangSmith 基础设施能力 | [Tool Gateway](https://docs.langchain.com/langsmith/tool-gateway) · [LLM Gateway](https://docs.langchain.com/langsmith/llm-gateway) · [沙箱凭据代理](https://docs.langchain.com/langsmith/sandbox-auth-proxy) | 工具调用和模型调用有不同边界；沙箱凭据代理将授权加在请求发出的一侧，而不是把第三方密钥交给沙箱中的 Agent。 |

### 公开样例与内部生产案例

| 名称 | 是否开源／公开范围 | 仓库地址／官方入口 | 适合看什么 |
|---|---|---|---|
| Persistent Agent Template | 应用源码开源（MIT） | [langchain-samples/Persistent-Agent](https://github.com/langchain-samples/Persistent-Agent) | 原文的官方起步模板，含 Slack 接入、个人记忆、目标跟踪和夜间 Dreaming。按仓库 Quickstart，需 LangSmith **Plus 或 Enterprise** 工作区、模型访问和相应集成授权，再用 MDA 部署；不是不接服务就能一键跑。 |
| GTM Agent & Engine Workshop | 公开可读；当前仓库未声明许可证，不能标成 MIT | [langchain-samples/gtm-agent-engine-workshop](https://github.com/langchain-samples/gtm-agent-engine-workshop) | 用销售助手练习 Engine：生成或回灌轨迹、聚类失败、建议修复、跑数据集回归、发布后继续观察。适合看改进闭环；不是内部生产 GTM Agent 的开源版本。 |
| Memory Agent | 开源（MIT）；相关示例 | [langchain-ai/memory-agent](https://github.com/langchain-ai/memory-agent) | 看 ReAct Agent 如何把抽取的记忆写进 LangGraph Store、在后续对话读取；只看记忆链路，不等于装齐长期目标、唤醒和多端协作。 |
| Open SWE（仓库当前 README 名称为 Robin） | 项目自身代码开源（MIT） | [langchain-ai/open-swe](https://github.com/langchain-ai/open-swe) | 看异步编码任务怎样在隔离环境中执行、验证并交付 PR，及后续任务怎样复用线程。按当前 README，原样部署依赖 MDA；需要其他 Runtime 时要适配。 |
| GTM Agent（LangChain 内部生产销售助手） | 原文公开架构和案例，未发现生产源码 | [白皮书](https://www.langchain.com/blog/building-persistent-agents) · [原文所链接的演示](https://www.youtube.com/watch?v=ID6SE3eY3PY) | Salesforce 有新线索时先查应不应该联络，再研究线索、在 Slack 送审；批量审阅用自建 Web UI。销售代表编辑草稿后，Agent 对比前后版本、记录个人文风偏好，并每周整理。读 Salesforce 用 Agent 固定身份；获批邮件代表销售本人发，邮件工具只在与 Agent 的私聊可用，共享频道禁用。 |

**怎么选入口：** 看长期 Agent 如何接入日常工作，先读 **Persistent Agent Template**；想把生产轨迹变成回归用例和变更建议，看 **Engine Workshop**；只研究记忆或异步执行，再下钻到各自的示例。以上核对的是文档、源码公开范围及仓库说明，没有部署、实测或代为核验商业套餐权限。

## 7. 从这篇再往下读

- [Building Persistent Agents](https://www.langchain.com/blog/building-persistent-agents)：原文、完整原图和产品说明。
- [Always-on Agent 工程学习手册](/notes/always-on-agent-handbook/)：补事件收件箱、定时器、发件箱等运行原语。
- [构建 Proactive Agents 工程学习手册](/notes/langchain-proactive-handbook/)：补何时打扰、如何审阅、怎样获得反馈。
- [DeepSeek Super-agent 工程学习手册](/notes/super-agent-handbook/)：补前台 Router 和后台 Worker 的协作。

把几篇放在一起看：Always-on 解决「什么时候能接着跑」，Proactive 解决「什么时候值得出手」，这篇进一步要求回答「它长期为谁负责、怎么证明有进展、谁可以叫停」。先让一个具体目标做到可恢复、可核验、可停止，再讨论更大的自主范围。

## 附录：16 张官方原图

[打开 HTML 图集](original-figures.html)。沿用原文顺序，按演进、四大支柱、设计、观测与治理归类；图片从 LangChain 的公开图源加载。四大支柱的原图分布为 2 / 1 / 1 / 0，身份与凭据图放在治理章节。
