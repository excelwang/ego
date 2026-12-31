---
version: 1.13.0
---

# L2 · 业务场景分工

Demo 只规定[业务契约](L1-CONTRACTS.md)、角色分工和任务流程。ROLES.Demo 表示 [Root 角色](../specs/L2-ARCHITECTURE.md)在本场景中的职责。所有场景共用同一 User、Ego 和 Root 运行时。机要秘书及其他具名岗位须先获 User 批准。

## DEMO_ROLES

### ROLES.Demo

#### User

**Role**: 保留跨场景最终决定权。

- **Observes**: 按 Root InspectAffair 查看事务及尚未关联事务的待决请求。可随时查阅并行项目、待选方案、证据缺口和需本人判断的动作。
- **Decides**: 决定具名岗位及职责范围、架构、规格与核心验收约定、代码合并、论文立意与提交、科研申报与成果披露、私人文稿选版、对外沟通和日程变更、交单、付款、不可逆预订及敏感资料的办理、委派和外发用途。
- **Acts**: 通过接管提供原始材料和现实反馈、提出变更、批准、否决或改向。批准绑定本次动作、对象、版本与用途。

#### Ego

**Role**: 统筹各场景的质量目标、可自动办理的事项和保留决策。

- **Observes**: 按通用常设授权在本地读取和分析个人资料，接收已授权的来源变化、工单结果、独立核查意见与现实凭据。
- **Decides**: 判断投入、分工、门禁和办结依据。开发与研究通常按复利型考虑，日常琐事通常以低成本达标为目标。Ego 按具体事务的预期收益、风险、长期价值和已确认标准确定投入，情况变化时重估。场景分类不降低已确认的质量或验收要求。
- **Acts**: 组织各场景的交付与审批，按异常和约定周期汇总。为各事务分别核对授权，对每次接管逐项归因。跟踪工作由 Ego 保持连续，认知任务按需委派，确定性动作按 Root ExecuteAction 直接办理。

#### Bot

**Role**: 承接确需长期积累的专业做法。

- **Observes**: 读取当前工作获准的依据和自己的领域档案。
- **Decides**: 写作 Bot 根据获准的写作档案组织表达。财务专业 Bot 受派时结合适用制度提出科目建议，项目额度和实际到账以原生记录为准。
- **Acts**: 交付专业成果与依据。只依据 Ego 反馈提出本领域偏好修订，经 User 逐条批准后更新，不能验收自己的成果或替 User 做保留决定。

**跨场景预设 · 机要秘书（Secretary）。** 全部日常琐事由同一名本地秘书负责。按实际目标、期限和完成标准组织工作，不按工作或生活分设岗位、队列或档案。Ego 按 [PromoteRole](../specs/L3-RUNTIME/03-execution.md) 优先复用已有身份。已授权的确定性步骤由 Ego 直接安排，无需秘书中转。身份和可审阅的事务性偏好档案长期保留，按任务启动。可以与 Ego 共用本地模型，任务视角、权限和档案各自独立。

- **Observes**: 通过本次受限视角读取获准的原件、适用时点的个人事实引用、制度、表单要求、机要档案和 Ego 反馈。上次任务的原件和授权不会随身份自动带入。
- **Decides**: 在已确认的约束内选择日常办理顺序、筛选与比选方法、文件分类、资料排序、报销单排版、代称和核对方法。任职信息矛盾交 Ego 核实，专业判断与保留决定分别交相应责任方。
- **Acts**: 在信息整理委托的当期事务内初筛并向 Ego 提交候选信号，拟稿、准备会议、跟进行动项、比选方案、办理获准的预约和续费。按 [HandleConfidentialAdmin](L3-WORKFLOWS/06-secretary.md) 归集会议附件、填制报销单、准备论文匿名材料、还原指定字段或整理获准的个人证件。按指定范围只读查信、盘点文件、核对修订候选稿、另存并回读。提交受限成果和缺口，只依据 Ego 的反馈提出日常办理偏好修订。
- **边界**: 不承担专业创作、财务裁决、全局取舍、审批或自身成果的独立验收。不改写个人事实、全局原则或其他领域档案。专业工作必须使用限本地的原文时，由 Ego 另选获准的本地专业执行者，秘书不代办专业工作。

#### Worker

**Role**: 单次分诊、执行或独立核查的受派者。

- **Observes**: 只读取获准的工单资料。开发对抗验收和论文双盲评审只接收匿名成果与冻结标准，可复核的匿名证据随成果交付。出处核查者按职责读取原始依据，不向双盲评审者透传。
- **Decides**: 受派专业分析、财务判断、核查或独立验收时判断来源、证据缺口及实际结果是否达标。能查到证据仍须核实其是否支持结论。
- **Acts**: 提交草稿、成果、差异或证据。独立验收与原执行分开委派，任务结束不保留私有偏好。

## 跨场景权责

