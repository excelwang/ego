---
version: 1.17.0
---

# L3 · 逻辑对象与授权凭据

下表列出各流程实际使用的逻辑信息。实现可采用等价表示并共用存储，身份、范围、状态、额度、版本与放行条件须能由 State 直接核验。

仅为已触发的职责记录所需信息。信号可先记 EventLog，发起委派才需 Job，分阶段时才需 Stage，跨阶段交付才需 HandoffPacket。成果验收、多项证据和重试分别触发 ReviewPlan、Bundle 和 RetryAttempt，可嵌入已有计划或清单。监听、机要处理、设岗、偏好变更及用户投入核算按各自流程留证。未触发时无需占位，已触发时不得以记录缺失免除保护或放行条件。

## [interface] RecordContracts · 逻辑对象与引用

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.ASSURANCE.SIMPLICITY, CONTRACTS.CONTINUITY.MONITOR, CONTRACTS.CONTINUITY.JOB_EXECUTION, CONTRACTS.CONTROL.TAKEOVER, CONTRACTS.AUTHORITY.PRIVACY, CONTRACTS.CONTINUITY.CONTEXT, CONTRACTS.CONTINUITY.FACTS, CONTRACTS.CONTINUITY.BUNDLE, CONTRACTS.CONTINUITY.PROMOTION, CONTRACTS.CONTINUITY.SHAPE, CONTRACTS.CONTINUITY.UNBLOCK, CONTRACTS.CONTROL.EVIDENCE, CONTRACTS.ASSURANCE.HANDOFF, CONTRACTS.ASSURANCE.CHANGE, CONTRACTS.ASSURANCE.PROPOSE_CHANGE, CONTRACTS.ASSURANCE.LOCK, CONTRACTS.PREFERENCE_AUTHORITY.TRANSFER, CONTRACTS.PREFERENCE_AUTHORITY.EVIDENCE_ONLY, CONTRACTS.CONTINUITY.FACT_OWNER, CONTRACTS.CONTINUITY.FACT_REFERENCE, CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.PREFERENCE_AUTHORITY.APPROVAL, CONTRACTS.PREFERENCE_AUTHORITY.PENDING, CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS, CONTRACTS.CONTINUITY.GOAL, CONTRACTS.CONTINUITY.STATUS, CONTRACTS.PREFERENCE_AUTHORITY.REVIEW_SCOPE, CONTRACTS.CONTINUITY.SUCCESSION, CONTRACTS.ATTENTION.USER_EFFORT, CONTRACTS.ASSURANCE.REVIEW_REQUIRED, CONTRACTS.CONTINUITY.TIMELINESS, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.ASSURANCE.FAILURE_LIMIT, CONTRACTS.CONTINUITY.EXIT_CRITERIA, CONTRACTS.CONTINUITY.RECURRING, CONTRACTS.CONTINUITY.RESOURCE, CONTRACTS.CONTINUITY.IMPACT, CONTRACTS.CONTINUITY.REPORT, CONTRACTS.CONTINUITY.ROLE_SCOPE, CONTRACTS.CONTINUITY.FITNESS, CONTRACTS.AUTHORITY.EXPIRY, CONTRACTS.REFLECTION.PRECEDENCE

**Rationale**: 在不指定数据库和传输协议的前提下，为身份、版本、依据和写入方提供一致的核验条件。

```text
read(请求身份, 用途, 对象引用, 可选版本) → 获准视角 | 拒绝(原因)
query(请求身份, 用途, 查找条件) → 获准范围内的引用 | 拒绝(原因)
append(可信来源, 原事件或凭据引用, 内容) → 新增或已有记录引用 | 拒绝(原因)
commit(有权提交者, 目标引用, 原版本或新建标记, 内容, 操作依据)
  → 确认后的引用与版本 | 拒绝(缺项、越权、冲突、冻结或引用失效)
```

State 从可信入口取得身份与工单绑定。查询和读取遵循同一视角，追加保留原始证据，处理进度与原文分开保存。SharedRecord 等接口可复用上述操作。提交时一并核验当前权限、依赖版本及相应专有规则，包括 Transition、ProtectAsset、RequestChange、PreferenceWrite、ResolveRules、MaintainBundle 和 ReviewGate。通用操作不得绕过对象的写入边界。

