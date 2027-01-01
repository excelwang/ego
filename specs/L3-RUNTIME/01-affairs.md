---
version: 1.49.1
---

# L3 · 持续协调、信号与事务生命周期

本组规格承接 L0 v1.25.0、L1 v1.49.1 和 L2 v1.48.1。十份文件分别规定[目标复核与条件规划](00-planning.md)、持续协调与事务、[接管与授权](02-control.md)、[委派与执行](03-execution.md)、[独立验收](04-assurance.md)、[反省与偏好](05-reflection.md)、[逻辑对象、业务效果与资源](06-records.md)、[本地机要处理](07-confidential-admin.md)、[动作投递与对账](08-dispatch.md)和[共用确定性判据与只读推演](09-rules.md)。接口签名描述逻辑输入和结果，不限定编程语言。

战略、照管和执行循环共用 ReconcileResponsibilities 核对预期与现实。各自的触发条件、取舍与结果认定沿用原流程。核对从原约定和实际义务出发，不能仅凭计划推断履行。

## [workflow] ReconcileResponsibilities · 核对受托责任与现实

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]
Implements: [Component: COMPONENTS.Infrastructure.Daemon]

> Covers L1: CONTRACTS.CONTINUITY.ACTION_FOLLOWUP, CONTRACTS.CONTINUITY.RESPONSIBILITIES, CONTRACTS.CONTINUITY.FULFILLMENT, CONTRACTS.CONTINUITY.WAKE, CONTRACTS.CONTINUITY.RECURRING, CONTRACTS.CONTINUITY.IMPACT, CONTRACTS.CONTINUITY.CLOSURE, CONTRACTS.ATTENTION.REASSESS, CONTRACTS.ASSURANCE.JUDGMENT

**Rationale**: 待办只说明已经安排的工作。核对是否漏接责任，需要从仍然有效的约定和已发生的事实出发。

**Steps**

1. **确定范围。** State 在依据、决定、现实凭据或处置变化时核对受影响的责任。Daemon 按 WakeAgents 在到期、重启和定期扫描时补核。按原依据、实际范围与期次、独立分支和应满足的条件归并，版本用于核实效力。目标复核、履行核对与办理反馈可共用本次核对，逐一保留触发原因和覆盖期间。多入口复用同一项，多个责任共用工作或证据时分别判断。普通原始提示只产生待处理责任，意图由 Ego 经 Takeover 按序落实。
2. **从来源核对。** State 从下表各自的原记录枚举应照管的事项，即使没有 Watch、待办、工单或事务也要检查。按 RecordContracts 核对来源集合及版本。缺失期间或覆盖不明时保留已知项和补查责任，不据空结果认定全部履行。

   | 来源 | 要核对的责任 | 处置依据 |
   |---|---|---|
   | 跟踪约定、承诺、待复核的机会与安排 | 结果差距、履行或解除、复核窗口、选择条件及取舍时效 | ReviewGoals、PlanPortfolio、Prioritize |
   | 长期委托及实际期次 | 持续条件、应有期次、到期办理与各期处置 | ManageMandate |
   | 各责任的观察要求、Watch 和来源凭据 | 内容及时间覆盖、独立监听、缺口和补查 | CheckFulfillment、ObserveSignal、WatchTiming |
   | 接管、信号、待决请求及无事务活动 | 待处理输入、本人接手范围与结束条件、有效用途、各用途最迟决策时点中的最早者、核验与维护 | Takeover、Triage、DecideAuthority 及原活动流程 |
   | 需要本人参与的原约定与步骤、接管请求和实际凭据 | 仍需本人决定、补充或办理的部分、提醒时限、受影响的选择、实际结果和后继 | [RequestTakeover](02-control.md)、CheckPlan、原活动流程 |
   | 事务、分支、工单与上级交接点 | 办理、等待、验收、纠偏和整体结果 | Transition、Handoff、CloseAffair |
   | 判断及所用依据、各办理途径的未结效果、动作及占用和归档后影响 | 到期核实、受限引用、现实效果与未结义务 | AssessImpact、RecoverAffair、[ManageEffect](06-records.md)、AllocateResource |

   暂停跟踪的目标仅保留恢复条件。暂停或终止的委托按 ManageMandate 限制新期次。另有依据的承诺、已发动作和未结影响继续核对。
3. **比对现实。** 对每项核对预期条件、已有证据及其时效、已确认的差距与未知项。按 CheckFulfillment 核对适用的履行条件，不能以已安排下一步代替履行能力。State 主动发现缺证、已到时限、冲突或失效的依据以及接续遗漏。按 [AssessImpact](03-execution.md) 限制依赖失效前提的操作，按 TrackContinuation 核实后继或补回待办。到期、超期或预计失守时按 WatchTiming 核对上报和告警。到期未核不推定失败，普通缺口不自动形成硬阻塞。已获准且无需新判断的工作按原条件接续。
4. **处置差距。** Ego 优先处理接管和紧急风险，按原流程核实需要判断的部分及新查明的关联。可继续、等待、调整投入、请示或在满足退出条件时停止。需要新办理时经 Triage，效果不明先对账。确需本人参与时按 RequestTakeover 准备并跟进，决定项复用原待决请求。请求或提醒遗漏时从原依据补回核实责任，不能据此直接重发。没有变化的有效等待保留原触发条件，不重复唤醒 Ego 或请示 User。已到期的方向复核仍按 ReviewGoals 审视新路径，即使履行条件充足且事务进展正常。
5. **核对后继。** 原流程在提交处置时逐项引用履行、解除或交接依据。State 在同次提交中核对剩余差距、责任方、下一步或可发现的触发条件、适用期限与接续覆盖。接手只结清原步骤，持续条件满足一次后仍按约定监测。仅已满足原解除条件的责任退出当前视角。实际结果或新证据按影响触发下一次核对，单纯重建视角和重复通知不产生新一轮办理。

以上核对嵌入各原流程的提交与扫描。同一次核对复用原流程已核实的判据与凭据，不递归启动该流程。一次简单办理可直接引用原输入、结果和结清依据，无需另建责任记录。

## [workflow] ManageMandate · 长期委托与各期办理

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.RECURRING, CONTRACTS.CONTINUITY.RESPONSIBILITIES, CONTRACTS.CONTINUITY.FULFILLMENT, CONTRACTS.CONTROL.TAKEOVER, CONTRACTS.CONTINUITY.GOAL, CONTRACTS.CONTINUITY.RECOVERY

**Rationale**: 提醒渠道更换后仍须知道原委托覆盖哪些日期、哪些期次已经办理。

**Steps**

