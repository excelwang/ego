---
version: 1.11.0
---

# L3 · 科研项目与成果管理

申报、阶段检查、正式验收与成果汇报可独立委托。Ego 按 Triage 区分目标和周期，按 RecordContracts 核对各自的事务立项范围，通过 SharedRecord 关联同一项目和成果。只准备材料时不启动提交。

## [workflow] ApplyProgram · 申报与受理

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.PROGRAM.APPLICATION, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: Ego 决定是否办理本批申报，主管方决定科研项目是否获批。

**Steps**

1. 按 ObserveSignal 区分申报批次。Ego 对照主管方原始要求、适用版本、资格、受众、截止时间和预期结果，经 Triage 判断是否办理。登记机会可与申报事务立项同时完成。仅登记机会时可分诊、安排必要核验和相关请批，不启动材料编制。
   - 立项后按 WatchTiming 倒推准备、确认和补件时间。按 MaintainBundle 将资格证明、申报书和附件关联到本批提交，标明适用条件、责任方、缺口和完成标准。资格、任职或规则变化时按 AssessImpact 核对适用期间、证明材料和提交条件。
2. 由获准执行者组织目标、技术路线、进度、依赖、资源与预期成果。可复用 ReportOutputs 的核实结论，计划不得作为既有成果。机要文书按 AssignSecretary 处理。按 ReviewScope 核对材料，缺必需项或承诺未决时停止提交。
3. 按 DecideAuthority 核对申报书、实绩表与证明附件组合后向主管方披露的内容。由 User 审批具体目标、版本、附件、承诺和披露范围。变更重核并重新请批。经 ExecuteAction 重核实际内容并提交，结果未知交 RecoverAffair。若约定跟踪项目是否获批，按 Transition 登记现实等待。不得凭受理回执认定项目获批。
4. 截止时核实延期、提交凭据和受理范围，撤出失效选项。仅委托提交时核对正式回执。按批次、申报编号和受理方核实正式决定，经 Transition 结束本次决定等待。项目未获批可满足取得决定的目标，不能满足获批目标。仍可补正时查明条件，无可行路径时按 CloseAffair 核对退出权限。下批申报另经 Triage 判断，不继承提交批准。

## [workflow] TrackMilestone · 进度、检查与验收

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.PROGRAM.MILESTONE, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.REVIEW, CONTRACTS.CROSS_SCENE.CAPACITY

**Rationale**: 工程交付与项目验收可能有不同的判据和确认方。

**Steps**

1. 引用获批任务书和适用变更，逐项关联指标定义、单位、统计窗口、责任方、依赖、期限、达标条件及所需确认方。Ego 按申报、实验、采购及外部验收的准备时间确定预警点，按 WatchTiming 跟踪变化。原始基准保持可查，正式变更经 RequestChange。
2. 对照计划收集实际成果和缺口。仅有安排列为计划，未复核观测注明局限，交付须有版本和回执，独立验收须有适用标准与通过依据。这些是证据结论，事务主状态仍由 Transition 裁定。依赖延期时复核关联事项，按 Prioritize 说明影响与选择。按 AllocateResource 核对采购、实验与差旅的经费承诺和设备时段。指标、依赖或预算变化交 AssessImpact，须改动冻结基准时先经 RequestChange。
3. 按 MaintainBundle 关联实测记录、交付版本与回执，需判断的关键指标交独立 Worker 经 ProjectView 核实。无阶段时在原清单中标明办结所需证据，报告通过不能补足缺失的实测记录。仅证据包缺件时补齐后重核齐备性。若独立核验也在等待该记录，Ego 按指标、报告和实测版本关联各入口的凭据，经 RunAssignment 合并重复补证，仅补核待核指标。待核期间报告换版时，按 AssessImpact 标出受影响的指标，按 RetryLimit 同轮补核，旧版迟到结论仅留证。需外部验收时按项目、里程碑和交付版本登记等待。外部验收明确拒绝只结束对应尝试，退补时保留原意见并复核受影响项。外部退补不直接消耗内部重试额度。按 Handoff 和 CloseAffair 核对阶段与整体目标。
4. 按持续委托经 ObserveSignal 分期跟踪检查与验收。某次延期、跳过或已交付不免除后续检查及已承诺的外部义务。

