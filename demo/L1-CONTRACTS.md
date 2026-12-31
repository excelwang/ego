---
version: 1.5.0
---

# L1 · 业务场景契约

承接[业务愿景](L0-VISION.md)与[通用行为契约](../specs/L1-CONTRACTS.md)。场景中的自动操作限于已委派、已授权的范围。下列事前审批均为 User 保留的决定，批准只对所审动作、对象、版本及用途有效。准备、选择或验收通过均不产生对外执行许可。通用限制与场景要求同时生效，以更严格者为准。

## CONTRACTS.CROSS_SCENE · 跨场景协作

- **SCOPE**: Ego MUST 依据实际用途列全跨场景要求，将同一目标的多源信息交统一分诊，将同一动作的全部限制交由通用授权流程核对。
  > Covers L0: VISION.DEMO_COORDINATION
  > Responsibility: 跨场景归属与动作审批
  > Verification: 会议只跟进一次。因会议出行办理预订时，改期批准不能代替预订批准。对外发送证件时只批准发送文案也不能放行。

- **CONDITIONS**: Ego MUST 提交业务里程碑、待决条件及证据，按通用机制取得事务状态。各场景只引用裁定结果。
  > Covers L0: VISION.DEMO_COORDINATION
  > Responsibility: 业务进度与限制
  > Verification: 同一申请既有重报阻塞又在等待审核时，审核通知不能解除重报阻塞。

- **REVIEW**: Ego MUST 按[通用独立验收规则 ReviewScope](../specs/L3-RUNTIME/04-assurance.md)记录场景成果的验收安排及依据。依赖成果的动作、交接和办结须通过相应检查。业务审批不能替代独立验收。
  > Covers L0: VISION.DEMO_DEVELOPMENT, VISION.DEMO_RESEARCH, VISION.DEMO_OFFICE, VISION.DEMO_REIMBURSEMENT, VISION.DEMO_LIFE, VISION.DEMO_SECRETARY
  > Responsibility: 各场景成果放行
  > Verification: 关键预算归属需认知判断时，仅有财务建议和交单批准仍不能提交。纯确定性整理满足通用豁免条件时，能核对全部标准的检查依据。

## CONTRACTS.SECRETARY · 跨场景机要秘书

本组在[通用本地机要处理契约](../specs/L1-CONTRACTS.md)上规定场景岗位。以下“秘书”均指这名本地具名 Bot。

- **IDENTITY**: Ego MUST 为全部场景复用唯一的机要秘书。场景只预设职责，首次设岗须由 User 在接管时明确批准角色及职责范围，获批后才可登记身份和空档案。属于机要文书职责的工作即使只办理一次也交给该秘书。每次办理单独核对授权，不得按场景复制角色或让普通工作一律经秘书中转。
  > Covers L0: VISION.DEMO_SECRETARY
  > Responsibility: 跨场景身份复用
  > Verification: 待批或驳回时不建档、不改派他人代办秘书职责，暂停依赖步骤，无关工作继续。并发首次申请只请批一次。获批后同一用户的会议附件归集和报销填单由同一身份办理，沿用一份领域档案。报销工单无法凭该身份读取会议原件，普通拟稿可以直接委派。

- **REMIT**: 机要秘书 MUST 在获准的本地环境中整理文件、归集和客观汇总材料、处理表单及按需脱敏和还原。不得承担专业内容创作、全局取舍、审批或自身成果的独立验收。Ego MUST 将超出职责的部分另行安排。
  > Covers L0: VISION.DEMO_SECRETARY, VISION.DEMO_RESERVED
  > Responsibility: 文书办理与专业执行分工
  > Verification: 论文匿名材料可由秘书准备，论证由获准的专业执行者完成。若论证必须使用限本地的原件，Ego 选择获准的本地专业执行者，缺少合格人选时报告缺口，不把专业写作改派给秘书。

- **PREFERENCES**: 机要秘书 MUST 只维护文件整理、文书办理和隐私处理特有的做法，仅依据 Ego 的反馈提出修订，经 User 逐条批准后生效。Ego 和其他 Bot MUST 引用相应规则，不得在另一档案重复维护。秘书不能把个人事实、外部制度、披露权限或专业领域规则固化为自己的偏好。
  > Covers L0: VISION.DEMO_SECRETARY
  > Responsibility: 事务性偏好的唯一维护
  > Verification: 文件命名、表单版式和代称使用方法可由秘书提议。用户批准一种代称规则后，多个适用场景引用同一有效版本，原文接收权限保持不变。调整任职信息只更新 Ego 维护的事实。

## CONTRACTS.DEVELOPMENT · 项目开发

原稿 §7.1、§7.2。以高可靠交付为目标。

