---
title: "Human-in-the-Loop Agent：risk gate、审批状态机与幂等审计"
title_en: "Human-in-the-Loop Agents: Risk Gates, Approval State Machines, and Idempotent Auditing"
date: 2026-12-28
tags: ["AI Agent", "LangGraph", "Human-in-the-Loop", "Workflow", "Evaluation"]
summary: "Agent 上线前真正要解决的不是能不能自动回复，而是何时必须停下来、停下来之后如何恢复、以及重复执行时如何不产生重复副作用。本文用一个可运行的客服工单 workflow 说明 risk gate、审批状态机、幂等与审计的设计，并给出 20 个固定场景的评测结果与失败案例。"
summary_en: "Before an agent goes to production, the hard questions are when it must stop, how it resumes after stopping, and how retries avoid duplicate side effects. This post walks through a runnable support-ticket workflow with a risk gate, an approval state machine, idempotency, and auditing, evaluated on 20 fixed scenarios."
repo: "https://github.com/zhenglieAllen/langgraph-support-workflow-agent"
draft: false
---

# Human-in-the-Loop Agent：risk gate、审批状态机与幂等审计

很多 Agent demo 的叙事是“全自动”：输入一句话，Agent 自己规划、调用工具、完成任务。但在真实业务里，全自动恰恰是最先被否决的方案。客服工单涉及退款、账号权限、数据导出和法律风险时，业务方真正关心的问题不是 Agent 能不能生成一封回复，而是：

1. 什么情况下它**必须停下来**等人工确认？
2. 停下来之后，状态存在哪里，进程重启后如何**恢复**？
3. 人工审批被重复点击、接口被重试时，如何**不产生重复副作用**？
4. 事后如何**解释**每一步是谁、在什么时间、基于什么证据做的？

