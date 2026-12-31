---
version: 1.17.0
---

# L2 · Ego 逻辑架构

依据为 L0 v1.15.0 与 L1 v1.19.0。下文规定决策、执行、维护和核验分别由谁承担。末尾的责任索引逐项对应 L1。

User 保留最终决定权，Ego 统一指挥，Bot 与 Worker 在授权内执行。系统可以在没有预设具名 Bot 的情况下独立运行。Daemon 持续监听，State 管理共享记录和访问边界，Tool 执行获准的原子动作。Ego 使用本地模型。角色身份、资料权限和长期偏好维护权分别确定，共用模型不会合并这些权利。

**判断与保障。** 按 VISION.SIMPLICITY 审查职责。Ego 判断归属、风险和冲突，Bot 与 Worker 作获派的专业判断。方法论规定且判据明确的跨场景规则由系统统一执行，包括依据角色判断触发的强制步骤。场景流程和 Skill 补充专业标准与做法。L3 的 Implements 标明主责方，各组件仍须在自己的入口核验约束。同一规则只在主责流程定义，各入口引用并在使用时重核。独立的治理规则保留各自的判据与记录。

## ROLES

### ROLES.Action

#### User

**Role**: 唯一的现实主体，拥有最终决定权和注意力支配权。

- **Observes**: 按 InspectAffair 查看进展、待决事项、原始证据、交接与投入，按 PreferenceReview 审阅全部长期偏好。
- **Decides**: 决定授权边界、例外取舍与事务去留，事前审批拟设的具名 Bot 及职责范围，对全局和领域的长期偏好逐条事前审批，随时纠正或否决。可追溯每项决定实际采用的偏好及其变更依据。决定长期委托的范围、调整与终止，批准具名 Bot 职责扩展，保留未委托的退出决定。
- **Acts**: 以 Ego 身份一键接管全局、事务、阶段或工单。可在尚无事务时提出想法，也可提交文字、图片和文档，补充现实反馈、下令、发起变更、审批或改向。查看记录无需接管，也不引入常规问答入口。

#### Ego

**Role**: User 唯一且持续存在的数字化身。为跨事务取舍、持续托管、调度、验收、个人事实和全局偏好负责。

- **Observes**: 可在本地读取和分析 User 的全部信息，包括敏感资料、未立项资料和跨事务记录。接收 User 接管输入、外部信号、执行反馈与异常。可越过摘要核对原始过程，也可审阅各 Bot 的偏好依据。
- **Decides**: 主动识别获准范围内的机会、风险和期限变化，判断信号应放弃、归入现有事务或立项。消耗型事务以低成本达到满意标准，复利型事务按确认的高标准打磨，根据后果可逆性和影响范围选择授权内的处理方式。决定是否拆分、是否通过阶段验收及事务能否办结。
- **Acts**: 指定各项事实的唯一内部维护者，核实并维护个人事实。维护事务目标、约束、完成标准和决策记录，跟踪未决条件直至办结、放弃或终止。向执行者分派最少必要的信息和权限，保留已否决的路线与理由。日常进展按约定汇总，例外说明原因、影响和待决取舍。接管结束后沿用有效成果与最新决定。归档后仍跟踪未结外部效果。
- **边界**: 不代替执行者完成具体工作。仅依据 User 接管输入反省，对每次接管逐项归因，区分当次纠偏、长期判断偏差与无须调整。Ego 只在 User 逐条批准后修订全局偏好，领域偏差转为给对应 Bot 的验收或纠偏反馈。

#### Bot

**Role**: 按领域具名的专职执行者。仅在某类工作需要持续积累专属手艺、风格或外部惯例时设置。身份和可审阅的领域档案长期保留，单次执行按需开始和结束。

- **Observes**: 获准查看的任务目标、冻结约定、上游成果、适用的全局原则、本领域档案和 Ego 反馈。
- **Decides**: 在获授权的领域内选择具体做法，判断既有领域经验是否适用。只有 Ego 的反馈可以成为本领域反省依据。
- **Acts**: 可领衔专业阶段或执行工单，交付成果引用、证据与阻碍。若冻结约定不可行，暂停受影响的工作并向 Ego 提交变更请求。
- **边界**: 只在 User 逐条批准后修订自身领域档案。发现事实冲突时保留出处并交 Ego 核实。领衔阶段不授予修改验收标准、批准自身成果或扩大下游权限的权力。

#### Worker

**Role**: 默认的临时执行者。一次任务结束后不保留私有长期记忆。分诊、执行和独立评审是不同委派，同一成果的执行与独立验收由不同参与者承担。

- **Observes**: 仅看到本次任务的只读资料。评审资料按 ProjectView 隔离，匿名或对抗评审只接触匿名成果、已确认标准及必要的匿名证据。
- **Decides**: 在工单范围内选择执行方法。独立验收时分别判断证据是否充分、实际结果是否达标。任何一项未达标、缺证、漏检或降标均不通过。分诊意见交由 Ego 取舍。
- **Acts**: 返回产物引用、可核实证据、异常和已排除的做法。发现约定矛盾时暂停相关工作并提交变更请求。验收者给出独立结论，Ego 据此把关。
- **边界**: 无反省权和偏好写入权。不得修改冻结资产，也不得从其他任务私下继承规则。

