---
version: 1.3.0
---

# L3 · 项目开发

依据业务 L1 的 DEVELOPMENT 契约。采用完整分阶段形态，规格、实现、独立验收和合并分别保留证据。

## [workflow] DevelopProject · 从意图到可合并成果

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.DEVELOPMENT.BASELINE, CONTRACTS.DEVELOPMENT.DECISIONS, CONTRACTS.DEVELOPMENT.IMPLEMENT, CONTRACTS.DEVELOPMENT.INDEPENDENCE, CONTRACTS.DEVELOPMENT.MERGE, CONTRACTS.DEVELOPMENT.PORTFOLIO, CONTRACTS.CROSS_SCENE.REVIEW

**Rationale**: 架构、约定变更和合并有各自的批准依据，项目之间的进度和许可不能混用。

**Steps**

1. 从项目记录取得需求、有效约束和已有决定。按 ReviewScope 记录各阶段验收安排，实现成果必须独立验收。单独委派规格整理，明确接口的输入、输出、字段约束和异常，逐项关联预期行为、核心验收用例及断言。适用的性能、并发和安全指标须给出检查条件与达标判据。判据未定的部分不进入实现。
2. 将架构路线、接口契约、规格和核心验收测试交 User 确认。按 ProtectAsset 立即冻结已确认版本，记录哈希与确认者，Daemon 持续复核。越权改动立即拒绝、告警并向 Transition 提交相关活动事务的硬阻塞依据。恢复原文件不能自行解除阻塞，须按 Transition 核实人工处置与复核结果。
3. 规格阶段通过 Handoff 后，委派编码 Worker 按冻结版本实现与自测。User 可接管发起修订，执行者遇到矛盾须暂停并提交 RequestChange。架构、规格或核心验收约定的变更均由 User 批准。变更生效后重核受影响的实现与证据。
4. 在实现阶段内另派独立 Worker 执行 ReviewImplementation。候选成果仅供验收，不能提前作为已验收成果交给合并阶段。未通过时留在本阶段，按 RetryLimit 处理。通过后按 Handoff 锁定并交接验收版本与证据。
5. 将项目、合并目标、候选版本及验收结论交 User 单独决定。目标或候选版本变化后重核受影响的验收项，并重新请批。批准与实际动作匹配时才可通过 ExecuteAction 合并。核对目标中的实际版本，结果不明时先查证，不重复合并或宣告完成。

## [workflow] CodeAgainstBaseline · 受约束的实现与自测

Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.DEVELOPMENT.IMPLEMENT, CONTRACTS.DEVELOPMENT.BASELINE

**Rationale**: 实现缺陷与契约缺陷需要分别处理。

**Steps**

1. 取得冻结约定及必要的前置成果，只读使用核心验收用例。依据确认的架构实现并自测，关联实际改动、对应要求和可复核结果。
2. 遇到矛盾或不可行的约定时暂停受影响部分，按 RequestChange 提出具体差异、理由及影响。候选约定不得作为已通过的证据。
3. 经 SharedRecord 提交候选版本、自测证据和未决风险。由 State 按 ProjectView 生成匿名成果，剔除编码者身份、调试过程、主观辩护、偏好档案及可反查这些信息的引用。

## [decision] ReviewImplementation · 独立反降标验收

Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.DEVELOPMENT.INDEPENDENCE, CONTRACTS.DEVELOPMENT.IMPLEMENT

**Rationale**: 自测成功无法单独证明实现遵守了架构和边界。

- 先核对独立性、候选版本及冻结基准。仅使用含匿名验证证据的匿名成果与冻结标准。隔离失败时停止评审并上报，发现锁定内容越权变动时触发 ProtectAsset。
- 对照真实输入与结果检查硬编码样例或模拟结果冒充真实能力、断言被弱化或跳过、异常处理和边界校验遗漏、偏离架构等情况。在约定条件下逐项比较性能、并发和安全指标的实测结果与判据。
- 按 VerifyResult 分别列出实际未达标项、降标行为和证据缺口。任一项存在均不通过。只有全部要求逐项证实达标才返回通过结论，编码者自测通过不能代替独立判断。

## [workflow] InspectProjects · 并行项目接管

Implements: [Role: ROLES.Demo.User]

> Covers L1: CONTRACTS.DEVELOPMENT.PORTFOLIO, CONTRACTS.DEVELOPMENT.DECISIONS

**Rationale**: 项目间独立保留断点，减少上下文切换成本。

**Steps**

1. 同时查看各项目当前阶段、自然断点、最近已验收成果、约定版本、阻碍与待决事项。默认仅高亮 BLOCKED 和 AWAITING_USER，可按项目核对交接凭据。
2. 在架构、接口或疑难排错断点按 Takeover 一键接管。只替代指定范围的冲突决定，交回后按 Resume 沿用仍有效的成果。其他项目独立推进，不继承本项目的变更或合并许可。
