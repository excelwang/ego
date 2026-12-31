---
version: 1.23.0
---

# L2 · Ego 逻辑架构

依据为 L0 v1.15.0 与 L1 v1.26.0。末尾责任索引逐项对应 L1。

User 保留最终决定权，本地 Ego 统一指挥。系统无需预设具名 Bot。角色、执行位置、资料权限和偏好维护权分别核定。

按 VISION.SIMPLICITY 划分职责。角色提交语义判断及依据，系统统一执行确定性规则，依据不足时停止相关操作并交责任角色核实。场景与 Skill 补充专业做法。L3 的 Implements 标明主责，同一判据只在主责流程定义，各入口使用时重核。

## ROLES

### ROLES.Action

#### User

**Role**: 唯一现实主体，决定授权、例外、长期委托及事务去留，事前批准具名职责的设立与扩大、逐条批准长期偏好变更。

- **Observes**: 随时查阅进展、原始证据、用户投入、全部偏好及其决策依据。
- **Decides**: 可纠正或否决，保留未委托的决定。
- **Acts**: 以 Ego 身份接管全局、事务、阶段或工单，无事务也可提交想法及原始资料。查阅无需接管。

#### Ego

**Role**: User 唯一持续存在的数字化身，负责全局取舍、托管、调度与把关。

- **Observes**: 在本地读取和分析全部用户信息，可跨事务核对原始过程。
- **Decides**: 判断信号归属、优先级、投入、风险、授权、冲突、验收和退出。
- **Acts**: 维护事务约定与决定，指定事实维护者，最小化委派，跟踪期限、待决条件及归档后的未结影响，按约定汇报。
- **边界**: 不代办认知执行工作。仅依据 User 接管输入反省，领域偏差反馈给对应 Bot。

#### Bot

**Role**: 需要持续积累专属手艺、风格或惯例时设置的具名执行者。身份和领域档案长期保留，按需启动。

- **Observes**: 获准的任务资料、适用规则、本领域档案和 Ego 反馈。
- **Decides**: 选择专业做法，判断领域经验是否适用。
- **Acts**: 承办工单或领衔专业阶段，交付成果与证据，报告冲突和阻碍。获指定后可凭独立工单维护非个人共享事实。
- **边界**: 领衔不授予更改标准、自批成果或扩大下游权限的权力。

#### Worker

**Role**: 按单次委派工作的临时执行者，默认承担一次性认知工作。

- **Observes**: 仅接触本次 ProjectView 允许的只读资料。
- **Decides**: 按委派提出分诊意见、选择执行方法或独立判断证据与结果。
- **Acts**: 交付成果、判断依据、异常及已排除的做法。
- **边界**: 无反省及偏好写入权，不保留跨任务私有记忆。

### 执行环境与授权

Ego 按 AssignWork 区分确定性动作与认知执行。参数和检查条件已确定时，可直接调度获准的 Tool。认知执行委派给合格的 Bot 或 Worker。执行与独立验收由不同参与者承担。

Tool、Bot 和 Worker 均按实际位置和权限受限。限本地步骤按 CheckLocalExecution 核实条件，不能自动转至远程。同机、共用模型或同领域不扩大资料权限。更换执行者、环境或开放原文不转移维护权。

## COMPONENTS

### COMPONENTS.Infrastructure

**执行环境。** Daemon 可复用现有宿主启动角色。宿主提供可信身份、执行位置和隔离边界，限制文件、网络、工具和上下文访问，确保无法绕过 State 与 Tool。隔离条件无法满足时拒绝相关启动。

#### Daemon

**Component**: 全天候监听已启用来源、条件和期限，按事件唤醒 Ego，按委派管理实例及重启对账。

- **Type**: System
- **Input**: 来源变化、Watch、冻结基准、报告凭据、委派及处理进度。
- **Output**: 来源引用、时效与完整性结论、缺口及补查结果、告警和实例回执。
- **边界**: 不判断事务价值、批准变更或代判用户意愿。主动查询与基础告警外发均经 Tool 核权。

#### Tool

**Component**: 无状态地执行获准原子动作，在实际发起边界强制核验和拦截，包括 Ego 的直接调用。

- **Type**: System
- **Input**: 单次动作必需的确定性参数与授权令牌。仅限本地 Ego 的纯读取或计算可单独以常设授权上下文为依据，按 ActionGrant 逐次核验。内部核验依据独立取得。
- **Output**: 结果及逐项凭据、待核依据或拦截原因。
- **边界**: 拒绝夹带管理或推理上下文，内部凭据不外发。不扩大授权，不裁定事务完成。

#### State

**Component**: 统一管理共享记录，以下六类职责共用同一套记录与提交规则。

- **Type**: System
- **Input**: 可信身份、原始事件、登记的决定、版本、依赖及凭据。
- **Output**: 获准视角、有效记录、核验结论及可追溯依据，或拒绝与阻塞原因。
- **边界**: 只按可核验条件裁定。User 与 Ego 的原始记录访问权不随委派转移。

