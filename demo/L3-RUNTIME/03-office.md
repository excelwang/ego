---
version: 1.4.0
---

# L3 · 工作琐事

依据业务 L1 的 OFFICE 契约。涉及票据与交单的工作另见[发票报销](04-reimbursement.md)。

## [workflow] OfficeCycle · 归集、会议与行动项

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.OFFICE.DIGEST, CONTRACTS.OFFICE.MEETING, CONTRACTS.OFFICE.RELEASE, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.REVIEW

**Rationale**: 信息归集、会议完成和履行承诺是不同的结果。

**Steps**

1. Daemon 监听获准的邮件、消息、日程和文档动态。按事件唤起 Worker 过滤噪音，核对同一行动项在不同渠道的记录。候选重复项保留各来源，责任人或期限冲突时标明差异。Ego 按 Triage 决定立项、关联或放弃。邮件和日历中的同一场会议共用事务，生活日程只引用该会议。出行与报销有各自完成标准时分别关联。取消会议时复核在途预订与报销资格，不自动退订或撤单。放弃后停止派工。
2. Ego 按 WatchTiming 为会前材料准备、确认、协调以及会后行动项预留处置时间，改期时重算。会前组织议题、背景材料、未决事项与参考引用。需整理机要附件时，由本地机要秘书按 [HandleConfidentialAdmin](06-secretary.md) 归集，按接收范围脱敏，拟稿仍交 Worker。会后核对纪要和决议，把每项行动与责任人、期限、跟进状态关联，缺失信息标为待核。后续变更保留与原决定的关系。
3. 跟进临期、超期和阻碍，按日或周汇总。普通通知不逐条打扰，冲突、重大风险及需决定事项即时上报。会议与生活安排冲突时，按 Prioritize 一并说明影响、期限与选项，不能自行改写日程。
4. Ego 按 ReviewScope 判断草稿、敏感表态和承诺的验收要求。关键措辞或承诺边界需要认知判断时另派独立 Worker 核实。需对外发送、公开发布、作出承诺、进行敏感表态或变更日程时，呈现本次动作、内容版本、接收范围及时间。按 DecideAuthority 同时核对其他适用要求。发送含证件的附件须明确覆盖发送、附件版本及披露用途。将待批项连同已有约束交 Transition。仅确认草稿不能放行，内容、对象或时间变化后须重新请批。
5. State 核对当前内容及附件的放行依据后，通过 ExecuteAction 执行获准动作，记录发送、发布或日程变更的实际结果。结果不明时先核实，不能重复执行。会议结束或发送成功后，未履行的承诺和行动项继续跟进，逐项核实完成证据后才办结。

## [workflow] PrepareCommunication · 拟稿与交付

Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.OFFICE.DRAFT, CONTRACTS.OFFICE.RELEASE

**Rationale**: 草稿应让用户能在发送前识别事实与承诺。

**Steps**

1. 从 ProjectView 取得获准资料，准备邮件、评审意见或汇报材料，标明引用、待核事实、收件范围、敏感措辞和可能形成的承诺。
2. 经 SharedRecord 提交草稿版本与待决定事项。User 可在敏感措辞、承诺或日程冲突处接管。交回后仅沿用仍有效的版本，草拟工单不执行发送。
