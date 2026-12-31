---
version: 1.22.0
---

# L3 · 冻结、变更与验收

冻结保护、独立验收与跨阶段放行分别处理写入权限、成果质量和交接完整性，任一项通过都不能替代其他项。

## [algorithm] ProtectAsset · 冻结资产保护

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.UNBLOCK, CONTRACTS.ASSURANCE.LOCK, CONTRACTS.ASSURANCE.CHANGE, CONTRACTS.CONTINUITY.IMPACT

**Rationale**: 改动验收依据会让既有结论失去可核实的基础。

```text
protect(目标及版本, 当前冻结基准, 请求者, 拟议操作, 批准依据, 完整性证据)
  → 只读引用 | 获批新版本 | 完整性待核(缺口) | 拒绝并告警(目标, 原因, 关联阻塞)
```

1. 事务约定与验收标准在确认时立即冻结，成果在通过验收时立即冻结。State 保存确认者、范围、版本、内容哈希和算法，Daemon 持续按同一基准复核。Bot、Worker 只读，提交变更请求本身不改变冻结状态。
2. 拦截未经批准的覆盖、删除或弱化。拒绝直接修改，保留原基准，记录尝试并立即交 Transition 阻塞相关活动事务，已归档对象维持只读终态，通知 Ego 和 User。对 ObserveSignal 的差异，State 按观察时点核对所查版本、当时有效的基准和获批切换顺序。证实未经批准的变化时同样告警、阻塞并停用异常版本。合法换版前的匹配回执仅证明旧版。无法读取、缺证或顺序不明时按 AssessImpact 暂停依赖该版本的使用和放行，交 RecoverAffair 补查，仅凭缺口不触发硬阻塞。
3. 仅当 RequestChange 的批准对象、原版本和变更范围匹配时，接受有权决定者确认的新版本。保留旧版本及依据，标记受影响的旧验收结论须复核。阻塞的解除还须满足 Transition。检测到越权改动或接受新版本时均交 AssessImpact，保留原有告警和阻塞。

**违规原因复核。** Ego 查明违规途径及影响，State 核对该途径已受控并按有效冻结基准验证完整性。仅有拦截尝试时须证实原版本未变。实际发生改动时须证实异常版本已停用、已恢复到有效基准或经 RequestChange 合法换版，且 AssessImpact 已隔离受影响的引用。缺证时保持阻塞。以上仅证明违规原因消除，人工处置和解除由 Transition 核验，下游逐项复核前不得恢复使用。

## [workflow] RequestChange · 显式变更

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.ASSURANCE.CHANGE, CONTRACTS.ASSURANCE.PROPOSE_CHANGE, CONTRACTS.ASSURANCE.LOCK, CONTRACTS.AUTHORITY.LIMITS, CONTRACTS.ASSURANCE.APPROVER

**Rationale**: 申请变更与获准采用新约定具有不同的效力。

**Steps**

1. User 可在接管时主动提出修订，Ego 可在授权内主动提出局部修订，两者均无需等待执行者报告问题。Bot 或 Worker 发现矛盾或不可行时须暂停受影响的工作并提出申请。
2. 所有入口均建立 ChangeRequest，记录真实发起者、目标引用及版本、拟议差异、理由和影响范围。Ego 查明受影响的工单、证据与后续阶段。提案不改变冻结基准，也不能作为验收依据。
3. Ego 核对冻结版本的确认者与变更影响。仅当局部约定由 Ego 在授权内制定，且本次修订仍在授权内、不影响上层约束、不涉及 User 保留的决定事项时，Ego 才能批准。其余均须 User 明确批准，包括修订 User 确认的核心约定或验收标准、间接影响它们的局部变更以及权属不明的申请。
4. State 分别核对提案和批准依据。User 在同一次接管中明确批准本次具体差异时可直接核验，无须重复请批。仅有提案或接管身份不能视作批准。仍待 User 决定的申请按 Transition 进入 AWAITING_USER，已有硬阻塞时保留待批事项。
5. 驳回时保留原约定和驳回理由。仍不可行则保留阻碍并上报，不得自行降标。获批后，State 核对批准人、目标、基准、差异和影响范围，任一不符均不应用。基准变化后退回重新评估。
6. 经 ProtectAsset 接受新版本后，依据 AssessImpact 的范围按 ProjectView 重发受影响的只读资料，重新核验受影响的成果。无关的已确认成果继续有效。

## [decision] ReviewScope · 独立验收适用判断

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.ASSURANCE.BLIND_REVIEW, CONTRACTS.ASSURANCE.REVIEW_REQUIRED, CONTRACTS.CONTINUITY.SHAPE, CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.ASSURANCE.FAILURE_LIMIT, CONTRACTS.CONTINUITY.IMPACT

**Rationale**: 简化组织方式后，成果仍需满足相同的放行标准。