**条件提交与查重。** Triage 的目标、RunAssignment 的工作、DecideAuthority 的效果和待决请求、AllocateResource 与 RetryLimit 的预留共用以下规则。各流程定义各自的匹配范围、有效条件和复用结果。

1. 需要语义判断时，State 按实际影响范围提供候选集合及版本，空集也有版本，不以拟用编号缩小范围。Ego 提交复用或新建的判断及依据。相关记录变化与集合版本同步更新。
2. State 在一次操作内核对当前权限、适用的集合和依赖版本、专有条件，查找并复用匹配记录或登记新记录。版本冲突不写入，退回重读，涉及语义的由 Ego 重判。多项预留须全部成立才登记。
3. 同一请求参数不符时拒绝，一致时仅返回当前有权查看的状态或结果，不重复生效。换请求仍按业务范围查重。复用不恢复已关闭的请求、失效权限或已消费的许可。

| 对象 | 必备逻辑信息 | 写入边界 |
|---|---|---|
| Affair 事务 | affair_id、目标引用、目标对象与范围、周期、来源事件、依赖事务、归属判断依据与版本、tier、delegation_level、status、context_spine、stage_refs[]、当前待决条件、期限与投入上限、退出条件与授权依据、归档时的结果与理由、未结义务引用 | Ego 或接管中的 User 决定，State 仅按 Transition 写入主状态。管理记录含意图、约束、整体完成标准、关键决定和否决理由 |
| Stage 阶段 | stage_id、affair_id、owner_role、继承的事务意图与约束及相关决策引用、阶段目标、stage_dod、locked_spec_refs[]、bundle_checklist[]、handoff_packet | Ego 编排，Bot 可领衔。按引用继承事务依据，不另存可写副本。清单引用 Bundle，交接前封包可为空，跨阶段放行前不得为空 |
| Watch 监听 | 获准来源与对象、条件、期限、关联事务或新信号、发现与上报时限、中断容忍时长、起算依据和版本、适用的无响应判据、告警条件、覆盖故障、必要依赖与已告知的缺口、获准渠道和字段、处置所需时间、来源与首次发现时间、报告凭据、中断区间、时效结论、最近核实时间、覆盖缺口与补查依据、适用时的长期委托与 User 决定引用、触发与例外、启停范围、各期目标及结果引用 | Ego 指定范围，Daemon 提交监听结果，State 记录连续性和去重依据 |
| RoleRegistration 具名角色登记 | bot_id、长期职责范围、档案引用、登记版本、职责增减及生效依据、设岗提案、理由及 User 裁决事件引用、有效期间、候任关系及范围、交替依据（含适用的替代撤出决定）、接收确认和迁移集合版本 | State 按 PromoteRole 唯一登记，交替时与 TransferPreference 同步切换。提案与裁决按 RecordEvent 留证 |
| Job 工单 | job_id、业务工作引用及归属依据、候选集合版本、职责与获派范围、轮次及适用的重试或接替依据、按用途关联原信号、affair_id 或维护依据及操作、stage_id、executor_type、获派身份、专业职责及适用版本、能力与独立性核验依据、允许与实际处理位置、资料用途与授权引用、view_projection、isolation_mask、output_artifact_refs[]、feedback、委派版本、执行引用与绑定、进度及启停凭据 | State 按 RunAssignment 登记。业务必关联事务，无阶段可省略阶段引用。分诊沿用原信号，独立维护绑定维护依据 |
| Entity 实体 | entity_id、entity_type、source_of_truth、content_hash、is_locked、lifecycle_status、版本、适用时的容量及来源、计量单位、时段、承诺、预留、占用、消耗与释放依据 | State 统一登记，外部事实保留原生权威。哈希标识内容版本，不能单凭哈希判断两个引用指向同一实体。冻结时必须有可复核哈希与确认者 |
| Fact 事实 | 对象与属性、来源、唯一内部维护者、归属版本与交替依据、适用期间、版本、核实依据、未决差异、受影响引用 | 仅指定维护者提交核实结果。个人事实只接受 Ego 写入。按适用时点解析，来源冲突交 ReconcileFact |
| ConfidentialMaterial 机要资料 | 任务、获派身份、处理位置、原件及版本、脱敏件、受限对应关系、专业成果、还原件、各版本的核验依据及接收范围 | 获准的本地 Bot 或 Worker 提交受限原件、脱敏件或还原件的引用。专业成果按实际执行身份和版本关联。State 按各自权限独立解析，原文和对应关系不随脱敏件传播 |
| ActionRecord 动作记录 | 动作引用、关联事务、信号或维护工单、目标和预期效果、适用的业务效果引用、归属依据及候选集合版本、对象版本、适用约束版本及逐项决定引用、授权结论、许可引用、预留归属、限制变更与越界先后依据、消费与释放依据、关联实体占用与业务轮次引用（如适用）、发起状态、结果、外部凭据与未决部分 | State 按 ExecuteAction 与 RecoverAffair 登记。User 线下办理时保留实际办理人和现实凭据，不生成 Tool 执行记录或消费令牌 |
| EventLog 原始事件 | event_id、timestamp、origin、target_ref、payload、适用时的提交身份、原报告与回执引用、关联处理进度及处置引用 | State 按 RecordEvent 追加，保留真实来源，原始内容可用受限引用表示 |
| ChangeRequest 变更 | cr_id、真实发起者、target_entity_ref、基准版本、proposed_diff、rationale、impact_scope、status、确认权属、裁决者与裁决依据 | 待审、批准、驳回可追溯。发起与审批分别留证，批准后只允许按核定范围更新 |
| PreferenceProposal 偏好提案 | 条目、操作、维护者、依据、范围、基准及前后差异、迁移双方、归属审查结论、相关版本与复核所依据的生效记录、逐条决定引用与生效状态 | 维护者按 PreferenceWrite 提交，User 按 PreferenceReview 裁决。迁移按 TransferPreference 办理 |
| EgoGlobalTruth 全局偏好 | user_profile_prefs、meta_governance_principles、version、audit_trail[] | 仅 Ego 依据 User 接管输入反省，经逐条批准后写入 |
| BotPlaybook 领域档案 | bot_id、domain_scope、craft_prefs、domain_external_rules、version、audit_trail[] | 仅相应 Bot 依据发给它的 Ego 反馈反省，经逐条批准后写入。制度保留来源引用 |
| UserEffortRecord 用户投入 | 期间、事务范围、介入请求及关联决定、重复分类、实际用时证据、基准和可比依据、主动打扰的发出凭据、缺口与核算结果 | Ego 提交分类与可比依据，State 按 UserEffort 统一核算 |
| ReviewPlan 验收安排 | 事务、验收目标、轮次、分项范围与汇总结论、成果与标准版本、用途、风险、ReviewScope 判断依据、最低要求、验收方式及理由、各项标准对应的检查及版本、动作引用与结果，或自检与复核、独立验收凭据 | Ego 按 ReviewScope 选定安排，State 按 ReviewGate 核验 |
| RetryAttempt 重试 | 事务、目标、轮次、失败结论引用、请求引用、上限与授权、预留、启动或释放依据、中断核实、接续或结清依据、适用的复验结论 | State 按 RetryLimit 登记、结算与查重 |
| Bundle 证据包 | 唯一引用、所属事务或阶段、要求版本、逐项证据引用、适用性、必需条件、独立证据要求、阻断性冲突、依赖该包的放行条件、期限、补充证据的责任方、核验结果及依据、当前齐备结论 | Ego 确认清单，State 归集证据引用并按版本保留核验结果 |
| HandoffPacket 交接封包 | 阶段与锁定版本、Artifact Refs、Gate Verification Proof、Boundary & Negative Knowledge、Isolation Mask | 四部分均须明确。State 对照 Handoff 校验，禁传范围用于裁剪，不能直接透传给评审者 |

