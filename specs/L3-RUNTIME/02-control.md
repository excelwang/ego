---
version: 1.24.0
---

# L3 · 接管、授权与例外

查看信息不会改变指挥权。User 仅通过接管主动介入。

## [workflow] InspectAffair · 进展与原始证据

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.ATTENTION.QUIET_PROGRESS, CONTRACTS.CONTROL.PROGRESS, CONTRACTS.CONTROL.EVIDENCE, CONTRACTS.CONTROL.CHANNELS, CONTRACTS.AUTHORITY.PRIVACY, CONTRACTS.ATTENTION.USER_EFFORT, CONTRACTS.CONTINUITY.TIMELINESS

**Rationale**: 既要减少例行打扰，也要允许核验任何关键判断。

**Steps**

1. 默认视图仅高亮 BLOCKED 与 AWAITING_USER，说明影响和当前需要的决定。尚无事务的有效请求按 RecordContracts 的原始依据单列，可直接进入全局接管。按请求引用展示一次，关联事务后沿用原请求。没有待办时不以其他状态补位。普通进展按约定汇总，查阅待现实反馈的事务时标明等待对象和缺少的证据。
2. User 或 Ego 可按事务查看目标、完成标准、现处阶段或工单、已作决定及理由、阻碍和接管记录。可逐项查看证据包中的依据、缺口及负责补齐的人。从结论可追溯至交接证据、原始过程、执行异常及实际引用的偏好依据。Ego 可在本地直接查阅全部用户信息及原始引用，包括敏感资料，不受当前事务或工单视角限制。
3. 查阅无需接管，不产生接管事件。需要提交资料或作出决定时进入 Takeover，不建立常规问答会话。
4. User 可按期间和事务范围查看 UserEffort 的核算依据及 WatchTiming 的发现、上报、中断和补查记录，包括尚未关联事务的监听缺口。查阅不计为被要求介入。

## [workflow] UserEffort · 用户投入核算

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.ATTENTION.USER_EFFORT, CONTRACTS.CONTROL.EVIDENCE

**Rationale**: 重复确认会增加负担，接管持续时间未必都是实际投入。

**Steps**

1. Ego 指明期间及全局或指定对象。State 从获准记录按请求引用去重。全局直接纳入期间内的介入及打扰，包括未立项的分诊、审批、全局接管与故障处置。指定范围按事务、信号、委托或提案关联筛选。同一请求可分别追溯，重复送达、后续立项或关联多个对象均不增加合计次数。主动接管按进入接管的事件去重，单独计次，不计为被要求介入，实际投入有据时仍计时。
2. Ego 标明事项、原决定和判断依据。对同一事项在依据未变且已有有效决定时再次要求确认的请求，计入重复确认。已明确纠正且仍适用的决定未被沿用，导致 User 再次纠正的，无论是否有介入请求，均按本次纠正输入和原决定去重计次。分别列出次数和原决定引用，标明交叠，不将各项相加作为介入总数。因版本或授权变化而必要的重新审批不算重复确认。
3. State 按已登记的分类和依据汇总请求数与重复次数，仅汇总可核实的实际投入，在期间内合并重叠时段，不把离线等待或接管跨度直接计为用时。范围、成果和计时口径可比且资料齐全时，以基准用时减实际投入估算节省量，负值列为增加的负担。否则列明已知部分、未知项和缺口，不推算总节省量。不新增监听，不改变审批要求。
4. 随约定的周期汇总，Ego 按第 3 步说明基准来源、期间和可比依据。State 按实际发出记录列出主动打扰次数，同一次合并提醒计一次，分开发出的催办分别计次。Ego 对照用时、打扰、重复介入及验收结果说明变化。质量或口径不可比时仅列差异，未知项不折算为收益。

## [workflow] Takeover · 接管与交回

Implements: [Role: ROLES.Action.User]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTROL.CHANNELS, CONTRACTS.CONTROL.INTAKE, CONTRACTS.CONTROL.TAKEOVER, CONTRACTS.REFLECTION.CONTROL, CONTRACTS.REFLECTION.ATTRIBUTION, CONTRACTS.ASSURANCE.PROPOSE_CHANGE, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.CONTINUITY.PROMOTION, CONTRACTS.CONTINUITY.RECURRING, CONTRACTS.CONTINUITY.ROLE_SCOPE

**Rationale**: 同一范围内只能有一个有效指挥者。

**Steps**