- **BASELINE**: Ego MUST 组织将零散意图收敛为结构化规格、接口定义、适用的性能、并发与安全指标及核心验收用例。规格和核心验收测试（含断言）经 User 确认后立即只读锁定，并持续校验完整性。
  > Covers L0: VISION.DEMO_DEVELOPMENT, VISION.DEMO_RESERVED
  > Responsibility: 建立可独立检查的基准
  > Verification: 每项约定有对应判据。未获批准就修改规格或删除核心断言时，改动被拒绝，原基准保留，相关活动事务阻塞并告警。

- **DECISIONS**: Ego MUST 将架构决策、规格及核心验收约定变更、代码合并分别交 User 事前批准。可在既有授权内安排 Worker 实现与自测。
  > Covers L0: VISION.DEMO_DEVELOPMENT, VISION.DEMO_RESERVED
  > Responsibility: 保留项目决定权
  > Verification: 可撤销的架构改动也要请批。批准改规格不能代替合并批准。

- **IMPLEMENT**: Worker MUST 按冻结版本实现并自测。发现矛盾或不可行时暂停受影响的工作并提出变更，不得修改冻结依据。
  > Covers L0: VISION.DEMO_DEVELOPMENT
  > Responsibility: 交付实现和自测证据
  > Verification: 变更申请未决或被驳回时仍按原断言判断，不得用提议中的新标准验收当前实现。

- **INDEPENDENCE**: Worker MUST 独立于编码者，按冻结标准逐项核实匿名实现的实际结果，检查硬编码或模拟结果冒充真实交付、弱化或跳过断言、遗漏异常和边界处理、偏离架构等降标行为。
  > Covers L0: VISION.DEMO_DEVELOPMENT
  > Responsibility: 反降标验收
  > Verification: 即使自测通过，实测指标未达标、缺少可复核结果或存在降标行为均不通过，分别给出偏差或缺口。

- **MERGE**: Ego MUST 只将已通过独立验收且版本一致的成果交 User 决定是否合并。合并前核对项目、目标和候选版本，合并后核实实际结果。
  > Covers L0: VISION.DEMO_DEVELOPMENT, VISION.DEMO_RESERVED
  > Responsibility: 约束合并范围
  > Verification: 候选版本或目标改变后，旧批准不能放行。以合并为完成条件时，仅有审批或动作受理记录不能办结。

- **PORTFOLIO**: User MUST 能同时查看各项目的当前阶段、最近已验收成果、阻碍和待决事项，并在对应断点接管。
  > Covers L0: VISION.DEMO_DEVELOPMENT
  > Responsibility: 并行项目透视
  > Verification: 一个项目因规格冲突暂停时，可独立跟进另一项目。

## CONTRACTS.RESEARCH · 论文写作

原稿 §7.1、§7.3。以严谨原创和逐项可核实为目标。

- **LITERATURE**: Worker MUST 在每次文献跟踪任务中检索、筛选相关文献并更新研究脉络，保留原文位置及与科学问题的关联。
  > Covers L0: VISION.DEMO_RESEARCH
  > Responsibility: 追踪文献
  > Verification: 新文献能定位原文和相关论点，重复文献不重复计作独立证据。

- **THESIS**: Ego MUST 组织持续跟踪文献，先收敛单一科学问题、论证链与实验证据，由 User 确认核心立意后再安排正文撰写。检索、整理和格式检查可在授权内自动进行。
  > Covers L0: VISION.DEMO_RESEARCH, VISION.DEMO_RESERVED
  > Responsibility: 定调与写作边界
  > Verification: 材料齐全但核心论点未获确认时不得自行定调。

- **WRITING**: Bot 和 Worker MUST 在承担写作时围绕已确认的问题克制表达，逐条给出引用、实验数据和对比结论的可核实出处。
  > Covers L0: VISION.DEMO_RESEARCH
  > Responsibility: 论证可溯源
  > Verification: 单个数据点或对比结论缺少可核实出处时不能作为已证实结论交付。

- **SOURCES**: Worker MUST 在独立于写作者的核查任务中，逐项验证引用、实验数据和对比结论的出处及其对当前论证的支持程度。
  > Covers L0: VISION.DEMO_RESEARCH
  > Responsibility: 核实证据与主张的对应关系
  > Verification: 原文可找到但不支持相应结论时，指出不符之处。无法取得必要依据时列明缺口。两种情况均不能通过核查。

