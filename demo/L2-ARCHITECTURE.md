---
version: 1.17.0
---

# L2 · 业务场景分工

Demo 只规定[业务契约](L1-CONTRACTS.md)、角色分工和任务流程。ROLES.Demo 表示 [Root 角色](../specs/L2-ARCHITECTURE.md)在本场景中的职责。所有场景共用同一 User、Ego 和 Root 运行时。机要秘书及其他具名岗位须先获 User 批准。

## DEMO_ROLES

### ROLES.Demo

#### User

**Role**: 保留跨场景最终决定权。

- **Observes**: 通过 InspectAffair 查阅各项目进展、未归属信号的请批、待选方案和证据缺口。
- **Decides**: 决定具名岗位及职责范围、架构、规格与核心验收约定、代码合并、论文立意与提交、科研申报与成果披露、私人文稿选版、对外沟通和日程变更、交单、付款、不可逆预订及敏感资料的办理、委派和外发用途。
- **Acts**: 通过接管提供原始材料和现实反馈、提出变更、批准、否决或改向。批准绑定本次动作、对象、版本与用途。

#### Ego

**Role**: 统筹各场景的质量目标、可自动办理的事项和保留决策。

- **Observes**: 无需已有事务即可按 Root 常设授权在本地读取和分析个人资料，接收已授权的来源变化、工单结果、独立核查意见与现实凭据。
- **Decides**: 按预期收益、风险和已确认标准决定投入、分工、验收安排和退出。研发通常按长期价值投入，日常事项以低成本达标为主，情况变化时重估。
- **Acts**: 统筹委派、审批、持续跟进与汇报，按接管输入归因。向 Root 提交跨场景约束的适用依据和各次尝试的结果，分别核对整体目标。按 Root AssignWork 逐步区分直调 Tool、秘书文书工作和专业判断。常设读取权不能用于写入、委派或外发。

#### Bot

**Role**: 承接确需长期积累的专业做法。

- **Observes**: 读取当前工作获准的依据和自己的领域档案。
- **Decides**: 写作 Bot 根据获准的写作档案组织表达。财务专业 Bot 受派时结合适用制度提出科目建议，项目额度和实际到账以原生记录为准。
- **Acts**: 交付专业成果与依据，按 Root 维护获批领域偏好，不自批或代作保留决定。登记为项目指标维护者时，可凭事实依据独立受派，维护资格与领域档案写权分开核验。

**跨场景预设 · 机要秘书（Secretary）。** 共用一名获批的本地 Bot 和一份可审阅的日常办理档案。按目标、期限和完成标准组织工作，不按工作或生活拆分岗位、队列或档案。按任务启动，共用模型不合并权限。

- **Observes**: 仅按当前工单读取获准原件、适用时点的个人事实、制度、表单、领域档案和 Ego 反馈。
- **Decides**: 选择办理顺序、筛选比选方法、分类、排版和字段核对方法。任职冲突交 Ego 核实。
- **Acts**: 在当期整理事务内初筛并提交候选信号。承办会议、沟通、比选、预约、续费、报销文书、匿名材料及获准的私人事务，交付受限成果和缺口，持续跟进实际结果。
- **边界**: 不承担专业创作、财务裁决、全局取舍、审批或自身成果的独立验收。限本地原文的专业任务另派获准的本地专业执行者。

#### Worker

**Role**: 单次分诊、执行或独立核查的受派者。

- **Observes**: 独立核验统一经 ProjectView。出处和预算核查可读取获准的原始凭据，开发对抗验收与论文双盲评审仅接收匿名成果、冻结标准和必要匿名证据。
- **Decides**: 受派专业分析、财务判断、核查或独立验收时判断来源、证据缺口及实际结果是否达标。能查到证据仍须核实其是否支持结论。
- **Acts**: 提交草稿、成果、差异或证据。独立验收与原执行分开委派，任务结束不保留私有偏好。

## 跨场景权责

[场景任务流程](README.md)按需组合。下表列出场景向 Root 提交的业务依据。各流程按 [RecordContracts](../specs/L3-RUNTIME/06-records.md) 共用引用和版本，不另设场景状态或授权记录的裁定者。