1. **落实委托。** Ego 依据 [Takeover](02-control.md) 中 User 的明确决定，核实委托范围、有效期间、持续条件、周期或触发事件、例外、各期目标和授权边界。涉及重要责任时，按 CheckFulfillment 事前核对。State 按 RecordContracts 查重，在接管决定生效时一并登记 Mandate、版本和接续依据。监听授权或单次办理不能建立长期委托。已经生效的委托即使缺少观察方式也须保留，列出缺口。
2. **关联观察。** Ego 按所需条件关联已获准的 Watch 和其他可核实依据。纯时间条件由 TrackContinuation 登记到点核对，无须外部来源。按 WatchTiming 保留适用的时效和告警要求，跟踪到期复核与审批失效。切换观察方式只更新相应用途的关联，复核覆盖和中间空档。按 ObserveSignal 核对原查询效果、投递和未决占用，切换本身不重新发起查询。撤出用途时停用仅靠该用途成立的查询和后续使用。仍有其他有效依据的用途各自核权。
3. **核对期次。** State 从有效委托、已到时间和已核实事件推导应办范围，与已有期次对账。连续维持的条件持续核对，无约定周期时不虚设期次。周期或事件型委托按委托、约定目标和实际周期或事件查重，记录所用版本。来源、通知次数和版本号均不能另开一期。事件归属待核时保留信号和核实责任，不能推定没有发生。Ego 经 Triage 核对跨入口的同一办理目标，逐次核权，关联办理结果、跳过或未办原因。已立项的一期按 Transition 处理。批准仅适用于明确覆盖的范围，单期决定和结果不改变后续委托。
4. **调整与接续。** 调整周期、日期、范围或合并委托时，Ego 按 Triage 比对新旧实际范围、目标和完成标准，按 DecideAuthority 核实已办、在途和线下效果。State 核对新旧委托、期次和效果版本，同次切换对应关系和后继。重叠部分沿用已有结果。在途或归属不明部分先交 RecoverAffair，仅对尚未履行的独立部分重新核权。暂停、到期或终止后按生效范围停止新期次，保留独立成立的事务、在途效果和必要观察。恢复时先核对期间缺口、时效、例外和实际结果，仅在委托覆盖、仍有价值且获授权时补办。迟到信号不能恢复失效委托。

**接入旧记录。** 首次接入仍由 Watch 保存委托或期次的记录时，先核对归属，再生成应办期次和补查请求。

- Ego 追溯原接管决定及后续调整，按生效范围核实委托、实际周期与当前效力。以同一委托的原决定和变更关系归并多条 Watch，分开同一 Watch 服务的不同委托。原监听停用不终止委托，监听仍在运行也不能恢复暂停、到期或已终止的委托。
- State 按期次核对及调整规则匹配原期次，关联已办、跳过、失败、未办及在途的原始凭据，保留既有请求、占用和未结责任。按 RecordContracts 核对旧记录、决定、现有委托及期次集合版本，一并提交已核实的对应关系和后继。重复接入沿用原引用，不再立项、重发、重扣或重复请批。
- 只有监听授权时仅保留原获准观察。委托依据或期次归属不足时保留原件、缺口和核实责任，暂停依赖不明归属的新办理，未明效果先对账。已独立成立的义务继续照管。接入不扩大授权，历史记录不改写。

## [workflow] CheckFulfillment · 从结果倒推履行条件

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.ATTENTION.ACTION_TIMING, CONTRACTS.ATTENTION.CONDITIONAL_PLAN, CONTRACTS.ATTENTION.SIMULATION, CONTRACTS.CONTINUITY.FULFILLMENT, CONTRACTS.CONTINUITY.MONITOR, CONTRACTS.CONTINUITY.TIMELINESS, CONTRACTS.CONTINUITY.FITNESS, CONTRACTS.CONTINUITY.RESOURCE, CONTRACTS.CONTINUITY.PARALLEL, CONTRACTS.ATTENTION.FEASIBILITY, CONTRACTS.AUTHORITY.ESCALATE, CONTRACTS.CONTINUITY.RESPONSIBILITIES

**Rationale**: 邮箱可以持续在线，而财务系统已经停止发送到账通知。需要分别核实来源是否运行、所需变化能否及时获知和取得信号后是否来得及办妥。

**Steps**

1. **明确所需结果。** Ego 在拟承担重要责任、扩大范围或恢复履行前，按约定结果倒推所需事实、观察期间、最迟获知时间、执行与验收条件、现实凭据和必要补救。明确时效承诺、重大风险或不可错过的期限均适用。已成立的现实义务在查明时立即纳入。其他责任只核对所需的观察覆盖，简单事项可直接引用现有依据。
2. **核实观察覆盖。** Ego 说明各项必要事实、来源及互补或替代关系。State 按 [ObservationCoverage](09-rules.md) 核对实际覆盖、保证获知时间与缺口，引用 WatchTiming 的时效和中断依据。来源能力可能变化时登记复核条件或时点，到期重核。取证用时在观察时效和后续排程中只计一次。
3. **核实剩余路径。** 由 State 以 ScopeClosure 核实竞争范围，Ego 列出须保障的情况、可区分条件和共同投入。将拟同时承担的责任、相交责任的必要工作和未决履约需求一并纳入，包括尚未立项、排期或预留的投入。按原引用合并共用工作、承诺和预留，可选机会另作比较。只读使用已核实的执行资格、授权、验收要求、投递保障、结果查证和补救依据。缺项列明，不启动实际办理。

   将观察覆盖依据、WatchTiming 的上报时限及各路径的必要用时交 [CheckPlan](09-rules.md) 联合推演。已获知或上报的按实际时点，未发生的按可保证的最迟时点，不重复计时。依赖分辨结果才能开始的步骤若届时已来不及，核对能否事先完成共同准备或采用不依赖该结果的路径。待批条件和未核实的能力不能当作已经具备。

   依赖本人参与时从请求或原决定核实所需投入、有效约定或本人确认、通知途径、可用时段和结果凭据，按 CheckPlan 核实能否按时发出、留足约定提前量并在剩余时间内办妥。已发出的提醒沿用 WatchTiming 的实际凭据，不能仅凭按时发出认定可以及时送达。不能保证及时获知、参与或核实结果时，按条件方案核对延期、未回应时仍可采用的路径。仅有拟议请求、空闲时段或通知回执不足以确认履行有保障。推演中不实际请求或提醒本人。
