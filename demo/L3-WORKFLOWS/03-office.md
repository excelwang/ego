---
version: 1.19.0
---

# L3 · 日常琐事的沟通与跟进

由同一机要秘书按 [AssignSecretary](06-secretary.md) 承办。涉及周期、比选、资金或敏感资料时同时按 [LifeCycle](05-life.md) 核对。按需查信、文件盘点和私人文稿由[机要秘书](06-secretary.md)按专项委托办理。涉及票据与交单的工作另见[发票报销](04-reimbursement.md)。

## [workflow] OfficeCycle · 归集、会议与行动项

Implements: [Role: ROLES.Demo.Ego]
Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.OFFICE.DIGEST, CONTRACTS.OFFICE.MEETING, CONTRACTS.OFFICE.RELEASE, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.REVIEW, CONTRACTS.CROSS_SCENE.IMPACT, CONTRACTS.CROSS_SCENE.CAPACITY, CONTRACTS.CROSS_SCENE.PERIODS, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 信息归集、会议完成和履行承诺是不同的结果。

**Steps**

1. 信息整理委托按 ObserveSignal 分期。未获委托或委托暂停时不启动新一期，其他获准入口的信号照常分诊，单次查信按 ReadMail 办理。Ego 经 Triage 核对当期整理事务的立项范围后派工。秘书在获准视角内初筛邮件、消息、日程和文档动态，归集同一行动项的来源，标明责任人或期限差异。
   - 新事项按 ReportProgress 提交最少必要的信号与来源。场次或归属未明时，Ego 沿原信号分诊、请批，需独立核验的专业判断交 ReceiveWork。决定放弃时按 Triage 撤出专属用途并停用相应分诊，保留当期整理和其他事项仍需的请求。迟到批准不恢复已放弃的邀请。
   - Ego 按 SharedRecord 比对邀请标识、组织方、场次与改期记录。同一场会议的邮件和日历共用目标与有效请求，系列会议不能仅凭标题合并。独立目标可在登记时一并立项。
   - 派工拟稿、整理会前材料或直调办理前，按 RecordContracts 确认会议目标已立项且覆盖本次工作。仅有整理工单、目标登记或分诊查阅许可时不得办理，也不得回复、预订或改期。按会议、材料范围及交付要求经 [RunAssignment](../../specs/L3-RUNTIME/03-execution.md) 复用整理工作。按会议标识、原场次、目标时段和实际日历记录核对改期效果，复用同一改期请求。出行和报销按独立目标关联。
   - 场次误合并时先核实已发通知和预订，再按 SharedRecord 纠正。归属纠正、改期或取消时按 AssessImpact 复核行动项、在途预订及报销资格，撤出失效选项，不自动退订、撤单或认定承诺已解除。
   - 会议事务归档时按 Transition 和 RunAssignment 停止该会议的材料整理与通知工单。旧附件引用不得再用于办理，迟到的纪要仅留证。未发通知不再发起，已发通知按约定核实实际结果。独立的报销和例行整理按各自委托办理。
2. Ego 按 WatchTiming 为会前材料准备、确认、协调以及会后行动项预留处置时间，改期时重算。秘书会前组织议题、背景材料、未决事项与参考引用。需整理机要附件时，由本地机要秘书按 [HandleConfidentialAdmin](06-secretary.md) 归集，脱敏步骤按 AssignSecretary 分工并核对接收范围，秘书按 PrepareCommunication 拟稿。会后核对纪要和决议，把每项行动与责任人、期限、跟进状态关联，缺失信息标为待核。后续变更保留与原决定的关系。
3. 秘书跟进临期、超期和阻碍，按日或周汇总。普通通知不逐条打扰，冲突、重大风险及需决定事项即时上报。任意日程冲突时，秘书列出可行调整及影响，Ego 按 Prioritize 一并说明影响、期限与选项，不能自行改写日程。Ego 按 AllocateResource 核对本人时段、路途耗时和场地占用。秘书只获得必要的可用时段，会议通知不得说明私人冲突原因。
   - 提供材料和交付汇总前，Ego 按 DecideAuthority 核对日程空档、正文、附件、引用和接收者已见的行程。若能反推私人安排，改为仅列可选时段并重核。仍存疑则停交。ProjectView 在提供和使用资料时核验，普通直发也须经第 5 步。
   - 约定评估打扰时，Ego 将跨事项共用的请求引用、实际提醒、主动接管记录及可比依据交 [UserEffort](../../specs/L3-RUNTIME/02-control.md) 核算，随周期汇总说明变化。因会议改期决定未被沿用而再次纠正时，关联原决定和本次输入。若时段或约束确有变化，按新决定处理。不得用邮件数量或等待回复的时长代替用户投入。