## [workflow] ReportOutputs · 成果统计与受众版本

Implements: [Role: ROLES.Demo.Ego]
Implements: [Role: ROLES.Demo.Bot]
Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.PROGRAM.OUTPUT, CONTRACTS.CROSS_SCENE.REVIEW, CONTRACTS.CROSS_SCENE.IMPACT, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 同一成果的多次引用不能增加成果数量，内部证据也不自动获准公开。

**Steps**

仅核实或更正共享指标时，直接按下文“指标维护”办理。编制或重发报告须核实相应业务目标和立项范围。

1. 明确受众、要支持的决定、统计口径、截止时点及披露范围。通过 SharedRecord 按原生标识、成果版本和贡献依据核实身份。同一成果的多份材料共用引用，在同一统计口径下只计一次。身份或贡献归属不清时单列待核，不计入已确认合计。发现重复登记或误合并时按 SharedRecord 纠正，分别重算各受影响统计窗口的数量与贡献，不覆盖已报版本。
2. 按 DecideAuthority 核对各工单的用途、接收范围与材料组合，经 ProjectView 提供获准版本。委派工程责任方核实运行环境、日期、指标及实效，研究责任方核实主张、局限与贡献。编制者只引用核实结果，保留证据位置、未测项、依赖风险和下一步。对每个指标保留原始依据、统计口径及实际引用它的版本。按 [TrackQuery](../../specs/L3-RUNTIME/06-records.md) 关联统计集合。约定按编制日快照汇报时锁定当时的成员。约定发布时齐全的，发布前补录期内成果须重算并复核受影响的表述、图表和批准。来源矛盾交 ReconcileFact，缺证时缩小表述。
3. 内外版本分别关联依据。按 PrepareInvention 核对论文、技术材料与项目的披露限制。Ego 按 DecideAuthority 核对受众、禁发期和实际版本。合计、图表、附件属性或引用与受众已见的阶段报告组合后可能暴露禁传结果时，裁剪后重核，存疑则停交。脱敏按 [AssignSecretary](06-secretary.md) 分工。
4. 按 ReviewScope 核对实际版本后交 User 审阅。仅编制材料到此交付。对外发布另按 OfficeCycle 请批，经 ExecuteAction 重核集合凭据和实际内容并核实结果。

**指标维护**

- Ego 按 ReconcileFact 核对原始观测、统计窗口、归属版本和维护资格。即使相关事务全部归档，登记的 Ego 仍可直接维护，登记且合格的 Bot 可凭新观测或待核差异独立受派，按本次维护绑定经 SharedRecord 读取观测。编制工单和档案维护权均不授予指标写权。
- 工单结束或绑定失效时拒绝旧提交。原任仍合格时可凭新绑定接续，归属版本不变。资格失效时即使工单仍在运行也拒绝写入。Ego 核对未决差异并指定合格接任者，缺位时禁止代写，暂停依赖待核值的汇报。换任不改变实测值。
- 转录差错可据同一窗口的原始记录核实。剔除异常样本等重要专业判断按 [ReceiveWork](03-office.md) 沿原指标依据独立核验。Worker 对照约定的剔除条件、样本清单和重算结果提交逐项依据。缺证时列明待补数据，违反条件时指出偏差。停止追加投入后，争议值不得作为已核实指标，申报、验收和更正告警仍按约定跟踪。观测或口径换版后不得直接沿用旧结论。
- 仅由登记的维护者经 ReconcileFact 关联依据并更新。原用途核验不产生正式验收轮次。归档后另需交付更正报告时，经 Triage 对独立目标立项，再按上述步骤编制、验收和核对披露。

**影响复核。** 成果归属或数据更正时按 AssessImpact 追查论文、专利材料、验收件、汇报和产品说明。未发版本暂停使用受影响结论，重算并按原标准复验。已提交或已归档版本独立记录影响、接收者和处置依据，由 User 决定是否对外更正，获批前不得撤回或重发。
