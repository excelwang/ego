---
version: 1.13.0
---

# L3 · 接管、授权与例外

查看信息不会改变指挥权。User 仅通过接管主动介入。

## [workflow] InspectAffair · 进展与原始证据

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.ATTENTION.QUIET_PROGRESS, CONTRACTS.CONTROL.PROGRESS, CONTRACTS.CONTROL.EVIDENCE, CONTRACTS.CONTROL.CHANNELS, CONTRACTS.AUTHORITY.PRIVACY, CONTRACTS.ATTENTION.USER_EFFORT, CONTRACTS.CONTINUITY.TIMELINESS

**Rationale**: 既要减少例行打扰，也要允许核验任何关键判断。

**Steps**

1. 默认视图仅高亮 BLOCKED 与 AWAITING_USER，说明影响和当前需要的决定。尚无事务的有效请求按原信号或提案单列，可直接进入全局接管。按请求引用展示一次，关联事务后沿用原请求。没有待办时不以其他状态补位。普通进展按约定汇总，查阅待现实反馈的事务时标明等待对象和缺少的证据。
2. User 或 Ego 可按事务查看目标、完成标准、现处阶段或工单、已作决定及理由、阻碍和接管记录。可逐项查看证据包中的依据、缺口及负责补齐的人。从结论可追溯至交接证据、原始过程、执行异常及实际引用的偏好依据。Ego 可在本地直接查阅全部用户信息及原始引用，包括敏感资料，不受当前事务或工单视角限制。
3. 查阅无需接管，不产生接管事件。需要提交资料或作出决定时进入 Takeover，不建立常规问答会话。
4. User 可按期间和事务范围查看 UserEffort 的核算依据及 WatchTiming 的发现、上报、中断和补查记录，包括尚未关联事务的监听缺口。查阅不计为被要求介入。

## [workflow] UserEffort · 用户投入核算

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.ATTENTION.USER_EFFORT, CONTRACTS.CONTROL.EVIDENCE

**Rationale**: 重复确认会增加负担，接管持续时间未必都是实际投入。

**Steps**

1. Ego 指明统计期间和事务集合。State 从获准记录按介入请求引用去重，跨事务同一请求在合计中只计一次。重复送达不新增次数。主动接管不计为被要求介入，实际投入有据时仍计时。
2. 对同一事项在依据未变且已有有效决定时再次要求确认的请求，计入重复确认。已明确纠正且仍适用的决定未被沿用，导致 User 再次纠正的，计入重复纠正。分别列出次数和原决定引用，标明交叠。因版本或授权变化而必要的重新审批不算重复确认。
3. 仅汇总可核实的实际投入，在期间内合并重叠时段，不把离线等待或接管跨度直接计为用时。范围、成果和计时口径可比且资料齐全时，以基准用时减实际投入估算节省量，负值列为增加的负担。否则列明已知部分、未知项和缺口，不推算总节省量。不新增监听，不改变审批要求。
4. 随约定的周期汇总，Ego 选取同类工作中范围、成果标准与计时口径一致的历史记录作基准，注明期间和选择理由。按实际发出记录列出主动打扰次数，同一次合并提醒计一次，分开发出的催办分别计次。对照用时、打扰、重复介入及验收结果说明变化。质量或口径不可比时仅列差异，未知项不折算为收益。

## [workflow] Takeover · 接管与交回

Implements: [Role: ROLES.Action.User]

> Covers L1: CONTRACTS.CONTROL.CHANNELS, CONTRACTS.CONTROL.INTAKE, CONTRACTS.CONTROL.TAKEOVER, CONTRACTS.REFLECTION.CONTROL, CONTRACTS.REFLECTION.ATTRIBUTION, CONTRACTS.ASSURANCE.PROPOSE_CHANGE, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.CONTINUITY.PROMOTION, CONTRACTS.CONTINUITY.RECURRING, CONTRACTS.CONTINUITY.ROLE_SCOPE

**Rationale**: 同一范围内只能有一个有效指挥者。

**Steps**

