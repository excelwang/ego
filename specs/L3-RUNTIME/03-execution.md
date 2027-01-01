---
version: 1.56.0
---

# L3 · 委派、资料与执行

具体办理由 Ego 按有效办理决定指挥，直接响应统一反馈闭环的适用触发。交付和实际效果沿原依据返回 [ReconcileResponsibilities](01-affairs.md)，涉及目标或投入变化时经 AssessImpact 触发战略复核。Ego 持有完整的管理记录。工单只读取本次任务所需内容，按 RecordContracts 限定用途和交付范围。

## [decision] AssignWork · 选择最少必要的执行者

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.ATTENTION.USER_ACTION, CONTRACTS.CONTINUITY.COMMAND, CONTRACTS.CONTINUITY.DIVISION, CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.CONTINUITY.FITNESS, CONTRACTS.CONTINUITY.CONTEXT, CONTRACTS.ASSURANCE.ORGANIC_STRUCTURE, CONTRACTS.CONTINUITY.PROFESSIONAL_EXPERIENCE, CONTRACTS.ASSURANCE.HANDOFF

**Rationale**: 从最小可行办理方式出发，组织变化须解决实际职责、独立性、权限或接续需要，并有相称收益。

Ego 先按目标辨明本人必须或值得亲自完成的部分。需要本人决定、补充信息或行动时按 [RequestTakeover](02-control.md) 协调。本人主动或应邀接管均不建立 Job，不赋予其他参与者额外资格。以下分工适用于自主推进的部分，包括可代办的准备与后续工作。与已生效的本人控制或已核准的本人办理安排冲突时不派工、不直调。

涉及限本地或受限资料时，先按 [CheckLocalExecution](07-confidential-admin.md) 核实条件。按 ReviewScope 核定验收需求，在指定办理者范围内按实际用途选择执行方式。不得以拆分、代办或直调越过限制。

| 条件 | 办理方式 |
|---|---|
| 本人限定办理者 | 只在指定范围内选择。仍须满足下述条件，无法兼顾时暂停受限部分并报告 |
| 参数和检查条件均确定的原子动作 | 允许直调时 Ego 可按 ExecuteAction 调度获准 Tool。写入另核授权 |
| 独立验收或无事务独立核验 | 另派未参与相应执行、符合资格与隔离要求的 Worker。无合格人选时保留待核项，不以业务专属职责或代办资格替代 |
| 原活动所需的认知取证 | 复用已覆盖取证的有效委派，否则沿原活动依据单独委派。适用专属职责时按下述专属与代办规则办理，其余可复用合格 Avatar，默认委派一个 Worker |
| 业务认知执行落入已生效的专属职责 | 即使只办一次也交对应 Avatar。职责归属冲突先厘清 |
| 无专属限制的业务认知执行 | 可复用职责匹配的合格 Avatar，其余一次性任务默认一个 Worker |
| 目标、独立判断或权限边界无法兼顾 | 只拆分冲突部分。执行者不得兼任同一成果的独立验收者 |

**临时代办。** 承担专属职责的 Avatar 无法办理时，只有原约定明确允许替代且符合指定办理者限制，Ego 才可在原范围、期限内委派合格的 Worker 或其他 Avatar。记录原职责版本、替代依据和终止条件。否则暂停受限部分并报告。代办不移交长期职责、偏好维护资格或原工单权限。在途工作按 RunAssignment、RecoverAffair 核清效果、隔离旧执行后接替，沿用原验收轮次，涉及重试时仍受 RetryLimit 约束。原任恢复也不得并行重办。

Ego 按风险、复杂程度和验收需要组合办理方式。认知执行默认一单。需持续跟踪时按项保留进度和后继，无需执行者常驻。仅在独立交付、验收、权限边界或依赖接续有需要，或独立价值足以抵偿协调成本时增加协作或阶段。阶段无需都有外部动作。各部分均可在授权内直调符合上表条件的 Tool 采证。多项证据按 MaintainBundle 核齐，能引用原记录即不另建包。等待沿原依据按 TrackContinuation 接续，事务的现实等待另按 Transition 登记。

Ego 在授权内安排检查，不重复请批、不代办认知执行。Ego 以取舍依据、委派目标、执行反馈和核实结果为线索复核规划，改进工期估计和安排。反馈不构成 User 意愿或偏好变更。有长期分工价值时才按 Emanate 提议调整。可复用的方法按 [MaintainExperience](05-reflection.md) 引用，积累经验不要求另设角色。禁止纯转派、传话或汇总的中间管理层，领衔 Avatar 须承担专业工作。简化组织不降低授权和验收要求。

**协作范围。** 需要多方执行时，Ego 随委派标明各自交付责任、可协作的职责与事项、适用资料、依赖、适用的投入上限和须上报的条件。披露范围按 DecideAuthority 核定。执行者自行判断需要查阅的专业资料和待澄清的问题，不为传话增派人员。

**派工与复验。** Ego 在派工前及职责、执行环境、工具或授权变化时，按实际操作核对所依赖的职责或维护资格版本、专属限制及适用的代办条件、可验证的能力依据、处理位置、权限和独立性。登记或获批不能证明能力，读权限与读取成功均不能证明可写。State 记录验证范围、时点与依据。缺项或失效时停止依赖该项的派工、资料发放和执行，交 RecoverAffair。仍合格的工作可继续。复验通过后仍须核对原有授权和恢复条件。

**工作依赖与阶段调整**

1. Ego 按实际工作和已确认约定，指出各步骤启动或接续所需的成果、版本、用途及交接条件，沿原办理依据记录。只在成果能独立验收且关键背景可完整交代时设阶段。阶段的排列不产生先后要求。
2. 设阶段时从 SharedRecord 引用事务意图、有效约束、冻结约定和决策台账，核对相关的已选路线、否决理由及接管决定。在继承的约束内确定阶段目标、完成标准、责任方和必要证据。冲突、依赖成环而无法推进或缺少必要依据时，标明缺口并澄清或调整，涉及冻结约定按 RequestChange 处理。
3. 步骤开始、接续或所依赖的决定变化时，核齐必要输入，按 Handoff 逐项核对所依赖的成果。条件不满足时限制相应步骤及其依赖。按 ProjectView 更新受影响工单的只读资料。阶段只保留对上层记录的引用，不能将整份决策台账交给执行者。
4. Ego 在实际协作条件、结果依赖或风险变化时仅调整受影响的结构。拟拆分、折叠阶段或结束无必要的委派时，沿用原目标、标准和已验收成果，核对在途工作、权限及仍需保障的独立验收和交接。涉及冻结约定按 RequestChange；涉及结束、接替、撤权或效果未明按 RunAssignment、RecoverAffair 等原流程核清。State 按 RecordContracts 同次核对旧新范围、引用、原决定及有效版本，停止已撤出结构的新派工并登记剩余接续依据，保留历史和限制。不得以折叠阶段跳过仍适用的 Handoff 或 ReviewGate；结构不变时无需额外决定、记录或复核。