[场景任务流程](README.md)供智能体按需组合。下表列出应提交的业务依据与 [Root 通用流程](../specs/L3-RUNTIME/01-affairs.md)的对应关系。各场景提供目标、工作、决定和效果各自的匹配依据，由 Root 各入口按 [RecordContracts](../specs/L3-RUNTIME/06-records.md) 查重登记。

| 场景提供 | 统一处理入口 | 场景可引用的结果 |
|---|---|---|
| 业务目标、现实结果、期限、投入及退出依据 | Triage、CloseAffair、Transition | 事务引用、依赖、归档结果及未结义务 |
| 工作范围、职责、轮次及共用的决定对象 | RunAssignment、DecideAuthority | 可复用的进度、交付与决定引用 |
| 改期、付款或交单的业务对象、期次、预期结果与线下凭据 | DecideAuthority、ExecuteAction | 经核对的效果引用、已有结果或须重判的归属 |
| 持续委托、例外、期次、已办凭据 | ObserveSignal、WatchTiming | 对应期次、遗漏与补办依据 |
| 时间、额度、承诺及使用量 | AllocateResource、Prioritize | 余量、冲突与调整依据 |
| 事实来源、维护资格、未决差异、成果版本与下游引用 | ReconcileFact、AssessImpact | 唯一维护者、受影响版本、复验与纠正依据 |
| 原委托、实际交付、问题及回执 | HandleReport、SharedRecord | 原单关联、答复与验收依据 |
| 各来源、汇总用途与实际接收者 | ProjectView | 按组合结果核准的视角或拒绝原因 |
| 里程碑、待决项、阻塞原因、现实凭据 | Transition | 事务主状态及未决条件 |
| 操作后果、业务限制、所需批准 | DecideAuthority、ActionGrant、ExecuteAction | 统一授权结论、对应许可及实际发起凭据 |
| 事由、适用材料、独立证明要求与依赖环节 | MaintainBundle | 当前齐备结论、缺口和补件责任 |
| 成果用途、版本、风险、标准、分项所属目标与轮次 | ReviewScope、ReviewGate、RetryLimit | 检查或修正范围、目标汇总结论与放行依据 |
| 中断的修正、候选版本与未验证项 | RecoverAffair、RetryLimit、RunAssignment | 原次接续或结算依据、剩余限制 |
| 关联事项、介入请求、实际提醒与可比依据 | UserEffort | State 核算用时、介入及打扰，Ego 解释差异 |
| 业务期限、办理耗时、来源、通知渠道与接管范围 | WatchTiming、Takeover、WakeAgents、RecoverAffair | 可用渠道、漏报区间、待核效果与补救依据 |
| 岗位职责、能力及环境 | PromoteRole、AssignWork、RecoverAffair | 有效职责、可用范围及恢复依据 |
| 领域做法与 Ego 反馈 | DomainReflection、ReviewOwnership、PreferenceWrite | 唯一归属及获批版本 |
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
| 报销 | 机要秘书归集填表并跟进至核销或终止，终止后按有效授权协助核实未结款项，财务专业 Bot 或 Worker 提出科目建议 | 票据实体、事由清单、科目建议、占用、各轮交单与到账依据 |

**混合事项。** 秘书承办行政部分，Ego 分派专业判断与必要的独立验收。工单之间仅共享获准的时间、资源约束和结论。暂时缺位时保留依赖工作，永久交替按 AssignSecretary 接续。私人协作限获准的最小脱敏片段。

**专业职责。** 规格审查者独立于实现者和申请人，只看同版条款及调整意向。交付实现须独立验收。论文出处核查与双盲评审分别委派。Ego 核实匿名材料与回传意见的隔离依据。秘书处理文档清理，涉及专业内容的匿名判断另派获准的本地专业执行者。

**科研成果。** 同一成果跨论文、技术材料与项目共用实体引用。Ego 核实贡献与统计口径，按目标分别核对验收和发布许可。论文通过评审不代表项目通过验收。

**报销。** 秘书整理票据并引用适用时点的任职记录。财务专业执行者判断制度与科目。Ego 核实票据身份、交单效果和到账归属，按明细核对分配，再逐张核实核销结果。秘书维护票据排序和版式偏好，财务 Bot 仅维护财务判断领域的做法。单位制度、额度与到账引用原生依据。

## 业务契约责任索引

| 契约组 | 条目 | 行动实体 | 代表性任务流程 |
|---|---|---|---|
| CONTRACTS.CROSS_SCENE | RECEIPT | Ego | ReceiveWork |
| CONTRACTS.CROSS_SCENE | REPORT | Ego、Bot、Worker | ReportProgress |
| CONTRACTS.CROSS_SCENE | PERIODS | Ego、User | ResearchCycle、LifeCycle |
| CONTRACTS.CROSS_SCENE | CAPACITY | Ego | OfficeCycle、TrackMilestone |
| CONTRACTS.CROSS_SCENE | IMPACT | Ego | ReportOutputs |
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
