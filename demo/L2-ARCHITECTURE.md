---
version: 1.5.0
---

# L2 · 业务场景分工

下列 Demo 标识是[通用 L2](../specs/L2-ARCHITECTURE.md) 中同名实体承担[业务契约](L1-CONTRACTS.md)的职责。所有场景共用同一个 User、同一个 Ego 与同一份实体登记。本场景集预设本地机要秘书职责。秘书与其他具名岗位均按通用角色形成规则先获 User 批准再建立。

## DEMO_ROLES

### ROLES.Demo

#### User

**Role**: 保留跨场景最终决定权。

- **Observes**: 默认仅高亮 BLOCKED 与 AWAITING_USER。可随时查阅并行项目、待选方案、证据缺口和需本人判断的动作。
- **Decides**: 决定具名岗位及职责范围、架构、规格与核心验收约定、代码合并、论文立意与提交、对外沟通和日程变更、交单、付款、不可逆预订及敏感资料的办理、委派和外发用途。
- **Acts**: 通过接管提供原始材料和现实反馈、提出变更、批准、否决或改向。批准绑定本次动作、对象、版本与用途。

#### Ego

**Role**: 统筹各场景的质量目标、可自动办理的事项和保留决策。

- **Observes**: 按通用常设授权在本地读取和分析个人资料，接收已授权的来源变化、工单结果、独立核查意见与现实凭据。
- **Decides**: 判断投入、分工、门禁和办结依据。开发与研究通常按复利型考虑，工作与生活通常以低成本达标为目标。Ego 按具体事务的预期收益、风险、长期价值和已确认标准确定投入，情况变化时重估。场景分类不降低已确认的质量或验收要求。
- **Acts**: 组织下表的交付与审批，按异常和约定周期汇总。为各事务分别核对授权，对每次接管逐项归因。跟踪工作由 Ego 保持连续，认知任务按需委派，确定性动作可直接调度 Tool。

#### Bot

**Role**: 承接确需长期积累的专业做法。

- **Observes**: 读取当前工作获准的依据和自己的领域档案。
- **Decides**: 写作 Bot 根据获准的写作档案组织表达。财务专业 Bot 受派时结合适用制度提出科目建议，项目额度和实际到账以原生记录为准。
- **Acts**: 交付专业成果与依据。只依据 Ego 反馈提出本领域偏好修订，经 User 逐条批准后更新，不能验收自己的成果或替 User 做保留决定。

**跨场景预设 · 机要秘书（Secretary）。** 文件管理、机要文书和隐私处理是需要持续积累经验的长期职责。Ego 按 [PromoteRole](../specs/L3-RUNTIME/03-execution.md) 优先复用已有身份。尚无秘书时由 Ego 统一请批，State 核实 User 本次设岗决定后登记唯一身份和空档案。身份和可审阅的事务性偏好档案长期保留，按任务启动。可以与 Ego 共用本地模型，任务视角、权限和档案各自独立。

- **Observes**: 通过本次受限视角读取获准的原件、适用时点的个人事实引用、制度、表单要求、机要档案和 Ego 反馈。上次任务的原件和授权不会随身份自动带入。
- **Decides**: 在已确认的约束内选择文件分类、资料排序、报销单排版、代称和核对方法。任职信息矛盾交 Ego 核实，专业判断与保留决定分别交相应责任方。
- **Acts**: 按 [HandleConfidentialAdmin](L3-RUNTIME/06-secretary.md) 归集会议附件、填制报销单、准备论文匿名材料、还原指定字段或整理获准的个人证件。提交受限成果和缺口，只依据 Ego 的反馈提出机要偏好修订。
- **边界**: 不承担专业创作、财务裁决、全局取舍、审批或自身成果的独立验收。不改写个人事实、全局原则或其他领域档案。专业工作必须使用限本地的原文时，由 Ego 另选获准的本地专业执行者，秘书不代办专业工作。

#### Worker

**Role**: 单次分诊、执行或独立核查的受派者。