| 场景提供 | 统一处理入口 | 场景可引用的结果 |
|---|---|---|
| 原信号、目标归属、期限、投入及退出依据 | Triage、CloseAffair、Transition | 分诊引用、已有或新建事务、归档结果及未结义务 |
| 工作范围、职责、轮次、办理依据及共用的决定对象 | RecordContracts、RunAssignment、DecideAuthority、InspectAffair | 可复用的进度、交付与决定引用 |
| 改期、付款或交单的业务对象、期次、预期结果与线下凭据 | DecideAuthority、ExecuteAction | 经核对的效果引用、已有结果或须重判的归属 |
| 持续委托、例外、新旧期次覆盖范围、已办凭据 | ObserveSignal、WatchTiming | 对应期次、遗漏与补办依据 |
| 票据来源、账期、只读查询范围与触发条件 | ObserveSignal、ActionGrant、ExecuteAction | 获准的观察结果或缺口，独立于关账告警和交单批准 |
| 关账预警点、获准渠道和故障区间 | WatchTiming、Takeover、ExecuteAction | 同一告警的渠道切换依据、发出凭据或缺口 |
| 时间、额度、承诺及使用量 | AllocateResource、Prioritize | 余量、冲突与调整依据 |
| 事实来源、维护资格、归属版本、未决差异、成果版本与下游引用（指标含观测依据及统计窗口） | ReconcileFact、RunAssignment、AssessImpact | 唯一维护者、独立维护依据、受影响版本、复验与纠正依据 |
| 原委托、实际交付、问题及回执 | HandleReport、SharedRecord | 原单关联、答复与验收依据 |
| 归档事务的排队工单、运行实例、占用与在途效果 | Transition、RunAssignment、AllocateResource、RecoverAffair | 失效的业务委派、实际停止与核销凭据、仍须核实的影响 |
| 来源、汇总用途、实际接收者、评审职责及接管范围 | Takeover、ProjectView | 经组合披露与最低隔离核验的视角 |
| 本次尝试、受理凭据、最终决定和其他未决条件 | Transition | 已结束的等待、剩余限制与事务主状态 |
| 业务对象、资料版本、渠道、用途、候选限制的适用依据与补充要求 | DecideAuthority、ActionGrant、ExecuteAction | 统一授权结论、许可及发起凭据 |
| 事由、适用材料、独立证明要求与依赖环节 | MaintainBundle | 当前齐备结论、缺口和补件责任 |
| 成果用途、版本、风险、标准、验收目标与轮次、待核项及补证版本 | ReviewScope、RunAssignment、ReviewGate、RetryLimit | 同轮补核、State 汇总裁定的正式结论、放行依据及授权周期内的额度余额 |
| 原件、匿名或还原版本、实际动作或工单、字段差异与逐项保真依据 | CheckLocalExecution、RedactMaterials、RestoreFields、ProjectView、ReviewGate | 获准接收范围、评审者可见材料与原件可采信的检查项 |
| 修正进度、重试授权效力、候选版本与未验证项、纠偏与新增授权依据 | RecoverAffair、RetryLimit、Transition、RunAssignment | 原次接续、结算或解除失败阻塞的依据及剩余限制 |
| 关联事项、请求、接管输入、原决定、提醒与可比依据 | UserEffort | State 分列用时、请求、主动接管、重复纠正及打扰，Ego 解释差异 |
| 业务期限、办理耗时、来源、通知渠道与接管范围 | WatchTiming、Takeover、WakeAgents、RecoverAffair | 可用渠道、漏报区间、待核效果与补救依据 |
| 岗位职责、重叠范围、能力、环境、交替及迁移依据 | PromoteRole、RecordContracts、TransferPreference、AssignWork、RecoverAffair | 唯一现任、维护权、可用范围及接续依据 |
| 领域做法、Ego 反馈及独立维护提案 | DomainReflection、ReviewOwnership、PreferenceWrite、RecoverAffair | 唯一归属、获批版本及无事务维护的恢复依据 |
| 当次约定与领域偏好的适用范围、冲突及选择理由 | ResolveRules | 本次可采用的做法或退回原因，原档案不变 |
| 核实的票据身份、报销资格占用、付款明细分配与核销依据 | SharedRecord、AllocateResource、ExecuteAction、RecoverAffair | 统一实体、动作引用与核实结果 |