## [workflow] RunAssignment · 委派、启动与结束

Implements: [Component: COMPONENTS.Infrastructure.State]
Implements: [Role: ROLES.Action.Worker]
Implements: [Role: ROLES.Action.Avatar]

> Covers L1: CONTRACTS.CONTINUITY.JOB_EXECUTION, CONTRACTS.ASSURANCE.EVALUATION, CONTRACTS.CONTINUITY.GOAL, CONTRACTS.PREFERENCE_AUTHORITY.WORKER_READ_ONLY, CONTRACTS.ASSURANCE.FAILURE_LIMIT, CONTRACTS.ATTENTION.FILTER, CONTRACTS.CONTINUITY.PROFESSIONAL_EXPERIENCE, CONTRACTS.ASSURANCE.VERIFY, CONTRACTS.CONTINUITY.ROLE_SCOPE, CONTRACTS.ASSURANCE.HANDOFF, CONTRACTS.CONTINUITY.FACT_OWNER, CONTRACTS.CONTINUITY.COMMAND, CONTRACTS.CONTINUITY.BUNDLE

**Rationale**: 同一执行者可承担多项工作，每次执行只继承本次委派的权限。

派工、启动、领取、资料发放和交付生效时由 State 分别按 [EvaluateConstraints](09-rules.md) 组合适用判据。一次委派不能替代后续核验。

**业务派工查重。** Ego 按目标、交付范围、标准及已有进度确认工作引用和依据，区分执行、独立评审及各自获派范围。首次办理以原委派为准，正式重试按 RetryLimit 关联原工作，接替沿用原次。归属未明时暂停可能重复的派工。不同入口、工单编号或执行者不能另立同一工作。

**Steps**

1. State 按 RecordContracts 核对活动依据，业务派工另核业务准入，对工作集合执行条件提交。按工作引用、职责、适用轮次与重试引用查重。分诊按 Triage，维护、取证、核验和同轮补核按下文查重。核验 AssignWork 确认的委派和相应资格版本、适用的代办条件、能力、授权及适用的事务和交接限制。Avatar 须仍有有效专业职责或领域维护资格，单凭身份或历史工单不得受派。独立评审及补核另核实际评审者为符合 ReviewScope 的 Worker。正式重试按 RetryLimit 关联请求，首次启动前须有有效预留。按 AllocateResource 预留所需资源，与工作及唯一有效执行引用一并登记。
2. State 按 RecordContracts 重核活动依据及适用的业务准入条件，确认委派有效且符合生效的急停与接管限制，Daemon 才按执行引用向宿主请求一次启动。进入或接续任务前 State 再核上述条件、实际身份、位置与隔离，按 Handoff 核齐当前步骤依赖的成果及适用的交接条件，绑定工单、执行引用、ProjectView 和权限。本地实例在 ClaimLocalWork 领取时完成绑定。正式重试按 RetryLimit 核验启动与计次。重复实例或任一核验失败均不得进入任务。
3. State 和 Tool 每次访问、提交和动作发起均核验当前绑定与适用版本，使用上游成果时重核本步骤、接收者及用途对应的放行版本。宿主隔离上下文、文件和网络，禁止跨工单读取或绕过受控入口。命中已生效的提交暂停时仅按 Takeover 的隔离计算条件保留进度。授权或隔离失效时立即阻断相关访问与执行。
4. State 核对交付者、范围与版本后留存交付依据，生效前按 Takeover 和 RecordContracts 重核，Ego 按原委派核实内容。结束、中止、撤权、接替或按 Transition 归档时，State 同时停用对应委派、启动资格和执行绑定，保留历史启动凭据，按 TrackContinuation 移交未结责任。Daemon 取消排队启动、停止运行实例并清理临时环境。按 AllocateResource 核销实际用量并释放已确认未用的部分。迟到结果只留证，真实外部效果仍须核实。
5. 启动回执丢失、停止未确认或执行中断时保留占用，交 RecoverAffair。确认原工作仍获准继续、旧执行已隔离且影响已核清后，Ego 方可安排接替。State 核对原进度和接替依据，沿用原工作与适用轮次，另建执行绑定。已结束的委派不得重启。执行进度随 Job 保存，事务生命周期仍按 Transition 裁定。

**同轮补核。** 原评审结束或按 ReviewGate 换版后，Ego 仅对正式验收的 ReviewGate 待核项提交满足补核条件的新依据。State 在派工时核对目标、轮次和待核项，确认本轮尚无正式结论，按项和成果、标准、补核依据版本查重。重复送达复用进度，新依据并入同项有效委派。须新派时仅补缺项，沿用原工作、轮次、适用的重试引用与有效证据，启动时重核独立性与权限。

**独立维护。** Ego 依据 RecordContracts 委派 Avatar。State 按维护依据、身份、操作与版本查重，复用有效绑定。ProjectView 仅提供本项获准资料，不授予业务权限。待批可结束实例，获批后按新操作重新绑定。资格失效或中断按委派结束与中断规则处理，未生效变更保留原依据。

- 偏好维护以 DomainPlaybook 的领域标识、当前维护者和资格版本为准，另核本次 Job 绑定。Avatar 按 DomainReflection、PreferenceWrite 或 TransferPreference 办理。未生效的职责提案不提供维护或访问资格；必要的接收条件核验沿原获准活动办理。
- 事实维护按 ReconcileFact 核验获指定的 Avatar、当前维护资格与范围，以事实、归属版本和本次核实依据区分工作。经 SharedRecord 报告差异，事实值仅经 ReconcileFact 更新。事实维护与档案维护的资格不可互用。
- 专业方法按 RecordContracts 区分提炼、验证和重验，核对 Avatar 对该方法的职责版本及本次操作依据。验证或重验按候选版本、待核项和材料版本查重，启动无须已有验证结论。已有业务委派覆盖本次操作时复用其绑定，否则可按 MaintainExperience 单独委派。偏好或事实维护资格不能代替专业职责。

