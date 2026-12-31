---
version: 1.7.0
---

# L3 · 日常琐事的周期、比选与办理

本流程适用于任意来源的日常琐事，由机要秘书按 [AssignSecretary](06-secretary.md) 承办。涉及对外沟通、承诺或日程变更时同时按 [OfficeCycle](03-office.md) 核对授权。

## [workflow] LifeCycle · 周期事务与临场变化

Implements: [Role: ROLES.Demo.Ego]
Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.LIFE.RECURRING, CONTRACTS.LIFE.FEEDBACK, CONTRACTS.LIFE.OPTIONS, CONTRACTS.LIFE.SENSITIVE, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.REVIEW, CONTRACTS.CROSS_SCENE.IMPACT, CONTRACTS.CROSS_SCENE.CAPACITY, CONTRACTS.CROSS_SCENE.PERIODS

**Rationale**: 本期提醒、方案选择和实际履行需要分别跟踪。

**Steps**

**持续委托。** Ego 按 ObserveSignal 记录 User 约定的范围、触发条件、期次和例外。同一期账单的邮件、短信和补查信号合并办理。跳过一期仅记录当期决定，已立项时须按 Transition 处理。暂停或结束委托后不启动新一期，仍跟踪既有订单、在途支付和退款。停止续费委托不自动取消外部订阅。恢复时先查遗漏、时效和线下办理凭据，已核实付清的账单不再支付。

1. Ego 可按[通用本地访问权限](../../specs/L1-CONTRACTS.md) 直接核对个人证件有效期或家庭资料，无需单独请批。需由[机要秘书](06-secretary.md)整理证件时须有对应委派授权，不能凭整理许可将原件用于比选、预订或外发。秘书以获准资料核对账单、续费、证件到期、体检、维保或出行准备的本期目标与期限。区分仅需提醒、提供备选和需要实际办理的事项。Ego 按 WatchTiming 为预约、受理、办理和审批预留时间，期限或可用时段变化时重新核对。Daemon 按约定持续提醒，秘书跟进每期结果并提交依据，不沿用上期付款或具体办理的资料使用许可。
2. 需要比选时由机要秘书在授权内按 CompareOptions 完成比选。Ego 按 ReviewScope 核对比选依据和风险，按 AllocateResource 核对日程、预算及名额。内部预留不证明外部锁价或订位。涉及重大风险或关键标准需要认知判断时，由独立 Worker 核实后才将成果作为推荐或办理依据。Ego 向 User 呈现精选方案与取舍，保留来源以便核对。User 可接管决定个人偏好和突发变动的处理方式。
3. User 通过接管提交票据、现场记录、临时想法、线下沟通结果或真实感受后，按 RecordEvent 保留来源，按 Triage 判断应关联当前事务、发起后续事项还是放弃。每次接管均按 AttributeInput 逐项归因。临时接受更高费用不自动改变长期节约偏好。
4. 报价、库存或时段失效时经 DecideAuthority 撤出原选项，重核可行方案并对新动作请批。临场变更时按 AssessImpact 核对联程、住宿及相关预约，停止旧方案中尚未执行的冲突动作，先核实在途结果，再更新方案并重核授权。付款、不可逆预订、将个人证件或家庭敏感资料用于具体办理、委派或外发前，Ego、Bot 和 Worker 均须核对 User 对本次动作、对象与用途的明确批准。按 DecideAuthority 合并本次涉及的全部要求。因会议改期重新预订时保留会议关联，改期批准不覆盖预订。待批项交 Transition。选中方案或同意调研不能替代批准。
5. 秘书按已批准的目标和参数办理预约、预订、续费等事项，获准动作按 ExecuteAction 执行。秘书核对实际结果并跟进缺口。需要现实结果时由 Ego 向 Transition 登记等待对象及匹配条件，仅依据匹配且经核实的 User 接管反馈或外部权威凭据推进。外部凭据不触发反省。提醒已发出或动作已受理不能代替约定的实际结果。仅约定预订时核实订单，约定抵达时还须跟踪实际抵达。按 CloseAffair 核实本期目标，仍有后续委托时保留下一期提醒依据。
6. 取消或改签前说明费用、退款条件和关联影响，核对 User 对具体动作的批准。受理、实际取消、应退金额和实际到账分别留证。未知结果交 RecoverAffair，未结退款持续跟踪，按核实凭据调整资源占用。

## [decision] CompareOptions · 低摩擦比选

Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.LIFE.OPTIONS, CONTRACTS.LIFE.SENSITIVE

**Rationale**: 选择数量与用户授权相互独立。

- 在获准的只读视角内按偏好筛选。发往外部的查询只含必要的非敏感参数，不能附带证件、家庭敏感资料、用户画像、偏好档案或取舍理由。即使办理用途已获批，比选查询仍不得使用这些资料。
- 按偏好和当前约束筛选可行方案。可行方案充足时返回 2–3 个选项，说明成本、可撤销性和关键差异。只有一个时说明缺口，没有可行项时指出限制，不拼凑候选。
- 通过 SharedRecord 交付方案、来源引用和取舍依据。需要证件或家庭敏感资料才能继续办理时停止比选，交 Ego 单独请批。不得将比选权限当作订购或付款权限。注明报价时间、有效期限和待核条件。期限未明时标出不确定性，办理前重查。
