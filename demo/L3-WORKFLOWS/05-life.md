---
version: 1.11.0
---

# L3 · 日常琐事的周期、比选与办理

本流程适用于任意来源的日常琐事，由机要秘书按 [AssignSecretary](06-secretary.md) 承办。涉及对外沟通、承诺或日程变更时同时按 [OfficeCycle](03-office.md) 核对授权。

## [workflow] LifeCycle · 周期事务与临场变化

Implements: [Role: ROLES.Demo.Ego]
Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.LIFE.RECURRING, CONTRACTS.LIFE.FEEDBACK, CONTRACTS.LIFE.OPTIONS, CONTRACTS.LIFE.SENSITIVE, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.REVIEW, CONTRACTS.CROSS_SCENE.IMPACT, CONTRACTS.CROSS_SCENE.CAPACITY, CONTRACTS.CROSS_SCENE.PERIODS

**Rationale**: 本期提醒、方案选择和实际履行需要分别跟踪。

**Steps**

**持续委托。** 按 ObserveSignal 区分期次。邮件、短信及补查信号并发到达时，Ego 按收款方、账户、账单号和账期比对付款记录与线下凭据，经 DecideAuthority 按 RecordContracts 复用同一期付款效果。不同账期即使金额相同也分别办理。停止续费委托不自动取消外部订阅，仍跟踪在途支付、订单与退款。

1. Ego 可按[通用本地访问权限](../../specs/L1-CONTRACTS.md) 直接核对个人证件有效期或家庭资料，无需单独请批。需由[机要秘书](06-secretary.md)整理证件时须有对应委派授权，不能凭整理许可将原件用于比选、预订或外发。秘书以获准资料核对账单、续费、证件到期、体检、维保或出行准备的本期目标与期限。区分仅需提醒、提供备选和需要实际办理的事项。Ego 按 WatchTiming 为预约、受理、办理和审批预留时间，期限或可用时段变化时重新核对。已约定的提醒按 ObserveSignal 触发，秘书跟进每期结果并提交依据，不沿用上期付款或具体办理的资料使用许可。
2. 需要比选时由机要秘书在授权内按 CompareOptions 完成比选。Ego 按 ReviewScope 核对比选依据和风险，按 AllocateResource 核对日程、预算及名额。内部预留不证明外部锁价或订位。低风险、易纠正的内部比选可由秘书自检、Ego 复核。重大风险、重要专业判断及其他须独立验收的事项先交独立 Worker。由比选转为实际办理时重新核对用途、验收和授权。Ego 向 User 呈现精选方案与取舍，保留来源以便核对。User 可接管决定个人偏好和突发变动的处理方式。
3. 接管中的现场记录、线下办理凭据和真实感受按 Triage、AttributeInput 处理。临时接受更高费用不自动改变长期节约偏好。
4. 报价、库存或时段失效时按 DecideAuthority 撤出旧选项并重核新方案。临场变化按 AssessImpact 核对联程、住宿、预约和在途结果。付款、不可逆预订及证件和家庭敏感资料的使用按 LIFE.SENSITIVE 请批。会议改期批准不覆盖预订，选中方案或同意调研不授权付款。
5. 秘书按已批准的目标和参数办理预约、预订和续费，由 ExecuteAction 按 ActionGrant 核对实际收款方、金额、期次或预约时段，秘书提交实际结果及缺口。仅按确定参数查询订单时记录回执与缺口，无需另验回执。若交付比选报告，仍按第 2 步验收。Ego 按 Transition、CloseAffair 核对本期目标。仅约定预订时核实订单，约定抵达时还须核实实际抵达。持续委托保留下期提醒依据。
6. 取消或改签前说明费用、退款条件和关联影响，核对 User 对具体动作的批准。受理、实际取消、应退金额和实际到账分别留证。未知结果交 RecoverAffair，未结退款持续跟踪，按核实凭据调整资源占用。

## [decision] CompareOptions · 低摩擦比选

Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.LIFE.OPTIONS, CONTRACTS.LIFE.SENSITIVE

**Rationale**: 选择数量与用户授权相互独立。

- 在获准视角内按 ResolveRules 核对本次约束和偏好。发往外部的查询只含必要的非敏感参数，不能附带证件、家庭敏感资料、用户画像、偏好档案或取舍理由。即使办理用途已获批，比选查询仍不得使用这些资料。
- 按偏好和当前约束筛选可行方案。可行方案充足时返回 2–3 个选项，说明成本、可撤销性和关键差异。只有一个时说明缺口，没有可行项时指出限制，不拼凑候选。
- 通过 SharedRecord 交付方案、来源引用和取舍依据。需要证件或家庭敏感资料才能继续办理时停止比选，交 Ego 单独请批。不得将比选权限当作订购或付款权限。注明报价时间、有效期限和待核条件。期限未明时标出不确定性，办理前重查。