**适用范围。** 仅执行参数已确定的动作且不产生或依赖待验收成果时，按 ExecuteAction 核验动作和回执，按 CloseAffair 核实约定结果，无需 ReviewPlan。确定性检查产生的凭据直接供 ReviewGate 核验，不递归验收。动作生成待交付成果或使用已有成果时，对相应成果执行下列规则。

1. Ego 按 REVIEW_REQUIRED 说明用途、风险、价值、是否涉及重要专业判断或关键对外交付、纠正难度及检查对各项标准的覆盖情况，注明依据和不确定项。按 ReviewGate 返回的可选方式安排验收，可加严并记录原因。
2. 派发前 Ego 在 ReviewPlan 中确定验收目标、轮次和各项标准的评审范围。分项不拆分原目标的重试额度。独立验收按 ProjectView 派发。对匿名或对抗评审，必要证据可匿名时随成果提供。无法匿名时，仅在约定允许分项验收且不违反匿名要求时，将可分离的核验项另派给有权查看证据的独立 Worker。原评审者只能就获派范围下结论。不可分离、缺少合格人选或无法隔离时保留缺口并报告。
3. Ego 按当前轮次、成果和标准版本逐项核对已有依据，有确认未达标项时立即提交，独立验收采用 VerifyResult 的结论。逐项说明达标、已证实违反标准或证据不足的理由，未查、缺证和冲突未决的项列明补核条件。交 ReviewGate 汇总，需再次委派时按 RunAssignment 同轮补核。
4. 无阶段事务和长期清单同样适用。用途、风险、约定或成果变化时，Ego 先重判并按 AssessImpact 复核受影响部分。例如内部草稿改作关键对外交付，必须先取得独立通过结论和相应交付授权。

## [algorithm] ReviewGate · 最低验收要求

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.ASSURANCE.REVIEW_REQUIRED, CONTRACTS.ASSURANCE.BLIND_REVIEW, CONTRACTS.ASSURANCE.SIMPLICITY, CONTRACTS.CONTINUITY.FITNESS, CONTRACTS.ASSURANCE.FAILURE_LIMIT, CONTRACTS.CONFIDENTIAL_ADMIN.REDACTION

**Rationale**: 同一成果在派工、交付、交接及办结时适用一致的验收要求。

```text
reviewGate(已确认约定, 成果与标准版本, 用途与任务或动作依据, Ego 判断及依据, 拟选方式, 可选验收凭据)
  → 可选方式 | 仅限验收或纠偏访问 | 本轮失败 | 待核(缺项) | 放行 | 拒绝(原因)
```

**用途边界。** State 按已登记的任务或动作及其实际用途核对访问。仅为检查、定位或修正而访问待验成果时，不要求该成果先通过，仍须满足资料授权、隔离、冻结保护和适用的 RetryLimit。涉及 Tool 时经 ExecuteAction 核权。专为检查生成的衍生材料须有对应原件、版本和检查范围的保真依据。匿名材料须按 RedactMaterials 核验隔离与逐项保真依据，直调凭据按实际动作核对，委派依据按实际工单核对。State 按实际访问路径核对身份、范围和上述依据，工单访问经 ProjectView，直调访问经 ActionGrant，缺项则拒绝提供该版本。检查凭据仅覆盖已核实的版本和标准，检查访问不授予业务使用权。用途不明时拒绝，业务动作依赖成果、跨阶段交接或办结时须按下列规则放行。

1. 独立验收始终可选。约定要求独立验收、重大风险、高价值、重要专业判断或关键对外交付任一成立，或必要判断不明时，只允许独立验收。
2. 其余情形下，确定性检查覆盖全部标准时可选完整校验。仅供内部使用、风险低且易纠正时可选执行者自检加 Ego 复核。拟选方式须同时满足已确认约定和已登记的加严要求。
3. 安排时返回可选方式并拒绝不合规选择。正式验收时，State 核对本轮目标、范围、版本和分项依据，按下表自上而下汇总。放行时重算最低要求，核对实际用途、版本和所选方式的全部凭据。独立验收还须核对实际评审身份、资格、与执行者的独立性及 ProjectView 隔离记录。后续使用时凭据失效则拒绝放行，交 AssessImpact 复核，不据此补记失败。

| 当前有效依据 | 本轮裁定 |
|---|---|
| 任一必要项已证实未达标 | 立即失败，其他待核项不推迟结论 |
| 全部标准达标，方式合规，自检与 Ego 复核、完整校验或独立验收的相应凭据齐备有效 | 通过 |
| 其余情况，包括缺项、冲突未决或凭据过期 | 待核，返回缺口 |

正式结论经 RetryLimit 唯一登记后生效，仅通过可放行。重复核验沿用仍有效的结论。