**单独取证。** Ego 沿原活动的有效依据明确证据缺口、获准来源、用途与范围。State 按 RecordContracts 核对原活动的专有条件及版本，按原依据、待查项、用途和材料版本查重，复用仍匹配的进度与成果。事实维护核对事实与归属，目标复核核对跟踪资格与本次复核责任，归档后查证核对未结效果及责任。无需为取证建立事务或 Fact。确需新增业务办理时交 Triage。

认知取证属于执行。需要派工时，Ego 按 AssignWork 选择执行者，绑定原依据，按 ProjectView 提供资料。受派者经 SharedRecord 向原活动提交出处、证据、差异及候选解释。原流程按 ReviewScope 核实后采信，须独立核验时另派未参与相应执行的合格 Worker。原用途撤出、依据或资格失效时停用对应绑定，迟到结果仅留证。

**无事务独立核验。** Ego 按 ReviewScope 另派未参与执行且满足累计隔离要求的 Worker。State 按 RecordContracts 的核验依据、核验项及实际补证或修正版本查重，复用有效进度或结论。待核须补齐所缺条件或有中断接续依据。隔离失效时，已核实的泄露范围及符合 ReviewScope 的新评审者和隔离方案可作为补核依据。未达标仍成立时须有修正依据，换人或换编号不能重发相同核验。仅在 ReviewScope 确认继续投入后派发。按 ProjectView 发放资料，按 VerifyResult 核验，经 SharedRecord 回交。核验不继承原工单的业务或维护资格。

**业务与分诊。** Worker 分诊仅向原信号提交归属或价值意见及依据，不立项、决策或执行业务动作。独立评审按 VerifyResult 办理。Worker 不反省或写偏好。Avatar 的领域档案修订另经维护委派和 DomainReflection，领衔阶段仍由 Ego 组织验收。

- 经 ProjectView 取材，普通执行按 ResolveRules，机要处理按 CheckLocalExecution 的结论办理。专业问题按 HandleReport 在获准范围内直接澄清。
- 事实冲突交 ReconcileFact，约定矛盾或不可行时暂停并交 RequestChange。动作经 ExecuteAction，缺口、异常、结果与求助按 HandleReport 反馈。
- 经 SharedRecord 提交成果引用、证据、阻碍及已排除做法，交付或中止时附用量、占用和停止依据。原始过程留证，未验收尝试不作里程碑，结束后不保留私有过程记忆。

## [algorithm] ClaimLocalWork · 本地执行与事务性领取

Implements: [Component: COMPONENTS.Infrastructure.State]
Implements: [Component: COMPONENTS.Infrastructure.Tool]

> Covers L1: CONTRACTS.CONTINUITY.DURABILITY, CONTRACTS.ATTENTION.BUDGET, CONTRACTS.CONTINUITY.JOB_EXECUTION, CONTRACTS.CONTINUITY.RESOURCE, CONTRACTS.CONTINUITY.RECOVERY, CONTRACTS.ASSURANCE.FAILURE_LIMIT, CONTRACTS.ASSURANCE.VERIFY

**Rationale**: 本地进程可能在返回启动回执前退出。需要可靠判定是否已启动时，以执行体进入任务的持久转换为启动点，恢复时可以查证，无需猜测进程执行过多少指令。

```text
claimLocalWork(工单或动作引用, 工作与步骤, 输入版本, 执行代次, 就绪实例, 适用的重试请求)
  → 可临时计算 | 已进入(启动凭据) | 已有进度 | 拒绝(原因) | 待核(提交标识)
```

**临时计算。** 仅对符合 CommitHistory 临时等级的本地直调，且无需新绑定、占用变化或一次性许可时，使用 ExecuteAction 提供的身份、位置、隔离、访问、急停与资源凭据核实当前条件，记录本地审计后可计算，无须领取任务。返回前重核限制，审计包含动作、版本、时点和结果或中断。可丢弃的临时结果不构成已办理或已验收凭据。涉及持久控制或实际资源变化时，先完成相应等级的提交。任何正式重试与工单首次进入均须执行以下领取。

**事务性领取。**

1. **就绪。** 由已到达任务入口的本地实例或直调本地计算的 Tool 领取。Daemon 不代领。排队、拉起进程、核权、准备输入和预留均不算启动。就绪与运行只描述本次执行，不改变事务生命周期。
2. **条件领取。** State 按实际工作和步骤查重，核对当前执行代次、实例身份、输入版本和未关闭状态。委派重核 RunAssignment 的启动准入、位置和隔离条件，直调重核 ExecuteAction 的共用条件。同步核实有效限制和 AllocateResource 额度。换实例或换入口不产生另一份工作。
3. **原子进入。** State 在同一提交中核实当前工作版本及启动条件，将就绪转为运行、绑定执行实例、登记启动凭据并更新接续责任。正式重试同时核验 RetryLimit 的启动及计次条件，首次启动同次按 ReviewGate 分配复验轮次，任一条件失败均不进入。以 [CommitHistory](06-records.md) 的实际提交点为启动时点。授权和时限须覆盖该时点，提交未明时先查原结果。实例须确认本次提交及绑定仍有效才可计算。重送仅返回当前有权查看的原凭据与进度，禁止再次启动或恢复过期绑定。
4. **中断查证。** 回执丢失先按提交标识核对可信历史。已提交则保留启动事实，即使尚无产出。仅在能证明本次执行从一开始就受可核实的领取协议约束、确认未提交且已阻止迟到领取时，才可据此判定未启动。缺少领取记录本身不足以排除启动。无法核实时保留占用和查证待办。
5. **接续。** 可复用进度按工作、步骤、输入版本和执行代次留存检查点。RecoverAffair 核实旧执行已隔离、实际影响和检查点适用性后，新实例按领取条件重核并绑定新代次，关联原启动凭据。无可复用进度且必须重来时，正式重试按 RetryLimit 的不可接续规则结清。实际机时和费用按凭据单独核销。

本地领取只证明进入任务。工单内的工具调用仍按 ExecuteAction 核验。使用外部服务或产生业务效果时，实际发起与结果仍分别由 DispatchAttempt 和 ReconcileAction 核实。

## [interface] SharedRecord · 活动记录与实体引用

