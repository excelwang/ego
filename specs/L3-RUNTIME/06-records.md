---
version: 1.23.0
---

# L3 · 逻辑对象与授权凭据

各流程所需信息可共用存储、按引用关联或从留存依据重建。State 须能直接核验身份、范围、状态、额度、版本与放行条件。

按职责触发记录。信号可只记 EventLog，委派才需 Job，分阶段才需 Stage，跨阶段才需 HandoffPacket。ReviewPlan、Bundle 和 RetryAttempt 分别用于成果验收、多项证据和重试，可嵌入计划或清单。未触发的职责无需占位、启动流程或增派人员。缺失记录不能豁免已触发的保护。

## [interface] RecordContracts · 逻辑对象与引用

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.ATTENTION.QUIET_PROGRESS, CONTRACTS.ASSURANCE.SIMPLICITY, CONTRACTS.AUTHORITY.COMPOSITION, CONTRACTS.CONTINUITY.MONITOR, CONTRACTS.CONTINUITY.JOB_EXECUTION, CONTRACTS.CONTROL.TAKEOVER, CONTRACTS.AUTHORITY.PRIVACY, CONTRACTS.CONTINUITY.CONTEXT, CONTRACTS.CONTINUITY.FACTS, CONTRACTS.CONTINUITY.BUNDLE, CONTRACTS.CONTINUITY.PROMOTION, CONTRACTS.CONTINUITY.SHAPE, CONTRACTS.CONTINUITY.UNBLOCK, CONTRACTS.CONTROL.EVIDENCE, CONTRACTS.ASSURANCE.HANDOFF, CONTRACTS.ASSURANCE.CHANGE, CONTRACTS.ASSURANCE.PROPOSE_CHANGE, CONTRACTS.ASSURANCE.LOCK, CONTRACTS.PREFERENCE_AUTHORITY.TRANSFER, CONTRACTS.PREFERENCE_AUTHORITY.EVIDENCE_ONLY, CONTRACTS.CONTINUITY.FACT_OWNER, CONTRACTS.CONTINUITY.FACT_REFERENCE, CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.PREFERENCE_AUTHORITY.APPROVAL, CONTRACTS.PREFERENCE_AUTHORITY.PENDING, CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS, CONTRACTS.CONTINUITY.GOAL, CONTRACTS.CONTINUITY.STATUS, CONTRACTS.PREFERENCE_AUTHORITY.REVIEW_SCOPE, CONTRACTS.CONTINUITY.SUCCESSION, CONTRACTS.ATTENTION.USER_EFFORT, CONTRACTS.ASSURANCE.REVIEW_REQUIRED, CONTRACTS.CONTINUITY.TIMELINESS, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.ASSURANCE.FAILURE_LIMIT, CONTRACTS.CONTINUITY.EXIT_CRITERIA, CONTRACTS.CONTINUITY.RECURRING, CONTRACTS.CONTINUITY.RESOURCE, CONTRACTS.CONTINUITY.IMPACT, CONTRACTS.CONTINUITY.REPORT, CONTRACTS.CONTINUITY.ROLE_SCOPE, CONTRACTS.CONTINUITY.FITNESS, CONTRACTS.AUTHORITY.EXPIRY, CONTRACTS.REFLECTION.PRECEDENCE, CONTRACTS.CONTINUITY.JOB_EXECUTION

**Rationale**: 在不指定数据库和传输协议的前提下，为身份、版本、依据和写入方提供一致的核验条件。

```text
read(请求身份, 用途, 对象引用, 可选版本) → 获准视角 | 拒绝(原因)
query(请求身份, 用途, 查找条件) → 获准范围内的引用 | 拒绝(原因)
append(可信来源, 原事件或凭据引用, 内容) → 新增或已有记录引用 | 拒绝(原因)
commit(有权提交者, 目标引用, 原版本或新建标记, 内容, 操作依据)
  → 确认后的引用与版本 | 拒绝(缺项、越权、冲突、冻结或引用失效)
```

State 从可信入口取得身份与绑定。查询和读取使用同一视角，追加保留原证据，进度与原文分存。决定或成果生效前按 Takeover 重核。所有提交均核对权限、依赖版本及对象主责流程的专有条件，通用操作不能绕过写入边界。

