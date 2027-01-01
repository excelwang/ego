---
version: 1.26.0
---

# L3 · 本地机要处理

[AssignWork](03-execution.md) 决定各步由 Tool 直办还是委派认知执行。字段识别、代称、格式和比对方法由场景流程或 Skill 规定。

## [decision] CheckLocalExecution · 本地执行条件与分工

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]
Implements: [Component: COMPONENTS.Infrastructure.Tool]

> Covers L1: CONTRACTS.CONFIDENTIAL_ADMIN.REMIT, CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.ASSURANCE.HANDOFF

**Rationale**: 专业能力、处理位置和资料权限各自都可能限制一次委派。

各步先按 DecideAuthority 核对资料范围和办理者限制。限本地处理不扩大权限。

1. Ego 标明各步原件版本、用途、接收者、位置及隔离条件。原件使用、专业处理、脱敏、还原与交付分别按 DecideAuthority 核权。限本地步骤须先核实本地环境和资料权限。直调 Tool 经 ExecuteAction，委派资料经 ProjectView。常设读取权限不能用于写入或交付。
2. 向 AssignWork 返回各步可用的执行方式及缺口。本地 Tool 脱敏或还原须能完整检查该步要求，还原须有唯一映射。披露线索、内容保真或字段歧义需要专业判断时，仅可委派获准的本地 Avatar 或 Worker。对获准且必须读取的限本地原件仅提供必要原文，否则可先脱敏，确认可交付且足以支持判断后再派专业任务。仅获准接收脱敏件者不得取得原件或对应关系。
3. 脱敏不足时复核本地专业执行条件。缺少必要能力、环境或权限时暂停相关步骤并报告，不自动转至远程或由 Ego 代办。仅供检查的版本按 ReviewGate 限定访问。各版本按 ReviewScope 区分原用途核验与业务验收，作为下游业务步骤的输入时，经 Handoff 逐项核对放行版本与接收范围，外发经 ExecuteAction。

**脱敏与还原的共同要求。** Tool 返回实际动作及逐项检查凭据。受派 Avatar 或 Worker 提交工单依据，工单内调用工具时两者均须保留。State 将结果版本、来源、适用范围和受限核验依据关联到 ConfidentialMaterial，按实际路径核对身份、位置、授权及动作或工单，不为直调补造工单。Tool 仅执行确定性检查。向执行者提供资料经 ProjectView，共享或外发经 ExecuteAction。两处均按 DecideAuthority 核验实际版本和接收范围。敏感资料脱敏后首次放行、跨域传递或外发须有本地 Ego 的审查凭据，保真依据不能替代该凭据。缺证或未通过时停交。

## [workflow] RedactMaterials · 脱敏与隔离核对

Implements: [Role: ROLES.Action.Avatar]
Implements: [Role: ROLES.Action.Worker]
Implements: [Component: COMPONENTS.Infrastructure.Tool]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONFIDENTIAL_ADMIN.REDACTION, CONTRACTS.ASSURANCE.BLIND_REVIEW

**Rationale**: 删除正文中的姓名后，附件、属性或引用仍可能暴露身份。

**Steps**

1. 按 CheckLocalExecution 核准的版本、用途与接收范围处理，保留原件。
2. 脱敏件须为本地生成的独立版本。仅在有获准的还原需要时，按具体材料、原件与脱敏件版本、指定字段和还原用途保留必要映射。State 经 ConfidentialMaterial 关联本地受限引用和生成凭据。映射与脱敏成果分开保存，不得随交付内容或可解析引用泄露。

   工单或动作结束即停用该次映射访问资格。仍有获准还原需要时在原保护范围内保留映射，后续访问按 RestoreFields 另核。保留依据失效时停用相关引用，按原资料保护约定处置。

3. 核对正文、附属资料、元数据和可解析引用，标明残留线索及相互关联，供 Ego 按 DecideAuthority 判断。匿名评审还须排除作者线索和执行者自述。发现泄露线索、任一部分无法核验或隔离不足时，不交付，报告受影响范围和缺口。
4. 按共同要求提交脱敏版本和受限核验依据。用于匿名评审时，在本地关联原件、副本和标准版本，逐项说明变换范围及核验所需的内容和证据是否保持原意，受限依据供 State 按 ReviewGate 核对，不向评审者开放原件或映射。无法证明保真时不得用于该项评审，交 ReviewScope 处理缺口。
5. 原件、成果、接收方、用途或隔离要求变化后，旧检查不能直接用于新交付。涉及冻结版本的变更按 RequestChange 处理。

## [workflow] RestoreFields · 按版本还原与交付

Implements: [Role: ROLES.Action.Avatar]
Implements: [Role: ROLES.Action.Worker]
Implements: [Component: COMPONENTS.Infrastructure.Tool]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONFIDENTIAL_ADMIN.RESTORATION, CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS

**Rationale**: 相同代称可能在不同材料中代表不同的人，接收脱敏件的权限也不能用于接收还原件。

**Steps**

1. 每次访问映射前，State 按 DecideAuthority 核实当前办理者、指定办理者限制、本地环境、获准用途及字段。受派者须有有效工单和当前绑定。直调及工单内调用工具均须核实本次动作授权。沿 ConfidentialMaterial 核对材料、原件与脱敏件版本、待还原成果及来源关系，仅向获准的本次办理开放匹配字段。接替或换用工具均不继承旧访问权。专业处理产生的新版本须能追溯到获准的脱敏输入。
2. 每个待还原字段都须与对应版本的原件唯一匹配。同名代称不足以证明对应关系。映射缺失、版本不符、字段歧义或事实冲突时保留原件和已有成果，暂停相关还原及交付。事实差异交 ReconcileFact，其余缺口交 Ego 核实。
3. 还原件须独立成版，差异仅限获准字段，核验依据须证明其余内容及专业结论未变。存在范围外差异或无法核实时停止交付并保留核验依据，不覆盖冻结版本或自行修改专业结论。
4. 按共同要求提交还原件的受限引用和差异核验依据。Ego 核对接收者、用途及验收要求，State 按还原件自身授权核验。无法满足独立验收隔离时停交并报告。
