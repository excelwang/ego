---
version: 1.17.0
---

# L3 · 产品研发与运行维护

依据业务 L1 DEVELOPMENT。Ego 根据交付目标选用以下步骤。

## [workflow] DevelopProject · 探索验证与实现交付

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.DEVELOPMENT.BASELINE, CONTRACTS.DEVELOPMENT.DECISIONS, CONTRACTS.DEVELOPMENT.MERGE, CONTRACTS.CROSS_SCENE.REVIEW, CONTRACTS.CROSS_SCENE.IMPACT, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 架构、约定变更和合并有各自的批准依据，项目之间的进度和许可不能混用。

**Steps**

1. Ego 经 Triage 核实目标、立项范围、期限与投入，按 ReviewScope 确定验收，资源冲突交 Prioritize。按交付目标选择分支。
   - **仅验证可行性**。可用一个工单记录问题、条件、判据、观察和局限。核实结论后按 CloseAffair 办结，到此结束，不执行第 2–6 步。不得据此合并或部署。转交付前按 Triage 核实实现目标的立项范围和授权，再进入第 2 步。涉及保留决策仍按 DECISIONS 请批。
   - **小型实现**。把范围、接口、核心用例与断言写入同一任务说明，按第 2–6 步办理，省略独立规格阶段和不适用的交接。
   - **正式项目**。分阶段委派规格整理、实现与交付，按第 2–6 步办理。
2. 两类实现均须明确接口输入输出、字段约束、异常行为、用例和断言，列明适用的性能、并发和安全指标、验证条件及判据。判据未定的部分不进入实现。将架构路线、接口契约、规格和核心验收测试交 User 确认，按 ProtectAsset 冻结。核心断言无法读取时，列明受影响的测试和候选实现，补查前停用相关验收依据。获批换版时按校验时点核对基准，旧版回执不能证明新版完整。发生违规时，按 ProtectAsset 区分被拦截的尝试与实际改动，提交断言完整性凭据。实际改动还须列出受影响的测试报告与候选版本，按 AssessImpact 隔离。即使 Transition 已解除阻塞，未复核的结果也不得用于合并。
3. 确认基准且适用的阶段交接通过后，委派编码 Worker 按冻结版本实现与自测。User 可接管发起修订，执行者遇到矛盾须暂停并提交 RequestChange。涉及产品意图或条款冲突时，Ego 先另派独立 Worker 按 ReviewSpecification 出具意见，不能把工程材料转作审查依据。架构、规格或核心验收约定的变更均由 User 批准。变更生效后按 AssessImpact 追查受影响的实现、测试、部署计划及引用指标的报告，重验前不沿用旧放行结论。
4. 交付实现另派独立 Worker 执行 ReviewImplementation。派发前将接口、异常和性能检查映射到验收目标与轮次。按 CheckLocalExecution 和 RedactMaterials 在本地清除编码者身份、调试过程、辩护及反查线索。固定身份字段可由获准的 Tool 清理，仍由获准的专业执行者在本地逐项核对匿名处理是否改变接口行为、测试条件与实测证据，由 Ego 按 DecideAuthority 排除实测记录与代码引用组合后暴露编码者的风险，再经 ProjectView 交付。仅供检查的副本按 ReviewGate 使用，无法证明保真的检查项不得据此认定原实现达标。
   - Ego 按 ReviewScope 核齐接口、异常和性能检查依据，交 ReviewGate 汇总。仅补交待核凭据时经 RunAssignment 同轮补核，不重派编码。待核期间接口标准获批换版时，按 [RetryLimit](../../specs/L3-RUNTIME/04-assurance.md) 保留轮次，列明须重验的接口和用例。
   - 正式失败后，Ego 将修正或直接复验关联到原目标和失败轮次。按 RetryLimit 核对授权与周期，同次修正中的委派和直调检查共用原请求，直调结果按 ExecuteAction 留证。检查通过不能替代独立验收。因额度耗尽阻塞时提交人工处置、修正方案和新增授权依据。解除后仍须复验。
   - 修正中断、授权到期或撤销时，按 RecoverAffair 核对工单或动作的启动凭据、是否停止、可用补丁、已完成修改和剩余检查，交 RetryLimit 裁定。获准接续才可经 RunAssignment 接替，接替编码者不能独立验收该成果。关闭后保留补丁，不能凭旧授权复验。
   - 通过后锁定版本，跨阶段按 Handoff 交接。获批的接口变更触发重验时，按 AssessImpact 核对关联路径及可沿用项，换版不重置总额度。