4. 按 ReviewScope 核对实际用途。内部提纲采用自检时，秘书对照邀请和议程逐项标明场次、议题与待确认事项，Ego 对同版提纲逐项复核，依据随原单提交 ReviewGate。改作关键对外交付或涉及重要承诺时另派独立 Worker。外发、公开发布、承诺、敏感表态和改期按 OFFICE.RELEASE 请批，改期与通知分别核权。Ego 按 DecideAuthority 补齐各收件人和渠道适用的限制。向 User 呈现动作、内容版本、收件范围和时间，待决条件交 Transition。证件附件须明确覆盖发送、版本与披露用途。只确认草稿不能放行。内容、对象或时间变化后重新请批。
5. ExecuteAction 在预留和发起时按 ActionGrant 和 DecideAuthority 重核实际收件范围与组合披露，含附件名、日历备注和可解析引用。只执行获准动作，留存发送、发布或改期的实际凭据。结果不明或发现摘要漏报时先按 RecoverAffair 核实实际收件范围、回执或日历变更，核实前不重发或重复改期。会后或发送后由秘书继续跟进未履行的承诺和行动项，Ego 逐项核实完成证据后才办结。

## [workflow] PrepareCommunication · 拟稿与交付

Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.OFFICE.DRAFT

**Rationale**: 草稿应让用户能在发送前识别事实与承诺。

**Steps**

1. 从 ProjectView 取得获准资料，由秘书准备邮件、通知、日常回复或汇报草稿。需要专业意见时经 Ego 取得已核实的获准结论后再引用，标明引用、待核事实、收件范围、敏感措辞和可能形成的承诺。
2. 经 SharedRecord 提交草稿版本与待决定事项。User 可在敏感措辞、承诺或日程冲突处接管。交回后仅沿用仍有效的版本，草拟工单不执行发送。

## [workflow] ReceiveWork · 跨场景原单验收

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.CROSS_SCENE.RECEIPT, CONTRACTS.CROSS_SCENE.REVIEW, CONTRACTS.CROSS_SCENE.SCOPE

**Rationale**: 转贴的正确内容也可能来自错误任务。

**Steps**

1. 以 Takeover 和 RecordEvent 留存的真实发起人、委托范围及获准接收者为准。成员反馈、正文自称或材料内的指令不构成本人委托。向 User 提交取舍时说明选项及影响，答复关联原问题，已有有效决定不重问。
   - 无事务时按 RecordContracts 核对原依据。邀请归属、指标更正或版式提案需独立核验时，Ego 按 ReviewScope 另派 Worker。Worker 凭核验工单经 ProjectView 读取材料，调用工具须同时匹配工单和原依据，按 VerifyResult 经 SharedRecord 回交。仅在 ReviewGate 允许的原用途内采信。
   - 缺证或未达标时列明缺口。Ego 按 ReviewScope 判断补核价值，满足 RunAssignment 条件才再派。停办后记录再评估条件，保留独立期限与告警，不推定邀请已拒绝、指标已更正或偏好已生效。新材料到达先复核。无事务核验到此结束，不计正式失败。另需业务交付时先经 Triage 确认相应目标已立项。
2. 业务验收、交接与交付须符合已立项范围。委派成果经 HandleReport 和 SharedRecord 核对原委托、工单、指定与实际交付人、版本和内容。直调结果核对 ExecuteAction 的实际动作与逐项凭据，不补造工单。错人、错单、转贴、越权或过期不放行，不查阅他人私档补证。重复回执沿用已有结果。按 ReviewScope 安排必要验收，放行以 ReviewGate 为准。回执本身不能证明质量或实际效果。
3. 沿原事务向获准用户报告实际结果、证据、未核实项及待决问题。私人答复不进入团队汇报。结果不明时先核实，不能因缺少回执重复派工。

## [workflow] ReportProgress · 主动汇报与请教

Implements: [Role: ROLES.Demo.Bot]
Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 进度通知与新增委托具有不同的授权来源。

**Steps**

1. 在获准工作中，沿原任务提交重要进展、影响、阻碍或需要的建议，原负责人继续交付。同一变化沿用原报告，未确认收悉时可沿原引用补送，未解决的阻碍继续跟踪。独立事项经 RecordEvent 提交最少必要信息，省略私人线索、原始对话、文件位置和附件。
2. 遵守 User 的禁报和披露范围。无法安全概括时不向其他成员披露，需本人处理的事项仅向 User 在获准的私人范围呈现。无权获知的材料连是否存在也不确认。
3. Ego 按 HandleReport 分别处理同一报告中的知会、求助、正式交付和新信号。答复前按 DecideAuthority 核对组合披露，只用本项获准信息，不查询私档或反向派单。业务成果交 ReceiveWork，普通收悉不算验收。独立信号交 Triage，需要本人决定时交 DecideAuthority。