4. **合并结论。** State 将上述证据、等待或查证所需的时间以及联合排程交 FulfillmentFit，逐项保留结论、失效来源、历史空档及未知项。
5. **处置与复核。** 存在缺口或依据不足时，Ego 及时说明影响、剩余时间和可用替代途径。在授权内补证或调整，涉及全局取舍时交 PlanPortfolio，涉及新增权限、改变承诺或须本人取舍时按 DecideAuthority 上报。履行条件未核实时，不得确认已有保障或据此新增对外承诺。既有义务继续跟踪，保留获准的补救和无关办理。State 将竞争范围及集合版本、容量与日程版本、时间边界、结论、缺口及复核条件随原记录提交。相交责任增减、获知时点或可区分的情况变化、来源规则、可用路径、期限、权限或资源变化及证据到期时按 AssessImpact 停用受影响的旧结论，由 TrackContinuation 登记复核。相同依据和条件下复用仍有效的结论，不因核对本身触发新一轮办理。Ego 离线时仍标明可确定的缺口，按 Watchdog 的原有条件告警。
6. **生效前重核。** 在承担、扩责、恢复或发起相关对外承诺时，State 按当前时间和实际进度重核剩余排程。依据 RecordContracts 将相交责任集合（含原为空集时）、资源及其他依赖的版本核对与决定生效统一排序。并发新增责任或容量变化时，先提交者改变了核验依据，后提交者须重读受影响范围并重新试算。即使版本未变，也不能沿用已错过选择时限或执行时段的结论。冲突或缺证时按履行缺口登记复核与补救，不得据旧结论承诺。登记已成立的义务仍须同时保留缺口与后继。对外承诺涉及本人时间或有限现实资源时，即使无需完整的重要责任评估，也须在 ExecuteAction 预留及越界前按 AllocateResource 核对履约需求。

## [interface] ObserveSignal · 外部信号与校验

Implements: [Component: COMPONENTS.Infrastructure.Daemon]

> Covers L1: CONTRACTS.CONTINUITY.MONITOR, CONTRACTS.CONTINUITY.FULFILLMENT, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.CONTINUITY.RECOVERY

**Rationale**: 外部事件要保留可核对的出处，后续的分诊不能改变来源。

```text
observe(原生来源, 只读对象引用, 已设条件, 适用的默认策略或专项时限与起算依据, 等待条件或期限)
  → 变化事件 | 基础告警凭据或失败原因 | 到期提示 | 时效告警 | 硬规则过滤 | 异常(原因, 对象引用)
```

- Ego 在 User 授权内指定关注来源和条件，尚未立项的机会与风险也可产生新信号。已承担的事务另行登记等待条件和期限，登记后不随执行者退出而失效。Daemon 7×24 持续监听，不依赖 User 在线或工单存活。只做确定性过滤或比较，不代替 Ego 决定放弃事务。
- 监听、校验或补查均须遵守资料范围和指定办理者限制。仅获准接收触发信号时不得据此读写原件。条件不足时保留待办和覆盖缺口，独立获准的监听继续。
- **主动查询。** 外部来源需要轮询或主动补查时，Ego 预先按 DecideAuthority 核定只读来源、用途、接收者、位置、参数范围、触发条件、有效期及资源限制，按该流程的组合披露判据核定可外发内容，在 Watch 留存授权依据和审查凭据。Daemon 按约定生成确定性参数，按下述查询效果核对原请求。经 ActionGrant 和 ExecuteAction 发起，仅将结果作为观察依据。无需已有事务、信号或工单。Ego 无响应时仅继续无需新判断且条件可核验的查询。撤权、缺证或超出约定时停查并记录缺口，需改范围时交 Ego 重判。
- 变化、约定反馈和期限事件进入 RecordEvent。发现委托触发只提交信号，由 ManageMandate 核对期次，其他信号经 Triage 评估。仅目标或规划复核到期时沿原依据通知，不生成委托期次。中断时记录最后可核实的时间、受影响对象和缺口，供 Ego 与 User 查阅。恢复后从最后已核实处补查，按原事件引用去重。补查不全时保留缺口，禁止把缺少结果判为校验通过。无法取得原始资料时返回异常，不以内部推断补写外部事实。
- 仅在已获授权的 Watch 覆盖冻结对象的变化时监听该变化。发现差异时将对象、版本、观察时点及相关凭据交 ProtectAsset 核实。
- Daemon 为每次观察保留可核实的来源时间、首次发现时间和监听中断区间。发现即将或已经超限时输出时效告警，补查沿用原始时间。业务事件去重不丢弃延误证据。
- Ego 无法响应时，Daemon 仅按 WatchTiming 预设条件经 Watchdog 向 User 发送基础告警。

**查询效果。** Watch 只标识观察配置。Ego 在启用或调整时，按 [DecideAuthority](02-control.md) 核对原观察目的、实际触发或期次、对象与数据范围、所需时点及预期效果，明确哪些入口在补查同一次查询。独立观测、要求取得更新时点的数据或不同期次分别核实。不能只按 Watch、来源或请求编号认定一次新查询。

1. State 在切换、补查和发起前按 RecordContracts 跨新旧 Watch 核对等效查询，包含停用配置的请求和未结尝试。相同效果按 ManageEffect 沿用原引用，随 ExecuteAction 查重预留。并发首次查询仅允许一条路径发起。范围变化、部分重叠或归属存疑时，先核实相关部分，不能借扩大查询范围重复执行。
2. 已取得的结果按当前用途、授权及覆盖范围核实后复用。仍在途或效果未知时保留原请求、投递次数、费用占用和披露记录，按 ReconcileAction 对账。不得更换 Watch、渠道或请求重新发起。仅可按 DeliveryPolicy 和 ReconcileAction 的条件受控重投原请求，仍须符合原上限和现行许可。确认原路径已关闭且效果不会发生后，另行发起仍须按 RecoverAffair 重新核权。
3. 共用效果不合并用途权限，也不允许新配置继承旧令牌。当前来源、接收者、参数或用途变化时重新核权。需要重新判断且 Ego 不可用时只保留核实责任与缺口，独立获准的观察继续。

**共用来源。** Daemon 按有效 Watch 的范围和版本观察。State 按 CheckFulfillment 分别核对每项用途，观察记录可共用，查询与披露权限不合并。来源能力、授权或连续性变化时保留原始凭据，通知受影响的照管分支。只剩部分用途时按当前范围重新核权。

## [algorithm] TrackContinuation · 未结工作的接续责任

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.ACTION_FOLLOWUP, CONTRACTS.CONTINUITY.RESPONSIBILITIES, CONTRACTS.CONTINUITY.WAKE, CONTRACTS.CONTINUITY.GOAL, CONTRACTS.CONTINUITY.STATUS, CONTRACTS.CONTINUITY.CLOSURE, CONTRACTS.CONTINUITY.RECOVERY

**Rationale**: 立项或阶段验收已经提交，下一张工单可能尚未建立。重启后仍须能从记录找到下一步的责任方和处理条件。

```text
trackContinuation(原活动依据, 分支与步骤, 进度版本, 本次处置, 后继或结清依据)
  → 待通知引用 | 已有工作或等待引用 | 已结清 | 版本冲突
```

**覆盖条件。** 对 ReconcileResponsibilities 枚举的每项未结责任，逐一核对各独立分支是否具备下表所列的有效依据。每个非终态事务、无事务活动及归档后的未结义务均须覆盖。未分支时检查原事项本身。已结清全部子项但仍须整体验收或办结时，保留上级的接续责任。采纳安排或采信 CheckPlan 结论的原流程随处置一并登记下一时间边界。State 将其与 ManageMandate、CheckFulfillment、Prioritize 及关键判断的时间边界和 RequestTakeover 的提示与跟进时点（含 GroupDecisions 的审阅安排）一并核对，到点或恢复时补查遗漏，不能等到下一规划窗口。对尚未确定的路径，沿原责任跟踪分辨条件、最迟选择时点和到期处置。凭据先到、时效变化或到点仍缺证时登记复核，沿用共用步骤的进度，不启动假设中的分支。

