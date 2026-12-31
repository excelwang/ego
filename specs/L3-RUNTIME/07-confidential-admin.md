---
version: 1.8.0
---

# L3 · 本地机要处理

[AssignWork](03-execution.md) 在分派前核对以下条件。脱敏与还原按需委派，每项由当次获准的一名本地 Bot 或 Worker 承担。两类执行者适用相同的资料保护要求。

## [decision] CheckLocalExecution · 本地执行条件与分工

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.CONFIDENTIAL_ADMIN.REMIT, CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS, CONTRACTS.CONTINUITY.DIVISION, CONTRACTS.CONTINUITY.COMMAND, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.ASSURANCE.REVIEW_REQUIRED

**Rationale**: 专业能力、处理位置和资料权限各自都可能限制一次委派。

1. Ego 标明本次工作所需专业能力、允许的处理位置、原件与版本、用途、交付对象、隔离条件和授权依据。按 DecideAuthority 分别核对原件使用、脱敏、专业处理、还原和交付的实际需要。纯本地分析许可不能转授。
2. 先筛除不能满足专业、位置、授权或独立性要求的候选。已有合格的领域 Bot 时按 RunSpecialty 派工。没有预设 Bot 时，一次性任务可直接按 RunJob 委派合格的本地 Worker。需要长期积累领域经验时按 PromoteRole 判断。不得仅因保密要求增设岗位或复制其他领域档案。
3. 本地执行者能完成全部获准工作时可直接处理。受派者只获准处理部分资料时，按需由合格的本地执行者执行 RedactMaterials。脱敏件满足专业要求且可向指定接收方交付时，才能另派专业任务。若专业判断必须读取限本地原文，State 仅向具备该用途原文权限的合格本地执行者提供必要原文，无须先脱敏。仅获脱敏授权的执行者即使在本地也不得取得原文或对应关系。脱敏后不足以判断时改派合格的本地执行者，无人合格则暂停并报告缺口。
4. State 在 ProjectView 发放和后续引用解析时核对实际身份、位置与允许范围。身份、用途、版本、位置或接收者变化时重新判断。缺少合格环境或授权时，停止受影响的交付和执行，按 SharedRecord 报告缺口，需 User 决定时交 DecideAuthority。不得默认转至远程或由 Ego 代办。
5. 执行者经 SharedRecord 提交版本和受限核验依据。跨阶段按 Handoff 交接。还原时重新核对本地执行资格和字段许可，交 RestoreFields。按 ReviewScope 分版本确定验收要求，独立验收另派满足同等位置和资料限制且符合隔离要求的 Worker。

## [workflow] RedactMaterials · 脱敏与隔离核对

Implements: [Role: ROLES.Action.Bot]
Implements: [Role: ROLES.Action.Worker]

> Covers L1: CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS, CONTRACTS.CONFIDENTIAL_ADMIN.REDACTION, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONTINUITY.CONTEXT_FLOW, CONTRACTS.ASSURANCE.BLIND_REVIEW

**Rationale**: 删除正文中的姓名后，附件、属性或引用仍可能暴露身份。

**Steps**

1. 受派的本地执行者按已确认的用途、实际接收者和隔离要求核对原件及版本，确定可保留、须移除及需要替换的内容。不得改写原件。缺少依据时报告并停止交付。
2. 在本地生成独立的脱敏版本。仅在需要还原时保留必要的字段对应关系，限定到本次任务、具体材料及版本。对应关系与脱敏成果分开保存，禁止将其夹在正文、批注、附件或接收者可解析的引用中。
3. 依据接收者能看到的内容，核对正文、附件、文件名、文档属性、批注和引用能否单独或组合泄露禁传信息。匿名评审还须排除作者线索和执行者自述。残留线索、附件无法核验或隔离不足时，不交付，报告受影响范围和缺口。
4. 向 State 提交脱敏版本、适用范围和受限核验依据。Ego 确认允许交付的范围，State 按 ProjectView 裁剪。专业执行者只能读取获准内容，不能从脱敏件反查原件或对应关系。外发仍须 ExecuteAction 核验。
5. 原件、成果、接收方、用途或隔离要求变化后，旧检查不能直接用于新交付。涉及冻结版本的变更按 RequestChange 处理。

## [workflow] RestoreFields · 按版本还原与交付

Implements: [Role: ROLES.Action.Bot]
Implements: [Role: ROLES.Action.Worker]

> Covers L1: CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS, CONTRACTS.CONFIDENTIAL_ADMIN.RESTORATION, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.ASSURANCE.HANDOFF

**Rationale**: 相同代称可能在不同材料中代表不同的人，接收脱敏件的权限也不能用于接收还原件。

**Steps**

1. 受派的本地执行者核对获准的还原用途、指定字段、本地处理范围及对应原件。通过 State 核实本次任务、原件版本、脱敏版本、待还原成果版本及其来源关系。专业处理产生的新版本须能追溯到获准的脱敏输入。
2. 逐项确认待还原字段与原件唯一对应。不得凭代称相同跨文档套用。映射缺失、版本不符、字段歧义或事实冲突时，保留原始资料与已有成果，暂停受影响的还原和依赖交付。事实差异交 ReconcileFact，其余缺口交 Ego 核实。
3. 生成独立还原件，只替换获准字段。逐项对照待还原成果确认其余内容及专业结论未变。发现差异时停止交付并保留核验依据，不覆盖冻结版本或自行修改专业结论。
4. 提交还原件的受限引用及差异核验结果，由 Ego 核对接收者、用途和验收要求。State 按还原件自身的授权提供视角。跨阶段交付经 Handoff，对外发送按 ExecuteAction 核验。无法满足独立验收隔离时报告缺口，不以执行者自验替代。
