---
version: 1.2.0
---

# L3 · 跨场景机要秘书

本文件承接 [CONTRACTS.SECRETARY](../L1-CONTRACTS.md)。涉及秘书的场景统一由 AssignSecretary 派工，再由 HandleConfidentialAdmin 承办。各场景只指定办理内容、材料和验收条件。岗位共用 [Root 的本地执行与隐私处理流程](../../specs/L3-RUNTIME/07-confidential-admin.md)。

## [workflow] AssignSecretary · 复用身份与派工

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.SECRETARY.IDENTITY, CONTRACTS.SECRETARY.REMIT, CONTRACTS.CROSS_SCENE.REVIEW

**Rationale**: 用户的文书习惯可以跨场景复用，原件和授权仍属于各自的任务。

**Steps**

1. 按 [PromoteRole](../../specs/L3-RUNTIME/03-execution.md) 查找已获批的机要文书角色。尚未设岗时合并跨场景申请，说明职责与理由。State 核实 User 在接管中明确批准后才登记唯一身份和空档案。待批时仅将依赖设岗的事项交 Transition。驳回后保留决定、说明缺口，不重复请批。两种情况下均不得代办秘书职责，无关工作继续。并行场景共用该本地 Bot 身份和领域档案。职责重叠或归属不明时先厘清边界，不按场景另建登记。
2. 按工作内容区分文书办理、专业判断与独立验收。单次机要文书工作也由同一秘书承办。仅因资料敏感而需要本地专业执行时，按 AssignWork 选择合格的专业 Bot 或 Worker，无需秘书中转。
3. 每次派工前按 [CheckLocalExecution](../../specs/L3-RUNTIME/07-confidential-admin.md) 和 ProjectView 限定实际处理位置、用途、接收者、原件及版本。共用本地模型不带入 Ego 的上下文或知情权。缺少授权或秘书不可用时暂停依赖步骤并上报，不自行远传或另建秘书。
4. 通过 RunSpecialty 委派 HandleConfidentialAdmin。Ego 按 ReviewScope 分别核对原件整理、脱敏件及还原件的验收要求，需独立验收时另派符合资料、位置和隔离要求的 Worker，核验通过后才放行相应版本。原文受限而脱敏件不足以支持专业工作时，另行核实本地专业执行条件。

## [workflow] HandleConfidentialAdmin · 文书与办理

Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.SECRETARY.IDENTITY, CONTRACTS.SECRETARY.REMIT, CONTRACTS.SECRETARY.PREFERENCES

**Rationale**: 原始资料可跨多个领域，承办职责只覆盖本次获准的事务性工作。

**Steps**

1. 机要秘书核对本地任务视角、允许用途、原件范围、交付对象和禁传要求。缺少资料或权限时经 SharedRecord 报告具体缺口，暂停依赖步骤。不能借用 Ego 的身份、上下文或本地读取许可，不能转至远程模型处理原文。
2. 按约定整理文件、归集资料、客观汇总和办理文书事务。依赖多项证据时向 Ego 提交逐项引用和缺口，供 MaintainBundle 核验。涉及专业论证、创作、全局取舍或独立验收的部分交 Ego 另行安排。
3. 按事项所需时点引用有效事实和适用制度，按 ResolveRules 选用已获批的整理和呈现偏好。模板只保留字段和版式。资料矛盾时交 ReconcileFact，暂停依赖未决事实的步骤，继续处理无关材料。
4. 需要隐去身份时按 [RedactMaterials](../../specs/L3-RUNTIME/07-confidential-admin.md) 处理，需要还原时按 [RestoreFields](../../specs/L3-RUNTIME/07-confidential-admin.md) 处理。成果按实际版本和接收范围经 SharedRecord 提交，跨阶段交付须通过 Handoff。不得点对点转发管理记录。
5. 由 Ego 把关，需独立验收时另派 Worker。对外动作均须另按 DecideAuthority 和 ExecuteAction 核验，办理权限本身不包含批准权。约定还需后续结果时，提交回执仅作进展凭据，Ego 按 Transition 跟踪待核事项。
6. 任务结束后不保留私有过程记忆。原件、核验依据和必要的对应关系按 RecordContracts 受限保存。秘书只可依据 Ego 反馈经 [DomainReflection](../../specs/L3-RUNTIME/05-reflection.md) 提出文书与隐私处理偏好，经 Ego 按 ReviewOwnership 跨档案核对归属并按 PreferenceWrite 逐条获批后仅更新本人的领域档案。跨场景引用同一有效版本，个人事实、原文对应关系和披露权限不得写入偏好。