**匿名评审。** ReviewPlan 保留原件和标准版本。Worker 仅使用 ProjectView 允许的匿名评审资料。State 在汇总与放行时逐项匹配原件、副本、标准版本、评审范围和 RedactMaterials 的保真依据。仅将匹配项的结论归入原件对应标准，不转移整件放行结论。隐藏、失真或无法匹配的部分交 ReviewScope 分项核验或保留缺口。依据变化按 AssessImpact 复核。

**完整校验。** Ego 将每项已确认标准对应到获准的确定性检查，说明覆盖依据。Tool 经 ExecuteAction 执行，按动作引用返回检查标识与版本、成果版本、标准版本及逐项结果。State 从实际执行记录核对来源和对应关系，仅在当前全部标准都有匹配的通过凭据且符合第 1 至 3 步时放行。逐项结果和缺口交 Ego 按 ReviewScope 核对。无法确定覆盖情况时按第 1 步重选，不能用执行者自述补证。

## [decision] VerifyResult · 独立验收判断

Implements: [Role: ROLES.Action.Worker]

> Covers L1: CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.ASSURANCE.BLIND_REVIEW

**Rationale**: 执行者的自查和说明不足以证明成果达到用户确认的目标。

先检查独立性、隔离和版本。通过前置检查后，按 ReviewScope 的分项判据核实获派标准，分别提交偏差和缺口。只有最后一行允许返回通过。

| 检查 | 处理 |
|---|---|
| 本人参与过该成果的执行，或直接输入、引用泄露 ProjectView 禁传内容 | 停止评审，报告隔离失败，由 Ego 另行安排独立评审 |
| 所查材料与获派版本不匹配，或验收依据被越权修改 | 停止使用该版本，交 Ego 复核，越权改动交 ProtectAsset 处理 |
| 实际结果偏离标准，含已证实漏交本轮必交材料、跳过执行者必检项或降低标准 | 返回未达标，列出标准、实际结果、偏差与证据 |
| 外部证明尚未产生且本轮不要求随附、评审检查中断或证据矛盾，无法判断该项 | 返回待核，说明缺口和可继续核验的条件 |
| 全部必要检查均已完成，且可独立核实的证据逐项证明实际结果满足全部已确认标准 | 返回通过结论及逐项依据，交 Ego 把关 |

仅据 ProjectView 允许的材料判断。执行者自述或偏好档案不能补证。

## [workflow] Handoff · 阶段交接

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.ASSURANCE.HANDOFF, CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.CONTINUITY.CONTEXT, CONTRACTS.CONTINUITY.CONTEXT_FLOW, CONTRACTS.CONTINUITY.BUNDLE, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONFIDENTIAL_ADMIN.REDACTION, CONTRACTS.CONFIDENTIAL_ADMIN.RESTORATION, CONTRACTS.ASSURANCE.REVIEW_REQUIRED, CONTRACTS.CONTINUITY.IMPACT

**Rationale**: 下一阶段只能消费通过验收并符合其可见范围的成果。

**Steps**

1. Ego 按 ReviewScope 确认成果验收安排，对照阶段标准核验交付结果。未通过时留在本阶段并记录原因。
2. 通过后锁定交付版本。Ego 组织交接，包含冻结产物引用、通过凭据、成立前提及已排除做法、禁止传递的信息范围。没有已排除做法或额外禁传项时明确标明无。
3. State 在交接时按 MaintainBundle 重核适用证据包，按 ReviewGate 核验成果通过凭据，并核对交接内容。涉及机要成果时，核对 RedactMaterials 或 RestoreFields 的适用检查、交付版本及接收范围。脱敏件和还原件分别验收和授权，不得沿用另一版本的放行结论。任一类缺失、引用失效或保护未生效时不允许启动下一阶段。User 可在此核对证据或接管。
4. 通过门禁后，Ego 才能将已验收里程碑与相关决定写入事务记录。交接封包是上游向下游交付成果的唯一通道。State 按 ProjectView 裁剪下游资料，执行者不得另行传递管理上下文或其片段。
5. 下游发现上游事实冲突时先按 ReconcileFact 核实。涉及冻结内容变更时按 RequestChange 回到受影响的约定。最后阶段转入 CloseAffair。无分阶段的简单事务直接核验整体完成标准。

交接及后续使用时由 State 核对封包所依赖的版本和 AssessImpact 复核结果。受影响部分暂停交付与使用，按原门禁重验后更新引用。

## [algorithm] RetryLimit · 连续失败的计数与解除

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.ASSURANCE.FAILURE_LIMIT, CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.CONTINUITY.CLOSURE, CONTRACTS.CONTINUITY.UNBLOCK, CONTRACTS.CONTINUITY.RECOVERY

**Rationale**: 换人或重新派单不能重置同一失败记录。