| 接续依据 | 可恢复的内容 |
|---|---|
| 就绪待办或待启动委派 | 责任方、待处理步骤及当前版本 |
| 执行中或待对账 | 有效执行绑定和中断发现条件，或未结尝试及查证责任 |
| 等待 | 等待对象、负责方、可发现的触发条件及适用期限 |
| 暂停、阻塞或待决定 | 受限范围、原因、责任方与解除或裁决途径 |

1. **原子交接。** State 采用事务发件箱（Transactional Outbox）。按 RecordContracts 核对原进度，在同一提交中保存处置和各后继依据、登记就绪通知、结清被接替的责任并推进事件进度。仍需安排且缺少后继时，保留一项待 Ego 安排的工作。已有工单、动作、监听、待决或阻塞记录可直接引用。仅在结清或后继已持久接手时移除原待办。
2. **分支与等待。** 分拆时逐支登记。汇合时按汇合点与版本合并已到结果，全部必要前提满足后只生成一项后继。登记等待时一并核对先到的事件。触发、失效或到期时提交相应复核待办，待决和限制仍由原流程解除。归档时停用业务待办，将未结义务及在途核实责任一并转入独立跟踪。
3. **通知去重。** 以原活动依据、分支、步骤和进度版本唯一标识通知。接手方提交时重核版本和当前绑定，重复只返回已有进度，已失效的通知不启动工作。通知送达不结清待办，通知重发不授权重投业务动作。
4. **对账。** 对照应检查的分支与实际后继。发现漏项、绑定中断或无有效触发途径的等待时，按原分支和版本查重登记恢复待办。发现失去有效依据的待办时停止该用途，保留其他有效用途。并发变化时重读，已结束的分支不重开。涉及多个分支的循环等待若无独立解除途径，则合并为一项阻碍交 Ego 处理。补漏只恢复处置责任，不代替业务决定或改变生命周期。

## [workflow] WakeAgents · 唤醒与重启接续

Implements: [Component: COMPONENTS.Infrastructure.Daemon]

> Covers L1: CONTRACTS.CONTROL.EMERGENCY_STOP, CONTRACTS.CONTINUITY.DURABILITY, CONTRACTS.CONTINUITY.WAKE, CONTRACTS.CONTINUITY.RECOVERY

**Rationale**: 监听持续运行，角色按需启动。通知丢失时仍能从记录接续。

**Steps**

1. Daemon 根据已登记的输入、到期、异常和交付条件，从 State 取得待处理引用。按 HandleReport 登记的专业问答只通知目标工单当前有效的实例，内容由接收方按 ProjectView 读取。接管提示仅通知 Ego，由其按 Takeover 处理。其他事项仅在需 Ego 处置时唤醒或通知 Ego。重复通知可合并，未处理项保持可发现。有效派工按 RunAssignment 启动。
2. Daemon 对 TrackContinuation 登记的内部就绪通知采用至少一次投递。接管请求的外发提醒仅按 RequestTakeover 和 ExecuteAction 办理，内部通知重复不能触发重复外发。通知丢失或接手未确认时沿用原引用退避补发。等待期间只跟踪触发条件。Daemon 启用时登记有限的全量扫描周期，日常按变更增量核对，每周期按 ReconcileResponsibilities 从全部责任来源核对并执行 TrackContinuation 对账。分批扫描按写入代次与生效顺序保留游标，覆盖关键提交和本地进度，完成时补查扫描期间的变更和到期条件。游标不连续时从原责任来源补核。
3. 重启时先按 [CommitHistory](06-records.md) 隔离旧出口并恢复可信历史。先恢复有效急停和未决限制，再核对检查点和可重新生成的待办。涉及旧 Watch 时，State 先核对已有的委托与期次关联及未结查询。归属未明时暂停依赖该归属的新办理和查询。恢复可独立运行的监听，按 ObserveSignal 补查缺口与过期未办事项。从已核实的委托补查期次和中断影响。需要 Ego 判断的部分在积压接管处理后按 ManageMandate 接入旧记录并按 CheckFulfillment 复核。按 RunAssignment 核对宿主实例，隔离身份或状态不明的执行。扫描未处理事件、待 Ego 处理的接管提示、本人控制范围及结束条件、未结接管请求和提醒凭据、各途径未核清的业务效果及履约需求（含无请求的本人办理）、未启动委派、中断工单（含维护工单）、待决事项和未结动作。立即从全部责任来源全量对账。中断时保留错过的复核时点，目标与规划按 PlanPortfolio 合并补核。按原引用合并并发到达的通知。
4. 已核实且仍有效的未启动委派可继续启动。中断或效果不明的工作交 Ego 按 RecoverAffair 核实后决定接续。无法唤醒时保留待办，按 WatchTiming 告警。

**工单内等待。** 需要异步等待专业答复时，State 将原问题、受限步骤、答复条件和最迟处理时间随工单登记，同时核对已有答复，避免遗漏先到事件。等待期间不空转，按 AllocateResource 释放已确认闲置的资源，继续前重核所需额度。通知送达不代表问题已解决。

重启时一并重查已登记的问答等待，按原问题和处理进度补通知。登记或更新等待时，State 核对依赖是否成环。遇到循环等待、到期未解或对方委派失效且仍缺答复，State 按同一阻碍登记一次待办，由 Daemon 通知 Ego 处理。不得因催答自动派工或重启已结束的委派。接替须经 RunAssignment，原问答不向新实例自动转发。

**组件失效时的边界**

State 按 [AffectedScope](06-records.md) 标记缺失能力的使用方。恢复一项能力只触发相关分支复核。故障期间仍核验授权、资源、接管限制和处理进度，不因超时认可未决决定。

| 不可用的能力 | 故障期间 | 恢复后 |
|---|---|---|
| Ego 判断 | State 保存接管提示并提供只读看板，普通提示不生效。明确急停经 EmergencyStop 直接生效，获准工作仍受急停限制。Daemon 维持获准监听、Watchdog 和已有确定性调度。仅继续 RecoverAffair 允许的工作 | Ego 按 Takeover 处理积压提示，核实未结效果 |
| State 读写、独立存储或核验 | 暂停依赖该能力的派工、提交和发起。按 CommitHistory 的分级条件保留可独立核实的本地工作、观察或本地告警，不凭缓存许可外发，不推进未持久化的处理进度 | 按 CommitHistory 核实提交位置，从最后核实处补查、去重并核对未决占用 |
| Daemon 或宿主 | 不能证实连续监听的时段按缺口处理，独立监测端仅能按 Watchdog 提示失联 | 按本节重启步骤对账 |
| Tool 或交付渠道 | 停止受影响的调用，发起不明时保留占用 | 按 RecoverAffair 核实，禁止盲目重发 |