Implements: [Component: COMPONENTS.Infrastructure.State]
Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.CONTINUITY.FACTS, CONTRACTS.CONTINUITY.FACT_OWNER, CONTRACTS.AUTHORITY.DISPATCH, CONTRACTS.CONTINUITY.FACT_CONFLICT, CONTRACTS.CONTINUITY.CONTEXT, CONTRACTS.CONTINUITY.CONTEXT_FLOW, CONTRACTS.CONTINUITY.PROFESSIONAL_EXPERIENCE, CONTRACTS.ASSURANCE.ORGANIC_STRUCTURE

**Rationale**: 同一实体只维护一份当前状态，历史决定仍需有据可查。

```text
resolve(活动依据, 原生来源, 对象标识, 获准用途, 适用时点) → 唯一实体引用、归属版本及当前状态 | 待核或冲突(缺口) | 拒绝
record(原活动依据及版本, 用途, 有权提交者及适用的工单绑定, 提交内容及凭据引用) → 更新后的记录 | 拒绝及原因
```

**实体归属。** 仅供当次任务参考且不涉及共享、持续维护或受控操作的临时观察可直接引用出处，无需建立实体和事实档案。resolve 仅解析，不预留或登记。State 按 RecordContracts 核实原活动依据、版本、有效用途及权限。目标复核、规划、长期委托、监听和独立维护等沿各自依据解析实体，无须先有事务或新信号。解析结果不附带读取原件或执行业务的权限。Avatar、Worker 还须具备 RunAssignment 的当前绑定，解析结果经 ProjectView 裁剪。record 只允许下列各用途的提交，不授予实体登记权。

1. 可信原生标识在对应来源内唯一且无冲突时，State 可直接匹配已有对应关系。其余情形由 Ego 核对各来源、对象特征及适用时点，说明同一、不同或存疑的依据。文件名或哈希相同不足以合并。归属未明时保留来源，按 AssessImpact 暂停依赖该归属的使用、占用和一次性操作。
2. 登记时按 RecordContracts 对所有可能对应的实体及来源关系查重，不能按入口分割候选。State 仅在归属明确后复用已有实体或登记唯一新实体，版本冲突退回重核。共享实体不合并目标或效果，不改变权限或事实维护者。
3. 新依据表明已登记的实体应合并或拆分时，Ego 先暂停冲突操作，仅复用 RecoverAffair 的效果核查步骤，核对在途效果、已有消费、占用和冻结引用，提交逐项归属及理由。State 按 RecordContracts 核对受影响的实体、Fact 集合及归属版本，按 ReconcileFact 同次切换已核实的对应关系、事实归属和写权，保留旧引用、原凭据及纠正历史，同步按 AssessImpact 标记依赖。无法定位的效果或占用保留原限制并约束全部相关候选，核清前不得释放、重复分配或重发。纠正本身不恢复已消费资格，不改写冻结或归档记录。

**提交与引用。**

- State 按 RecordContracts 核验原活动的有效依据、版本、提交者、用途与权限，受派者另核当前工单绑定。意见、报告、证据和阻碍关联原活动，缺口交 Ego 核实。无事务的分诊、取证、维护和独立核验直接沿原依据提交。目标复核引用本次复核责任，归档后查证引用未结责任。无事务核验结论按 ReviewGate 关联实际核验工单。上述反馈不改写源记录、事实或档案，不作业务交付，也不重开已归档事务。
- 提交涉及事务办理时，State 另核 Triage 确认的现行归属及版本，按 RecordContracts 核验适用的业务准入，拒绝使用旧归属产生新的办理效果。每件事务唯一保留意图与投入标准、约束与冻结约定引用、整体完成标准、关键决策及理由。关联授权、进展、阶段、工单、已排除做法和接管记录。Ego 统一提交事务决定，涉及 User 裁决时保留按 Takeover 处理的原始依据，Avatar 与 Worker 提交成果和建议，不能代写决策。
- Avatar 和 Worker 经 State 提交实体引用与反馈，业务执行中的专业问答按 HandleReport 关联原工单。接收方通过 ProjectView 取得所需信息。同一阶段、换人或跨阶段均不得点对点传递管理上下文，包括片段、摘要和引用。接收上游成果时按 Handoff 沿接收步骤或所需的交接封包核对放行依据。
- 成果责任方随进展把影响接续的专业结论、适用前提、已排除做法及依据记入本工单或成果，区分待验证假设和未决问题。使用方标明实际采用的来源与版本。依赖集合时，Ego 按约定明确时点要求，执行者随结论提交 [TrackQuery](06-records.md) 的集合依据。依赖衍生证据时，按 CheckProvenance 保留各项主张实际采用的输入与变换依据。普通问答无需逐句写成决定。涉及共享事实或冻结约定的差异分别交 ReconcileFact 或 RequestChange，不能用对话改写。
- 外部事实以原生来源为准，个人事实与正式制度按适用期间引用，不以旧凭证推定当前值。事实矛盾或缺证按 ReconcileFact 处理。实体当前状态、适用时点的事实和锁定版本分别可查。
- 实体状态变更经核实登记后，相关活动按权限立即可见。受同一原子提交控制的一次性变更跨入口至多生效一次。外部唯一性限于经核实的接收方幂等保障。其余外部或线下效果按 ManageEffect 拦截已知冲突，逐次保留实际后果并核权补救。历史凭据按当时的引用保留，不作为另一份可写状态。State 保留决定、证据、产物、交接与动作实际采用的来源版本、用途及适用期间，支持按来源反查。

## [workflow] ReconcileFact · 事实核实与唯一维护

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]
Implements: [Role: ROLES.Action.Avatar]

> Covers L1: CONTRACTS.CONTINUITY.FACT_OWNER, CONTRACTS.CONTINUITY.FACT_CONFLICT, CONTRACTS.CONTINUITY.FACT_REFERENCE, CONTRACTS.CONTINUITY.REABSORB, CONTRACTS.CONTINUITY.FACTS, CONTRACTS.CONTINUITY.COMMAND

**Rationale**: 同一事实在不同期间可有不同取值，收到资料的顺序不能决定哪条适用。

**Steps**

单次任务内的观察随原始依据留存。需要跨任务共享、持续维护或更新个人事实时，先核对已有记录，再按下列步骤办理。临时观察不得替代现行事实、跨来源查重或资源及一次性效果核验。