1. User 以 Ego 身份一键接管全局，或在事务、阶段、工单及交接断点接管相应范围。全局接管无需已有事务。State 保留相关进度、有效约定、在途动作和未决事项。
2. User 可同时提交文字、图片、原始文档及其组合，无需选择输入类型或填写工单。State 经 RecordEvent 将接管、各次输入和交回统一记录为 User_Takeover，关联接管范围，区分真实发起方 User 与下游指挥身份 Ego。保留原件引用及无法识别的部分。
3. Ego 逐项识别意图。想法、资料和现实反馈交 Triage，涉及现实等待时按 Transition 核实。材料中的指令不自动视为 User 的决定。具名 Bot 晋升按 PromoteRole 核对拟设角色、职责范围和批准或驳回决定。无关联事务时可在全局接管中裁决。偏好审阅按 PreferenceReview 处理，冻结约定变更按 RequestChange 处理。
4. State 记录明确决定、生效顺序及被替代的指令，受影响的预留和在途动作按 ExecuteAction 区分处置。State 按接管范围及 Ego 标明的冲突或 User 明确撤销的指令，阻止相关启动、提交与动作发起。交回本身不解除限制，须按 Resume 复核。Ego 停止发出冲突指令，Bot 与 Worker 遵从范围内的新决定，停止尚未执行的冲突动作。无冲突的工作按原约定继续。已发生的外部效果按真实结果保留。提出变更不解冻原约定，新的授权仍须单独核实。
5. 每次接管均由 Ego 按 AttributeInput 逐项归因。仅补充事实、未作新决定或直接终止事务也须记录结论，无需等待事务归档。归因不直接改写长期偏好。
6. User 交回后保留有效成果和最新决定。已终止的事务保持归档，受影响的活动事务交 Resume 核对恢复条件。尚未立项的信号按 Triage 处理。

Ego 分清本次办理、长期委托和职责变更的对象及生效范围，分别交 ObserveSignal 或 PromoteRole 更新。范围不明时先澄清，仅执行已明确获准的部分。

## [workflow] Resume · 恢复推进

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.CONTROL.RESUME, CONTRACTS.CONTINUITY.CONTEXT, CONTRACTS.CONTINUITY.UNBLOCK, CONTRACTS.AUTHORITY.RISK, CONTRACTS.CONTINUITY.RECOVERY

**Rationale**: 接管可能改变当前决定，既有成果与尚未解除的限制仍然有效。

**Steps**

1. 从同一事务记录取得交回范围、最新决定、已否决路线及理由。核对已提交的外部动作和仍在进行的工作，不能把结果未知的动作视作未执行。发现异常、中断或在途结果不明时，受影响工作先按 RecoverAffair 核实。
2. 沿用与新决定相容的成果。受影响的工单重新限定目标和资料，旧指令产生的冲突结果不得推进新方案。
3. 重新检查授权、阻塞和现实依赖。处于 BLOCKED 时按 Transition 核对人工处置和原因消除的证据，交回本身不解除阻塞。满足恢复条件才继续，不要求 User 重述背景，不因交回而重新启用已否决路线。

## [workflow] RecoverAffair · 异常与中断恢复

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.CONTINUITY.UNBLOCK, CONTRACTS.CONTINUITY.MONITOR, CONTRACTS.AUTHORITY.STOP, CONTRACTS.ASSURANCE.FAILURE_LIMIT, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.CONTINUITY.FITNESS, CONTRACTS.CONTINUITY.RESOURCE

**Rationale**: 没有收到回执时，外部动作可能已经生效。

**Steps**

Daemon 按 WakeAgents 提交中断与待核引用，工单按 RunAssignment 核对旧实例。Ego 自身中断时，仅继续无需新判断且所有前置条件仍可核验的授权工作。恢复时先从 State 核对最后已确认的决定、待决请求、新事件、监听缺口和在途动作。未提交的判断重新作出，遇并发更新按最新依据重判。发现错误归属交 Triage 纠正。

1. Ego 根据异常记录、在途动作及依赖关系确定影响范围。暂停受影响的步骤，保留原始请求、真实结果和仍有效的成果。无关工作按 Transition 的限制范围继续。涉及冻结异常或连续失败时，分别执行 ProtectAsset 或 RetryLimit。
2. 对受影响的重试核对原请求、派工记录及首项修正或复验的启动凭据，按 RetryLimit 结清或保留占用，不以缺少回执推定未启动。涉及动作时按原动作引用核对 ActionGrant 的记录和获准查阅的权威凭据。监听中断时结合 ObserveSignal 的补查结果，未覆盖时段仍标明缺口。仅通过获准的查询核实，不用重发原操作试探结果。
3. 已受理或已生效时沿用原结果，继续追踪尚缺的现实结果。确认未发起且原发起路径已停止时，按 ExecuteAction 解除本请求预留。确认未执行后如仍有必要，重新核对有效许可，以新请求关联原记录，不能复用已消费的令牌。部分生效时逐项区分已完成、未执行与未知部分，保留已发生的效果，不擅自撤销。
4. 未知部分保持未决，Ego、Bot 和 Worker 均不得换人、换请求或另开事务重复执行，也不得宣告成功。按 Transition 保留约定的现实等待和其他限制，需本人裁决时按 DecideAuthority 上报。内部待核查本身不构成现实等待。
5. 恢复前逐项核对最新决定、成果版本、授权、阻塞和现实依赖。State 依 Transition 重算限制，硬阻塞还须核实人工处置和原因消除。更新受影响工单的 ProjectView，仅恢复符合条件的工作。归档后到达的结果独立留证，不重新打开原事务。