多项故障同时受所有限制。无法实时留证的时段在恢复后标明未知，补报不计入实时覆盖。

## [decision] WatchTiming · 监听时效判断

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.Daemon]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.TIMELINESS, CONTRACTS.ATTENTION.ACTION_TIMING, CONTRACTS.CONTINUITY.ACTION_FOLLOWUP

**Rationale**: 到期前收到通知仍可能来不及处理。

普通监听由 Ego 按来源和用途选择或调整默认频率，Watch 引用适用策略，沿用获准的故障告警设置。无需逐项约定时限或计算未约定的指标，仍记录中断、补查和缺口。启用及风险、期限或来源能力变化时重新判断，已有承诺不得降级。

1. 明确时效承诺、重大风险或不可错过的期限适用专项时限。Ego 明确从来源事件到首次发现的最大时长、从发现到应上报事项首次向 User 发出的最大时长，以及单次可容忍中断时长。记录起算依据、适用范围和版本。定时提醒从约定触发时点起算。需要预留处置时间时，发现及适用的上报均不得晚于截止时间减去所需处置时间。新约定不追溯消除已发生的延误。
2. 对有时限的项目，Daemon 按适用的 Watch 版本、ObserveSignal 和实际报告凭据统一计算发现、上报与中断时长，逐项判定是否超限并交 State 留证。Ego 据此判断影响。纯定时提醒沿用原安排及版本，无须另设外部来源。以向 User 发出为上报时点，无须等待阅读。中断从可核实的中断起点算至恢复或当前时刻，起点不明时从最后核实处评估可能影响。缺少时间依据时标明未知，已有证据足以认定超时的仍记超时。

   **接管提醒。** 对三类请求，Daemon 按通知所对应的版本和用途，将实际发出时点与 CheckPlan 的最迟发送时点比对，将实际送达时点与最迟送达时点比对。两项分别留证，按时发出仍可能送达过晚。使用可核实的送达时间，不以回执到达系统的时间代替，不要求本人确认已读。送达不明时标记未知，不能据此认定准时、迟到或本人拒绝。

   出现新凭据、渠道能力变化、到达最迟送达时点或中断恢复时，按原时限补核。迟到凭据仍关联原通知，改排不冲销历史延误。只对仍依赖该通知的用途复核当前安排。

   **送达风险。** 已知或预计无法留足提前量，或到达最迟送达时点仍无依据保证送达时，State 立即按 [CheckPlan](09-rules.md) 的送达判据复核原路径。使用当前时点、已核实的进度、送达依据及相交日程，计入后续步骤和期限。即使 Ego 离线也须在同一提交中停用受影响的旧结论、记录复核结果及依据版本，并按 TrackContinuation 登记后续处置。列明可确定的最早开始时点、最早完成时点和超时差额，缺证部分标为待核，不能只登记待办。新凭据补齐或更正依据时重核，复核本身不采纳新安排。Ego 按 RequestTakeover 选择补救办法。
3. 来源能力不足、剩余时间不足或中断预计超限时立即报告，无需等待实际逾期。已超时同样立即报告影响、缺口和可行补救，需本人决定时交 DecideAuthority。State 保留原时限、报告及补查结果，供 InspectAffair 查阅。
4. 共用告警设置可按授权范围一次约定，启用时核对适用性。设置包括心跳来源与周期、无响应判据、故障或超时阈值、通知渠道及顺序、最少字段和各自独立授权。默认单次传达。仅 User 事先明确批准的重要基础故障及超时告警可启用有限补达；在同一设置中指定适用触发、接收者、首选及备用渠道、补达时点、有效窗口、传达上限（各至多一次）及相应授权、字段和用量上界。设置变更不重置已发生或未决的传达次数，不视为新故障。涉及外发时，Ego 先按 DecideAuthority 核定接收者、触发条件、有效期间、字段范围及组合披露风险，留存审查凭据。基础告警仅允许预审的监听标识、异常类型和已知时间，不附原始资料。Ego 在设置启用前及依赖变化时说明渠道覆盖、所需能力和无法实时告警的情形。沿用同一设置时直接引用，不得将恢复后补报计作实时覆盖。恢复时 Daemon 按中断区间补查触发条件和发出凭据，缺证标明未知。Ego 核对遗漏，立即补报影响及补救。基础告警单独记时，区分各次发出、可核实送达时点和未知状态；有限补达及恢复后补报均不能抵消业务上报延误。
5. Daemon 持续按 Watchdog 核对心跳和时效。Ego 无响应时仅按预设条件独立发送基础告警。有关决定生效或故障恢复后重新核实触发条件，仍需发送时沿用原告警引用，未发起的核对原策略，已发起的按 Watchdog 核对是否存在有效的备用传达资格。已失效的只留证并补报。

## [algorithm] Watchdog · 独立故障与超时告警

Implements: [Component: COMPONENTS.Infrastructure.Daemon]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.TIMELINESS, CONTRACTS.CONTINUITY.WAKE, CONTRACTS.CONTROL.TAKEOVER

**Rationale**: Ego 无响应时，发现故障和发送预先约定的最小告警不能等待其判读业务输入。

```text
watchdog(监听及设置版本, 心跳或触发凭据, 故障区间, 渠道依赖, 发出记录)
  → 继续监测 | 失联提示 | 告警引用及发出凭据 | 暂缓或待核(原因, 覆盖缺口)
```