已获批的写作 Bot 维护论述和表达偏好，秘书维护机械排版、附件顺序及获准范围内的脱敏方法。期刊要求引用原文，披露权限只取 User 授权。Ego 统一审查归属，各岗位只维护本职做法。

## 场景交付边界

| 场景 | 执行与独立核验 | 持续跟踪的成果 |
|---|---|---|
| 产品与运维 | 独立 Worker 只评规格，工程执行者诊断和实施，另派独立验收 | 条款依据、首次失败、可比条件、变更与回退版本、实际效果 |
| 团队维护 | Ego 核对职责与授权，获准执行者验证能力 | 提议、批准、接入范围、代表性任务与验证缺口 |
| 研究与技术材料 | 研究执行者设计研究并解释结果，工程执行者按需复现，独立 Worker 核查 | 假设、反例、实验依据、贡献归属、技术材料与披露边界 |
| 科研项目 | Ego 统筹，受派者组织材料，工程与研究责任方分别核实 | 申报依据、计划与实绩、里程碑、验收结论、去重成果及内外版本 |
| 私人事务 | 机要秘书在本地承办，专业部分按获准片段分派 | 查询覆盖、选定稿、标记核对、另存和回读凭据 |
| 开发 | 探索按 ReviewScope 核查结论。小型实现可合并步骤。交付实现另派独立验收 | 探索保留判据、观察和局限。交付实现保留冻结规格与核心测试、实现版本、自测、逐项验收及适用的合并结果 |
| 论文 | 撰写、出处核查、双盲评审分开委派 | 科学问题、论证与证据、稿件及评审版本、投稿凭据、逐条返修对照与最终决定 |
| 日常琐事 | 机要秘书负责准备、办理和结果跟进，Ego 统筹冲突、授权与办结 | 多源事项、草稿、会议决定、行动项、备选方案、当期结果与后续期限 |
| 报销 | 机要秘书归集填表并跟进至核销或终止，终止后由 Ego 核实未结款项，需秘书协助时另行核权委派，财务专业 Bot 或 Worker 提出科目建议 | 票据实体、事由清单、科目建议、占用、各轮交单与到账依据 |

**混合事项。** 秘书承办行政部分，Ego 分派专业判断与必要的独立验收。工单之间仅共享获准的时间、资源约束和结论。暂时缺位时保留依赖工作，永久交替按 AssignSecretary 接续。私人协作限获准的最小脱敏片段。

**专业职责。** 规格审查者独立于实现者和申请人，只看同版条款及调整意向。Ego 核实论文双向隔离依据。确定的字段处理可直调本地 Tool，需文书判断时由秘书办理，涉及专业内容的匿名判断另派获准的本地专业执行者。

**科研成果。** 同一成果跨论文、技术材料与项目共用实体引用。归档不转移指标维护权，编制材料或提交证据不授予写权。Ego 核实贡献与统计口径，按目标分别核对验收和发布许可。论文通过评审不代表项目通过验收。

**报销。** 秘书引用适用时点的任职记录，财务专业执行者判断制度与科目。Ego 核实票据身份、交单效果、到账分配与逐张核销。财务 Bot 只维护财务判断的做法，制度、额度与到账引用原生依据。

## 业务契约责任索引