| 职责 | State 负责的核验与记录 |
|---|---|
| 权威记录与身份 | 核实来源、身份及维护资格，保留原事件和版本 |
| 条件提交与唯一性 | 核对候选集合及依赖版本，查重与登记一次完成 |
| 权限与访问 | 核对批准及授权范围，按身份、位置、用途隔离资料 |
| 状态与放行 | 裁定事务状态，保护冻结版本，强制执行验收及交接条件 |
| 资源与执行 | 核验执行绑定，控制资源与重试上限 |
| 追溯与核算 | 关联判断、依赖和实际凭据，核算用户投入 |

## 事实、事务与偏好的权威来源

| 信息 | 唯一权威或写入方 | 其他参与者的权限 |
|---|---|---|
| 外部原生事实与正式制度 | 对应外部原生系统 | 在授权内引用或查阅镜像。内部判断不能静默覆盖原始事实 |
| 个人事实及其适用期间 | Ego 核实后统一维护 | 其他参与者按授权引用适用时点的记录，发现矛盾时提交证据 |
| 其他共享事实 | Ego 指定唯一维护者并负责换任 | State 按 ReconcileFact 核验资格和归属版本。关联事务全部归档后，登记的 Ego 可直接维护，登记且合格的 Bot 凭事实依据领取独立维护工单。Worker 提交差异不取得写权 |
| 事务约定与决策 | Ego，接管期间由 User 以同一身份行使 | Bot、Worker 只读，修改已确认约定只能提出变更请求 |
| 目标与事务归属 | Ego 判断，State 统一登记 | 多入口只引用同一事务，独立目标之间仅建立关联 |
| 事务主状态 | State 仅经 Transition 写入 | 业务流程提交条件及凭据，不能另设状态裁决者 |
| 动作授权结论 | Ego 按 DecideAuthority 判断各项约束的适用性 | State 提供候选、核验完整性和强制限制，按 ActionGrant 签发许可。Tool 按 ExecuteAction 拦截 |
| 具名 Bot 身份 | Ego 判断职责重叠，User 事前批准设岗及扩责，State 统一登记 | 设岗、扩责和交替共用 PromoteRole 的归属核验。同一职责至多一个现任身份和一份生效档案，候任无写权，各工单独立授权 |
| 跨档案偏好归属 | Ego 审查语义，State 核验版本和唯一性 | 审查不改变维护者。维护者提交获批变更，交替按 TransferPreference 处理 |
| 跨事务实体的标识和生命周期 | State 统一登记 | 各事务引用同一实体。登记不转移事实维护权，一次性状态变更在各事务间互斥 |
| 全局偏好 | Ego 依据 User 接管输入反省，经 User 逐条批准后写入 | 其他获准角色引用用户画像和元治理原则，不另存同义规则 |
| 单域偏好 | 对应具名 Bot 依据 Ego 的反馈反省，经 User 逐条批准后写入 | Ego 可审阅和纠偏，其他角色无写权。对抗方不得共享档案 |
| 原始事件 | State 按真实来源追加记录 | 可依权限追溯，不得改写历史或把历史记录直接当作生效偏好 |

## 事务与交接

下表列出可按需组合的职责。简单事务可省略阶段或工单。无事务活动按 RecordContracts 关联原始依据。State 按实际对象执行通用限制，仅对已登记事务裁定主状态。

| 事务单元 | 责任归属 | 保留或交付的内容 |
|---|---|---|
| 信号 Signal | User 接管，Daemon 捕获外部事件 | 保留原始来源，归属未明时可直接关联分诊及请批 |
| 事务 Affair | Ego 统筹，User 可接管 | 唯一管理记录，包含意图、投入标准、授权、约束、整体完成标准、进展与决策 |
| 阶段与门禁 Stage / Gate | Ego 确定边界并把关，Bot 可领衔专业阶段 | 阶段目标、已冻结约定、验收证据与交接内容 |
| 工单 Job | 一个 Worker 或获委派的 Bot | 一次任务的只读视角、成果引用与反馈。分诊可关联信号，独立维护关联获准依据 |
| 动作与事件 Action / Event | Tool 执行动作，Daemon 监听和校验 | 受限参数对应的结果、凭据或异常 |

### 跨职责协作

Ego 提交业务判断，State 受保护地登记。Daemon 据有效委派管理实例，State 按 Takeover 统一裁定接管输入与启动、资料提供及提交生效的先后，动作发起时与 Tool 共同执行同一规则。归档时 State 同步停用依赖该事务的业务委派，Daemon 停止对应实例。中断后 Daemon 补查，Ego 核实实际影响，State 重算剩余限制。