1. User 以 Ego 身份一键接管全局，或在事务、阶段、工单及交接断点接管相应范围。全局接管无需已有事务。State 保留相关进度、有效约定、在途动作和未决事项。
2. User 可同时提交文字、图片、原始文档及其组合，无需选择输入类型或填写工单。State 经 RecordEvent 将接管、各次输入和交回统一记录为 User_Takeover，关联接管范围，区分真实发起方 User 与下游指挥身份 Ego。保留原件引用及无法识别的部分。受理每次输入时，State 将原事件、范围和受理顺序一并登记，按下述规则与受限操作统一排序。对 User 直接指定对象的撤销操作，State 在受理时立即执行。需解释的输入标为待判读，单纯进入或交回不产生该限制。
3. Ego 按受理顺序逐项识别意图，说明受影响对象及无冲突的依据。想法、资料和现实反馈交 Triage，涉及现实等待时按 Transition 核实。材料中的指令不自动视为 User 的决定。具名 Bot 晋升按 PromoteRole 核对拟设角色、职责范围和批准或驳回决定。无关联事务时可在全局接管中裁决。偏好审阅按 PreferenceReview 处理，冻结约定变更按 RequestChange 处理。
4. State 在一次更新中按原受理顺序记录明确决定、被替代的指令及冲突范围，仅解除已判明部分的待判读限制，保留其他未决输入。迟到的判读不得覆盖后到的有效决定。受影响的预留和在途动作按 ExecuteAction 区分处置。State 按接管范围及 Ego 标明的冲突或 User 明确撤销的指令，阻止相关启动、提交与动作发起。交回本身不解除限制，须按 Resume 复核。Ego 停止发出冲突指令，Bot 与 Worker 遵从范围内的新决定，停止尚未执行的冲突动作。无冲突的工作按原约定继续。已发生的外部效果按真实结果保留。提出变更不解冻原约定，新的授权仍须单独核实。
5. 每次接管均由 Ego 按 AttributeInput 逐项归因。仅补充事实、未作新决定或直接终止事务也须记录结论，无需等待事务归档。归因不直接改写长期偏好。
6. User 交回后保留有效成果和最新决定。已终止的事务保持归档，受影响的活动事务交 Resume 核对恢复条件。尚未立项的信号按 Triage 处理。

**判读期间的限制。** 对 RunAssignment 启动、ProjectView 发放资料及后续解引用、RecordContracts 使决定或成果生效、ExecuteAction 发起，State 在实际操作边界与输入受理统一排序，按范围及依赖核对所有先到的未决输入。本地执行同样适用。无法排除冲突时仅暂缓相关操作。接管输入本身仍按第 2 至 4 步登记和裁决，执行所涉动作仍须核权。无关工作继续，必要的判读、留证和内部核对仍按现有权限进行，留证不使提交生效。资料本身不构成指令。判明无冲突后按最新条件复核即可发起。范围仍不明时由 Ego 仅就歧义请 User 裁决。中断、交回和重启均保留未决限制，恢复时按原事件接续。

Ego 分清本次办理、长期委托和职责变更的对象及生效范围，分别交 ObserveSignal 或 PromoteRole 更新。范围不明时先澄清，仅执行已明确获准的部分。

## [workflow] Resume · 恢复推进

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.CONTROL.RESUME, CONTRACTS.CONTINUITY.CONTEXT, CONTRACTS.CONTINUITY.UNBLOCK, CONTRACTS.AUTHORITY.RISK, CONTRACTS.CONTINUITY.RECOVERY

**Rationale**: 接管可能改变当前决定，既有成果与尚未解除的限制仍然有效。

**Steps**

1. 从同一事务记录取得交回范围、最新决定及已否决路线和理由。核对在途工作，异常、中断或效果不明时先交 RecoverAffair。
2. 沿用与新决定相容的成果。受影响的工单重新限定目标和资料，旧指令产生的冲突结果不得推进新方案。
3. State 按 Transition 重算限制，交回本身不解除阻塞。Ego 重核授权和现实依赖，满足条件才接续，不要求 User 重述背景，不重新启用已否决路线。

## [workflow] RecoverAffair · 异常与中断恢复

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.CONTINUITY.UNBLOCK, CONTRACTS.CONTINUITY.MONITOR, CONTRACTS.AUTHORITY.STOP, CONTRACTS.ASSURANCE.FAILURE_LIMIT, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.CONTINUITY.FITNESS, CONTRACTS.CONTINUITY.RESOURCE