1. Ego 沿原活动依据按 SharedRecord 核实对象，按属性、来源和适用期间跨来源查重。个人事实只由 Ego 维护。非个人共享事实由 Ego 指定自己或合格的 Avatar 维护。外部事实和正式制度保留原生权威，引用不转移维护权。

   - 已有等效记录时沿用其归属和历史，不同期间分别核实。维护者缺位时按原记录办理接替。不得借变更来源、期间或标识重复登记或恢复已撤资格。对应关系不明时保留差异，先核实归属。
   - 合并或拆分实体时，Ego 按更正后的对象、属性、来源和适用期间重核事实是否等效。State 在 SharedRecord 的同次提交中停用冲突或归属未明的旧写权与绑定，推进相关归属和集合版本。等效事实只保留一份现行归属，按下述条件核实唯一维护者或登记缺位。拆分不复制写权。无法定位的记录保留原依据，限制候选范围内的写入与依赖使用，禁止借首次登记绕过。值有分歧时按下述差异处理，保留各期原值、来源和未决问题。
   - 首次登记时，Ego 提交新建标记、原活动依据、查重所用的候选集合版本和初始维护者。State 按 RecordContracts 同次核对集合版本、无等效记录的依据和维护资格，建立唯一 Fact 及初始归属并更新相关集合版本。并发冲突时重读并重新匹配。登记归属本身不确认事实值，也不授予资料访问权。

2. Avatar 或 Worker 发现不一致时经 SharedRecord 提交相互矛盾的资料引用、出处和受影响步骤，暂停依赖未决事实的工作，不另立副本。不同期间的记录按办理依据选取。同一期间无法判明时保留各方证据，不按到达时间覆盖。
3. Ego 在授权内查验依据。确需 User 判断时按 DecideAuthority 上报，获得决定后仍须核实对应事实。未核实的差异保持待核，不用审批、推断或用户偏好代替事实依据。
4. 采用专业判断前按 ReviewScope 确认核验要求。唯一维护者按 RecordContracts 提交核实依据、适用期间及当前归属与事实版本。State 在同一次提交中核对资格与版本。由 Ego 维护且依据齐备时可随首次登记提交事实值，以本次核实的初始归属和新建标记为准。提交者为 Avatar 时，State 另核下述条件和 RunAssignment 的有效绑定。拒绝越权、版本冲突及重复现行记录。变化同步交 AssessImpact 标记受影响引用并复核，冻结历史保持原貌。
5. 事实更新不触发长期偏好修订。若依据来自 User 接管，Ego 可另按 AttributeInput 判断是否反省。未决事实冲突同样交 AssessImpact。

**维护与取证。** Ego 在自己的维护范围内可按 AssignWork 直接调度已获准且参数与检查条件均确定的工具动作。取证涉及认知执行时按 AssignWork 和 RunAssignment 委派。单独取证不取得事实写权。Avatar 在归属生效后经 RunAssignment 取得独立维护工单，首次写入事实值也须核对绑定。关联事务全部归档后仍沿用有效归属，按 RecordContracts 核实维护依据，不沿用旧业务工单或另行立项。涉及已归档交付的纠正工作按 AssessImpact 另行处理。

**非个人共享事实的维护资格与执行绑定。** Avatar 须在 RoleRegistration 中仍有有效专业职责，或在 DomainPlaybook 中仍有领域维护资格。指定、派工和写入时核对适用依据及版本。事实归属、资料访问和本次委派分别核验。

- 指定或更换维护者时，Ego 核对事实范围、来源、未决差异、候选人的维护资格与必要访问权限。State 核实接任资格。首次登记按第 1 步办理。已有记录须在同次提交中核对事实及归属版本，更新唯一归属和相关集合版本，拒绝旧归属提交。并发变化退回重核，不自动转授资料权限或偏好维护权。
- 维护资格仍有效时，工单结束、中断或绑定失效按 RunAssignment 处置。拒绝旧绑定提交，保留维护者和归属版本。仍需办理时核实接续条件或另行委派，同一 Avatar 须凭有效绑定提交。
- 事实维护资格失效时，State 同次停用相应写权和维护绑定，逐项切换至已核准的接任者。不能立即切换的，推进归属版本并登记缺位，按 TrackContinuation 由 Ego 跟进指定。缺位期间无人可写，仍可提交差异。保留原值、适用期间、原生来源、历史与未决差异。仍有效的事实可按权限引用，依赖待核事实的步骤暂停。

## [workflow] AssessImpact · 依赖变化与判断复核

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.IMPACT, CONTRACTS.ASSURANCE.JUDGMENT, CONTRACTS.AUTHORITY.ESCALATE, CONTRACTS.CONTINUITY.RESPONSIBILITIES, CONTRACTS.CONTINUITY.FULFILLMENT, CONTRACTS.CONTINUITY.PROFESSIONAL_EXPERIENCE

**Rationale**: 原始事实没有换版，新证据、适用期限和实际用途仍可能改变原结论的适用范围。

**判断形成时。** 对足以改变重要取舍、授权适用或结果认定的判断，Ego 沿原决定区分核实过的事实、推断和待核前提，说明适用范围、主要不确定项，以及哪些观测、期限或偏差需要重判。专业判断引用执行者的依据，必要的独立核验按 ReviewScope 办理。State 核对原约定、所用证据和可确定的必要条件，登记实际依赖和适用的复核时点。假设可供比较，不能证明动作前提成立或目标达成。低风险且易纠正的日常判断沿原单留证，无须逐项新建复核工作。

**触发与拦截。** State 在关联记录变化、条件到期、恢复和依赖该判断的操作生效前，按当前时点核对已登记的必要条件、版本、证据及明确的偏差判据。即使无新事件或 Ego 未响应，已失效、出现可核实矛盾或到点仍缺必要证明的判断也不能继续放行。仅有语义疑点时保留原始依据供核实，未处理的接管提示仍按 Takeover 办理。Ego 取得反证、发现实际结果重大偏离预期或查明新关联时，即使原记录版本未变也须提交受影响的判断和范围。

**Steps**

