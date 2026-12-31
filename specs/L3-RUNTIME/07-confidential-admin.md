---
version: 1.16.0
---

# L3 · 本地机要处理

[AssignWork](03-execution.md) 决定各步由 Tool 直办还是委派认知执行。字段识别、代称、格式和比对方法由场景流程或 Skill 规定。

## [decision] CheckLocalExecution · 本地执行条件与分工

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.CONFIDENTIAL_ADMIN.REMIT, CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS, CONTRACTS.CONTINUITY.DIVISION, CONTRACTS.CONTINUITY.COMMAND, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.ASSURANCE.REVIEW_REQUIRED

**Rationale**: 专业能力、处理位置和资料权限各自都可能限制一次委派。

1. Ego 标明各步原件版本、用途、接收者、位置及隔离条件。原件使用、专业处理、脱敏、还原与交付分别按 DecideAuthority 核权。限本地步骤须先核实本地环境和资料权限。直调 Tool 经 ExecuteAction，委派资料经 ProjectView。常设读取权限不能用于写入或交付。
2. 参数和检查条件均确定且检查可覆盖该步要求时，本地 Tool 可直接脱敏或按唯一映射还原。需要判断披露线索、内容保真或解释字段歧义时，委派获准的本地 Bot 或 Worker。专业判断必须读取限本地原件时，只向合格的本地执行者提供必要原文。否则可先脱敏，确认可交付且足以支持判断后再派专业任务。仅获准接收脱敏件者不得取得原件或对应关系。
3. 脱敏不足时复核本地专业执行条件。缺少必要能力、环境或权限时暂停相关步骤并报告，不自动转至远程或由 Ego 代办。仅供检查的版本按 ReviewGate 限定访问。各业务版本按 ReviewScope 验收，跨阶段经 Handoff，外发经 ExecuteAction。

**脱敏与还原的共同要求。** 直调时 Tool 返回实际动作及逐项检查凭据，委派时 Bot 或 Worker 提交工单依据。State 将结果版本、来源、适用范围和受限核验依据关联到 ConfidentialMaterial，按实际路径核对身份、位置、授权及动作或工单，不为直调补造工单。证据不足时停止相关交付。Tool 仅执行确定性检查，Ego 负责组合披露风险判断。

## [workflow] RedactMaterials · 脱敏与隔离核对

Implements: [Role: ROLES.Action.Bot]
Implements: [Role: ROLES.Action.Worker]
Implements: [Component: COMPONENTS.Infrastructure.Tool]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS, CONTRACTS.CONFIDENTIAL_ADMIN.REDACTION, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONTINUITY.CONTEXT_FLOW, CONTRACTS.ASSURANCE.BLIND_REVIEW

**Rationale**: 删除正文中的姓名后，附件、属性或引用仍可能暴露身份。

**Steps**

1. 按 CheckLocalExecution 确认的原件版本、用途和接收范围限定可披露内容。依据不足时停交并报告，原件保持不变。
2. 脱敏件须为本地生成的独立版本。仅在需要还原时保留必要的字段对应关系，限定到本次工单或动作、具体材料及版本。对应关系与脱敏成果分开保存，不得随交付内容或可解析引用泄露。
3. 依据接收者能看到的内容，核对全部内容、附属资料、元数据和可解析引用能否单独或组合泄露禁传信息。匿名评审还须排除作者线索和执行者自述。残留线索、任一部分无法核验或隔离不足时，不交付，报告受影响范围和缺口。
4. 按共同要求提交脱敏版本和受限核验依据。用于匿名评审时，在本地关联原件、副本和标准版本，逐项说明变换范围及核验所需的内容和证据是否保持原意，受限依据供 State 按 ReviewGate 核对，不向评审者开放原件或映射。无法证明保真时不得用于该项评审，交 ReviewScope 处理缺口。Ego 按 ProjectView 判断组合披露风险，State 核对结论及适用范围。
5. 原件、成果、接收方、用途或隔离要求变化后，旧检查不能直接用于新交付。涉及冻结版本的变更按 RequestChange 处理。

## [workflow] RestoreFields · 按版本还原与交付

Implements: [Role: ROLES.Action.Bot]
Implements: [Role: ROLES.Action.Worker]
Implements: [Component: COMPONENTS.Infrastructure.Tool]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS, CONTRACTS.CONFIDENTIAL_ADMIN.RESTORATION, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.ASSURANCE.HANDOFF

**Rationale**: 相同代称可能在不同材料中代表不同的人，接收脱敏件的权限也不能用于接收还原件。

**Steps**

1. 核对获准的还原用途、指定字段、本地处理范围及对应原件。通过 State 核实本次工单或动作、原件版本、脱敏版本、待还原成果版本及其来源关系。专业处理产生的新版本须能追溯到获准的脱敏输入。
2. 每个待还原字段都须与对应版本的原件唯一匹配。同名代称不足以证明对应关系。映射缺失、版本不符、字段歧义或事实冲突时保留原件和已有成果，暂停相关还原及交付。事实差异交 ReconcileFact，其余缺口交 Ego 核实。
3. 还原件须独立成版，差异仅限获准字段，核验依据须证明其余内容及专业结论未变。存在范围外差异或无法核实时停止交付并保留核验依据，不覆盖冻结版本或自行修改专业结论。
4. 提交还原件的受限引用和差异核验依据。Ego 核对接收者、用途及验收要求，State 按还原件自身授权核验，向执行者提供资料经 ProjectView，外发经 ExecuteAction。无法满足独立验收隔离时停交并报告。