| 契约组 | 条目 | 行动实体 | 代表性任务流程 |
|---|---|---|---|
| CONTRACTS.CROSS_SCENE | RECEIPT | Ego | ReceiveWork |
| CONTRACTS.CROSS_SCENE | REPORT | Ego、Bot、Worker | ReportProgress |
| CONTRACTS.CROSS_SCENE | PERIODS | Ego、User | ResearchCycle、LifeCycle |
| CONTRACTS.CROSS_SCENE | CAPACITY | Ego | OfficeCycle、TrackMilestone |
| CONTRACTS.CROSS_SCENE | IMPACT | Ego、Bot（登记维护者） | ReportOutputs |
| CONTRACTS.SECRETARY | MAIL, CATALOG, PRIVATE_EDIT | Bot（机要秘书）、User | ReadMail、SurveyFiles、RevisePrivate |
| CONTRACTS.DEVELOPMENT | SPEC_REVIEW | Worker | ReviewSpecification |
| CONTRACTS.DEVELOPMENT | DIAGNOSIS | Bot、Worker | DiagnoseService |
| CONTRACTS.DEVELOPMENT | ROLLOUT, CAPABILITY | Ego | VerifyOperation、VerifyCapability |
| CONTRACTS.RESEARCH | EXPERIMENT | Bot、Worker | Investigate |
| CONTRACTS.RESEARCH | REVIEW_TRACK | Ego、Worker | TrackReview |
| CONTRACTS.RESEARCH | INVENTION | Ego | PrepareInvention |
| CONTRACTS.PROGRAM | APPLICATION, MILESTONE, OUTPUT | Ego | ApplyProgram、TrackMilestone、ReportOutputs |
| CONTRACTS.CROSS_SCENE | SCOPE, CONDITIONS | Ego | OfficeCycle、LifeCycle、InvoiceIdentity、ClaimMaterials、ClaimSettlement |
| CONTRACTS.CROSS_SCENE | REVIEW | Ego | DevelopProject、ResearchCycle、TrackReview、LifeCycle、SurveyFiles、ClaimSettlement、TrackMilestone |
| CONTRACTS.SECRETARY | IDENTITY | Ego、User | AssignSecretary |
| CONTRACTS.SECRETARY | REMIT | Ego、Bot（机要秘书） | HandleConfidentialAdmin |
| CONTRACTS.SECRETARY | PREFERENCES | Ego、Bot | HandleConfidentialAdmin、PrepareClaimForm、ResearchCycle |
| CONTRACTS.DEVELOPMENT | BASELINE, DECISIONS, MERGE | Ego | DevelopProject |
| CONTRACTS.DEVELOPMENT | IMPLEMENT, INDEPENDENCE | Worker | CodeAgainstBaseline、ReviewImplementation |
| CONTRACTS.DEVELOPMENT | PORTFOLIO | User | InspectProjects |
| CONTRACTS.RESEARCH | LITERATURE, SOURCES | Worker | ResearchEvidence |
| CONTRACTS.RESEARCH | BLIND | Ego、Worker、Bot（按需） | ResearchEvidence、TrackReview |
| CONTRACTS.RESEARCH | THESIS, SUBMISSION, REVISION | Ego | ResearchCycle |
| CONTRACTS.RESEARCH | WRITING | Bot、Worker | WriteManuscript |
| CONTRACTS.OFFICE | DIGEST | Ego、Bot（机要秘书） | OfficeCycle |
| CONTRACTS.OFFICE | RELEASE | Ego | OfficeCycle |
| CONTRACTS.OFFICE | MEETING, DRAFT | Bot（机要秘书） | OfficeCycle、PrepareCommunication |
| CONTRACTS.REIMBURSEMENT | COLLECT, CHECK, MATERIALS, BUDGET | Ego、Bot、Worker | ClaimMaterials、InvoiceIdentity |
| CONTRACTS.REIMBURSEMENT | CLAIM_FORM, EMPLOYMENT | Ego、Bot（机要秘书） | PrepareClaimForm |
| CONTRACTS.REIMBURSEMENT | SUBMIT, SETTLEMENT | Ego、Bot（机要秘书）、User | ClaimSettlement、InvoiceIdentity |
| CONTRACTS.LIFE | FEEDBACK | Ego | LifeCycle |
| CONTRACTS.LIFE | RECURRING, OPTIONS | Bot（机要秘书）、Ego | LifeCycle、CompareOptions |
| CONTRACTS.LIFE | SENSITIVE | Ego、Bot、Worker | LifeCycle |