1. **限制使用。** 目标、承诺、长期委托、现行安排、实体归属、关键事实、约定、集合依据、证据及其来源关系、成果、关键判断或当前适用偏好集合变化时，State 按 [AffectedScope](06-records.md) 在登记变化时限制依赖旧依据的使用和放行，同时提供原因、传播路径、缺项与受限操作，按 TrackContinuation 登记复核责任。影响观察覆盖或履行条件时交 [CheckFulfillment](01-affairs.md)。影响方向或安排时分别交 [ReviewGoals 或 PlanPortfolio](00-planning.md)。未查清前不能凭缓存放行。共用长期目标本身不会使不同事务互相停办。
2. **复查关联。** Ego 核对适用时点、用途和实际差异。新证据显示关联范围有变化时，按原约定、实体、来源、期次和实际使用范围重查相关候选，核实新关联的成果、在途动作或已交付内容。State 将补正的关联和限制一并提交，按新范围重算，记录排除依据。仅暂停相关结论、工单、验收、交接与动作，普通复核不自动构成硬阻塞。
3. **重新判断。** Ego 对照原判断与新证据，说明维持、修正或仍待核的理由。适用偏好变化时按 ResolveRules 重核相关取舍和原决定的独立依据。专业判断需补证或独立核验时按 ReviewScope 办理，待批、重大风险、高度不确定或需本人取舍时交 DecideAuthority。执行反馈可用于核实事实、纠正业务、改进规划或按 MaintainExperience 验证专业方法。Ego 反省仍限 AttributeInput 认可的本人输入。判断失效本身不撤销既有约定或已发生的效果。
4. **逐项恢复。** 需要变更冻结内容时经 RequestChange，按原要求补证、重验并重发获准视角。纠正关联原结论、反证和新依据，按原主责流程重核决定。State 依 AffectedScope 核实上游依据和本次复核版本仍有效后逐项恢复。期间再有变化则按新版本重核。

**已发生的影响。** 发现已发起的动作即交 RecoverAffair 查明实际影响，依赖其效果的步骤须先对账。Ego 向 User 说明影响和补救选择。已归档内容保持只读，另记证据，必要时经 Triage 关联纠正事务。撤回、重发和补偿均须单独核权。

## [algorithm] ProjectView · 生成只读任务视角

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.ASSURANCE.BLIND_REVIEW, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.CONFIDENTIAL_ADMIN.ACCESS, CONTRACTS.CONTINUITY.CONTEXT, CONTRACTS.CONTINUITY.CONTEXT_FLOW, CONTRACTS.CONTINUITY.PROFESSIONAL_EXPERIENCE, CONTRACTS.ASSURANCE.HANDOFF

**Rationale**: 管理记录须完整保留。State 按职责限制可见内容，防止评审者获取影响独立判断的信息。

```text
project(工单, 任务身份, 已获授权的用途, 实际处理位置, 按 RunAssignment 登记的活动依据及适用约定, 本步骤依赖的成果及对应放行依据（如有）, 隔离范围, 适用的累计可见记录和盲评锁定依据)
  → 只读视角及受限引用 | 拒绝(缺少授权、角色冲突或隔离失败)
```

1. 按 RecordContracts 重核活动依据，核对实际职责、获派身份、接收者、处理位置、用途和资料来源。限本地任务在发放资料前须核实实际处理位置，无法确认时拒绝交付。同机或共用模型不继承 Ego 的权限。身份、用途、版本或处理位置变化时重新裁剪。独立验收和无事务独立核验仅向符合 ReviewScope 的 Worker 发放评审资料。后者仅提供原依据中获准核验的材料，适用下述全部评审隔离要求。分诊工单仅按原信号、分诊用途和已获资料授权裁剪，不开放候选事务的完整记录，不签发业务动作许可。拒绝私下转交的上下文。业务步骤依赖的上游成果逐项匹配 Handoff 放行的接收步骤、接收者、用途和版本。
2. 开始与接续时，State 按委派主动提供职责必需的目标、完成标准、有效约束、禁止事项与成立前提。按需关联冻结约定、已排除做法、上游交接、进度、未决问题及有效偏好。合并工单、所依赖成果的原交付依据及适用交接封包的禁传范围，任一方禁止的内容都必须排除。必需条件无法安全交代时暂停相关步骤并报告缺口。跨目标取舍只交代本工单获准且必需的安排和约束，不能展开其他目标、个人日程或完整规划。仅在有效偏好维护绑定下向对应 Avatar 提供本域维护所需的档案。业务工单只引用获准规则。专业方法按 MaintainExperience 另核用途与版本，不能据此读取原工单。按 ResolveRules 核验偏好效力。维护工单按 RunAssignment 另行裁剪，待审内容仅作维护依据。
3. State 按实际评审职责强制最低隔离。所有独立验收和独立核验均排除执行者偏好档案、自评和影响独立判断的内部说明，默认排除上游执行过程。仅对 ReviewScope 按已确认标准登记的过程核验范围，按对象、版本、用途和资料授权裁剪必要的可独立核实的客观事件、时点、实际动作及原始凭据。不得提供完整上下文；无法安全分离则报告该项缺口。按 ReviewScope 核对同一评审者跨工单、渠道及别名的累计可见材料和盲评锁定记录。锁定前禁止开放可能泄露答案的过程材料及其派生信息，锁定后仅按剩余核验项开放。所有查询、问答和解引用均受此限制。合并额外禁传项，只能加严。省略配置、空配置或更名均不降低要求。
4. 匿名或对抗评审仅提供匿名成果、已确认标准和必要的匿名证据。按 RedactMaterials 取得隔离与逐项保真依据，State 按 ReviewGate 的检查访问条件核对版本、用途和接收范围。缺证交 ReviewScope。
5. 按 DecideAuthority 核实资料范围、办理者限制和适用的版本放行依据。不得通过检索、专业问答、附件或独立评审反查未获准的原件及映射。Avatar 和 Worker 可经 RecordContracts 的 query 发现获准资料，以 read 按需取用。目录、命中数量、摘要、拒绝原因和通知均不得暴露视角外的信息。查询范围不随对话、转引或同一身份的其他工单扩大。
6. State 在发放视角、查询返回、每轮问答交付和每次读取（含后续解引用）前按 Takeover 重核，核对资格、依赖复核状态及适用的 ReviewGate 用途限制。按 DecideAuthority 核验裁剪后的字段、标签、累计禁传组合及适用的审查凭据。任一条件不满足或无法隔离时停交并报告缺口，不能开放原始管理记录补齐。远程认知调用另经 ExecuteAction。
7. 依据变化时按 AssessImpact 暂停受影响的使用与提交，更新必需条件后再接续。先前已读不保证仍可使用。旧上下文无法隔离时按 RunAssignment 停止相关实例，交 RecoverAffair 处理。

## [workflow] HandleReport · 汇报与协调

Implements: [Role: ROLES.Action.Ego]
Implements: [Role: ROLES.Action.Avatar]
Implements: [Role: ROLES.Action.Worker]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.ATTENTION.USER_ACTION, CONTRACTS.CONTROL.CHANNELS, CONTRACTS.CONTINUITY.REPORT, CONTRACTS.CONTINUITY.CONTEXT_FLOW, CONTRACTS.AUTHORITY.LIMITS, CONTRACTS.AUTHORITY.DISCLOSURE, CONTRACTS.ASSURANCE.HANDOFF