- 首次创建时，尚未产生的结果、裁决与凭据可处于待定状态。进入依赖它们的动作或门禁前必须补齐，不能把待定视作通过。无分阶段事务允许阶段引用为空。
- 事务的投入标准区分满意解与高标准，授权等级取 DecideAuthority 的四档，状态与归档原因由 Transition 限定。按事务及验收目标保存适用的重试上限和连续失败依据，省略阶段不免除重试限制。跨事务排序保留关联事项、理由和推迟影响。
- 事务逐项保留阻塞原因、触发事件与剩余限制。解除时关联本次人工处置记录、原因消除的复核证据和适用的新增授权。处置记录不能由自动复核结果代替。
- User_Takeover 事件关联同一次接管及其范围（全局、事务、阶段或工单），保留真实发起者 User 与指挥身份 Ego。按 Takeover 留存每次输入的受理顺序、判读进度、影响范围及处置依据。全局接管可先关联新信号，无需事务引用。事实、决定及归因结论分别引用对应的原始输入，不修改原始事件，不作为已生效的偏好。
- 同一偏好有稳定引用、唯一归属、适用范围和有效版本。审计记录保留来源事件、反省依据、写入者、变更前后版本、用户决定及生效状态。迁移时旧引用仍可查历史，当前使用按新归属授权。State 提供规则时按 PENDING 核验效力，采纳决定时按 ResolveRules 复核并记录冲突与选择依据。审阅和维护可按权限查阅非生效项。效力变化与 AssessImpact 的引用标记同时生效。
- State 核实读取身份和处理位置。对本地 Ego，直接读取及后续引用均按常设权限开放全部用户信息，无需关联工单或逐项审批。候任者仅在绑定有效交替关系的维护工单内核对获准的接收依据，State 核对身份、有效关系、交替范围和逐项资料许可，关系结束即停止该访问。Bot 和 Worker 执行工单时通过 ProjectView 读取，包括对 Ego 提供的引用再次解析时。只读权限不改变冻结保护和写入边界。
- 同一事件重复送达不重复生效。实体的一次性状态变更跨事务互斥。版本冲突保留原记录并要求重核，不以最新提交覆盖有效约定。待决请求保留稳定引用、原信号或提案、关联事务（如有）、对象、范围、版本、适用条件、期限及撤出依据。实际依赖保留来源与使用方版本、适用时点、影响范围及复核依据。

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