**Rationale**: 没有收到回执时，外部动作可能已经生效。

**Steps**

Daemon 按 WakeAgents 提交中断与待核引用，工单按 RunAssignment 核对旧实例。Ego 自身中断时，仅继续无需新判断且所有前置条件仍可核验的授权工作。恢复时先从 State 核对待判读接管输入、最后已确认的决定、待决请求、新事件、监听缺口和在途动作。未提交的判断重新作出，遇并发更新按最新依据重判。发现错误归属交 Triage 纠正。

无关联事务时，沿用 RecordContracts 规定的原始依据。以下步骤中跳过 Transition 和 Resume，按原依据核实最新决定、执行资格、授权、依赖和已生效结果。确认仍有未完成工作才可接续，重新委派仍经 RunAssignment。

1. Ego 根据异常记录、在途动作及依赖关系确定影响范围。暂停受影响的步骤，保留原始请求、真实结果和仍有效的成果。无关工作按 Transition 的限制范围继续。涉及冻结异常或连续失败时，分别执行 ProtectAsset 或 RetryLimit。
2. 对重试核实原请求、派工和首次修正或复验的启动凭据，提交旧实例隔离、实际效果、可复用进度及剩余工作，交 RetryLimit 裁定计次和接续。涉及动作时按原引用核对 ActionGrant 记录及权威凭据，仅用获准查询核实，不重发试探。监听中断按 ObserveSignal 补查并标明缺口。
3. 已受理或已生效时沿用原结果，继续追踪尚缺的现实结果。确认未越界且无法再发起时按 ExecuteAction 关闭请求并释放预留。确认未执行且仍需办理时，按 ActionGrant 重核许可，以新请求关联原记录。部分生效时逐项区分已完成、未执行与未知部分，保留已发生的效果，不擅自撤销。
4. 未知部分保持未决，Ego、Bot 和 Worker 均不得换人、换请求或另开事务重复执行，也不得宣告成功。按 Transition 保留约定的现实等待和其他限制，需本人裁决时按 DecideAuthority 上报。内部待核查本身不构成现实等待。
5. 已归档时按 Transition 独立留证并核销，不恢复原业务。其余事务按 Resume 第 2、3 步核对成果与最新决定的相容性及恢复条件。更新受影响工单的 ProjectView 后才可接续。

**执行条件中断。** Ego 按 AssignWork 复核资格，按 RunAssignment 隔离失效执行，保留监听，按上述步骤核实效果和最后可靠进度。原工作已失效时只核实和留证。仍有效时按风险和期限安排接续，允许替代时按 AssignWork 验证接任者，经 RunAssignment 接替。无合格替代时报告缺口、影响和选项，需 User 决定时交 DecideAuthority。原执行者恢复也须重新验证，不得与接任者重复执行。

## [decision] DecideAuthority · 按后果决定可用权限

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.MONITOR, CONTRACTS.CONTINUITY.GOAL, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.AUTHORITY.RISK, CONTRACTS.AUTHORITY.LIMITS, CONTRACTS.AUTHORITY.ESCALATE, CONTRACTS.AUTHORITY.RESERVED, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.AUTHORITY.COMPOSITION, CONTRACTS.AUTHORITY.EXPIRY, CONTRACTS.CONTINUITY.EXIT_CRITERIA

**Rationale**: 同一事务中的不同动作可能产生不同后果，授权需逐项核对。

Ego 按实际后果判断可逆性、影响范围和敏感性，核对 User 保留事项、冻结约定确认者及授权范围。只有 User 能改变授权范围。委派不能扩大授权，动作可撤回也不能绕过保留决定。

**候选约束。** State 按 RecordContracts 从主体、对象、来源、用途、接收者、处理位置及实际关联范围取得通用和局部约束，不按入口过滤。Ego 补充语义相关项，逐项说明适用性、冲突及排除依据。确定适用的限制不得排除。接管改向或相关主体、动作、参数、对象、用途、接收者、位置、约束、事实或后果变化时，原结论失效，重新判断。

**业务效果归属。** 对可能重复的效果，Ego 按目标、实体、期次和预期结果比对跨事务、跨渠道及线下凭据。独立期次分别关联。Ego 与 State 按 RecordContracts 核对候选集合并查重登记效果。已实现则沿用结果，在途、归属存疑或效果未明时先交 RecoverAffair。登记不产生许可或预留。Watch 的确定性查询与基础告警按 ObserveSignal 确定效果引用，Ego 在启用前核定适用条件，无需逐次重新判断。