**无事务活动。** 分诊引用原信号，设岗、职责变更及偏好提案审查引用相应提案，档案维护引用 Ego_Feedback、待处理提案或有效交替关系，事实维护引用 Fact、归属版本和待核差异或新依据，监听引用委托或 Watch。请批、查阅、恢复均沿用原始依据及版本，无需另造信号、提案或事务。依据仅标明来源，不授予权限。动作依据及本地 Ego 常设权限的适用条件见 ActionGrant。State 按实际操作核验身份、权限、版本、冻结及资源限制，保留处置依据。冻结违规按 ProtectAsset 拒绝并告警。仅对关联事务按 Transition 重算，仅其正式验收目标适用 RetryLimit。

**条件提交与查重。** 适用于 ExecuteAction 的动作请求、ObserveSignal 的期次与监听动作、Triage 的目标、RunAssignment 的工作、PromoteRole 的职责归属、DecideAuthority 的约束、效果与待决请求，以及 AllocateResource、RetryLimit 的预留。匹配范围和复用结果由各流程定义。

1. 需要判断时，State 按实际影响范围提供带版本的候选集合，空集也有版本，不按拟用编号缩小范围。Ego 提交判断及依据。相关记录变化与集合版本同步更新。
2. State 在一次操作内核对当前权限、适用的集合和依赖版本、专有条件，查找并复用匹配记录或登记新记录。版本冲突不写入，退回重读，涉及语义的由 Ego 重判。多项预留须全部成立才登记。
3. 同一请求参数不符时拒绝，一致时仅返回当前有权查看的状态或结果，不重复生效。换请求仍按业务范围查重。复用不恢复已关闭的请求、失效权限或已消费的许可。

| 对象 | 最小逻辑信息（含专有流程要求的依据，可引用） | 写入边界与主责流程 |
|---|---|---|
| Affair 事务 | 标识、目标对象与范围、周期、来源与归属依据、依赖、意图、投入标准、授权等级、约束、完成标准、决定及否决理由、状态、待决条件、归档结果及未结义务，适用时含阶段、期限、投入上限、现实结果、专项验收、退出条件与授权 | Ego 或接管中的 User 决定，Triage 确认归属，State 仅经 Transition 写主状态 |
| Stage 阶段 | 标识、事务、责任方、上层约定与决定引用、阶段目标与标准、冻结版本、证据清单及交接引用 | Ego 按 AssignWork 编排，Bot 可领衔，按 Handoff 交接 |
| Watch 监听 | 来源、对象、条件、期限、起算依据与时限版本、处置用时、无响应及告警条件、覆盖与依赖、渠道与字段、来源与发现时间、报告凭据、时效、中断、最近核实时间、缺口及补查依据，适用时含主动查询约定、授权依据与触发引用、事务或信号、长期委托、User 决定、启停、例外、新旧期次对应关系、各期结果及告警引用 | Ego 定范围，Daemon 按 ObserveSignal、WatchTiming 提交，State 登记 |
| RoleRegistration 具名角色登记 | 身份、职责、档案、版本、有效期间、提案及裁决、变更依据、归属审查依据与职责候选集合版本、候任关系、交替与替代撤出依据、接收确认及迁移集合版本 | State 按 PromoteRole 唯一登记 |
| Job 工单 | 标识、信号或事务与可选阶段或维护依据、工作归属与集合版本、职责、轮次、重试或接替依据、身份、能力及独立性、委派版本、允许与实际位置、用途、权限、视角、隔离、执行绑定、启停、进度、成果及反馈 | State 按 RunAssignment 登记 |
| Entity 实体 | 统一标识、类型、原生权威、版本与内容哈希、冻结依据、生命周期，适用时含容量来源、单位、时段、承诺、预留、占用、消耗与释放凭据 | State 登记，按 ProtectAsset、AllocateResource 核验。哈希相同不足以认定同一实体 |
| Fact 事实 | 对象、属性、来源、维护者及归属版本、交替依据、适用期间、版本、核实依据、差异与受影响引用 | 指定维护者按 ReconcileFact 提交，个人事实仅 Ego 可写 |
| ConfidentialMaterial 机要资料 | 工单或直调动作、身份、位置、原件、脱敏件、受限映射、专业成果及还原件的 Entity 引用、版本关系、核验依据和接收范围 | State 按 RedactMaterials 或 RestoreFields 关联实际 Tool 凭据或获准执行者的提交，分别核验访问权限 |
| ActionRecord 动作记录 | 动作引用及 ActionGrant 所列动作依据（含适用的常设授权上下文引用），目标、效果与归属、对象版本、候选集合版本、约束及逐项判断、授权与许可、预留、限制与发起顺序、消费与释放、实体占用及轮次、实际结果、凭据与未决部分 | State 按 ExecuteAction、RecoverAffair 登记。线下办理保留真实办理人与凭据，不生成 Tool 执行或消费令牌 |
| EventLog 原始事件 | 标识、时间、真实来源、目标、内容、提交身份、原报告与回执、进度及处置引用 | State 按 RecordEvent 追加，原文可用受限引用 |
| ChangeRequest 变更 | 标识、发起者、目标与基准版本、差异、理由、影响范围、状态、确认权属、裁决者及依据 | 按 RequestChange 分别留存提案与审批 |
| PreferenceProposal 偏好提案 | 条目、归属、操作、依据、范围、基准与差异、迁移双方、归属审查及复核版本、逐项决定与效力 | 维护者按 PreferenceWrite 提交，User 裁决，迁移按 TransferPreference |
| EgoGlobalTruth 全局偏好 | 用户画像偏好、元治理原则、版本及审计依据 | 仅 Ego 按 PreferenceWrite 写入 |
| BotPlaybook 领域档案 | Bot、领域、手艺偏好、外部惯例及制度来源、版本与审计依据 | 仅对应 Bot 按 PreferenceWrite 写入 |
| UserEffortRecord 用户投入 | 期间、范围、请求与决定、重复分类、用时证据、可比基准、打扰凭据、缺口及结果 | Ego 提交判断，State 按 UserEffort 核算 |
| ReviewPlan 验收安排 | 事务、目标、轮次、分项、成果与标准版本、用途、风险、选择依据、最低要求与方式、逐项检查版本与凭据、缺口和汇总结论 | Ego 按 ReviewScope 安排，State 按 ReviewGate 裁定 |
| RetryAttempt 重试 | 事务、目标、轮次、失败依据、授权范围与周期、上限、请求、预留、启动、释放、中断、接续、关闭原因、结清及复验依据 | State 按 RetryLimit 登记与结算 |
| Bundle 证据包 | 标识、事务或阶段、要求版本、逐项证据、适用性、必需与独立要求、冲突、放行依赖、期限、补证责任、核验依据和齐备结论 | Ego 确认清单，State 按 MaintainBundle 核验 |
| HandoffPacket 交接封包 | 阶段及锁定版本、成果、验收凭据、适用前提与已排除做法、禁传范围 | Ego 按 Handoff 组织，State 核验并按 ProjectView 裁剪 |

