---
version: 1.19.0
---

# L3 · 日常琐事的周期、比选与办理

本流程适用于任意来源的日常琐事，由机要秘书按 [AssignSecretary](06-secretary.md) 承办。涉及对外沟通、承诺或日程变更时同时按 [OfficeCycle](03-office.md) 核对授权。

## [workflow] LifeCycle · 周期事务与临场变化

Implements: [Role: ROLES.Demo.Ego]
Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.LIFE.RECURRING, CONTRACTS.LIFE.FEEDBACK, CONTRACTS.LIFE.SENSITIVE, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.REVIEW, CONTRACTS.CROSS_SCENE.CAPACITY, CONTRACTS.CROSS_SCENE.PERIODS

**Rationale**: 本期提醒、方案选择和实际履行需要分别跟踪。

**Steps**

**持续委托。** 按 ObserveSignal 区分期次。Ego 经 Triage 核对本期目标，复用已立项范围内的工作。提醒本身不授权比选、预约或付款。按 SharedRecord 用收款方、账户、账单号和账期核对邮件、短信及补查记录。多次提醒共用已核实的账单，按 DecideAuthority 比对线上及线下付款效果。不同账期即使同额也分别办理。账单错配时先核对原扣款、退款及在途授权，归属未明不补付。月缴改季缴时，核对季度账单覆盖的月份和已抵扣款项，保留在途付款依据，金额归属不明时暂停相关付款。停止续费委托不自动取消外部订阅，仍跟踪在途支付、订单与退款。

1. Ego 可按[通用本地访问权限](../../specs/L1-CONTRACTS.md) 直接核对个人证件有效期或家庭资料，无需单独请批。即使没有事务、信号、工单或 Watch，也可按 ActionGrant 凭常设授权调用本地只读工具。另存证件、计费查询或对外提供资料须另核授权，仍受 LIFE.SENSITIVE 限制。需由[机要秘书](06-secretary.md)整理证件时须核实立项范围与委派授权，不能凭整理许可将原件用于比选、预订或外发。秘书以获准资料核对账单、续费、证件到期、体检、维保或出行准备的本期目标与期限。区分仅需提醒、提供备选和需要实际办理的事项。Ego 按 WatchTiming 为预约、受理、办理和审批预留时间，期限或可用时段变化时重新核对。已约定的提醒按 ObserveSignal 触发，秘书跟进每期结果并提交依据，不沿用上期付款或具体办理的资料使用许可。
2. 机要秘书按 CompareOptions 提交精选方案、来源和取舍。Ego 按 AllocateResource 核对日程、预算与名额，内部预留不能证明外部锁价或订位。按 ReviewScope 核对用途，内部比选采用自检时，秘书附上来源并自检，Ego 对照同版方案核实费用、报价时点、有效期和可撤销性，双方可在方案上合并留证，按 ReviewGate 放行。转为预订时先按 Triage 核对是否在已立项范围内，重判验收和授权，需独立判断时另派 Worker。User 可接管决定偏好及突发情况的取舍。
3. 接管中的现场记录、线下办理凭据和真实感受按 Triage 处理。发现理解偏差或长期取舍变化时再按 AttributeInput 反省。临时接受更高费用不自动改变长期节约偏好。
4. 报价、库存或时段失效时按 DecideAuthority 撤出旧选项并重核新方案。临场变化按 AssessImpact 核对联程、住宿、预约和在途结果。付款、不可逆预订及证件和家庭敏感资料的使用按 LIFE.SENSITIVE 请批。会议改期批准不覆盖预订，选中方案或同意调研不授权付款。
5. 秘书按获批方案办理预约、预订和续费。ExecuteAction 核对实际收款方、金额、期次或预约时段。付款默认单次投递。发起前按 [DeliveryPolicy](../../specs/L3-RUNTIME/08-dispatch.md) 核实回执丢失时的查证路径。若只能付费查单，按 AllocateResource 在原上限内一并预留查单额度，缺少查询授权或额度时暂缓付款。获准重投时另核对收款账户、账单、原参数和去重保障。回执缺失先按 ReconcileAction 查证，不能另开付款。仅查订单时记录回执和缺口，交付比选报告仍按第 2 步验收。
   - Ego 按 Transition 核实 User 接管反馈或外部权威凭据，按机构、申请编号、时段等信息定位本次尝试。受理回执不证明约成。明确拒约只结束本次等待，按原目标核对替代时段及所需批准。结果未知时先查证，不因 User 改向重复预约。
   - Ego 按 CloseAffair 核对本期目标。仅约定预订时核实订单，约定抵达时另核实际抵达。持续委托保留下期提醒依据。
6. 联程办理部分失败时按 RecoverAffair 核对各步结果及补偿顺序。取消或改签前说明费用、退款条件和关联影响，核对 User 对具体动作的批准。受理、实际取消、应退金额和实际到账分别留证。未知结果交 RecoverAffair，未结退款持续跟踪，按核实凭据调整资源占用。

## [decision] CompareOptions · 低摩擦比选

Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.LIFE.OPTIONS, CONTRACTS.LIFE.SENSITIVE, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 选择数量与用户授权相互独立。

- 在获准视角内按 ResolveRules 核对本次约束和偏好。外部比选只用必要的非敏感参数。即使办理用途已获批，比选仍不得附带证件、家庭敏感资料、用户画像、偏好档案或取舍理由。
- Ego 按 DecideAuthority 核对查询参数与接收方已见信息。日期和区域组合后可推知受限的家庭就诊安排时，缩小披露范围并重核。无法排除风险时停查。实际发出的参数由 ExecuteAction 核验。
- 按偏好和当前约束筛选可行方案。可行方案充足时返回 2–3 个选项，说明成本、可撤销性和关键差异。只有一个时说明缺口，没有可行项时指出限制，不拼凑候选。
- 自检时区分来源未公布期限与遗漏约定的期限检查，分别标出未知项和偏差。通过 SharedRecord 交付方案、来源引用和取舍依据。需要证件或家庭敏感资料才能继续办理时停止比选，交 Ego 单独请批。不得将比选权限当作订购或付款权限。注明报价时间、有效期限和待核条件。期限未明时标出不确定性，办理前重查。