5. 需要合并时，将项目、合并目标、候选版本及验收结论交 User 单独决定。按 MaintainBundle 关联本次合并所需的冻结基准、测试凭据与独立验收结论，小型实现可在原任务说明中引用。目标或候选版本变化后重核受影响的验收项，并重新请批。批准与实际动作匹配时才可通过 ExecuteAction 合并。核对目标中的实际版本，结果不明时先查证，不重复合并或宣告完成。
6. 按委托核对交付版本、合并结果或 VerifyOperation 要求的实际运行效果，按 CloseAffair 核实目标与退出依据。归档时按 Transition 停止依赖该事务的编码、评审和部署工单。已发起的部署按 VerifyOperation 核实环境实况，不能凭归档推定回退。

## [workflow] CodeAgainstBaseline · 受约束的实现与自测

Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.DEVELOPMENT.IMPLEMENT, CONTRACTS.DEVELOPMENT.BASELINE

**Rationale**: 实现缺陷与契约缺陷需要分别处理。

**Steps**

1. 取得冻结约定及必要的前置成果，只读使用核心验收用例。依据确认的架构实现并自测，关联实际改动、对应要求和可复核结果。
2. 遇到矛盾或不可行的约定时暂停受影响部分，按 RequestChange 提出具体差异、理由及影响。候选约定不得作为已通过的证据。
3. 经 SharedRecord 提交候选版本、自测证据和未决风险，供 Ego 安排匿名验收。首次提交前自检受投入上限约束。退回修正时关联原失败项，随进度保存版本、修改位置及未验证项。

## [decision] ReviewImplementation · 独立反降标验收

Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.DEVELOPMENT.INDEPENDENCE

**Rationale**: 自测成功无法单独证明实现遵守了架构和边界。

- 先核对独立性、候选版本及冻结基准。仅使用含匿名验证证据的匿名成果与冻结标准。按 ReviewGate 获准检查候选版本不授予合并或部署权限。隔离失败时停止评审并上报，发现锁定内容越权变动时触发 ProtectAsset。
- 对照真实输入与结果检查硬编码样例或模拟结果冒充真实能力、断言被弱化或跳过、异常处理和边界校验遗漏、偏离架构等情况。在约定条件下逐项比较性能、并发和安全指标的实测结果与判据。
- 按 VerifyResult 列明偏差和缺口。性能实测超限或编码者漏做必检项判未达标。评审环境中断导致结果暂不可核实时，标明待核项和恢复检查所需的环境与证据。只有全部要求逐项证实达标才返回通过结论，编码者自测通过不能代替独立判断。

## [workflow] InspectProjects · 并行项目接管

Implements: [Role: ROLES.Demo.User]

> Covers L1: CONTRACTS.DEVELOPMENT.PORTFOLIO, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 项目间独立保留断点，减少上下文切换成本。

**Steps**

1. 同时查看各项目当前阶段、自然断点、最近已验收成果、约定版本、阻碍与待决事项。按 InspectAffair 查阅待决请求和阻塞，可按项目核对交接凭据。另需编制项目汇报时，Ego 核实办理范围，按 DecideAuthority 结合接收者已见的项目清单，核对合计、排序和引用能否暴露受限项目。经 ProjectView 提供获准资料，共享或外发另经 ExecuteAction 重核实际版本。
2. 在架构、接口或疑难排错断点按 Takeover 一键接管。只替代指定范围的冲突决定，交回后按 Resume 沿用仍有效的成果。其他项目独立推进，不继承本项目的变更或合并许可。

## [workflow] ReviewSpecification · 独立核对产品约定

Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.DEVELOPMENT.SPEC_REVIEW

**Rationale**: 独立审查应能识别下层约定偏离上位目标的情况。

**Steps**