- **BLIND**: Worker MUST 在双盲评审中独立于作者和出处核查者，检查创新性、实验漏洞、逻辑跳跃和图表自洽性。Ego MUST 保证写作者只获得匿名评审反馈，无法反查评审者身份。
  > Covers L0: VISION.DEMO_RESEARCH
  > Responsibility: 隔离评审
  > Verification: 评审者只凭匿名稿件、匿名证据和已确认标准判断。若能直接或通过引用获取作者身份、草稿过程、作者辩护或写作偏好，立即停止评审。若批注、属性或引用暴露评审者身份，不向写作者交付。User 和 Ego 仍可核对原始记录。

- **SUBMISSION**: Ego MUST 跟踪截稿倒计时、目标格式与投稿结果。首次投稿和返修提交均须核实当前稿件的出处核查、双盲评审及格式检查已通过，并取得 User 对本次目标和提交版本的事前批准。
  > Covers L0: VISION.DEMO_RESEARCH, VISION.DEMO_RESERVED
  > Responsibility: 提交控制
  > Verification: 截稿临近不能跳过未通过的检查。更换投稿目标或修改提交版本后原批准失效。投稿回执不能当作最终审稿决定。

- **REVISION**: Ego MUST 组织逐条拆解审稿意见，关联修改位置或不采纳理由，核对回复信（Rebuttal）与实际稿件。
  > Covers L0: VISION.DEMO_RESEARCH
  > Responsibility: 返修跟踪
  > Verification: 能查到每条意见的答复及修改对照，遗漏或答复与稿件不符时不标记返修完成。

## CONTRACTS.OFFICE · 工作琐事

原稿 §7.1、§7.4。以低打扰和重要事项无遗漏为目标。

- **DIGEST**: Ego MUST 组织邮件、日程、消息与文档动态的持续分诊，授权内自主归集，按日或周汇总，只对例外事项主动打扰。
  > Covers L0: VISION.DEMO_OFFICE
  > Responsibility: 降噪与跟进
  > Verification: 同一行动项跨渠道出现时可追溯各来源，普通通知不逐条打断，临近到期的异常可见。已放弃的低价值邮件不再触发调研、拟稿或请批。

- **MEETING**: Ego MUST 组织会前议程和背景材料，会后沉淀纪要、决议及行动项并跟进责任人和期限。
  > Covers L0: VISION.DEMO_OFFICE
  > Responsibility: 会议闭环
  > Verification: 会议结束不自动办结未完成的行动项。未确定的责任人或期限清晰可见。

- **DRAFT**: Worker MUST 在受派时提供邮件、评审意见或汇报材料草稿，分别标明待核事实、敏感表态与拟作出的承诺。
  > Covers L0: VISION.DEMO_OFFICE
  > Responsibility: 草拟沟通内容
  > Verification: 用户能在对外发送前核对内容和承诺。

- **RELEASE**: Ego MUST 将对外发送、公开发布、对外承诺、敏感表态和日程变更交 User 事前审批。缺少批准时等待 User 决定。
  > Covers L0: VISION.DEMO_OFFICE, VISION.DEMO_RESERVED
  > Responsibility: 沟通和日程边界
  > Verification: 确认草稿不能代替发送批准。改动正文、收件范围或约定时间后，原批准不能放行。小额承诺也须请批，解决冲突的建议不能直接改写日历。

## CONTRACTS.REIMBURSEMENT · 工作琐事中的发票报销

原稿 §7.4。以全局查重、材料合规和实际到账为完成依据。

- **COLLECT**: Ego MUST 组织从获准来源自动采集电子发票（PDF、OFD）和行程单，接收 User 在接管时提供的纸票、定额票、登机牌、水单及会议通知，关联原件与提取字段。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 多源归集
  > Verification: 模糊票号保留原件并标为待核，不得猜测补全后放行。

- **CLAIM_FORM**: Ego MUST 将报销文书工作委派给本地机要秘书。机要秘书 MUST 在本次授权内整理票据、填制报销单，按适用时点引用任职信息和单位制度，按已批准的偏好排列票据和编排表单。不自行修改个人事实、裁决预算归属、批准交单或付款。
  > Covers L0: VISION.DEMO_REIMBURSEMENT, VISION.DEMO_RESERVED
  > Responsibility: 报销单与票据整理
  > Verification: 即使只办理一笔报销，秘书也仅取得本申请所需的资料。模板只保留字段和版式，不固定单位名称。票据排序等长期偏好的变更须经用户逐条批准，交单批准不能代替偏好审批。

- **EMPLOYMENT**: Ego MUST 核实并统一维护工作单位及任职期间。机要秘书 MUST 按报销依据指定的日期引用相应记录，遇到同一期间的资料矛盾时提交出处，暂停依赖该事实的填报，核实后复核受影响的材料。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 任职信息核对
  > Verification: 若制度按出差日期确定单位，调动前后的两次出差分别引用甲、乙单位。历史凭证不随调动改写。同期证明冲突时不能按最新表格覆盖原记录，无关票据仍可整理。