**Rationale**: 执行者可自行澄清专业问题。需要调整目标、授权、分工或投入时仍由 Ego 统筹。

**Steps**

**专业问答。** 此通道限工单间协作，不接收 User 的指令或审批。同一事务内的业务执行者可就共同获准的专业事项自主提问、追问、纠正和判断是否解决。跨阶段、同阶段和未分阶段适用同一条件。通过 SharedRecord 交流，按 RecordEvent 保留真实来源及内容，作为 System_Feedback。State 每次核实双方当前工单、执行绑定、获准协作事项、实际用途、披露范围、隔离与资源限制，按接收方 ProjectView 核验后通知。双方仅在 DecideAuthority 允许的共同上下文内自主组织自由文本。发送方可接触额外受限材料时，先隔离上下文或按跨域披露审查，不能凭同阶段关系直传。阶段调整时按实际变化重核协作范围和待答问题。独立评审缺证交 ReviewScope，不参加此类问答。

普通交流不逐问跟踪。需异步等待时按 WakeAgents 登记，提问方判断是否解决，State 仅解除匹配当前委派、问题与依据版本的等待。迟到、重复或失效答复不能解除新的等待。后续采用的结论按 SharedRecord 留存，问答不替代派工、事实确认、约定变更、交付、交接或验收。可澄清接口含义，不能借答复、附件或引用提前传递受限成果或解除 Handoff 的输入限制。

超出范围、需追加投入、变更约定、跨事务协调或分歧无法解决时，暂停受影响的步骤并向 Ego 报告。需补充披露审查时，取得有效凭据前停交相关内容，期限和越权风险及时上报。

**汇报与处置**

1. Avatar 或 Worker 经 SharedRecord 提交必要事实、依据、影响和所需协助。需要本人决定、提供信息或到场办理时，提交所缺内容、已备材料与时限，交 Ego 按 RequestTakeover 核对，不直接向 User 请批、派工或催办。常规进展按约定汇总，期限风险、阻碍及越权风险及时报告，停止受限动作。State 经 RecordEvent 核对实际来源、工单或原信号及版本，重复报告复用处理结果，关联不明时先核实。
2. Ego 将知会并入进展，风险按 DecideAuthority 处理。记录实际耗用、偏差、已核实的结果和剩余前提。影响安排或方向时按 PlanPortfolio、ReviewGoals 复核，不因收到进展而重复派工。需协调的求助只依据本项获准信息经 State 答复并保留关联回执，不为答复调取未授权资料。跨事务协调仅返回 ProjectView 允许的结论。
3. Ego 对照原委托核实实际交付人、接收对象、成果版本和交付凭据。身份或范围不符时保留原始回执并核查，不改派工归属。收件确认不能代替验收。独立新信号交 Triage。答复关联原问题，未解决的阻碍继续跟踪，重复回执不触发新工作。报告和答复均不授予权限。
4. Ego 对照 DecideAuthority 留存的汇报约定，从原办理依据核实结果及未决事项，覆盖直调与委派。可合并汇报，逐项保留履行凭据。仅约定可查时按 InspectAffair 展示，要求主动送达时按约定核实交付，不能仅凭看板可查结清。紧急上报不等待汇总。

## [workflow] Emanate · 分身与 Reabsorb（收回）

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.EMANATE, CONTRACTS.CONTINUITY.REABSORB, CONTRACTS.CONTINUITY.ROLE_SCOPE, CONTRACTS.CONTINUITY.DIVISION, CONTRACTS.CONTINUITY.PROFESSIONAL_EXPERIENCE, CONTRACTS.CONTINUITY.FACT_OWNER

**Rationale**: 长期分工可通过分身和收回独立调整专业职责或领域偏好维护资格。二者可联合提交，实例变化不改变身份。

**Steps**

1. Ego 按专业经验、领域偏好维护需要、长期职责及分工价值判断是否值得形成、扩大或收回专业分身，优先复用已有合格 Avatar。仅高频、耗时、名称、位置、保密或一次特殊要求不足以设立角色；执行反馈可用于判断分工，不触发 Ego 反省。Avatar 可报告分化建议，但不发起 Emanate、Reabsorb，也不向其他执行者派工。嵌套领域不产生管理或权限继承。
2. Ego 列明本次变更涉及的新旧身份、范围、生效条件、当前版本、在途工作、待审提案及接收所需的独立访问条件。按实际语义和有效期间核对重叠，不清时先厘清。
   - 专业职责按 RoleRegistration 列明职责版本、业务边界、专属要求和获准的替代条件。单独调整业务时不改变偏好资格，无须提交无关条目。
   - 切换偏好维护资格时，按稳定领域标识核对 DomainPlaybook，列明新旧维护者（含 Ego 或缺位）、资格版本及该域全部条目的标识和版本。确无条目时列空集。新域未建档时标明新建，核对同域档案不存在的依据。只批准部分条目时，既不能拆分写权，也不能扩大到整域。确需按不同适用域分开维护，先按 TransferPreference 逐条完成真实迁移，再按新集合提案。内容变化另经 PreferenceWrite。

   | 操作 | 长期分工 |
   |---|---|
   | Emanate（分身） | 新设或扩大 Avatar 的专业职责或整域维护资格，可同时授予。没有偏好也可分出业务 |
   | Reabsorb（收回） | Ego 收回部分或全部专业职责或整域维护资格。单域仍属原域，认知执行继续委派 |

   同一提案可联合两种操作，将源 Avatar 的获批职责或维护资格移给另一个 Avatar；直接核验全部变更，原子切换，不产生中间维护身份或独立第三种操作。已撤权的领域可由获准 Emanate 或 Reabsorb 解除缺位。仅改变实例、模型、环境或执行绑定时按 RunAssignment，不发起上述操作。
