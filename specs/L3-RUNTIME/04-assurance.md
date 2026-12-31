---
version: 1.9.0
---

# L3 · 冻结、变更与验收

冻结保护、独立验收与跨阶段放行分别处理写入权限、成果质量和交接完整性，任一项通过都不能替代其他项。

## [algorithm] ProtectAsset · 冻结资产保护

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.ASSURANCE.LOCK, CONTRACTS.ASSURANCE.CHANGE, CONTRACTS.CONTINUITY.IMPACT

**Rationale**: 改动验收依据会让既有结论失去可核实的基础。

```text
protect(目标及版本, 当前冻结基准, 请求者, 拟议操作, 批准依据, 完整性证据)
  → 只读引用 | 获批新版本 | 拒绝并阻塞(目标, 原因)
```

1. 事务约定与验收标准在确认时立即冻结，成果在通过验收时立即冻结。State 保存确认者、范围、版本、内容哈希和算法，Daemon 持续按同一基准复核。Bot、Worker 只读，提交变更请求本身不改变冻结状态。
2. 拦截未经批准的覆盖、删除或弱化。拒绝直接修改，保留原基准，记录尝试并立即交 Transition 阻塞相关活动事务，已归档对象维持只读终态，通知 Ego 和 User。Daemon 报告外部完整性异常时同样停止使用异常版本，不能将异常内容作为新基准。
3. 仅当 RequestChange 的批准对象、原版本和变更范围匹配时，接受有权决定者确认的新版本。保留旧版本及依据，标记受影响的旧验收结论须复核。阻塞的解除还须满足 Transition。检测到越权改动或接受新版本时均交 AssessImpact，保留原有告警和阻塞。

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

> Covers L1: CONTRACTS.ASSURANCE.REVIEW_REQUIRED, CONTRACTS.CONTINUITY.SHAPE, CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.CONTINUITY.IMPACT

**Rationale**: 简化组织方式后，成果仍需满足相同的放行标准。

1. Ego 按验收目标逐项记录已确认约定是否要求独立验收、成果是否涉及重大风险、关键标准是否需要认知判断。任一成立或不能排除时安排独立验收。操作可撤回不排除重大风险，格式校验不能代替对专业结论的判断。
2. 仅当三项均明确不成立且确定性检查逐项覆盖全部标准时，Ego 可记录覆盖关系和免除理由。其余情形按 ProjectView 另派合格的独立 Worker 执行 VerifyResult。缺少合格评审者时停止依赖该成果的放行，报告缺口。
3. State 在依赖成果的业务动作发起、阶段交接和整体办结前核对验收安排、当前成果和标准版本、有效证据及必要的独立通过结论。免除独立验收仍须全部确定性检查通过。缺项、失败或版本不符不得放行。风险、约定或成果变化时 Ego 重判适用性，复核受影响证据。无阶段事务和长期清单同样适用，验收失败均按 RetryLimit 处理。

依据版本变化时重新核对 AssessImpact 的结论，受影响部分未经复核不得沿用旧放行依据。

## [decision] VerifyResult · 独立验收判断

Implements: [Role: ROLES.Action.Worker]

> Covers L1: CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.ASSURANCE.BLIND_REVIEW

**Rationale**: 执行者的自查和说明不足以证明成果达到用户确认的目标。

先检查独立性、隔离和版本。前置检查通过后，逐项对照已确认的标准、实际结果和证据，分别记录未达标项与证据缺口。只有最后一行允许返回通过。

| 检查 | 处理 |
|---|---|
| 本人参与过该成果的执行，或直接输入、引用泄露 ProjectView 禁传内容 | 停止评审，报告隔离失败，由 Ego 另行安排独立评审 |
| 成果与确认版本不匹配，或验收依据被越权修改 | 不予通过，越权改动交 ProtectAsset 处理 |
| 证据可独立核实，但任一实际结果未达到对应标准 | 返回不通过，列出该项标准、实际结果、偏差与证据 |
| 必要检查被跳过、标准被弱化，或证据不足以判断是否达标 | 返回不通过，列出漏检项、被弱化的条件或需补充的证据 |
| 全部必要检查均已完成，且可独立核实的证据逐项证明实际结果满足全部已确认标准 | 返回通过结论及逐项依据，交 Ego 把关 |

匿名或对抗评审仅凭 ProjectView 允许的两类输入判断。缺证时要求补充可独立核验的匿名成果，不得以执行者的自述或偏好档案补足证据。