- **CHECK**: Ego MUST 在归集时及交单前组织自动核验抬头、税号与日期有效性，按发票号跨事务查重。确认重报或超期已不符合办理条件时阻塞相关申请并上报。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 合规和全局查重
  > Verification: 同一发票的截图与 PDF 指向同一票据，重复采集不触发重报阻塞。两个申请不能同时占用同一票据。一处核销后，其他事务立即可见且不能再次核销。

- **MATERIALS**: Ego MUST 按差旅、会议、采购或测试等事由自动维护证据包，以引用挂载材料，主动提示缺件并在月度、年度关账前按适用期限预警。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 材料与期限
  > Verification: 缺少一项必需附件时显示缺口，补件后复核，已有材料不重复收集。

- **BUDGET**: Ego MUST 安排受派者依据全局原则、适用的报销口径和项目额度提出课题与预算科目归属建议，标明依据和冲突。由获授权的财务专业 Bot 或 Worker 判断，不能仅为整理票据另设承担相同职责的 Bot。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 科目建议
  > Verification: 额度不足或无法确认归属时提示待决，不代替审批或扣减额度。

- **SUBMIT**: Ego MUST 在证据包和合规检查通过后，取得 User 对本次交单的批准，跟进线下交单、财务审核和退回补件。每轮以同一动作引用关联材料、批准、票据预留、正式占用及交单凭据。补件后重新核验并取得新一轮交单批准。
  > Covers L0: VISION.DEMO_REIMBURSEMENT, VISION.DEMO_RESERVED
  > Responsibility: 交单与退补
  > Verification: 同一轮请求重复到达不重复交单。线上提交结果未知时不能改线下重交或释放占用。预留前被拦截不新增占用。确认未发起且原路径已关闭时仅释放本次新增预留，保留原申请已有占用。退回补件时保留原申请关联，新一轮获批后可再次交单，其他申请不得抢占票据。

- **SETTLEMENT**: Ego MUST 跟进待打款和实际到账，仅在到账凭据能唯一归属本申请、足额到账并完成一次性核销后，才可按完成归档。终止后核实的到账仍须独立留证并核销相应票据，原事务保持终止归档。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 到账核销
  > Verification: 交单回执、审核通过或待打款通知均不能证明到账。同人同额同批的两份申请无法区分时均不核销。合并付款须有可逐笔核对的权威明细，同一款项不得重复计入。终止后到账不重开事务。

## CONTRACTS.LIFE · 生活琐事

原稿 §7.1、§7.5。以低摩擦决策和隐私保护为目标。

- **RECURRING**: Ego MUST 持续跟进账单、续费、证件到期、体检、维保和出行准备，按期限提醒，分别核实本期结果与后续周期。
  > Covers L0: VISION.DEMO_LIFE
  > Responsibility: 周期托管
  > Verification: 约定要办妥的事项不能仅凭提醒已发出办结。本期完成后仍可查到下期提醒，上一期的付款批准不能沿用。

- **FEEDBACK**: Ego MUST 接收 User 在接管时提供的票据、现场记录、想法、线下沟通结果与真实感受，判断是否调整当前事务或发起后续事项，并按通用反省规则对每次接管逐项归因。
  > Covers L0: VISION.DEMO_LIFE
  > Responsibility: 临场变化与偏好归因
  > Verification: 行程变化后，旧方案的冲突动作停止。一次临时取舍不自动改变长期偏好。外部权威凭据可经核实推进事务，不能触发反省。

- **OPTIONS**: Worker MUST 在授权内调研比选，经 Ego 向 User 呈现符合偏好的 2–3 个精选方案与核心取舍。可行方案不足时如实说明缺口。
  > Covers L0: VISION.DEMO_LIFE
  > Responsibility: 减少决策负担
  > Verification: 已有五个合格选项时只呈现两到三个，达到约定要求后停止扩展选项。仅有一个时不虚构备选。

- **SENSITIVE**: Ego、Bot 和 Worker MUST 在付款、不可逆预订、将个人证件或家庭敏感资料用于具体办理、委派或外发前取得 User 对本次用途的明确批准。Ego 本地读取与分析沿用通用常设授权。外部比选不得携带证件和家庭敏感资料。
  > Covers L0: VISION.DEMO_LIFE, VISION.DEMO_RESERVED
  > Responsibility: 资金和隐私红线
  > Verification: Ego 可在本地核对证件有效期，无需单独请批。用户选中方案或批准秘书整理资料后，仍不能自动付款、作出不可逆预订或将原件发往查询方。小额付款同样需要本次批准。
