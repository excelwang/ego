---
version: 1.5.0
---

# L3 · 生活琐事

依据业务 L1 的 LIFE 契约。调研、提醒与授权范围内的准备工作可自主进行。

## [workflow] LifeCycle · 周期事务与临场变化

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.LIFE.RECURRING, CONTRACTS.LIFE.FEEDBACK, CONTRACTS.LIFE.OPTIONS, CONTRACTS.LIFE.SENSITIVE, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.REVIEW

**Rationale**: 本期提醒、方案选择和实际履行需要分别跟踪。

**Steps**

1. Ego 可按[通用本地访问权限](../../specs/L1-CONTRACTS.md) 直接核对个人证件有效期或家庭资料，无需单独请批。需由[机要秘书](06-secretary.md)整理证件时须有对应委派授权，不能凭整理许可将原件用于比选、预订或外发。以获准资料确定账单、续费、证件到期、体检、维保或出行准备的本期目标与期限。区分仅需提醒、提供备选和需要实际办理的事项。Ego 按 WatchTiming 为预约、受理、办理和审批预留时间，期限或可用时段变化时重新核对。Daemon 按约定持续提醒，每期分别记录结果，不沿用上期付款或具体办理的资料使用许可。
2. 在授权范围内默认由一个 Worker 按 CompareOptions 完成比选。Ego 按 ReviewScope 核对比选依据和风险。涉及重大风险或关键标准需要认知判断时，由独立 Worker 核实后才将成果作为推荐或办理依据。Ego 向 User 呈现精选方案与取舍，保留来源以便核对。User 可接管决定个人偏好和突发变动的处理方式。
3. User 通过接管提交票据、现场记录、临时想法、线下沟通结果或真实感受后，按 RecordEvent 保留来源，按 Triage 判断应关联当前事务、发起后续事项还是放弃。每次接管均按 AttributeInput 逐项归因。临时接受更高费用不自动改变长期节约偏好。
4. 临场变更时停止旧方案中尚未执行的冲突动作，先核实在途结果，再更新方案并重核授权。付款、不可逆预订、将个人证件或家庭敏感资料用于具体办理、委派或外发前，Ego、Bot 和 Worker 均须核对 User 对本次动作、对象与用途的明确批准。按 DecideAuthority 合并本次涉及的全部要求。因会议改期重新预订时保留会议关联，改期批准不覆盖预订。待批项交 Transition。选中方案或同意调研不能替代批准。
5. 获准动作按 ExecuteAction 执行。需要现实结果时向 Transition 登记等待对象及匹配条件，仅依据匹配且经核实的 User 接管反馈或外部权威凭据推进。外部凭据不触发反省。提醒已发出或动作已受理不能代替约定的实际结果。按 CloseAffair 核实本期目标后办结，保留下一期的提醒依据。

## [decision] CompareOptions · 低摩擦比选

Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.LIFE.OPTIONS, CONTRACTS.LIFE.SENSITIVE

**Rationale**: 选择数量与用户授权相互独立。

- 在获准的只读视角内按偏好筛选。发往外部的查询只含必要的非敏感参数，不能附带证件、家庭敏感资料、用户画像、偏好档案或取舍理由。即使办理用途已获批，比选查询仍不得使用这些资料。
- 按偏好和当前约束筛选可行方案。可行方案充足时返回 2–3 个选项，说明成本、可撤销性和关键差异。只有一个时说明缺口，没有可行项时指出限制，不拼凑候选。
- 通过 SharedRecord 交付方案、来源引用和取舍依据。需要证件或家庭敏感资料才能继续办理时停止比选，交 Ego 单独请批。不得将比选权限当作订购或付款权限。