**合并约束**

1. 任一明示禁止、仅限提供选项或要求互斥时，不签发执行许可。说明冲突和可行选项，普通批准不能覆盖禁止。适用范围不明时先核实。
2. 对其余动作合并全部前置条件、审批和汇报义务。逐项匹配有权者、动作、对象、版本、接收者、时间与用途。一份明确决定可以覆盖其中逐项列明的要求。缺项只补所缺，不推定授权。
3. State 核对候选集合版本、逐项处理完整性、确定适用的限制、相容性和各项批准。同一动作仅保留一份有效结论及其版本、依据与未决条件。漏项、依据不足或版本变化时拒绝并退回 Ego 重判，仅沿用仍精确匹配的批准。签发及使用按 ActionGrant 重核。

| 适用授权 | 可以做什么 | 汇报或等待条件 |
|---|---|---|
| 静默自决 | 在授权范围内推进 | 保留记录，正常进展不主动打扰 |
| 事后汇总 | 在授权范围内推进 | 纳入约定汇总，列明结果与遗留问题 |
| 事前审批 | 准备方案和审批所需依据 | 等待 User 对对应动作作出明确决定，获批后重核范围 |
| 仅提供选项 | 说明可选方案及取舍 | 不执行候选动作，选择意向不自动扩大执行权 |

- Ego 本地读取与分析适用常设授权，调用 Tool 时按 ActionGrant 核实适用条件。不可逆操作、对外承诺须有 User 对本次操作的明确授权。敏感资料共享和外部使用须有相应 User 授权。按实际步骤分别核权，准备、选择不授权执行。已覆盖的用途不重复请批。保留事项未获批准时登记待决条件，关联事务交 Transition。
- 重大风险、高度不确定、触及红线或需本人取舍时，暂停受影响的动作，向 User 说明缘由、影响、选项和关键权衡。有关事务的阻塞与待决条件一并交 Transition。沉默不能代替批准。

**待决事项复核**

Ego 标明决定对象、范围和适用版本。State 在请批前按 RecordContracts 复用匹配的有效决定或待决请求，仅对缺项新建请求。不同入口和关联事务共用同一请求引用。无事务时按 RecordContracts 直接关联原始依据，立项后沿用原引用。按 WatchTiming 跟踪约定提醒和期限。收到决定后按原目的继续分诊或审查，拒绝时停用该路径。原目的消失时撤出，禁止以迟到答复恢复。

1. Ego 在约定到期、对象或依据变化、接收裁决和恢复执行前核对请求的当前版本与适用条件。独立的设岗、职责和偏好申请同样适用。未约定期限时不自行设置超时裁决。
2. State 按版本撤出失效选项并留存原因，拒绝将迟到答复套用到新版本。保留仍适用的选项和限制。若动作仍有必要且缺少批准，继续停止并按新依据请批。失效不产生批准、否决或终止记录。
3. Ego 复核目标与可行路径，必要时按 CloseAffair 判断是否退出。State 对所有关联事务一并更新待决条件，再分别按 Transition 重算，期间不得短暂放行。

## [interface] ExecuteAction · 受限动作

Implements: [Component: COMPONENTS.Infrastructure.Tool]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.MONITOR, CONTRACTS.CONTINUITY.TIMELINESS, CONTRACTS.AUTHORITY.STOP, CONTRACTS.AUTHORITY.PRIVACY, CONTRACTS.AUTHORITY.LIMITS, CONTRACTS.AUTHORITY.ACTION_INPUT, CONTRACTS.CONTINUITY.COMMAND, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.AUTHORITY.COMPOSITION, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.CONTROL.TAKEOVER, CONTRACTS.ASSURANCE.REVIEW_REQUIRED, CONTRACTS.CONTINUITY.RESOURCE, CONTRACTS.CONTINUITY.IMPACT, CONTRACTS.CONTINUITY.FITNESS, CONTRACTS.CONTINUITY.BUNDLE

**Rationale**: 在实际产生外部效果的位置核验授权，避免上游误判直接造成承诺。

**预留与发起共用条件。** 两个时点分别按实际参数重核 ActionGrant、执行资格、最新决定、全部前置条件及依赖版本、AssessImpact 复核结论和 AllocateResource 容量。依赖证据包或成果时，分别按 MaintainBundle、ReviewGate 核验当前用途的放行依据。缺项或失效时停止，预留不替代发起核验。