> Covers L1: CONTRACTS.CONTINUITY.TIMELINESS, CONTRACTS.AUTHORITY.LIMITS, CONTRACTS.AUTHORITY.RESERVED, CONTRACTS.AUTHORITY.STOP, CONTRACTS.AUTHORITY.PRIVACY, CONTRACTS.AUTHORITY.ACTION_INPUT, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.AUTHORITY.COMPOSITION, CONTRACTS.AUTHORITY.DISPATCH

**Rationale**: 把一次获准的动作限定到实际对象和用途，使授权范围可以复核。

```text
check(令牌引用, 动作引用, 实际发起者, 对象与版本, 参数范围, 用途, 实际接收者, 处理位置)
  → 匹配的有效授权 | 拒绝(缺失、范围不符、失效、撤销或复用)
```

- State 记录授权主体、授予依据、获派身份、关联事务、信号或维护工单、动作类型、目标与版本、接收者、处理位置、允许的用途与参数范围、有效条件、禁止条件、撤销、预留与使用状态。预留与消费按 ExecuteAction 分别核验和登记。令牌绑定 DecideAuthority 的统一结论及适用条件版本。State 仅在结论有效且逐项依据齐备时签发。接管改向或目标、主体、参数、约束、相关事实变化时旧结论失效，退回重判。
- check 仅供内部核验。执行身份与位置来自可信宿主，有工单时须与 RunAssignment 的当前绑定一致。Tool 从实际调用身份及 State 中本次动作与许可的记录取得核验依据，对照实际参数、接收者及处理位置逐项核实，不信任发起者自行声称已获批。核验只读取必要字段，不能展开事务背景。外部只接收 ExecuteAction 允许的动作参数。
- 静默或汇总授权可以作为范围内日常动作的依据。保留决策、不可逆动作及对外承诺必须有 User 对相应事项的明确批准。对 ExecuteAction 允许简化记账的纯本地读取或计算，可用可撤销的受控上下文引用表示令牌，按每次动作及参数核实当前常设授权。仅复用授权依据，不复用一次性令牌。该许可不能用于写入、向其他执行者提供资料或对外发送。涉及敏感资料的共享或外部使用须另有相应 User 授权。仅提供选项不产生执行许可。
- 告警外发绑定 Daemon 身份。State 仅在 WatchTiming 的预授权仍有效、实际触发与范围匹配时签发本次告警的单次令牌。Tool 按 ExecuteAction 重核，渠道或收件人变化不得沿用原授权。
- 核验失败、请求重复、许可消费和在途状态按 ExecuteAction 处理。许可变化不清除未决效果。主记录只保留授权引用，不向其他执行者散发可复用的令牌。