- 尚未产生的结果、裁决或凭据可待定，依赖它们的操作须等待。无阶段可省略阶段引用。
- 事务按 Prioritize 保留跨事务排序依据与推迟影响。正式验收按 RetryLimit 关联目标、连续失败及核销依据。
- 阻塞逐项记录原因、触发事件、剩余限制、人工处置、消除依据和适用的新增授权。
- User_Takeover 关联接管范围、真实 User 与指挥身份 Ego，按 Takeover 保留各次输入顺序、判读进度、影响与处置。事实、决定和归因分别引用原输入。
- 偏好保留稳定引用、唯一归属、适用范围、版本及效力，审计关联来源、反省、写入者、前后版本与用户决定。旧引用可查历史，当前使用按 ResolveRules 核验。审阅和维护可按权限查阅非生效项。效力变化与 AssessImpact 标记同步。
- State 核实身份及位置。本地 Ego 直接读取和后续引用均享有全部用户信息的常设权限，无需工单或逐项审批。Bot、Worker 解析任何引用均经 ProjectView，候任访问须持续满足 RunAssignment 的绑定及交替范围。可读不改变冻结及写入边界。
- 事件去重按 RecordEvent 处理。实体的一次性状态变更跨事务互斥。待决请求保留稳定引用、原始依据及适用的关联事务、对象、范围、版本、适用条件、期限及撤出依据。实际依赖保留来源与使用方版本、适用时点、影响范围及复核依据。

## [algorithm] AllocateResource · 有限资源分配与核销

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.RESOURCE, CONTRACTS.CONTINUITY.RECOVERY

**Rationale**: 动作完成后，预约可能仍占用时段，已花费的额度也不会自行恢复。

```text
allocate(资源与版本、目标、时段、数量、用途、请求引用、核对或预留)
  → 可用量与依据 | 预留凭据 | 拒绝及缺口
```