```text
retry(事务, 验收目标, 基准版本, 结论引用, 重试授权及适用范围与上限, 请求引用, 启动与占用记录、适用的中断核实与接续依据)
  → 本轮通过 | 接续原请求 | 可重试(剩余额度) | 已预留或已启动(重试引用) | 待核实 | 阻塞(失败依据, 解除条件)
```

正式验收从提交成果供 ReviewScope 所定的放行检查开始。此前自查修订只受期限、投入及授权约束。按 ReviewGate 的汇总结果登记正式结论。仅待核时保留原轮及未结请求，不登记结论或新增重试，执行中断按第 5、6 步处理。正式失败后退回草稿或换人修正仍计重试。外部效果不明先交 RecoverAffair。

**待核期间换版。** 仅在尚无正式结论且没有已确认的必要项失败时适用。Ego 按 AssessImpact 标明可复用证据和须重验的范围。State 核对变更依据与当前轮次，在一次更新中按 RunAssignment 结束旧版评审委派并停用绑定、更新 ReviewPlan 的成果与标准版本并保留版本历史。未证明仍适用的项全部待核，旧版迟到结果只留证。沿用原轮次、重试请求和已用次数，按 ReviewScope 重核方式，需委派时经 RunAssignment 同轮补核。换版不扩大授权，若已启动的重试中断且无法接续，仍按第 5、6 步处理。

**额度范围。** 通过即结束连续失败。因事实、用途或获批约定变化需重验时，Ego 核对原目标和授权范围，State 为通过后的重验分配新轮次并登记结论，按适用授权累计已用次数与预留。通过、改名、拆项、换人或换版均不恢复额度。仅明确按独立验收周期分配时才按核实的周期分别计量。通过后因依据变化进行的首次重验不扣重试额度。尚有未解决的正式失败时，依据变化不免除重试计次。

1. State 按 RecordContracts 以事务、目标和轮次登记唯一正式结论、版本和连续失败依据。同轮其他失败仅补证，过期结果只留证。重试首次启动分配复验轮次，接续沿用。复用通过项须经 AssessImpact 确认。初验不占额度，越权改动交 ProtectAsset 阻塞，不占重试。
2. 登记正式结论时同步结清对应的重试请求，保留已用次数。通过后结束本轮。归档后只核实并结清，不再阻塞、接续或新开重试。正式失败且没有未结重试时，若缺少有效重试授权或已启动次数达到上限，按 Transition 硬阻塞，Ego 报告原因、已尝试的修正及待决事项。仍有额度且授权有效时，暂缺材料、评审者或环境仅暂停依赖步骤，交 RecoverAffair 或 CloseAffair。其他阻塞独立判断。
3. State 按 RecordContracts 核对当前失败结论、轮次、授权及剩余限制，按 AllocateResource 将适用上限作为容量、已启动次数作为消耗进行预留与核销。同一目标同轮最多一次未结重试，并发请求只返回已有进度。最后一次已预留或正在使用时等待结果，不提前阻塞。
4. 实际开始修正或直接复验前重核限制。首次启动与关闭互斥，启动时将预留一次转为已用，修正和本次复验合计一次。已启动的不退回，恢复同次工作不重复扣减。

   **启动前失效或中断。** 归档、授权撤销、到期、依据失效或中断时，State 先阻止原请求启动。确认未启动且不能再启动后，一次关闭请求、按 AllocateResource 释放未用预留并按第 2 步重判，迟到启动无效。仍可重试时须按第 3 步另行申请。启动情况不明时保留占用，交 RecoverAffair 核实，不另派、不提前判为耗尽。查明确已启动时按原请求核对计次并转第 5、6 步。

5. 已启动后发生中断、授权撤销、到期或归档时，State 停止受限工作，涉及委派时按 RunAssignment 隔离旧执行。按原请求核对 RecoverAffair 的结论，停止情况、实际效果或进度未核清时保持未结，不得另启。事务未归档、原请求仍获授权且可沿用进度时，暂缺人选、材料或环境按第 2 步等待，条件满足后接续原请求，接替须经 RunAssignment。
6. 已确认执行停止且影响与进度已核清时，若事务已归档、原请求因撤权或到期失效，或进度无法沿用而必须重来，State 按当前版本一次关闭原请求并记录原因，保留已用次数和可复用成果。关闭与接续互斥，迟到结果仅留证。沿用原正式失败结论，不补造复验失败。按第 2 步重判，仍可重试时按第 3 步另行申请。新授权不恢复已关闭的请求。
7. State 核实覆盖本目标且有可用额度的新增重试授权，作为禁止继续重试的原因已消除的依据。由 Transition 核验本轮人工处置和纠偏依据、解除该项阻塞并复查其他限制，允许恢复后按第 3、4 步办理。解除不清除失败记录，不授予成果使用权。User 也可终止事务。