3. 按 DecideAuthority 复用申请，经 RequestTakeover 由 User 按 Takeover 对确切提案明确裁决。沉默、工单许可、验收、单项偏好批准或仅批准身份均不构成维护权移交。Ego 核实所需资料与接收条件，必要验证沿原获准核验或现有执行绑定，按 ProjectView 限定只读范围；未生效提案不登记新角色、不开启额外写权或业务权限。待批、驳回或取消不改变现有资格、不恢复已生效撤权，关闭仅由失效提案成立的用途。
4. User 缩减或撤销职责经 Takeover 生效时按范围与时间独立停止相应新派工、旧视角使用及尚未发起的动作，按 MaintainExperience 停止被撤职责内的方法修订，逐单核对在途效果，必要时 RecoverAffair。仅撤业务权时保留独立获准的领域维护权。撤领域维护权时在 DomainPlaybook 记录缺位并推进资格版本，同步停用相应写权及绑定。缺位期间仍引用有效偏好，保留新意见，不代写。撤权生效时立即核实所影响的资格与绑定，不等待收回或联合变更。
5. State 按 RecordContracts 同次核对获批范围、身份、相关集合和版本、接收条件与在途处置。条件齐备才原子提交下列受影响的部分。并发冲突重读，范围或版本变化重核相应批准，不恢复旧撤权。
   - RoleRegistration 沿用 Avatar 的稳定身份，登记各项获批专业职责、边界、版本及明确约定的期限。
   - 切换领域维护者时重核完整条目集合及各项版本，只在唯一 DomainPlaybook 上更新维护者、资格版本与有效期间。获批新建时同次建档。保留条目版本、来源、历史、否决和引用，单纯切换维护者不改变已批内容的效力。
   - 停用依赖已撤资格的 Job 绑定，保留未变资格及相应绑定。受影响引用按 AssessImpact 核对。

   独立撤权、获批变更及明确约定的权限到期均按实际生效范围处理。State 核对变更后的专业职责与领域维护资格。两者均无剩余时，同步停用剩余绑定，按 ReconcileFact 处理该身份所维护事实的接替或缺位。同次核对相关职责、资格与事实归属集合版本，防止遗漏并发指定。保留身份及历史，再次获批不恢复旧绑定或原写权。

6. 申请与裁决不自动改派；旧工单按原授权交付或按已生效撤权处置，不转移业务、资料、资源、独立验收权或执行者私有记忆。后续工作按 AssignWork 和 RunAssignment 独立核权并引用已有有效成果，不重做。专业方法按 MaintainExperience 保留与复用。待审提案保留历史，由当前维护者依据合格来源重核，批准所指维护者或差异改变时重新请批。工单结束、休眠、执行绑定失效或模型环境变化不改变长期身份；未结义务沿原依据继续照管。

## [workflow] MaintainBundle · 证据归集与核验

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.BUNDLE, CONTRACTS.CONTINUITY.RESPONSIBILITIES, CONTRACTS.ASSURANCE.ORGANIC_STRUCTURE

**Rationale**: 同一项判断可能需要多份独立证据。证据归集随原活动推进，交接封包只传递已验收的成果。

**Steps**

1. Ego 按原活动依据及有效约定确认必需项、标准和依赖操作。要求独立时明确须相互独立的项、所需份数和独立维度，区分原始观测、实验运行、分析过程等。要求不明时先核实，不得自行放宽。获派执行者按任务或 Skill 自主归集和补证。可直接引用原有清单或由已有凭据重建。约定明确要求或需协调补证时再编制证据包，关联原活动、用途和版本，按需说明期限和责任方。变更已确认要求须经 RequestChange。
2. Ego 经 SharedRecord 关联证据实体及版本，判断各项适用性、证明力和阻断性冲突，记录缺失、待核、有效、无效或待补充及依据。
3. Ego 说明缺口及补充途径。可补齐的在授权内办理。需本人决定时由 DecideAuthority 核定请求，需本人参与时按 RequestTakeover 跟进。等待补证或现实结果时，按 TrackContinuation 在原依据上保留等待对象、匹配条件、责任方和复核时点。原流程核实结果后仅结清相符的缺口。仅对关联的未归档事务按 Transition 重核相应条件。不得为补证另建占位事务，涉及新的业务办理仍须经 Triage。普通进展按约定汇总，期限风险按 DecideAuthority 上报。
4. State 按当前约定和实际证据核验齐备性。适用性未明、任一适用必需项缺少有效依据、CheckProvenance 未能确认所需独立性或存在未消除的阻断性冲突时，均不齐备。在采信、业务动作发起、交接或完成归档时重核相应证据，未单列证据包时直接核对原记录。缺少约定要求的包、凭据过期或不齐备即拒绝。补证、纠偏和无关工作仍按各自权限办理。齐备不代替验收、授权或完成判断。
5. 清单、适用性、证据或来源关系变化时，State 同步使相关齐备结论失效，按 AssessImpact 处理依赖。复核后重算，冻结历史按 ProtectAsset 保留。

## [algorithm] CheckProvenance · 证据独立性核验

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.BUNDLE, CONTRACTS.CONTINUITY.FACTS, CONTRACTS.CONTINUITY.IMPACT

**Rationale**: 不同报告可能部分共用同一次观测。共同使用一份规范也不必然影响实验运行的独立性。

```text
checkProvenance(约定版本, 待证事项, 独立组与维度, 拟采信的证据版本及来源关系)
  → 独立(依据及版本) | 不独立(重合依据) | 待核(缺口)
```

1. **还原来源。** 仅对有独立要求的证明组，核对所选证据与必需项、份数及证明范围。按 SharedRecord 统一来源标识，核实原始观测、运行或分析的实际凭据。证据以实体及版本为节点，按各项实际采用的输入到衍生结果连边，形成有向无环图。复制、匿名、转引和汇总均保留来源。份数不足、来源有缺口或归属不明时标记待核，不把断点当作独立起点。发现环时停止沿环展开，标记相应项待核，其余可核实路径继续检查。
2. **按维度归集。** 对每项主张沿相关输入逆向追溯。按拓扑序逐节点合并各输入传递的来源集合，计入该节点自身在相应维度的实际来源。同一次运行的别名、导出和换版使用同一运行标识。只要求分析过程独立时，可共享原始数据，须核对各自的分析依据。任一必需维度缺少可核实的标识则标记待核。
3. **比较。** 在每个独立组内按维度逐份核对，复用同一证据实体或任一要求独立的来源集合有交集时返回不独立，保留重合来源及路径。已证实的重合不因其他项待核而消失。没有已知重合但仍有缺口时返回待核。仅当所选证明足额、逐项有效且所有要求均满足时确认独立。
4. **复用与失效。** 结果绑定约定、待证事项、证据版本、来源关系及归属版本。State 在核验与使用时按 RecordContracts 比较全部依赖，变更时经 AffectedScope 限制旧结论并重算。原件和路径沿用原权限，评审者仅经 ProjectView 取得获准的结论与依据。