1. Daemon 使用独立于业务队列的定时任务。按 WatchTiming 核对实际来源和当前实例，仅用该实例递增的心跳序号刷新本地单调时钟上的最后接收时刻。常驻能力从启用时起算，按需唤醒的 Ego 从应响应的触发时刻起算，正常休眠不算失联。达到无响应阈值或约定超时点即记录触发，连续超时归入同一故障区间。恢复后关闭区间，重启后跨时钟的空档按 WakeAgents 留缺口，不用迟到心跳抹去超时。
2. State 按 Watch、故障区间和触发条件查重，先核实 Ego 已达无响应判据。基础告警只依赖获准的监测设置、触发凭据、字段、接收者、渠道及各自的授权和实际前提。待处理提示即使提及该渠道也不改变告警条件。急停期间仅独立预授权且不依赖受限业务的基础告警可继续。已生效的告警限制、渠道依赖受限、撤权、全局禁发或核验能力缺失仍须拦截。不能证明独立时停用该路径。Daemon 不判读原文，不将业务通知、查询或补报伪装成告警。
3. 按约定顺序选一条有效渠道。获准的本地提示核实接收范围，外发按 ActionGrant 和 ExecuteAction 核验本次预审内容。默认各渠道共用一个效果，按单次投递办理。改道前核实各渠道凭据，原渠道有预留时须确认未越界、关闭原请求并释放预留。备用渠道以新请求单独核权，原渠道恢复后不得补发。已发起或先后不明时停止普通改道和重投，转 ReconcileAction。留存实际发出时间或失败原因，无可用渠道时记录缺口。

   **有限补达。** 仅匹配 WatchTiming 中 User 明确批准的设置时，首选与备用分别以该告警引用及约定传达用途识别单次传达动作。到达约定补达时点且首选已发起或先后未明、尚无可核实的送达凭据，故障仍满足触发条件、窗口及传达上限有效，备用渠道也独立获准且符合步骤 2 的全部当前条件时，允许另行发起预定的备用传达；原请求仍按 ReconcileAction 对账，不推定未送达，不释放未决占用，不重投原请求。State 在预留及发起前按同一告警引用原子核对并登记传达资格及总次数，已发起或先后未明的尝试占用对应次数，任何重复触发、设置调整、崩溃恢复均不得重新取得已用或未决资格。未越界确认关闭的改道仍遵守原请求关闭规则及总上限；备用渠道已作为原传达的替代途径时，不再利用首选渠道恢复或另设备用来补达。确认送达、故障恢复、撤权、限制生效或有效窗口届满时，禁止新的备用发起；已越界或先后未明的分别记录并核实。各次传达仍通过 ActionGrant、DeliveryPolicy、ExecuteAction 和 DispatchAttempt，实际消耗逐次核算。不用于业务提醒、查询、补报或其他业务效果。
4. 如需覆盖 Daemon 或宿主整体中断，可在另行获准的用户端设置独立计时器。心跳传递须单独获准，心跳缺失时只在该端本地提示失联，不推断业务结果、不代为外发、不计作业务上报。告警及独立监测端不接收业务指令。User 需介入时仍使用 Takeover。

## [interface] RecordEvent · 记录真实来源

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTROL.EVIDENCE, CONTRACTS.CONTROL.CHANNELS, CONTRACTS.REFLECTION.ORIGIN, CONTRACTS.PREFERENCE_AUTHORITY.EVIDENCE_ONLY

**Rationale**: 相同内容由不同主体提供时，反省资格不同。

```text
append(实际来源, 时间, 关联对象或新信号, 原始内容或引用)
  → 事件引用 | 拒绝(来源不符或请求覆盖历史) | 待核(提交标识)
```

| 实际输入 | 记录类别 | 可供反省的主体 |
|---|---|---|
| User 在接管入口明确急停 | EmergencyStop 控制记录 | 无，仅收紧限制 |
| User 经 Takeover 主动或应邀介入、提交想法或资料、反馈、决定或交回 | User_Takeover | Ego |
| Ego 向具名 Bot 发出的验收或纠偏反馈 | Ego_Feedback | 仅被指定的 Bot |
| 其他执行结果、外部事件、通知回执、异常、分诊意见、规划产生的办理建议 | System_Feedback | 无 |

State 按可信入口或宿主核实的实际发起方和输入方式标记并追加事件，保留原始引用。转述、摘要、重新检索不改变原事件的来源。纠错另记关联事件。同一来源的同一事件重复送达时沿用已有引用和处理进度，未处理的继续处理，已生效的不得重复立项、派工或解除等待。User_Takeover 仅证明输入来自 User，作为决定或业务依据时须关联 Ego 按 Takeover 提交的处理结果。记录本身不具有长期规则的效力。执行者报告和一般协调答复按 System_Feedback 留存，关联实际提交者、工单和原始依据。只有 Ego 实际作出的验收或纠偏反馈才按上表记为 Ego_Feedback。

**本人输入的来源。** 只有经 Takeover 核实和接收的本人输入才记为 User_Takeover。邀请、浏览、送达和告警不生成该事件。Watch 观察到的本人邮件、日历变动、线下办理凭据以及执行者转述均保留 System_Feedback 来源，可核实事实或触发复核，不能作为本人指令。本人随后在接管中确认时另记输入、关联原证据，不改写原事件。

## [decision] Triage · 取舍与投入

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.ATTENTION.DISCOVERY, CONTRACTS.ATTENTION.FILTER, CONTRACTS.CONTINUITY.GOAL, CONTRACTS.ATTENTION.QUALITY, CONTRACTS.CONTINUITY.EXIT_CRITERIA

**Rationale**: 新消息可能只是已有事务的证据。

1. Ego 主动评估 ObserveSignal 的信号、补查结果和 Takeover 的零散输入，按 WatchTiming 核对时效，识别机会、风险和期限变化，不等 User 在线或扩大监听。跟踪中的目标、承诺或机会需要复核时登记 [ReviewGoals](00-planning.md) 待办。无具体办理目标时沿原依据结束本次分诊。规划送来的近期选择沿用原依据进入以下步骤，不重复评估同版信号。对目标缺口派生的建议，按 ReviewGoals 在采纳、请批与立项提交时核实仍有效的来源，不能借换入口继续已停用的建议。
2. 业务派工或请批前按 SharedRecord 核实相关实体，比对原生标识、目标、范围、周期和完成标准。共享实体或时间不足以合并。归属未明不建事务，暂停可能重复的业务派工、请批与执行。立项前按 RecordContracts 限定活动范围。State 按事件和目的复用工单或意见。资料授权缺项按 DecideAuthority 请批。采信前按 ReviewScope 核对用途。
3. Ego 提交归属依据，State 按 RecordContracts 查重，同一具体办理目标共用事务及待办，关联各来源、意见和待决请求，按 Transition 核实生命周期与运行条件，不转移权限。已归档目标仅独立留证。独立交付或不同周期分别管理并标明依赖。无需独立跟进且无已有办理目标的信号仅留处置，按放弃规则清理。
4. 新办理目标经 Transition 初始化，可同时立项或放弃。首次投入前按 Prioritize 核对投入影响，沿用已验证且仍适用的安排。前提未满足时保留分诊、核实与待决责任，不启动依赖该前提的工作。值得办理时，Ego 提交立项决定，明确目标、范围、约束、授权、投入及整体完成标准，可引用有效约定。承担重要责任前按 CheckFulfillment 核实履行条件，登记缺口和处置，未获保障的步骤不得按已满足推进。列明适用的期限、投入上限、退出条件、现实结果与专项验收，按需准备替代路径，不推定期限。State 按 RecordContracts 核对决定权限、归属版本和以上依据，确认尚未放弃或归档后，将决定、版本与适用范围记入 Affair，按 Transition 同步重算。缺项不立项。简单直办时，Ego 确认办理并引用原输入、适用约定及拟用动作或委派作为依据。State 核实后将查重、立项和首次办理请求一并登记。无需另拟计划。输入本身不等于立项或执行许可，缺项仅补所缺。业务派工经 RunAssignment，直调经 ExecuteAction。消耗型达标即停止追加投入，复利型按已确认高标准核证。自主终止仅按 Transition 办理。
5. 新立项或成本、风险、期限变化时按 Prioritize 复核。已纳入本次取舍且没有新增影响的，仅关联办理进度。目标变更或取消时暂停冲突动作，核实在途效果，逐项复核下游目标和许可，不自动取消关联事务或撤销效果。无冲突且获准的工作继续。现实反馈按 Transition 核实，不能凭通知办结。
6. 新证据表明原归属需拆分或已有重复事务时暂停冲突工作，按 RecoverAffair 核清在途效果后重新核对归属。保留原记录与纠正依据，按目标关联证据，重核待决请求、授权和完成条件。重复事务按 Transition 终止，依据不足停派并请 User 裁决。