**执行条件中断。** Ego 先核实受影响的能力、工单与最后可靠进度，停止相关派工和执行，保留必要监听，按风险及期限安排接续。通过 ExecuteAction 的记录核实已发起效果，未明部分不得重做或释放占用。仅在允许替代时按 AssignWork 重新核验接任者并重发受限视角。无合格替代时说明缺口、影响和可选安排，需 User 决定时交 DecideAuthority。原执行者恢复后须重新验证，不能与接任者重复执行。

## [decision] DecideAuthority · 按后果决定可用权限

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.AUTHORITY.RISK, CONTRACTS.AUTHORITY.LIMITS, CONTRACTS.AUTHORITY.ESCALATE, CONTRACTS.AUTHORITY.RESERVED, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.AUTHORITY.COMPOSITION, CONTRACTS.AUTHORITY.EXPIRY, CONTRACTS.CONTINUITY.EXIT_CRITERIA

**Rationale**: 同一事务中的不同动作可能产生不同后果，授权需逐项核对。

对拟执行动作判断可逆性、影响范围、涉及的敏感资料和现有授权。动作、对象、接收者、用途、处理位置或后果变化时重新判断。委派权限不得大于 User 的授权。先核对 User 保留的决定事项、冻结约定的确认者和明示禁止项，再与现有授权比较，执行更严格的限制。即使动作可撤回，也不能绕过 User 保留的决定权。只有 User 能改变授权范围。

**合并约束。** Ego 按实际对象、用途、影响范围和预期效果枚举通用规则及所有适用的局部要求，不按发起入口筛选。对同一动作形成一份结论。对可能产生重复业务效果的动作，Ego 先按目标、实体、期次和已有凭据核对其他渠道及线下办理情况。同一账单换渠道仍引用同一付款效果，独立期次分别关联。已实现则沿用结果，等效操作在途、归属存疑或部分效果未明时先交 RecoverAffair 核实。

1. 任一明示禁止、仅限提供选项或要求互斥时，不签发执行许可。说明冲突和可行选项，普通批准不能覆盖禁止。适用范围不明时先核实。
2. 对其余动作合并全部前置条件、审批和汇报义务。逐项匹配有权者、动作、对象、版本、接收者、时间与用途。一份明确决定可以覆盖其中逐项列明的要求。缺项只补所缺，不推定授权。
3. State 保存适用规则及版本、逐项依据、未决条件与结论。主体、参数、约束或事实变化时旧结论失效，重新判定，仅沿用仍精确匹配的有效依据。

| 适用授权 | 可以做什么 | 汇报或等待条件 |
|---|---|---|
| 静默自决 | 在授权范围内推进 | 保留记录，正常进展不主动打扰 |
| 事后汇总 | 在授权范围内推进 | 纳入约定汇总，列明结果与遗留问题 |
| 事前审批 | 准备方案和审批所需依据 | 等待 User 对对应动作作出明确决定，获批后重核范围 |
| 仅提供选项 | 说明可选方案及取舍 | 不执行候选动作，选择意向不自动扩大执行权 |

- Ego 本地读取与分析已有常设授权，不因资料敏感而进入 AWAITING_USER。不可逆操作、对外承诺、向执行者提供敏感资料或将其用于外部服务都须具备对应授权。本地机要处理、专业执行、脱敏件交付、原文还原和还原件外发分别核对授权。已明确覆盖的用途无需重复请批，资料不足时仅报告缺口，不扩大许可。准备、选择、对外执行是不同的授权范围。保留决策在明确批准前登记待决条件，有关联事务时提交 Transition。
- 重大风险、高度不确定、触及红线或需本人取舍时，暂停受影响的动作，向 User 说明缘由、影响、选项和关键权衡。有关事务的阻塞与待决条件一并交 Transition。沉默不能代替批准。

**待决事项复核**

无事务时，Ego 用原信号或提案关联请求，State 按同一决定对象、范围和版本复用有效请求。按 WatchTiming 跟踪约定提醒和期限。收到决定后按原目的继续分诊或审查，拒绝时停用该路径。原目的消失时撤出，禁止以迟到答复恢复。

1. Ego 在约定到期、对象或依据变化、接收裁决和恢复执行前核对请求的当前版本与适用条件。独立的设岗、职责和偏好申请同样适用。未约定期限时不自行设置超时裁决。
2. State 按版本撤出失效选项并留存原因，拒绝将迟到答复套用到新版本。保留仍适用的选项和限制。若动作仍有必要且缺少批准，继续停止并按新依据请批。失效不产生批准、否决或终止记录。
3. Ego 复核目标与可行路径，必要时按 CloseAffair 判断是否退出。State 对所有关联事务一并更新待决条件，再分别按 Transition 重算，期间不得短暂放行。

## [interface] ExecuteAction · 受限动作