- **Observes**: 只读取获准的工单资料。开发对抗验收和论文双盲评审只接收匿名成果与冻结标准，可复核的匿名证据随成果交付。出处核查者按职责读取原始依据，不向双盲评审者透传。
- **Decides**: 受派分诊、财务判断、核查、比选或验收时分别判断来源、证据缺口、候选取舍或实际结果是否达标。能查到证据仍须核实其是否支持结论。
- **Acts**: 提交草稿、成果、差异或证据。独立验收与原执行分开委派，任务结束不保留私有偏好。

## DEMO_COMPONENTS

### COMPONENTS.Demo

#### State

**Component**: 按通用实体规则登记证据、历史版本和当前使用状态。

- **Type**: System
- **Input**: 对象来源、核实后的业务标识、实体与版本引用、申请归属、交单轮次和变更依据。
- **Output**: 同一对象的当前状态、冲突或补件提示、可核对的占用与核销依据。同一发票的不同文件共用一条登记记录，核销结果在所有引用它的事务中立即可见。区分本轮临时预留与原申请正式占用，保留各轮批准、提交、退件、付款明细分配与核销依据。事务终止后仍可依据新凭据更新共享票据，归档记录只读。

## 跨场景权责

ROLES.Demo 与 COMPONENTS.Demo 是通用角色与组件在场景中的别名。所有场景使用同一 State。下表中的通用流程见 [Root L3](../specs/L3-RUNTIME/01-affairs.md) 及其分册。

| 场景提供 | 统一处理入口 | 场景可引用的结果 |
|---|---|---|
| 目标、周期、完成标准、来源 | Triage | 事务引用及依赖关系 |
| 里程碑、待决项、阻塞原因、现实凭据 | Transition | 事务主状态及未决条件 |
| 操作后果、业务限制、所需批准 | DecideAuthority、ActionGrant、ExecuteAction | 有效授权结论与动作记录 |
| 成果、标准、风险与核验凭据 | ReviewScope、VerifyResult | 独立验收结论或豁免理由及完整检查依据 |
| 业务期限、办理耗时与来源能力 | WatchTiming | 提醒时点、延误与补救依据 |
| 岗位职责、领域做法 | PromoteRole、PreferenceWrite | 唯一身份、档案及批准版本 |
| 票据业务标识、占用资格与核销依据 | SharedRecord、RecordContracts、RecoverAffair | 统一实体、动作引用与核实结果 |

已获批的写作 Bot 维护论述和表达偏好，秘书维护机械排版、附件顺序及获准范围内的脱敏方法。期刊要求引用原文，披露权限只取 User 授权。Ego 统一审查归属，各岗位只维护本职做法。

## 场景交付边界

| 场景 | 执行与独立核验 | 持续跟踪的成果 |
|---|---|---|
| 开发 | 规格整理、编码、独立验收分别委派 | 冻结规格与核心测试、实现版本、自测、逐项验收、合并目标与实际结果 |
| 论文 | 撰写、出处核查、双盲评审分开委派 | 科学问题、论证与证据、稿件及评审版本、投稿凭据、逐条返修对照与最终决定 |
| 工作 | Worker 分诊或拟稿，机要秘书按需整理附件，Ego 统一跟进 | 多源事项、会议决定、责任人与期限、草稿、对外动作与后续履约依据 |
| 报销 | 机要秘书归集填表，财务专业 Bot 或 Worker 提出科目建议 | 票据实体、事由清单、科目建议、占用、各轮交单与到账依据 |
| 生活 | Worker 比选，Ego 呈现取舍并安排提醒 | 本期目标和结果、后续期限、精选方案、审批及现实反馈 |

**报销中的信息归属。** Ego 依据核实材料维护工作单位及任职期间。单位制度、可用额度与到账事实分别引用相应的原生记录。机要秘书维护票据排序和报销单版式偏好。财务专业 Bot 如需设置，仅维护财务判断领域的专属做法。模板、历史报销单和各领域档案都不能成为另一份现行任职记录。

**独立验收。** Ego 在安排工作时按 [ReviewScope](../specs/L3-RUNTIME/04-assurance.md) 判断是否须另派独立 Worker。State 在业务动作、交接和办结前核对当前版本的放行证据。开发独立验收、论文出处核查与双盲评审始终必需。State 对双盲评审的稿件和回传意见分别隔离身份线索。