1. Ego 经 ProjectView 仅提供项目、同一基线、相关条款原文和调整意向。评审者须独立于实现者和申请人。视角中出现代码、补丁、测试结果、日志、工程讨论或无关历史时停止，退回重新整理，已接触禁传材料者不继续本次审查。
2. 按愿景、契约、职责和运行约束逐层核对，检查关联项目约定和事实来源。依据不足只请求缺少的同版条款。意向仅限定问题，不作为判据。
3. 保留引用、判断及理由。上位要求已明确时拒绝降标，工程方据此复核实现。下层约定矛盾时提出最小修订范围，目标冲突或扩权交 User。基线变化后重审。意见不修改或批准条款，新版本按 RequestChange、ProtectAsset 生效前沿用旧版。

## [workflow] DiagnoseService · 排障与性能比较

Implements: [Role: ROLES.Demo.Bot]
Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.DEVELOPMENT.DIAGNOSIS, CONTRACTS.CROSS_SCENE.CAPACITY

**Rationale**: 先定位可复核的偏差，才能判断该修复哪项工作。

**Steps**

1. 受派者核对生效基线和目标环境，留存首次失败时间、输入、预期、实际结果和版本。沿依赖核对各项目受影响路径，区分已证实事实、可能原因和未复现项。风险扩大时报告 Ego 并按 RecoverAffair 控制影响。
2. 性能测试与实验复现共用设备时，启动和追加负载前按 AllocateResource 核对时段、并发名额与工单预留。排队耗时与实际采样窗口分列。性能比较核对工作负载、数据规模、资源、并发、采样窗口及指标口径。条件不一致时分列结果和差异，不能据此断言改善。定时任务分别核对触发、执行和产出，检查依赖故障时仍应成立的要求。
3. 实现偏离时优先修实现，约定有疑义时经 Ego 交 ReviewSpecification。经 SharedRecord 交付诊断、修复建议、影响和未测项。

## [workflow] VerifyOperation · 运行变更与恢复

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.DEVELOPMENT.ROLLOUT, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.IMPACT, CONTRACTS.CROSS_SCENE.SCOPE

**Rationale**: 运行恢复需要目标环境的实际证据。

**Steps**

1. 核对 DiagnoseService 的依据或计划变更目标。监测告警经 Triage 关联已立项的处置目标或另行立项后才能启动修复。按 SharedRecord 关联仓库、构建记录与目标环境的实际发布版本。同一产物部署到两个环境时分别核实结果，不能用一处的恢复凭据关闭另一处故障。明确受影响依赖、资源竞争、检查条件、回退触发条件、可用版本和不可恢复部分。修复涉及开发时沿用 DevelopProject 的适用门禁。分别核对合并、部署及回退授权。
2. 按 ReviewScope 安排独立检查，若发布记录误关联，先按 SharedRecord 纠正并复核受影响的部署和回退依据。经 ExecuteAction 执行获准变更。失败或状态未知时按 RecoverAffair 核实。满足回退条件且具备许可才可回退，随后核实实际版本和剩余影响。
3. 按 MaintainBundle 分列实现、自测、独立验收、部署和实际运行证据。部署回执仅证明部署结果。以恢复为目标时，在目标环境复验原问题及关联路径，按约定观察期跟踪。仅发布成功或临时缓解时列出剩余工作。达到约定目标才按 CloseAffair 办结。另有持续运行监测委托时按 ObserveSignal 跟踪，单次故障修复不取消后续监测。

## [workflow] VerifyCapability · 团队能力维护

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.DEVELOPMENT.CAPABILITY, CONTRACTS.CROSS_SCENE.SCOPE

**Rationale**: 岗位获批后仍需知道实际可用范围。

**Steps**

1. 明确职责、所需能力和代表性任务。新增岗位按 PromoteRole 沿提案请批。提案不授权接入或验证，另行委托能力验证时按 Triage 核实立项范围。委派时只开放获准的角色与技能定义，使用虚构或明确获准的验证样例，不得通过他人、日志或备份探查私人记录。
2. 分别核对提议、User 批准、实际接入和验证证据。按约定核实完成正常任务、拒绝越权请求及交付可核对结果的能力，记录版本、适用范围和未测项。模拟结果只证明模拟覆盖的条件。
3. 条件变化时复查受影响部分。能力不足时暂停依赖步骤或改派符合场景约束的人选，不扩大权限。向 User 报告缺口和可用范围。改派仅限允许替代的职责。按 RecoverAffair 核实原执行者的在途结果和剩余任务，复验通过后按 AssignWork 核对有效职责、环境和权限。机要秘书的专属工作按 AssignSecretary 保留。