**放弃与撤出。** Ego 标明放弃范围、请求用途和相关委派。State 按 RecordContracts 核对归属及接管决定，仅对未立项目标一次登记放弃、按 DecideAuthority 撤出失效关联、按 RunAssignment 停用专属委派和绑定，并对已有事务按 Transition 核实生命周期与运行条件。信号无需占位事务。已立项的改按终止规则办理。

放弃后停止为该目标派工、发起动作或请批，对已撤出的用途，迟到答复和结果仅留证。保留共享请求的其他用途、硬阻塞和在途效果，继续必要的纠偏与核销。

## [decision] Prioritize · 目标与跨事务取舍

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.ATTENTION.BUDGET, CONTRACTS.ATTENTION.ONE_IDENTITY, CONTRACTS.ATTENTION.PRIORITIES, CONTRACTS.ATTENTION.CONDITIONAL_PLAN, CONTRACTS.ATTENTION.SIMULATION

**Rationale**: 资源有限时，选择一项工作也会改变其他事项的成本和风险。

1. **投入核对。** Ego 确认本次投入是否涉及有限资源、本人时间、目标取舍或已有安排的调整。均不涉及时直接沿用现行决定。已核实的整组投入内，State 按 RecordContracts 的取舍时效核验 [BudgetFit](09-rules.md)，通过时无需逐次重新比较。需核实新影响时，按 ScopeClosure 和 TrackQuery 取得相交需求及版本，含未排期需求。若无法证明没有新增影响，由 Ego 通过 PlanPortfolio 比较受影响的选项。已在比较中的方案直接进入下述取舍，不重复启动规划。

   **无新增影响的时效。** State 按 CheckPlan 对照维持现状与加入本次投入的结果。涉及时段时，核对未排期需求的必要连续时长、最迟开始时间和替代时段。即使总余量未变，必须提前决定、来不及核实或失去原有选择时也须重新取舍。以最早可能改变判断的时点为复核边界，不能只看本次工作自己的期限。试算不替未排期需求锁定时段。无法证明没有挤占时交 Ego 重新取舍。

   State 将判断与本次投入范围、用量、读集、核验时点及适用边界一并登记，无全局安排时随原办理依据保存。仍待投入且可确定下次边界时，按 TrackContinuation 登记到点复核。复用按 BudgetFit 核对实际条件和版本。到达边界、原试算因延迟失效或无法确定可复用区间时，按当前时点重新试算。已有预留按原引用核对，不能重复扣减或将本次拟用时段误作独立承诺。仅当场成立的判断不得留给稍后的启动使用。发现新增影响或无法核实时，停止依赖该判断的新增投入，登记复核待办。既有占用及在途效果按原规则处理。

2. 按 ReviewGoals 限定参与取舍的目标，按 ResolveRules 核对当次决定及适用偏好。依据 CheckPlan 结果比较各安排相对现状的收益、风险、机会窗口、挤占的本人时间及受影响的承诺。重要选择会失去时，说明最迟可变更的时点，比较提前取得信息、等待、保留替代路径和立即决定的代价。可争取的机会不自动成为硬约束。对长期未获投入的目标说明继续推迟的影响。保留原安排也须说明理由。排序不能挪用已有占用和恢复预留，或跳过冻结、审批与验收。
3. 仅将授权内可行的选择交回 PlanPortfolio 采纳，同步监听条件。涉及 User 保留决定、变更承诺或无法权衡的冲突时，维持原约定，暂停冲突动作，按 DecideAuthority 核对请求并由 GroupDecisions 合并呈现。各关联事务由 Transition 分别保留其余限制。User 决定生效后按最新事实和授权重新核对。

## [algorithm] Transition · 事务生命周期与六态摘要

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.ACTION_FOLLOWUP, CONTRACTS.CONTINUITY.STATUS, CONTRACTS.CONTINUITY.UNBLOCK, CONTRACTS.CONTINUITY.CLOSURE, CONTRACTS.ATTENTION.FILTER

**Rationale**: 同样处于停顿的事务，可能分别缺少批准、现实结果或纠偏。

```text
transition(事务引用, 当前生命周期, 触发事件, 有权决定者, 证据及各分支条件)
  → 生命周期与归档依据、独立运行条件、派生摘要及原因 | 保持原记录并返回未满足项
```

State 仅经本流程登记生命周期与归档结果。执行进度、待决请求、信息缺口、本人行动、现实等待、急停、局部限制和硬阻塞分别沿原依据和分支保留。条件变化不改写生命周期。各视角从同一读版本派生摘要。操作准入按生命周期、立项决定及覆盖该操作的全部条件核验。初始化、立项、条件解除与归档时同次按 TrackContinuation 核对后继，含尚未派工的事务。

**限制范围。** 证实冻结资产遭篡改、正式验收失败且已无可用重试，或命中已确认约定要求人工解除的事件时，登记硬阻塞的原因与起点。按 AffectedScope 停止对应目标、资产及其依赖分支，保留留证、获准监听、纠偏和终止。影响无法界定、覆盖全部或原约定要求整件停止时阻塞整件。范围查明后仅缩小隔离范围，原原因仍须分别解除。普通禁止、完整性待核、已完整拦截且原件完好的尝试和急停分别按原规则限制，不自动升级为硬阻塞。

专业问答产生异步等待时按 WakeAgents 记录受限步骤，不产生现实等待。其他等待由 Ego 在现有计划中标明受限步骤和依赖。独立工单可继续，依赖受限结果的动作、交接和办结须等待。范围不明先停相关步骤，核实后重算。所有必要分支满足约定才可整体完成。

**人工解除。** 每项阻塞分别核对以下条件。

1. Ego 提供针对该项阻塞的 User 接管决定或经核实的人工纠偏记录。State 核对处置人、处置内容与本次阻塞的对应关系。人工纠偏只证明已实施的处置，要求本人决定或新增授权时仍核对经 Takeover 生效的对应决定。仅进入接管、无关决定或以往的处置记录均不满足条件。
2. Ego 提供阻塞原因已消除的复核依据。自动复核结果只能证明当前情况，不能替代人工处置。冻结违规按 ProtectAsset 核实，失败阻塞按 RetryLimit 的新增授权条件核实，成果是否达标另由验收裁定。
3. State 仅解除上述条件均满足的阻塞项。按剩余原因重算范围，保留未解除的阻塞和其他限制。