这篇文章用一个可运行的项目回答这四个问题：[LangGraph Support Workflow Agent](https://github.com/zhenglieAllen/langgraph-support-workflow-agent)。它处理客服工单：分类、检索政策证据、起草回复、过 risk gate、高风险时暂停等待人工审批、更新工单系统，并记录完整审计链。代码开源（MIT），评测可离线复现。

## 问题与场景

场景设定为 SaaS 客服工单。工单类型包括账单（重复扣款、退款）、安全（账号异常）、API 问题、数据导出、账号权限、未知请求和法律风险。不同类型的风险完全不同：

- “如何导出我的数据”是低风险的说明类问题，可以自动回复；
- “我被重复扣款了，要求退款”涉及资金动作，必须人工确认；
- “请删除我的全部数据并出具证明”涉及合规与法律，必须升级处理。

如果把这三类工单交给同一个“自动回复”逻辑，系统要么过度保守（什么都转人工，自动化失去意义），要么过度激进（资金与合规动作被自动执行）。Human-in-the-Loop 的设计目标，是在这两者之间画一条**可解释、可评测**的线。

## 概念地图：workflow 而不是自由 Agent

这个项目刻意不用“LLM 自由规划”的形态，而是显式 workflow：

```text
intake
  → classify            分类、优先级、置信度
  → retrieve knowledge  检索政策证据
  → draft reply         起草回复
  → risk gate           风险判定
  → human approval      approve / revise / reject / escalate
  → update ticket       更新工单系统
  → ready to send / escalated
```

每个节点有明确的输入、输出和状态字段，LangGraph `StateGraph` 负责编排。为什么不用自由 Agent？三个原因：

- **可审计**：节点边界清晰，每一步的输入输出都能落盘记录；
- **可评测**：分类准不准、risk gate 拦没拦住，可以逐节点度量；
- **可恢复**：状态在节点之间持久化，暂停和重启都有明确的恢复点。

自由规划的 Agent 在探索型任务里有价值，但在有明确业务规则和合规要求的流程里，显式状态机是更成熟的选择。这也是我做企业 AI 系统时反复验证的判断：**先把流程做成可控的，再在节点内部引入模型智能。**

## 关键设计一：risk gate 是策略，不是模型输出

risk gate 的输入是分类结果、优先级、置信度和命中的风险信号，输出是三档风险（low / medium / high）与处置动作（自动通过 / 人工审批 / 直接升级）。

这里最重要的设计决策是：**风险判定由确定性策略执行，模型只提供信号。** 分类和起草可以由 LLM 完成（项目中可选 MiniMax 作为 hosted provider），但“是否需要人工审批”由规则决定。原因很实际：

- 策略可审查：业务方能读懂、能改、能签字确认；
- 策略可测试：20 个固定场景逐个断言风险档位；
- 模型升级不改变安全边界：换模型只影响信号质量，不影响闸门逻辑。

反过来，如果让模型自己输出“是否需要人工审批”，每次模型版本变化都可能悄悄移动安全边界，而这种变化很难在上线前被发现。

## 关键设计二：审批是状态机，不是弹窗

人工审批在很多 demo 里是一个确认弹窗，点完就结束。在这个项目里，审批是 workflow 状态机的一部分，工单有明确的生命周期状态（如 `waiting_approval`、`ready_to_send`、`escalated`），审批动作有四种：

- **approve**：按草稿继续执行；
- **revise**：人工修改后继续；
- **reject**：驳回草稿，回到处理流程；
- **escalate**：升级给更高级别处理人，Agent 退出。

状态持久化在 SQLite checkpoint 中，进程重启后可以从 `waiting_approval` 恢复，而不是从头重跑。这一点在长流程里至关重要：人工审批可能几小时后才发生，期间服务重启、部署、扩缩容都不能让工单丢失或重复处理。

需要说明的边界：当前 LangGraph checkpointer 使用内存版 `MemorySaver`，持久恢复由项目自己的 SQLite store 实现；把 checkpoint 换成 LangGraph 的持久化 checkpointer（如 PostgreSQL）是明确的 roadmap 项。写博客和做项目一样，未实现的东西要标注清楚。

## 关键设计三：幂等与审计，先于功能

业务自动化最常见的事故不是“答错了”，而是“执行了两次”：审批被重复提交、CRM 更新被重试、通知发了两遍。因此项目在两个地方做了幂等：

- **审批动作**带 idempotency key，重复提交同一审批只生效一次；
- **工单更新**带 idempotency key，processed-action ledger 记录已执行的动作，重试时直接返回已处理结果。

审计链记录每个节点的名称、时间戳、耗时和估算成本。审计的价值不只是事后追责，它还是评测和成本治理的数据来源：哪个节点最慢、哪类工单最贵、人工接管率是多少，都从审计事件里算。

## 评测：20 个固定场景，离线可复现

评测集包含 20 个固定场景，覆盖账单、安全、API、数据导出、账号权限、未知请求、法律风险，以及 approve / reject / escalate 三种审批路径。评测默认离线运行（确定性规则 + mock tools），不消耗模型额度，结果可复现：

| 指标 | 结果 |
|---|---|
| Category accuracy | 100%（20/20） |
| Risk-gate accuracy | 90%（18/20） |
| Completion rate | 100%（20/20） |
| Human takeover rate | 65% |
| 平均本地延迟 | 约 3.7–4.0 ms |
| Hosted cost（离线评测） | $0 |
| 单元/验收测试 | 12 passed |

另外做过一次真实 hosted model 的最小 live smoke：重复扣款工单被分类为 billing / high risk，正确停在 `waiting_approval`，共 2 次调用（217 input / 143 output tokens）。这验证的是“真实模型信号 + 确定性闸门”的组合路径，而不是模型质量本身。

human takeover rate 65% 值得单独说：它不是越低越好。在这个场景集里，高风险工单占比被刻意拉高，65% 的接管率说明闸门在认真拦截。生产环境里应该监控的是接管率的**变化**——它突然下降可能意味着闸门失效，突然上升可能意味着分类退化。

## 失败案例：两个被低估的风险

risk-gate accuracy 不是 100%，失败的是 s09 和 s18 两个账号/workspace 相关场景：预期 medium risk，系统判定为 low。复盘结论是：**涉及权限变更的动作，即使语气平和、分类明确，也应默认 medium 以上风险。** 这类失败恰好说明了固定评测集的价值——它把“策略盲区”变成可回归的测试用例，修策略时先看这两个场景是否转绿，再看有没有误伤其他场景。

我保留这两个失败在评测报告里，而不是调参调到 100%。评测集的意义是暴露问题；为了指标好看而删样本，是自欺。

## 适用边界与未解决问题

这个设计适用于：流程明确、有合规/资金/权限风险、需要人工兜底的业务自动化。它不适用于开放式探索任务，那类任务更适合自由 Agent + 沙箱。

未解决/未实现项（明确标注）：

- CRM 与通知是 mock adapter，真实集成需要重试与死信处理；
- LangGraph 持久化 checkpointer 未接入，当前靠项目 SQLite store 恢复；
- 评测集只有 20 个场景，生产级需要扩到数百个并包含对抗样本；
- 分类与起草的 hosted model 质量未做系统评测，live smoke 只验证了路径。

## 结论

Human-in-the-Loop 不是给 Agent 加一个确认按钮，而是一套工程控制：**risk gate 决定何时停，状态机决定停在哪，幂等决定重试不出事，审计决定事后说得清。** 模型负责信号与草稿，策略负责边界。把这四件事做扎实，自动化才敢从 demo 走进生产。

代码与评测：[github.com/zhenglieAllen/langgraph-support-workflow-agent](https://github.com/zhenglieAllen/langgraph-support-workflow-agent)（MIT License，Docker Compose 可直接运行，评测离线复现）。

## References

- LangGraph documentation — https://langchain-ai.github.io/langgraph/
- Lilian Weng, “LLM Powered Autonomous Agents”, Lil'Log, 2023 — https://lilianweng.github.io/posts/2023-06-23-agent/
- 项目仓库与评测报告 — https://github.com/zhenglieAllen/langgraph-support-workflow-agent

---

*本文数据来自项目离线评测与一次经授权的最小 live smoke；场景为构造样本，不代表生产流量分布。*