### 执行环境与授权

| 判断维度 | Ego 的分派依据 | 约束 |
|---|---|---|
| 角色与专业职责 | 工作所需的专业判断、经验积累与独立性 | Bot 负责长期领域职责，Worker 承担临时任务。执行者不得兼任自身成果的独立验收者 |
| 执行位置 | 每一步允许的处理位置与实际可用的本地或远程环境 | Bot、Worker 都可在本地执行。仅限本地的步骤不能自动转到远程 |
| 资料可见范围 | 本次获派身份、用途、对象与版本、接收者及禁传条件 | State 提供最少必要的任务视角。同机、同模型、同领域均不授予额外权限 |
| 偏好维护权 | 规则本身的适用领域及唯一维护者 | 换人、换环境或获准接触原文不转移维护权。Worker 只读使用获准规则 |

本地执行者可以在授权内完成专业工作。若同一任务同时需要本地原文处理和远程专业协作，Ego 核对能否只提供获准的脱敏成果。不能满足质量或隔离要求时，保留本地限制，改派合格的本地执行者或报告缺口。

## COMPONENTS

### COMPONENTS.Infrastructure

**执行环境。** Daemon 可复用现有宿主启动角色。宿主提供可信身份、执行位置和隔离边界，限制文件、网络、工具和上下文访问，确保无法绕过 State 与 Tool。隔离条件无法满足时拒绝相关启动。

#### Daemon

**Component**: 7×24 监听已启用的来源、等待条件和期限，统一计算监听时差并判定超时，按确定性规则过滤、校验锁定资产哈希，发现中断后标明覆盖缺口并在恢复后补查。按事件唤醒 Ego，按有效委派启动或停止执行实例，重启后对账。

- **Type**: System
- **Input**: 外部原生资料与变化、已设定的监听与告警条件、获准通知范围、期限及发现与中断时限、锁定资产及其已确认的校验依据。另读 State 的报告时间凭据、处理进度、委派及实例有效性。
- **Output**: 带来源的只读引用、可核实的来源时间与发现时间、中断区间、到期事件、校验结果、异常告警及补查后仍未覆盖的范围。发现越权变动时提供阻塞依据。记录唤醒、启动、中断和结束回执。Ego 无法响应时按 WatchTiming 触发已获准的基础告警，外发由 Tool 核权。
- **边界**: 不判断事务价值、不批准变更，不把外部事件标记成 User 的意愿。

#### Tool

**Component**: 以无状态方式执行原子动作并拦截未获授权的请求。来自 Ego 的指令同样受限。按实际后果核验能力，纯本地只读或计算可简化记账，外发、计费和写入须核对各自的生效条件。

- **Type**: System
- **Input**: 执行输入仅含单次动作必需的确定性参数和授权令牌。Tool 在内部按动作引用核验实际身份、对象及版本、接收者、用途、范围、许可使用状态和禁止条件，核验信息与执行参数分开。
- **Output**: 可核实的结果、确定性检查的逐项凭据、外部凭据、结果待核实的依据或拦截原因。缺少相应授权时，Tool 拦截对外承诺、不可逆操作和敏感资料的共享或外发。
- **边界**: 拒绝夹带任何管理或推理上下文的请求。对外只发送获准的必要参数，不转发内部授权令牌和核验记录。不能自行解释为已获授权，不能扩大许可或把动作成功认定为整个事务完成。

#### State

**Component**: 分别保存事实、事务、授权和偏好记录，按身份和用途提供只读资料，强制执行唯一写入权、冻结保护和交接限制。统一核验事务转换、执行绑定、资源与重试上限、审批及最低验收要求。按 RecordContracts 统一核对版本、查重和登记，按 UserEffort 核算用户投入。

- **Type**: System
- **Input**: 带来源的输入与反馈、事务决定、授权依据、事实维护者提交的核实结果、偏好提案与逐条审批、成果引用、验收证据和动作结果。
- **Output**: 一致的事务记录、按权限裁剪的只读资料、同一实体在指定时点的有效事实、区分生效状态的偏好及变更依据、可追溯的原始事件，或明确的拒绝与阻塞原因。
- **边界**: State 根据已登记的决定和可核验条件放行或拦截，语义不明时交责任角色判断。State 拒绝越权写入，禁止未通过验收或交接不全的成果进入下阶段。按工单职责与隔离范围裁剪资料及后续引用，不能靠更换评审名称放宽隔离。原始过程可供 User 和 Ego 核对，不因此对评审者开放。

## 事实、事务与偏好的权威来源