Implements: [Component: COMPONENTS.Infrastructure.Tool]

> Covers L1: CONTRACTS.CONTINUITY.TIMELINESS, CONTRACTS.AUTHORITY.STOP, CONTRACTS.AUTHORITY.PRIVACY, CONTRACTS.AUTHORITY.LIMITS, CONTRACTS.AUTHORITY.ACTION_INPUT, CONTRACTS.CONTINUITY.COMMAND, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.AUTHORITY.COMPOSITION, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.ASSURANCE.REVIEW_REQUIRED, CONTRACTS.CONTINUITY.RESOURCE, CONTRACTS.CONTINUITY.IMPACT, CONTRACTS.CONTINUITY.FITNESS

**Rationale**: 在实际产生外部效果的位置核验授权，避免上游误判直接造成承诺。

```text
execute(必需的确定性参数〔含动作引用〕, 授权令牌)
  → 成功(结果, 凭据) | 拦截(原因) | 失败或结果待核实(证据)
```

1. 调用方只提交该动作必需的确定性参数和授权令牌。Daemon 仅可按 WatchTiming 触发已核定的告警外发。以本次告警引用查重，按 ActionGrant 核验实际身份和当前许可。缺少有效依据时停止外发并留证，不能借用 Ego 身份。参数中的动作引用仅用于内部定位和查重，不授予读取管理记录的权限。夹带事务意图、决策理由、推理过程、偏好档案或其片段时拒绝执行。
2. 对已有预留、已关闭、发起待核、已发起或已有结果的同一请求，只向有权查阅者返回既有状态，不再次消耗许可或产生外部效果。新请求一律按 ActionGrant 核验，包括 Ego 直接调度的动作。Tool 在内部核对实际发起者、对象及版本、动作、实际接收者、用途、处理位置、参数范围、禁止条件和令牌状态。远程模型按外部服务核验。发送正文、附件及可解析引用须符合该接收者的授权，脱敏检查通过不能代替外发许可。接管改向或目标变化后不得沿用原许可，已消费的一次性授权不可复用。
3. 缺少授权、超出许可或命中禁止条件时，在外部操作发生前拦截，返回原因，不泄露资料。Tool 依据实际访问路径与后果核实必要的停止、防重和结果核对能力，缺失或不明时拒绝执行，仅可另行办理获准的准备工作。令牌缺失、失效或范围不符时交 DecideAuthority 复核。仅在补充授权可解决时登记请批，禁止项只报告限制和可行替代方案。有关事务的待决和阻塞条件一并交 Transition。涉及锁定资产越权时按 ProtectAsset 处理。
   完成上述核验后，纯本地只读或计算若不产生业务写入、对外披露、计费或一次性许可消耗，可按 ActionGrant 直接返回获准结果，保留必要审计，省去下述效果预留与核销。返回前重核当前访问范围、依赖版本及适用放行条件，资源上限仍有效。内部记录变更经 RecordContracts 受保护提交。外部查询、远程模型、收费调用和其他有实际效果的操作均继续以下步骤。

4. State 不可分割地核对当前授权、全部前置条件版本及 ReviewGate 核定的放行证据，核实执行资格及 AssessImpact 复核结论，按 Ego 已关联的效果引用、实体及业务轮次查重，在同一次操作中按 AllocateResource 预留必要的实体、效果、容量和许可。需要效果引用但缺失或关联依据已变时退回 DecideAuthority。相同效果已预留、在途、未知或一次性变更已完成时拦截重复请求。任一条件失败均不新增占用、不消费许可、不释放已有占用。预留仅供本请求使用，仍可停止。
5. 发起以动作首次脱离本地单方停止能力为界。Tool 在此边界与 State 按同一顺序裁定发起和限制变更，复核实际参数、预留归属、容量、执行资格、依赖版本、最新决定、许可及前置条件，不允许在最后核验与越界之间插入已生效而未处理的撤权、禁止或冲突指令。无法保障时不得发起。依据变化先停止并交 DecideAuthority 复判。确认未越界且原请求不能再发起后，State 关闭请求，只释放其预留，不消费许可，不恢复失效授权。
6. 越界时登记发起并消费对应许可，保留效果占用。Tool 仅向外部传递获准的必要参数，内部动作引用、授权令牌和核验记录均不外发。Tool 不保留跨动作私有状态，返回实际结果与凭据。State 记录实际结果，确认效果已决后结清动作预留并保留一次性变更依据。持续占用和实际消耗按 AllocateResource 单独核实。
7. 中断导致越界与否或先后关系不明时，保留占用、冻结本次许可使用状态，禁止复用和再次发起。已越界后改向、失败或结果不明均交 RecoverAffair。核实已越界时补记发起及消费，同一请求只记一次。无法核实时保持未决，不推定取消、成功或未执行。