## [workflow] Handoff · 阶段交接

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.ASSURANCE.HANDOFF, CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.CONTINUITY.CONTEXT, CONTRACTS.CONTINUITY.CONTEXT_FLOW, CONTRACTS.CONTINUITY.BUNDLE, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONFIDENTIAL_ADMIN.REDACTION, CONTRACTS.CONFIDENTIAL_ADMIN.RESTORATION, CONTRACTS.ASSURANCE.REVIEW_REQUIRED, CONTRACTS.CONTINUITY.IMPACT

**Rationale**: 下一阶段只能消费通过验收并符合其可见范围的成果。

**Steps**

1. Ego 先按 ReviewScope 核对验收安排和放行依据，按 MaintainBundle 复核适用的证据包，再对照阶段完成标准核验产物、必需证据、确定性校验及适用的独立验收结论。任何一项未达标、缺证或未完成必要验收时均不得放行。失败时留在本阶段，记录原因和重试结果。连续失败按 RetryLimit 判断是否阻塞并上报。
2. 通过后锁定交付版本。Ego 组织交接，包含冻结产物引用、通过凭据、成立前提及已排除做法、禁止传递的信息范围。没有已排除做法或额外禁传项时明确标明无。
3. State 核对通过结论与交接内容。涉及机要成果时，核对 RedactMaterials 或 RestoreFields 的适用检查、交付版本及接收范围。脱敏件和还原件分别验收和授权，不得沿用另一版本的放行结论。任一类缺失、引用失效或保护未生效时不允许启动下一阶段。User 可在此核对证据或接管。
4. 通过门禁后，Ego 才能将已验收里程碑与相关决定写入事务记录。交接封包是上游向下游交付成果的唯一通道。State 按 ProjectView 裁剪下游资料，执行者不得另行传递管理上下文或其片段。
5. 下游发现上游事实冲突时先按 ReconcileFact 核实。涉及冻结内容变更时按 RequestChange 回到受影响的约定。最后阶段转入 CloseAffair。无分阶段的简单事务直接核验整体完成标准。

交接及后续使用时由 State 核对封包所依赖的版本和 AssessImpact 复核结果。受影响部分暂停交付与使用，按原门禁重验后更新引用。

## [algorithm] RetryLimit · 连续失败的计数与解除

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.ASSURANCE.FAILURE_LIMIT, CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.CONTINUITY.CLOSURE, CONTRACTS.CONTINUITY.UNBLOCK, CONTRACTS.CONTINUITY.RECOVERY

**Rationale**: 换人或重新派单不能重置同一失败记录。

```text
retry(事务, 验收目标, 基准版本, 本次结论引用, 已批准的重试上限, 重试请求引用, 启动依据及占用记录)
  → 本轮通过 | 可重试(剩余额度) | 已预留或已启动(重试引用) | 待核实 | 阻塞(失败依据, 解除条件)
```

1. State 按事务和验收目标保留连续失败轮次、每次结论及版本。同一结论重复提交返回已有处置，过期轮次的结果只留证。初验不占额度，换人、重派、刷新版本均不重置。越权改动立即按 ProtectAsset 阻塞，不占重试机会。
2. 通过后结束本轮。未通过时，若没有获准额度、实际重试次数已达上限或无法继续，立即经 Transition 硬阻塞，Ego 向 User 报告原因、已尝试的修正和待决事项。上限为一次时，初验失败可安排一次修正与复验，该次再失败才因耗尽而阻塞。
3. State 将当前失败结论、轮次、有效授权、剩余限制和可用额度的核对与预留作为一次不可分割的操作。可用额度为上限减已启动次数及未结预留数。同一验收目标同一轮最多有一次未结重试。先按请求查重，已关闭的请求不得重启。已有未结重试时，并发申请只返回已有进度，不重复派工。最后一次额度已预留或正在使用时等待其结果，不因预留提前判定失败。
4. 实际开始修正或直接复验前重核限制。首次启动时将该预留一次转为已用，修正和本次复验合计一次。中断后按请求引用核实，确认未启动且旧请求已关闭才释放预留。已启动的不退回，恢复同次工作不重复扣减。释放后仅可凭新请求重核额度。情况不明时保留占用，交 RecoverAffair，核实前不得另派重试。
5. 失败阻塞后，须同时核实针对本轮失败的人工处置、纠偏依据与新增重试授权。State 按 Transition 复查其他限制，允许恢复后才能开启新一轮，保留历史。User 也可终止事务。