| 信息 | 唯一权威或写入方 | 其他参与者的权限 |
|---|---|---|
| 外部原生事实与正式制度 | 对应外部原生系统 | 在授权内引用或查阅镜像。内部判断不能静默覆盖原始事实 |
| 个人事实及其适用期间 | Ego 核实后统一维护 | 其他参与者按授权引用适用时点的记录，发现矛盾时提交证据 |
| 其他共享事实 | Ego 指定唯一维护者并负责换任 | State 按 ReconcileFact 核验资格和归属版本，保证同一时点至多一方可写 |
| 事务约定与决策 | Ego，接管期间由 User 以同一身份行使 | Bot、Worker 只读，修改已确认约定只能提出变更请求 |
| 目标与事务归属 | Ego 判断，State 统一登记 | 多入口只引用同一事务，独立目标之间仅建立关联 |
| 事务主状态 | State 仅经 Transition 写入 | 业务流程提交条件及凭据，不能另设状态裁决者 |
| 动作授权结论 | Ego 按 DecideAuthority 合并全部适用约束 | State 按 ActionGrant 签发许可，Tool 按 ExecuteAction 核验和拦截 |
| 具名 Bot 身份 | Ego 提议职责，User 事前批准，State 唯一登记 | 同一职责共用身份和档案，各工单独立授权 |
| 跨档案偏好归属 | Ego 审查语义，State 核验版本和唯一性 | 审查不改变维护者。维护者提交获批变更，交替按 TransferPreference 处理 |
| 跨事务实体的标识和生命周期 | State 统一登记 | 各事务引用同一实体。登记不转移事实维护权，一次性状态变更在各事务间互斥 |
| 全局偏好 | Ego 依据 User 接管输入反省，经 User 逐条批准后写入 | 其他获准角色引用用户画像和元治理原则，不另存同义规则 |
| 单域偏好 | 对应具名 Bot 依据 Ego 的反馈反省，经 User 逐条批准后写入 | Ego 可审阅和纠偏，其他角色无写权。对抗方不得共享档案 |
| 原始事件 | State 按真实来源追加记录 | 可依权限追溯，不得改写历史或把历史记录直接当作生效偏好 |

## 事务与交接

事务按以下五层职责组织。简单事务可省略阶段或工单。

| 事务单元 | 责任归属 | 保留或交付的内容 |
|---|---|---|
| 信号 Signal | User 接管，Daemon 捕获外部事件 | 保留原始来源的输入，供 Ego 判断 |
| 事务 Affair | Ego 统筹，User 可接管 | 唯一管理记录，包含意图、投入标准、授权、约束、整体完成标准、进展与决策 |
| 阶段与门禁 Stage / Gate | Ego 确定边界并把关，Bot 可领衔专业阶段 | 阶段目标、已冻结约定、验收证据与交接内容 |
| 工单 Job | 一个 Worker 或获委派的 Bot | 一次任务的只读视角、成果引用与反馈。分诊可关联信号，独立维护关联获准依据 |
| 动作与事件 Action / Event | Tool 执行动作，Daemon 监听和校验 | 受限参数对应的结果、凭据或异常 |

### 跨职责协作

| 边界 | 角色判断 | 系统保障 |
|---|---|---|
| 监听与接续 | Ego 约定监听时限、告警覆盖与补办范围 | Daemon 计时、告警和补查，State 核验告警限制并保留进度与缺口 |
| 立项与执行 | Ego 识别目标、工作、决定及预期效果，选择最少必要的执行者 | State 分别查重并绑定委派，Daemon 管理实例，Tool 核对实际动作 |
| 用户接管 | User 指定范围，Ego 判读冲突 | State 与 Tool 统一裁定输入受理和动作发起的先后 |
| 用户投入 | Ego 判断重复原因、基准可比性及质量变化 | State 按 UserEffort 计次、合并时段并计算用时及差值 |
| 资料交付 | Ego 判断组合披露风险，本地 Bot 或 Worker 核验机要成果 | State 按 ProjectView 隔离版本及引用，Tool 核验外发范围 |
| 成果放行 | Ego 判断证据适用性、证明力、成果用途、风险与检查覆盖，独立 Worker 作专业验收 | Tool 执行确定性检查，State 按 MaintainBundle 判定证据齐备性，按 ReviewGate 区分验收访问与业务放行 |
| 失败与恢复 | Ego 核实实际效果及原工作能否接续 | Daemon 补查监听缺口，State 按 RetryLimit 结算目标轮次，按 Transition 裁定剩余限制，Tool 拦截重复动作 |
| 维护与交替 | Ego 审查归属，User 批准职责和偏好变更，Bot 按维护资格办理 | State 分开核验业务、维护及候任资格，按 TransferPreference 切换归属 |
| 当次规则裁决 | Ego、Bot、Worker 判断适用性和语义冲突 | State 核验效力，按 PRECEDENCE 拒绝违反优先顺序的决定 |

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
| CONFIDENTIAL_ADMIN | REMIT | Ego | State |
| CONTINUITY | MONITOR | Ego | Daemon |
| CONTINUITY | EXIT_CRITERIA, GOAL, STATUS, COMMAND, DIVISION, CONTEXT, CLOSURE, UNBLOCK, SHAPE, BUNDLE | Ego | State |
| CONTINUITY | RESOURCE | Ego、Bot、Worker | State、Daemon、Tool |
| CONTINUITY | WAKE | Ego | State、Daemon |
| CONTINUITY | IMPACT, FITNESS | Ego | State、Tool |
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