```text
execute(必需的确定性参数〔含动作引用〕, 授权令牌)
  → 成功(结果, 凭据) | 拦截(原因) | 失败或结果待核实(证据)
```

1. 仅接受必需的确定性参数和授权令牌。动作引用只用于内部定位及查重。夹带事务意图、决策理由、推理过程或偏好档案片段一律拒绝。
2. 按 RecordContracts 处理重复请求，不再发起。Tool 对所有新请求按 ActionGrant 核实实际调用，包括 Ego 直接调度的动作。远程模型按外部服务核验，另遵守下述远程认知输入限制。发送正文、附件及可解析引用须符合该接收者的授权，脱敏检查通过不能代替外发许可。涉及成果时，按 ReviewGate 核对实际用途及对应条件。
3. ActionGrant 核验未通过时拦截并记录原因，不泄露资料。Tool 依据实际访问路径与后果核实必要的停止、防重和结果核对能力，缺失或不明时拒绝执行，仅可另行办理获准的准备工作。令牌缺失、失效或范围不符时交 DecideAuthority 复核。仅对可补授权的缺项请批，禁止项只报告限制和可行替代方案。待决和阻塞条件交 Transition。涉及锁定资产越权时按 ProtectAsset 处理。
   通过 ActionGrant 纯本地读取与计算核验的调用可免效果预留与核销。保留必要审计，返回前按 Takeover 重核限制、当前访问范围、依赖版本、资源上限和适用的 MaintainBundle、ReviewGate 放行条件。内部记录变更经 RecordContracts 受保护提交。其余调用继续以下步骤。

4. State 不可分割地重核上述共用条件，按 DecideAuthority 关联的效果、实体及业务轮次查重，在同一次操作中按 AllocateResource 预留必要的实体、效果、容量和许可。需要效果引用但缺失或关联依据已变时退回 DecideAuthority。相同效果已预留、在途、未知或一次性变更已完成时拦截重复请求。任一条件失败均不新增占用、不消费许可、不释放已有占用。预留仅供本请求使用，仍可停止。
5. 发起以动作首次脱离本地单方停止能力为界。Tool 在此边界与 State 按同一顺序裁定发起和限制变更，按 Takeover 核对接管限制，Watch 动作同样适用。不能排除冲突时暂缓发起，保留预留直至接续或关闭。限制解除时仅未关闭的原请求可接续本步，重复调用仍按第 2 步处理。发起前再核本请求的预留归属和全部共用条件，不允许在最后核验与越界之间插入已生效而未处理的撤权、禁止或冲突指令。无法保障时不得发起。依据变化先停止并交 DecideAuthority 复判。

   **发起前关闭。** 原请求受限或许可失效时，State 仍可依处置依据或原发起者申请关闭。State 与 Tool 保证关闭和发起只能有一项生效。确认未越界且已阻止原请求再次发起后，State 在同一次更新中关闭请求并仅释放该请求的预留，不消费许可，不恢复失效授权。已发起或先后不明时不得按此释放或改发，按第 6、7 步处理。
6. 越界时登记发起并消费对应许可，保留效果占用。Tool 仅向外部传递获准的必要参数，内部动作引用、授权令牌和核验记录均不外发。Tool 不保留跨动作私有状态，返回实际结果与凭据。State 记录实际结果，确认效果已决后结清动作预留并保留一次性变更依据。持续占用和实际消耗按 AllocateResource 单独核实。
7. 中断导致越界与否或先后关系不明时，保留占用、冻结本次许可使用状态，禁止复用和再次发起。已越界后改向、失败或结果不明均交 RecoverAffair。核实已越界时补记发起及消费，同一请求只记一次。无法核实时保持未决，不推定取消、成功或未执行。

**远程认知输入。** Ego 从获准的 ProjectView 中确定本次任务目标、必要材料和可披露的执行约束，核对组合披露风险。可将生效偏好落实为具体输出要求，不得携带档案摘录、形成要求的内部理由或可回查内部记录的引用。State 将获准内容版本及其依赖绑定到当前执行实例、用途、服务接收者和位置。Tool 仅按此版本传递确定的调用参数，逐次核对实际内容和外发许可。视角可读不代表允许外发。内容不符、依据失效或无法隔离时拒绝调用，交 Ego 重新裁剪或改派。模型输出按原工单处理，不能自行授权后续动作。