1. 根据 Entity、目标、所需时段、数量、用途和请求引用核对容量版本、计量单位与外部凭据。独占资源的容量按 1 计算。已确认的并发名额、计算时间和模型费用按约定范围跨工单合计。启动与追加用量前核对剩余额度，按可控制的用量预留，达到上限前停止新增消耗。无法保证不超限时拒绝启动或追加。无法确定必要容量或占用时返回缺口，不推定可用。
2. 对每个重叠时段或适用额度周期，从总容量扣除尚有效的承诺、预留、占用和累计消耗。同一份承诺在不同阶段或内外来源只扣一次。以权威剩余额度为基准时仅扣尚未反映的部分。
3. 只核对时不占用资源。State 按 RecordContracts 对所需资源一并查重和预留，容量不足交 Prioritize。与动作相关时并入 ExecuteAction。内部预留不能证明外部预订成功。
4. 据实际凭据将预留转为占用或消耗。确认未发起且无法再发起、实际结束或取消后仅释放相应未用部分。已消耗额度仅据核实的退款或更正调整。未决部分保留，交 RecoverAffair。重复凭据不重复核销。
5. 外部变动导致容量不足时保留真实承诺，停止新增冲突分配，交 Ego 复核影响并按 Prioritize 重新安排。取消或调整已有承诺须另核授权。

## [interface] ActionGrant · 授权令牌与动作凭据

Implements: [Component: COMPONENTS.Infrastructure.State]
Implements: [Component: COMPONENTS.Infrastructure.Tool]

> Covers L1: CONTRACTS.CONTINUITY.MONITOR, CONTRACTS.CONTINUITY.TIMELINESS, CONTRACTS.AUTHORITY.LIMITS, CONTRACTS.AUTHORITY.RESERVED, CONTRACTS.AUTHORITY.STOP, CONTRACTS.AUTHORITY.PRIVACY, CONTRACTS.AUTHORITY.ACTION_INPUT, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.AUTHORITY.COMPOSITION, CONTRACTS.AUTHORITY.DISPATCH

**Rationale**: 把一次获准的动作限定到实际对象和用途，使授权范围可以复核。

```text
check(令牌引用, 动作引用, 实际发起者, 对象与版本, 参数范围, 用途, 实际接收者, 处理位置)
  → 匹配的有效授权 | 拒绝(缺失、范围不符、失效、撤销或复用)
```

- State 按 DecideAuthority 的统一结论绑定授权主体与依据、身份、动作依据（事务、信号、获准的维护工单、监听动作所据的 Watch 或下述本地 Ego 常设授权上下文）、动作、对象版本、用途、参数、接收者、位置、有效与禁止条件。签发和每次使用时核对约束集合版本、逐项依据及撤销状态。适用依据变化时停用旧结论，按 DecideAuthority 重判。预留与消费按 ExecuteAction 登记。
- check 仅供内部核验。执行身份与位置来自可信宿主，有工单时须与 RunAssignment 的当前绑定一致。Tool 从实际调用身份及 State 中本次动作与许可的记录取得核验依据，对照实际参数、接收者及处理位置逐项核实，不信任发起者自行声称已获批。核验只读取必要字段，不能展开事务背景。外部只接收 ExecuteAction 允许的动作参数。
- **纯本地读取与计算。** 仅当操作限于本地读取或计算，无业务写入、共享、外发、计费或一次性许可消耗时，允许用可撤销的受控上下文引用表示等效令牌，并按 ExecuteAction 简化记账。仅经核实的本地 Ego 可单独以常设授权上下文为动作依据，无需另建事务、信号、工单或 Watch。其他调用者仍须原有动作依据和适用的执行绑定。逐次核实身份、实际位置、动作、参数、范围与当前限制，仅复用授权依据。条件不符或不明时拒绝使用此路径，须另按普通动作核权。
- Watch 可独立支持 ObserveSignal 的主动查询和 WatchTiming 的基础告警。State 核验 Daemon 身份、Watch 及预授权版本、实际触发和对应效果引用，仅对匹配约定的本次动作签发单次令牌。查询与告警不能互用许可，渠道或接收者变化须另核授权。缺证停发并留证。
- 核验失败、许可消费和在途状态按 ExecuteAction 处理。许可变化不清除未决效果。主记录只保留授权引用，不向其他执行者散发可复用的令牌。