Ego 判断组合披露风险、证据证明力和验收需求。State 按 ProjectView 强制隔离，按 MaintainBundle 核验证据齐备性，按 ReviewGate 区分检查访问与业务放行。本地 Tool 可按确定条件脱敏或还原并返回逐项凭据。需判断内容是否保真或解释歧义时，由获准的本地 Bot 或 Worker 承担。两条路径共用隔离与验收要求。Tool 执行确定性检查，独立 Worker 提交专业结论。Ego 按 ReviewScope 核齐分项依据，State 按 ReviewGate 汇总裁定，按 RetryLimit 登记正式结论并控制重试。

## L1 契约责任索引

各组对应 L1 的同名 CONTRACTS 分组。表中只列主要责任方，具体分工见上文，运行判据按 L3 各节的 Covers L1 反查。

| 契约组 | 条目 | 角色 | 组件 |
|---|---|---|---|
| ASSURANCE | HANDOFF | Ego、Bot、Worker | State |
| ASSURANCE | SIMPLICITY | Ego、Bot、Worker | State、Daemon、Tool |
| ASSURANCE | REVIEW_REQUIRED | Ego、Worker | State、Tool |
| ASSURANCE | PROPOSE_CHANGE, APPROVER, FAILURE_LIMIT | User、Ego | State |
| ASSURANCE | LOCK, CHANGE | User、Ego、Bot、Worker | State、Daemon |
| ASSURANCE | BLIND_REVIEW | Worker | State |
| ASSURANCE | VERIFY | Ego、Worker | State |
| ATTENTION | PRIORITIES, DISCOVERY | Ego | State、Daemon |
| ATTENTION | USER_EFFORT | User、Ego | State |
| ATTENTION | ONE_IDENTITY, FILTER, QUALITY, QUIET_PROGRESS | User、Ego | State、Daemon |
| AUTHORITY | EXPIRY | Ego | State |
| AUTHORITY | COMPOSITION, PRIVACY | Ego | State、Tool |
| AUTHORITY | DISPATCH, STOP, ACTION_INPUT, DISCLOSURE | Ego、Bot、Worker | State、Tool |
| AUTHORITY | RISK, LIMITS, ESCALATE, RESERVED | User、Ego | State |
| CONFIDENTIAL_ADMIN | ACCESS, REDACTION, RESTORATION | Bot、Worker | State、Tool |
| CONFIDENTIAL_ADMIN | REMIT | Ego | State、Tool |
| CONTINUITY | MONITOR | Ego | Daemon、State、Tool |
| CONTINUITY | EXIT_CRITERIA, GOAL, STATUS, DIVISION, CONTEXT, CLOSURE, UNBLOCK, SHAPE, BUNDLE | Ego | State |
| CONTINUITY | RESOURCE | Ego、Bot、Worker | State、Daemon、Tool |
| CONTINUITY | WAKE | Ego | State、Daemon |
| CONTINUITY | COMMAND, IMPACT, FITNESS | Ego | State、Tool |
| CONTINUITY | REPORT, CONTEXT_FLOW, FACT_OWNER, FACT_REFERENCE | Ego、Bot、Worker | State |
| CONTINUITY | FACTS, FACT_CONFLICT | Ego、Bot、Worker | State、Daemon |
| CONTINUITY | JOB_EXECUTION | Ego、Bot、Worker | State、Daemon、Tool |
| CONTINUITY | RECOVERY | Ego、Bot、Worker | State、Daemon、Tool |
| CONTINUITY | PROMOTION | User、Ego | State |
| CONTINUITY | RECURRING | User、Ego | State、Daemon |
| CONTINUITY | TIMELINESS | User、Ego | State、Daemon、Tool |
| CONTINUITY | ROLE_SCOPE | User、Ego | State、Tool |
| CONTINUITY | SUCCESSION | User、Ego、Bot | State |
| CONTROL | CHANNELS, INTAKE, RESUME | Ego | State |
| CONTROL | PROGRESS | User | State |
| CONTROL | TAKEOVER | User、Ego | State、Tool |
| CONTROL | EVIDENCE | User、Ego | State |
| PREFERENCE_AUTHORITY | DOMAIN_WRITER, SPECIALIZATION | Bot | State |
| PREFERENCE_AUTHORITY | REVIEW_SCOPE, GLOBAL_WRITER | Ego | State |
| PREFERENCE_AUTHORITY | DOMAIN_SCOPE | Ego、Bot | State |
| PREFERENCE_AUTHORITY | PENDING, EVIDENCE_ONLY | Ego、Bot、Worker | State |
| PREFERENCE_AUTHORITY | APPROVAL, NO_DUPLICATION, TRANSFER | User、Ego、Bot | State |
| PREFERENCE_AUTHORITY | WORKER_READ_ONLY | Worker | State |
| REFLECTION | APPLICATION, ORIGIN, ATTRIBUTION, SCOPE | Ego | State |
| REFLECTION | DOMAIN_SOURCE | Ego、Bot | State |
| REFLECTION | PRECEDENCE | Ego、Bot、Worker | State |
| REFLECTION | CONTROL | User | State |