**持续监听。** Ego 按 [WatchTiming](../specs/L3-RUNTIME/01-affairs.md) 结合各场景处置时间设定发现、上报和中断时限，时限不足时立即报告影响与补救。 Daemon 监听获准来源的票据和行程单变化，Tool 在授权内采集并提取字段。Daemon 复核锁定资产，按适用期限触发截稿、关账及周期提醒。监听中断时报告缺口，恢复后补查。单次 Worker 不承担常驻监听。

**证据与交接。** State 按通用职责维护唯一实体及只读视角。业务身份不能仅凭文件名或文件哈希判定。阶段继承事务意图、有效约束和相关决定，阶段间只通过已验收的交接封包传递成果。执行者不得私传上下文或其片段。

**动作与现实结果。** Tool 只执行获准的确定性动作，对外只发送必要参数。State 分别记录批准、实际动作与现实结果。线下交单等由 User 完成的动作以核实后的现实凭据为准。外部权威事实可推进对应事务，不能触发反省。

## 业务契约责任索引

| 契约组 | 条目 | 行动实体 | 基础设施职责 |
|---|---|---|---|
| CONTRACTS.CROSS_SCENE | SCOPE, CONDITIONS | Ego | State 提供统一记录和状态，Tool 核验动作 |
| CONTRACTS.CROSS_SCENE | REVIEW | Ego | State 核对各场景放行证据 |
| CONTRACTS.SECRETARY | IDENTITY | Ego、User | State 核对设岗批准、保持唯一身份和档案，按任务隔离视角 |
| CONTRACTS.SECRETARY | REMIT | Ego、Bot（机要秘书） | State 核对本地范围与交付版本，Tool 核验动作许可 |
| CONTRACTS.SECRETARY | PREFERENCES | Ego、Bot | State 校验唯一归属、反馈来源与 User 逐条批准 |
| CONTRACTS.DEVELOPMENT | BASELINE, DECISIONS, MERGE | Ego | State 冻结版本，Tool 核验合并许可并返回结果 |
| CONTRACTS.DEVELOPMENT | IMPLEMENT, INDEPENDENCE | Worker | Daemon 校验完整性，State 隔离验收 |
| CONTRACTS.DEVELOPMENT | PORTFOLIO | User | State 提供各项目断点 |
| CONTRACTS.RESEARCH | LITERATURE, SOURCES | Worker | State 关联出处并隔离评审 |
| CONTRACTS.RESEARCH | BLIND | Ego、Worker | State 双向隔离稿件与评审反馈 |
| CONTRACTS.RESEARCH | THESIS, SUBMISSION, REVISION | Ego | Daemon 跟踪期限，Tool 控制提交 |
| CONTRACTS.RESEARCH | WRITING | Bot、Worker | State 提供获准证据及版本 |
| CONTRACTS.OFFICE | DIGEST, MEETING, RELEASE | Ego | Daemon 汇集变化，Tool 控制对外动作 |
| CONTRACTS.OFFICE | DRAFT | Worker | State 保留草稿和待决事项 |
| CONTRACTS.REIMBURSEMENT | COLLECT, CHECK, MATERIALS, BUDGET | Ego | Daemon 监听来源和期限，Tool 采集、提取和核验，State 维护票据和证据包 |
| CONTRACTS.REIMBURSEMENT | CLAIM_FORM, EMPLOYMENT | Ego、Bot（机要秘书） | State 按适用时点提供任职引用并限制原件与表单访问 |
| CONTRACTS.REIMBURSEMENT | SUBMIT, SETTLEMENT | Ego | State 协调占用、交单轮次和核销，Tool 仅执行获准的线上动作 |
| CONTRACTS.LIFE | RECURRING, FEEDBACK | Ego | Daemon 跟踪周期与变化，State 保留输入来源与当期结果 |
| CONTRACTS.LIFE | OPTIONS | Worker | Tool 限定查询用途 |
| CONTRACTS.LIFE | SENSITIVE | Ego、Bot、Worker | State 限制资料范围，Tool 限制外部动作 |