**现实结果。** Ego 按有效约定指明等待对象、本次尝试、预期结果和匹配条件，State 登记版本。按当前步骤分别核实计划依赖、本人待办和现实等待。

- 未来须本人参与时，先在计划中保留依赖及预计投入。准备、验收尚未完成或尚未到可办理时段时，按 TrackContinuation 登记接续。仅有未来步骤、预告、接手控制或内部工单均不触发现实等待。
- RequestTakeover 按当前可处理的请求生成本人待办。可裁决的决定按下表处理。补充信息仅在该信息本身是约定等待的现实结果时登记现实等待。
- 已立项事务中，本人办理安排已生效、必要前提均满足、当前已到可办理时段且确实在等本次办理结果时，才据该安排登记现实等待。未曾安排但已实际办理的，按凭据核对当前仍需等待的约定结果，不补登记已经结束的等待。
- 安排生效、到点、前提变化、延期、撤出和结果核实时，在同一提交中重核对应等待及接续。未开始且已不可办的步骤退出当前等待。已有在途或可能发生的效果仍按 ManageEffect 保留占用及查证责任。对仍待约定结果的尝试继续等待，内部查证本身不触发此状态。

1. Ego 核实 User_Takeover 中的现实反馈或外部原生权威凭据，逐项说明对应尝试、实际结果及是否已有定论。外部凭据保留 System_Feedback 身份，不触发反省。即使本人事先未接管，也按实际来源和可核实的办理者记入原进度，不推定此前有请求、接管或批准。
2. State 核对来源、凭据、条件版本与匹配结论。成功、明确失败、拒绝或取消均可结束对应尝试的等待。仅有提交回执、接管、批准、交回、转述或无关反馈均不足为据。未知或矛盾时保留待核条件，必要时转请 User。重复凭据不重复推进。
3. 仅清除已查明的等待项，同次登记已实际开始的后续等待并按剩余条件重算。在途或效果不明的动作仍按 RecoverAffair 核实，不得重复发起。Ego 依 CloseAffair 另核整体目标。目标未达成时在授权内另选路径，必要时交 DecideAuthority 或按终止规则处理。

**生命周期。** Triage 确认新目标后初始化为待立项。核实归属、权限与当前版本后，立项转活动，允许同次初始化并立项。重核准入不撤销既有立项。未立项且放弃决定有效时，撤出失效用途，尚有硬阻塞或待本人裁决时先保留决定，条件消除后再归档为放弃。活动事务仅在无未解除的硬阻塞、有效待决定或约定现实等待且 CloseAffair 的整体核验通过时归档为完成。终止优先于其他未结条件。归档只读，违规另行告警。

**运行条件与摘要。** 先排除已撤出的用途，仅纳入本事务当前可由本人裁决的请求。缺权限、等待本人补充或行动不构成待决定。优先级只用于看板，取首个满足项，展示受限范围和其余并存条件。未获批准或明确被否决的路径不得据摘要恢复。

| 当前依据 | 摘要 |
|---|---|
| 已归档 | ARCHIVED，注明完成、放弃或终止 |
| 有未解除的硬阻塞 | BLOCKED，注明局部或整体 |
| 有可裁决的有效请求，含分诊 | AWAITING_USER 待决定 |
| 活动且等待约定的现实结果 | AWAITING_PHYSICAL 待现实反馈 |
| 待立项 | PENDING_FILTER 待过滤 |
| 其余活动事务 | IN_PROGRESS 推进中 |

**旧六态接入。** 保留旧状态及变更历史。归档沿用原结果，其余按立项记录与原决定还原生命周期，按请求、等待、在途效果和阻塞依据分别还原条件。不能从 BLOCKED 或 AWAITING_USER 推定已立项。缺证或矛盾时限制依赖操作并补核，不能靠旧摘要解除限制或重开事务。重复接入沿用原引用。

**终止规则。** User 可经 Takeover 明确终止任一非终态事务，由 Ego 提交其决定。对已立项事务，Ego 也可提交预先确认的客观退出条件、匹配凭据及仍有效的自主终止授权，由 State 按当前版本一并核实。终止不解除硬阻塞、不放行后续动作、不撤销外部效果。保留在途动作、告警和未决记录。无关反馈、缺证或未经许可的转换不得推进事务。调整规划、暂停投入或关闭长期目标均不能自行改变事务生命周期。

**留证与归档。** 记录生命周期、原因、证据引用和未决条件。放弃和终止均须保留原因、实际进展和已发生的效果，向 User 可见，不计入完成。

归档生效时，State 同步禁止依赖该事务的新派工和业务动作发起，按 RunAssignment 停用相关委派和绑定，按 RequestTakeover 撤出失效的本人待办及提醒用途，决定项由 DecideAuthority 同步撤出原请批用途。尚待核实的本人办理和未结效果保留独立接续。业务效果、动作、重试和资源分别按 ManageEffect、ExecuteAction、RetryLimit 和 AllocateResource 核销，归档本身不能证明执行已停止或效果已结清。

Ego 逐项列明未达目标和未结义务，保留 Watch 和 RecoverAffair 跟踪依据。对有关联的目标和承诺，State 在归档提交中保留结果与实际投入引用，按 TrackContinuation 移交复核责任。Ego 按 ReviewGoals 逐项判断贡献，归档不自动结清目标或其他承诺。后续凭据独立关联，另需履行或纠正的工作经 Triage 关联新目标并单独核权，不重开原事务。

## [workflow] CloseAffair · 核验整体结果

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.CONTINUITY.CLOSURE, CONTRACTS.ATTENTION.QUALITY, CONTRACTS.CONTINUITY.EXIT_CRITERIA

**Rationale**: 工单完成或动作成功只说明局部工作有了结果。

**Steps**

1. 按当前有效的整体完成标准逐项核对产物、验收结论、未决变更和必要的现实结果。完成归档时，State 按 RecordContracts 核实业务准入，按 TrackQuery、MaintainBundle 和 ReviewGate 重核适用的集合依据、证据与成果，无阶段事务同样适用。若采用阶段，只有已过门禁的里程碑可作为完成依据。
2. 缺少证据时说明缺口，继续办理或依 Transition 等待。提交动作的回执不能代替其后应发生的现实结果。
3. 全部满足时由 Ego 给出完成结论，State 经 Transition 保留依据并只读归档。终止与放弃按 Transition 分别归档。归档本身不触发偏好写入。伴随的 User 接管输入交 AttributeInput，Ego 对具名 Bot 的验收反馈交 DomainReflection，二者分别保留来源。

**无法继续时的处理。** 到期、额度耗尽或目标不可达时，Ego 停止超出约定的投入，核实实际结果和剩余可行路径。证据不足时保留相应待核条件。不得降低完成标准。满足终止规则时交 Transition，否则在授权内调整，需改变目标、增加投入或决定去留时交 DecideAuthority。
