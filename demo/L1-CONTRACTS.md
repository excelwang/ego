---
version: 1.19.0
---

# L1 · 业务场景契约

承接[业务愿景](L0-VISION.md)与[通用行为契约 v1.28.0](../specs/L1-CONTRACTS.md)。自动操作须在授权内，委派执行还须符合本次工单范围。下列事前审批均为 User 保留的决定，批准只对所审动作、对象、版本及用途有效。准备、选择或验收通过均不产生对外执行许可。通用限制与场景要求同时生效，以更严格者为准。

## CONTRACTS.CROSS_SCENE · 跨场景协作

- **SCOPE**: Ego MUST 按 Root FACTS 核对多源资料是否指向同一对象，再按 GOAL 区分办理目标、工作、待决事项和独立交付。改期、缴费、交单按业务对象、期次、预期结果与已办凭据识别同一效果。同一对象不自动共用办理结果或授权。无事务请批沿用原依据，按 Root QUIET_PROGRESS 展示。立项前放弃候选事项时按 Root FILTER 和 EXPIRY 撤出失效关联，保留共享请求的其他用途。Ego MUST 按 Root COMPOSITION 逐项核对登记的候选限制，补充实际用途和渠道涉及的跨场景要求。
  > Covers L0: VISION.DEMO_COORDINATION
  > Responsibility: 跨场景归属与动作审批
  > Verification: 同一会议的邮件和日历并发到达时，同版材料只整理一次，改期只请批一次，不能沿用改期批准预订。发送文案获批但漏核附件的证件限制时不能取得许可。账单邮件与续费提醒指向同一期时只付款一次。首张发票出现前需补充采集权限时，直接从监听委托请批，后续关联账期不重复请批。放弃候选会议后，迟到批准不能恢复会议分诊，仍需同一附件的独立出行事项保留原请求。

- **CONDITIONS**: Ego MUST 在立项时区分办理成果、单次尝试的结果与整体目标，明确投入标准及适用的期限、投入上限和退出条件。需要自主终止时核实相应授权。按 Root Transition 提交匹配凭据，分别核对剩余等待及限制。归档按 Root JOB_EXECUTION 停止相关业务工单，保留独立委托和未结效果的核实依据。撤出失效选项后按剩余目标判断能否继续。按 TIMELINESS 说明预警渠道、切换条件、接管限制及覆盖缺口，恢复后按 RECOVERY 核对漏报、在途结果和剩余办理时间。
  > Covers L0: VISION.DEMO_COORDINATION, VISION.DEMO_CONTINUITY
  > Responsibility: 业务进度与限制
  > Verification: 已按确认约定因违规重报硬阻塞时，审核通知不能解除该阻塞。核实正式拒稿后结束该稿的决定等待，可满足取得决定的目标，不能满足录用目标。过期报价不得继续请批，投入耗尽不自动终止。会议事务终止后旧工单不能再打开附件，独立报销仍按原授权办理。未判读的接管输入可能撤销唯一关账告警渠道时，暂缓外发并记录缺口。已预留的关账告警切换渠道时，原请求须确认未发起且已关闭，效果不明时不得改发。关账预警依赖的宿主停机时，可核对事前说明的限制和恢复后的补报。

- **PERIODS**: Ego MUST 区分长期委托与单期目标，按 User 的调整、暂停、恢复和终止决定安排后续各期，按 Root RECURRING 核对新旧期次的覆盖范围、遗漏和已办结果。
  > Covers L0: VISION.DEMO_CONTINUITY, VISION.DEMO_LIFE, VISION.DEMO_RESEARCH
  > Responsibility: 持续办理与单期结果
  > Verification: 跳过本周检索不影响下周。周检索改月检索时复用已覆盖部分，补查遗漏与新增资料。暂停期间不新开任务，恢复时已在线下办妥的当期事项不重复办理。

- **CAPACITY**: Ego MUST 在安排有竞争的时段、经费、设备、计算时间或并发名额前核对已有承诺与实际余量，说明冲突、替代安排和代价，保留 User 对日程和资金的决定权。
  > Covers L0: VISION.DEMO_COORDINATION, VISION.DEMO_RESERVED
  > Responsibility: 跨事项资源取舍
  > Verification: 余额 10 万元尚未扣除 6 万元承诺，另有两笔分别需 3 万元和 4 万元的申请时，不得同时分配。内部预留不能当作预约成功。不计费的本地性能测试与实验复现共用一个计算名额时不得同时启动，已由工单预留的用量不重复占用。

- **IMPACT**: Ego MUST 按 Root FACT_OWNER 保持项目指标等共享事实的唯一维护权，资格失效时重新指定维护者。归档后更正指标仍由登记的 Ego 或独立受派的合格维护 Bot 办理。涉及重要专业判断时须先按 REVIEW 独立核验。Ego MUST 按实际引用核对对象误合并、重复登记和事实更正对其他事项及已交付版本的影响，暂停受影响部分的使用，按原验收及授权要求组织纠正。
  > Covers L0: VISION.DEMO_CORRECTION, VISION.DEMO_PROGRAM
  > Responsibility: 跨场景复核与补救
  > Verification: 原维护者退出后不能补写指标，新任须核对未决差异。数据纠错时能定位引用该数据的论文和验收材料，无关成果照常使用。已提交版本可追溯，未经批准不对外重发。项目归档后更正实测指标，不能重启原编制工单、改写归档报告或凭更正直接重发。更正依赖异常样本剔除判断时，核验未通过不得采用新值，核验者无权代写。

- **REVIEW**: Ego MUST 区分分诊或维护依据、业务交付、动作回执与现实结果。无事务核验仅供原用途采信，按 Root QUALITY 判断是否值得补核。停止追加投入时保留证据缺口和仍需履行的义务。正式交付按事务、目标、版本、标准与轮次安排验收。Ego 核齐分项依据，按 Root VERIFY 验收。内部自检须保留执行者与 Ego 对同版成果的逐项依据。用途变化时重判。仅正式验收按 Root FAILURE_LIMIT 计次，外部退补或返修不直接计作内部失败。多项证据按 Root BUNDLE 标明必需项及依赖环节。业务审批不能代替证据或验收。
  > Covers L0: VISION.DEMO_DEVELOPMENT, VISION.DEMO_RESEARCH, VISION.DEMO_OFFICE, VISION.DEMO_REIMBURSEMENT, VISION.DEMO_LIFE, VISION.DEMO_SECRETARY, VISION.DEMO_PROGRAM, VISION.DEMO_EXPERIMENT, VISION.DEMO_OPERATIONS, VISION.DEMO_DISCLOSURE, VISION.DEMO_CORRECTION
  > Responsibility: 原用途采信与业务成果放行
  > Verification: 关键预算归属需认知判断时，仅有财务建议和交单批准仍不能提交。获准工具可检查待验清单，不能据此交付。实现同轮两项确认未达标只计一次正式失败。实测凭据跨入口重复送达时仅同轮补核一次。待核期间报告换版不另扣重试额度，旧版迟到结论不能放行新版。最后一次重试通过后，获批变更触发重验，原总额度不恢复。文件清单采用完整校验时，旧版或漏项的检查凭据不能放行。无独立验收要求且低风险、易纠正的内部比选稿可由秘书自检、Ego 复核，仅有秘书自述时待核，复核通过也不能直接预订。无事务核验通过的指标用于新报告时仍须正式验收报告。无阶段的项目仍缺必需的实测记录时，报告已通过验收也不能按完成归档。指标补核停办后不采用争议值，仍跟踪申报期限。单纯读取目录快照无需另验回执，交付盘点清单仍须验收。

- **RECEIPT**: Ego MUST 核对实际发起者、受派者、原任务、交付版本和授权范围，选择与审批分别记录。私人答复只沿原任务交付获准的用户。
  > Covers L0: VISION.DEMO_HANDOFF, VISION.DEMO_PRIVATE
  > Responsibility: 原单验收
  > Verification: 正确版本由其他成员转贴时不放行。用户已就原事项作出的有效决定不重复询问，不代替新增授权。

- **REPORT**: Bot 和 Worker MUST 在获准工作中按共享范围报告重要进展、风险和协调请求。Ego MUST 区分知会、求助、正式交付和新信号，答复只用本项获准信息。Ego MUST 判断组合后能否反推出禁传信息，按 Root 的 ProjectView 限制各来源及最终交付范围。
  > Covers L0: VISION.DEMO_HANDOFF
  > Responsibility: 主动汇报与请教
  > Verification: 同一阻塞不循环汇报或反派。成员问及私人材料不能触发查信、确认材料存在或取得本人委派权限。两份分别可读的材料合并后能反推出私人事项时，须裁剪并重核或拒绝交付。

## CONTRACTS.SECRETARY · 跨场景机要秘书

本组在[通用本地机要处理契约](../specs/L1-CONTRACTS.md)上规定场景岗位。以下“秘书”均指这名本地具名 Bot。

- **IDENTITY**: Ego MUST 为所有日常琐事复用同一名本地机要秘书，包括专业项目中的行政事务和一次性小事。首次设岗和扩责须由 User 事前明确批准，与交替共用 Root PromoteRole 的职责归属核验。不得要求 User 分类或按工作、生活拆单、换人、另建档案。每次办理单独核权，参数和检查条件已确定的获准步骤可按 Root COMMAND 直调 Tool，包括提醒、采集、校验和本地脱敏或还原。直调只覆盖该步骤，不替代秘书初筛、文书判断或专业核验。职责收缩或能力失效时停派停办受影响步骤，保留待办与必要监听，恢复前复核能力、权限与断点。交替按 SUCCESSION 办理，至多一名现任。
  > Covers L0: VISION.DEMO_SECRETARY
  > Responsibility: 跨场景身份复用
  > Verification: 待批或驳回时不建档、不改派他人代办秘书职责，暂停依赖步骤，无关工作继续。并发首次申请只请批一次。获批后同一用户的会议附件归集和报销填单由同一身份办理，沿用一份领域档案。会议改期与家庭预约冲突时由同一秘书整理取舍，不能把家庭资料写入会议通知。报销工单无法凭该身份读取会议原件。接管输入可能撤销会议附件读取权时，按 Root TAKEOVER 暂缓相关读取，无关报销继续。邮件能力中断不影响已获准的本地整理，恢复后不得重做 User 已办事项或恢复被撤销的预订职责。确定参数的获准提醒不依赖秘书设岗、工单、阶段或回执验收计划。换任前任一必要迁移批准失效均不部分切换，换任后不得继承原任务权限。会议与报销并发申请同一附件整理职责时，设岗与扩责最多产生一名现任和一份生效档案。撤销旧职责无需等待新职责获批。

- **REMIT**: 机要秘书 MUST 在获准的本地环境中负责日常信息初筛、日程与会议、沟通拟稿、调研比选、预约与出行、账单续费、报销、文书和隐私处理等琐事，跟进至结果可核实或明确停止。不得承担专业内容创作、全局取舍、审批或自身成果的独立验收。Ego MUST 另行安排专业判断和必要的独立验收。秘书收到获准结论后接续日常办理。
  > Covers L0: VISION.DEMO_SECRETARY, VISION.DEMO_RESERVED
  > Responsibility: 文书办理与专业执行分工
  > Verification: 论文匿名材料可由秘书准备，论证由获准的专业执行者完成。若论证必须使用限本地的原件，Ego 选择获准的本地专业执行者，缺少合格人选时报告缺口，不把专业写作改派给秘书。

- **PREFERENCES**: 机要秘书 MUST 只维护日常办理特有的做法，包括提醒、比选呈现、文件整理和隐私处理，仅依据 Ego 的反馈提出修订，经 User 逐条批准后生效。Ego 和其他 Bot MUST 引用相应规则，不得在另一档案重复维护。秘书不能把个人事实、外部制度、披露权限或专业领域规则固化为自己的偏好。当次办理涉及相互冲突的排序或版式要求时，秘书 MUST 按 Root PRECEDENCE 提交适用范围、冲突项与选择依据。
  > Covers L0: VISION.DEMO_SECRETARY
  > Responsibility: 事务性偏好的唯一维护
  > Verification: 文件命名、表单版式和代称使用方法可由秘书提议。用户批准一种代称规则后，多个适用场景引用同一有效版本，原文接收权限保持不变。调整任职信息只更新 Ego 维护的事实。本次约定按行程排序时，不得沿用与之冲突的按金额排序偏好。原偏好在其他适用事务中仍有效。独立维护版式提案中断后，沿原提案核实批准与生效情况，不建报销事务或重复写入。

- **MAIL**: 机要秘书 MUST 仅按已核实的本人委托只读查询指定邮件与附件，区分列出、取得、读取与核实。逐项列出来源和未查明部分。
  > Covers L0: VISION.DEMO_PRIVATE
  > Responsibility: 按需查信
  > Verification: 上月收信不等于上月开票。压缩包只下载未核查时不得计入已核实票据。单封失败不丢弃其他有效结果。

- **CATALOG**: 机要秘书 MUST 按获准目录与字段盘点，区分推测分类、已核事实和未覆盖范围。盘点不产生修改权。
  > Covers L0: VISION.DEMO_PRIVATE
  > Responsibility: 只读盘点
  > Verification: 仅授权元数据时不读正文，不因同名判定重复。未授权的文件名不进入结果，不移动、改名或删除文件。

- **PRIVATE_EDIT**: 机要秘书 MUST 先判断能否在职责内独立办理，专业协作只放行获准的最小脱敏片段。多个有效候选稿由 User 选定。修订另存后回读，保留原件。
  > Covers L0: VISION.DEMO_PRIVATE
  > Responsibility: 私人文稿交付
  > Verification: 错人、错版、标记指代变化或授权过期均不得还原。只评审时仅交意见。未核实保存结果不得报完成，未检查排版须说明。唯一映射可由本地 Tool 还原。仍须核实选版、写入许可和新副本内容，标记相同但指代有歧义时停办。

## CONTRACTS.DEVELOPMENT · 产品研发与运行维护

原稿 §7.1、§7.2。以高可靠交付为目标。

- **BASELINE**: Ego MUST 区分探索性验证、小型实现和正式项目。仅验证可行性时，记录问题、条件、判据、投入边界和局限，按 ReviewScope 核实结论，无须为此建立完整交付规格。交付实现须明确规格、接口、适用的性能、并发与安全指标及核心验收用例，小型实现可合并记录。规格和核心验收测试（含断言）经 User 确认后立即只读锁定，并持续校验完整性。
  > Covers L0: VISION.DEMO_DEVELOPMENT, VISION.DEMO_RESERVED
  > Responsibility: 建立可独立检查的基准
  > Verification: 每项约定有对应判据。未获批准就修改规格或删除核心断言时，改动被拒绝，原基准保留，相关活动事务阻塞并告警。暂时无法读取核心断言时暂停依赖该版本的验收，仅凭读取失败不触发硬阻塞。实际篡改后即使已恢复断言，解除阻塞也不恢复未经复核的测试结论。探索结果不能直接合并。小型实现省略阶段仍须按冻结判据独立验收。

- **DECISIONS**: Ego MUST 将架构决策、规格及核心验收约定变更、代码合并分别交 User 事前批准。可在既有授权内安排 Worker 实现与自测。
  > Covers L0: VISION.DEMO_DEVELOPMENT, VISION.DEMO_RESERVED
  > Responsibility: 保留项目决定权
  > Verification: 可撤销的架构改动也要请批。批准改规格不能代替合并批准。

- **IMPLEMENT**: Worker MUST 在交付实现时按冻结版本实现并自测，探索转交付时先补齐基准。修正期间须随进度保留候选版本、已完成修改及未验证项，供 Ego 核实接续条件。发现矛盾或不可行时暂停受影响的工作并提出变更，不得修改冻结依据。
  > Covers L0: VISION.DEMO_DEVELOPMENT
  > Responsibility: 交付实现和自测证据
  > Verification: 变更申请未决或被驳回时仍按原断言判断，不得用提议中的新标准验收当前实现。最后一次修正中断后，核实可接续的进度不重复扣次，确认只能从头重做且额度耗尽时阻塞并上报。

- **INDEPENDENCE**: Worker MUST 独立于编码者，按冻结标准逐项核实匿名实现的实际结果，检查硬编码或模拟结果冒充真实交付、弱化或跳过断言、遗漏异常和边界处理、偏离架构等降标行为。
  > Covers L0: VISION.DEMO_DEVELOPMENT
  > Responsibility: 反降标验收
  > Verification: 自测通过但实测未达标、执行者漏做必检项或降低标准时判未达标。仅因评审环境中断无法核实时待核。两者均不能合并。已启动修正后撤权，即使有可用补丁也须核清后关闭原请求，保留已用次数。解除重试阻塞后仍须复验通过并取得合并批准。

- **MERGE**: Ego MUST 只将已通过独立验收且版本一致的成果交 User 决定是否合并。合并前核对项目、目标和候选版本，合并后核实实际结果。
  > Covers L0: VISION.DEMO_DEVELOPMENT, VISION.DEMO_RESERVED
  > Responsibility: 约束合并范围
  > Verification: 候选版本或目标改变后，旧批准不能放行。以合并为完成条件时，仅有审批或动作受理记录不能办结。

- **PORTFOLIO**: User MUST 能同时查看各项目的当前阶段、最近已验收成果、阻碍和待决事项，并在对应断点接管。
  > Covers L0: VISION.DEMO_DEVELOPMENT
  > Responsibility: 并行项目透视
  > Verification: 一个项目因规格冲突暂停时，可独立跟进另一项目。

- **SPEC_REVIEW**: Worker MUST 在独立规格审查中只依据同一基线的既有条款，判断上位目标、职责边界和变更必要性，交付意见及依据。不得代批或改写生效规格。
  > Covers L0: VISION.DEMO_PRODUCT, VISION.DEMO_RESERVED
  > Responsibility: 独立产品审查
  > Verification: 夹带实现、测试或日志时退回。规格明确而实现偏离时要求按原约定修正。基线变化后重新审查。

- **DIAGNOSIS**: 受派 Bot 和 Worker MUST 保留首次失败、受影响范围、依赖、复现条件与归因依据，仅在条件可比时判断性能变化。
  > Covers L0: VISION.DEMO_OPERATIONS
  > Responsibility: 故障与性能判断
  > Verification: 两次负载不同不得直接宣称优化。跨项目故障能区分首个已证实偏差与尚待验证的推测。

- **ROLLOUT**: Ego MUST 在运行变更前核对目标、版本、资源风险、授权和回退条件，分别记录实现、测试、部署和实际效果。以恢复为目标时须核实原问题与关联路径。
  > Covers L0: VISION.DEMO_OPERATIONS
  > Responsibility: 变更与运行验收
  > Verification: 合并成功但未部署时不认定恢复。回退受理后仍须核实实际版本和服务效果，不自动扩大执行授权。

- **CAPABILITY**: Ego MUST 分开记录职责提议、User 批准、实际接入和能力验证依据。维护仅使用获准的职责与技能定义和验证材料。
  > Covers L0: VISION.DEMO_CAPABILITY
  > Responsibility: 能力验证
  > Verification: 已获批但未能完成代表性任务时不得标为可用。不得为排障查看或代查成员私人会话、记忆、私人文件或配置。

## CONTRACTS.RESEARCH · 科学研究与学术成果

原稿 §7.1、§7.3。以严谨原创和逐项可核实为目标。仅研究、专利技术材料和论文可分别交付，立意与投稿要求适用于论文。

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
  > Verification: 原文不支持结论或作者漏交本轮必交出处时判未达标。已交出处因访问中断暂不可核实时列为待核。两种情况均不得放行。

- **BLIND**: Worker MUST 在双盲评审中独立于作者和出处核查者，检查创新性、实验漏洞、逻辑跳跃和图表自洽性。Ego MUST 核对双向隔离依据，按 Root ReviewGate 将双盲结论逐项关联到保真依据覆盖的原稿版本和标准。稿件与反馈按 Root RedactMaterials 在本地核验。已有匿名反馈经核实后按 ProjectView 回传。清理署名或属性按 SECRETARY.IDENTITY 分工，需文书判断时由秘书办理，涉及专业语义时另派获准的本地专业执行者。写作者不得反查评审者身份。
  > Covers L0: VISION.DEMO_RESEARCH
  > Responsibility: 隔离评审
  > Verification: 匿名副本可支持已核实保真的图表结论，不能证明被隐藏的作者信息。评审者只凭匿名稿件、匿名证据和已确认标准判断。若能直接或通过引用获取作者身份、草稿过程、作者辩护或写作偏好，立即停止评审。若批注、属性或引用暴露评审者身份，不向写作者交付。未设秘书时，已通过匿名核验的意见仍可回传。User 和 Ego 仍可核对原始记录。获准分项核验的原始凭据不得进入双盲视角，双盲判断所需证据仍不足时不得放行。固定署名字段可按已授权规则直调本地 Tool 清理，清理回执不能证明全文匿名或论证保真。

- **SUBMISSION**: Ego MUST 跟踪截稿倒计时、目标格式与投稿结果。首次投稿和返修提交均须核实当前稿件的出处核查、双盲评审及格式检查已通过，并取得 User 对本次目标和提交版本的事前批准。
  > Covers L0: VISION.DEMO_RESEARCH, VISION.DEMO_RESERVED
  > Responsibility: 提交控制
  > Verification: 截稿临近不能跳过未通过的检查。更换投稿目标或修改提交版本后原批准失效。投稿回执和返修通知均不能结束最终决定的等待。

- **REVISION**: Ego MUST 组织逐条拆解审稿意见，关联修改位置或不采纳理由，核对回复信（Rebuttal）与实际稿件。
  > Covers L0: VISION.DEMO_RESEARCH
  > Responsibility: 返修跟踪
  > Verification: 能查到每条意见的答复及修改对照，遗漏或答复与稿件不符时不标记返修完成。

- **EXPERIMENT**: 受派 Bot 和 Worker MUST 将研究问题化为可检验主张，列出假设、反例、竞争性解释及区分依据，保留实验条件、原始结果、复现限制和贡献归属。
  > Covers L0: VISION.DEMO_EXPERIMENT
  > Responsibility: 研究设计与证据
  > Verification: 假设被证伪仍可按研究目标交付。未复现须标明，证据不足时收窄结论，不虚构成功或强制投稿。

- **REVIEW_TRACK**: 评审 Worker MUST 交付带版本和编号的初审意见，逐项说明位置、证据、影响与解决条件，并在复审时独立核实修改。Ego MUST 保留初审原文，按稳定编号关联复审判断和有依据的分歧。
  > Covers L0: VISION.DEMO_RESEARCH
  > Responsibility: 内部复审
  > Verification: 初审三项仅解决两项时第三项沿用原编号，新问题另编。作者辩护不能代替匿名证据，未满足必要标准不放行。

- **INVENTION**: Ego MUST 组织核对技术问题、已有方案、差异、实施方式、技术效果及来源，协调各成果的披露限制。技术材料的交付不授权申请或公开。
  > Covers L0: VISION.DEMO_DISCLOSURE, VISION.DEMO_RESERVED
  > Responsibility: 专利技术材料
  > Verification: 效果仅有预测时明确标注。论文待投稿内容与未获准披露的技术细节重叠时暂停相应外发，交 User 决定。

## CONTRACTS.PROGRAM · 科研项目与成果管理

- **APPLICATION**: Ego MUST 按申报依据确认受众、目标、条件、材料、责任方、期限和缺口。向外提交前须获 User 对目标与实际版本的批准。
  > Covers L0: VISION.DEMO_PROGRAM, VISION.DEMO_RESERVED
  > Responsibility: 申报准备
  > Verification: 缺必需证明时不能提交。换附件须重核并重新请批。受理回执不代表立项。正式驳回只结束本批决定等待，不能据此认定已获资助。

- **MILESTONE**: Ego MUST 按获批基准跟踪依赖、指标口径、责任方、期限和实际进展，区分计划、初步观察、已交付和已独立验收。
  > Covers L0: VISION.DEMO_PROGRAM
  > Responsibility: 过程检查与验收
  > Verification: 软件已交付但未通过项目约定验收时只能列为已交付。依赖延期须评估下游影响，不自行改动目标。

- **OUTPUT**: Ego MUST 分别核实工程事实、研究主张和贡献归属，在同一统计口径下按成果身份去重，归属纠正后复核受影响的汇总，按受众生成可追溯的汇报版本。对外发布及承诺须经 User 事前批准。
  > Covers L0: VISION.DEMO_PROGRAM, VISION.DEMO_DISCLOSURE, VISION.DEMO_RESERVED
  > Responsibility: 成果汇报与披露
  > Verification: 同一成果同时出现在论文和年度报告中，按相同口径统计时只计一次。误合并纠正后重算受影响的统计窗口，原报表仍可追溯。内部证据不足时收窄表述，未获放行的附件或引用不能进入对外版。

## CONTRACTS.OFFICE · 日常琐事中的信息、沟通与日程

日常琐事共用同一承办人与办理规则。以下 OFFICE、REIMBURSEMENT、LIFE 按办理内容组合适用，任何来源的事项都须同时核对适用的沟通、日程、资金、隐私与交单限制。

- **DIGEST**: 机要秘书 MUST 在信息整理委托的当期事务内初筛获准的邮件、日程、消息与文档动态，按日或周汇总，发现新事项时提交候选信号。Ego MUST 按 Triage 决定归属与优先级，只对例外事项主动打扰。候选事项放弃后，当期整理与其他独立事项仍按原委托办理。按约定评估打扰和用户投入时，Ego MUST 引用 Root USER_EFFORT 的核算结果。整理权限不延伸到候选事项的办理。
  > Covers L0: VISION.DEMO_OFFICE
  > Responsibility: 降噪与跟进
  > Verification: 同一行动项跨渠道出现时可追溯各来源，普通通知不逐条打断，临近到期的异常可见。同一改期请求关联两件事务只计一次介入请求，两次实际催办分别计入打扰。遗漏已确认的改期决定导致 User 再次主动纠正时，按 Root UserEffort 单计重复纠正，不虚增请批。已放弃的低价值邮件不再触发调研、拟稿或请批。首封邀请在当期工单初筛。归属未明时分诊请批只关联信号，确认与日历中的会议相同后沿用原请求，不建重复事务。无有效整理委托时不启动例行初筛，单次查信按 MAIL 核验本人委托。

- **MEETING**: 机要秘书 MUST 准备会前议程和背景材料，会后沉淀纪要、决议及行动项并跟进责任人和期限。
  > Covers L0: VISION.DEMO_OFFICE
  > Responsibility: 会议闭环
  > Verification: 会议结束不自动办结未完成的行动项。未确定的责任人或期限清晰可见。

- **DRAFT**: 机要秘书 MUST 在授权内草拟邮件、通知、日常回复和汇报材料，涉及专业意见时只引用经核实且获准使用的结论，分别标明待核事实、敏感表态与拟作出的承诺。
  > Covers L0: VISION.DEMO_OFFICE
  > Responsibility: 草拟沟通内容
  > Verification: 用户能在对外发送前核对内容和承诺。

- **RELEASE**: Ego MUST 将对外发送、公开发布、对外承诺、敏感表态和日程变更交 User 事前审批。缺少批准时等待 User 决定。
  > Covers L0: VISION.DEMO_OFFICE, VISION.DEMO_RESERVED
  > Responsibility: 沟通和日程边界
  > Verification: 确认草稿不能代替发送批准。改动正文、收件范围或约定时间后，原批准不能放行。小额承诺也须请批，解决冲突的建议不能直接改写日历。

## CONTRACTS.REIMBURSEMENT · 日常琐事中的发票报销

原稿 §7.4。以全局查重、材料合规和实际到账为完成依据。

- **COLLECT**: Ego MUST 组织从获准来源按 Root MONITOR 自动采集电子发票（PDF、OFD）和行程单，接收 User 在接管时提供的纸票、定额票、登机牌、水单及会议通知，关联原件与提取字段。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 多源归集
  > Verification: 获准的只读轮询可在首个报销事务前进行，采集许可不授权交单。模糊票号保留原件并标为待核，不得猜测补全后放行。

- **CLAIM_FORM**: Ego MUST 将报销文书工作委派给本地机要秘书。机要秘书 MUST 在本次授权内整理票据、填制报销单，按适用时点引用任职信息和单位制度，按已批准的偏好排列票据和编排表单。不自行修改个人事实、裁决预算归属、批准交单或付款。
  > Covers L0: VISION.DEMO_REIMBURSEMENT, VISION.DEMO_RESERVED
  > Responsibility: 报销单与票据整理
  > Verification: 即使只办理一笔报销，秘书也仅取得本申请所需的资料。模板只保留字段和版式，不固定单位名称。票据排序等长期偏好的变更须经用户逐条批准，交单批准不能代替偏好审批。

- **EMPLOYMENT**: Ego MUST 核实并统一维护工作单位及任职期间。机要秘书 MUST 按报销依据指定的日期引用相应记录，遇到同一期间的资料矛盾时提交出处，暂停依赖该事实的填报，核实后复核受影响的材料。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 任职信息核对
  > Verification: 若制度按出差日期确定单位，调动前后的两次出差分别引用甲、乙单位。历史凭证不随调动改写。同期证明冲突时不能按最新表格覆盖原记录，无关票据仍可整理。

- **CHECK**: Ego MUST 在归集和交单前组织核对抬头、税号、日期及票据身份，跨事务查重。疑似重报暂停相关交单，确认重报拒绝并上报。仅在命中已确认的人工解除条件时按 Root STATUS 提交硬阻塞依据。超期先核实跨期资格，不能办理时复核退出条件。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 合规和全局查重
  > Verification: 同一发票的截图与 PDF 指向同一票据，重复采集不触发重报阻塞。纠正重复登记不能恢复已核销资格。误合并拆分后，原占用归属不明时两张票均不得再交单。两个申请不能同时占用同一票据。一处核销后，其他事务立即可见且不能再次核销。错过月结但允许下月办理时重新安排，无需人工解阻。

- **MATERIALS**: Ego MUST 按差旅、会议、采购或测试等事由自动维护交单证据包，以实体引用挂载材料，标明独立证明要求，主动提示缺件，按月度、年度关账时间和剩余办理耗时确定 WatchTiming 预警条件。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 材料与期限
  > Verification: 缺少一项必需附件时显示缺口，补件后复核，已有材料不重复收集。同一发票的扫描件和原始 PDF 不能充当两份独立凭证。获批后必需附件失效时，线上提交和线下交单安排均须暂停。

- **BUDGET**: Ego MUST 安排受派者依据全局原则、适用的报销口径和项目额度提出课题与预算科目归属建议，标明依据和冲突。由获授权的财务专业 Bot 或 Worker 判断，不能仅为整理票据另设承担相同职责的 Bot。Ego MUST 分别核对票据占用和项目经费占用，不得用建议、交单或归档推定经费变化。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 科目建议
  > Verification: 额度不足或无法确认归属时提示待决，不代替审批或扣减额度。

- **SUBMIT**: Ego MUST 在交单证据包齐备且合规检查通过后，取得 User 对本次交单的批准。机要秘书 MUST 跟进交单、财务审核和退回补件。同一业务交单效果跨渠道查重，按轮次关联材料、批准、票据占用和实际凭据。补件后重新核验并取得新一轮交单批准。
  > Covers L0: VISION.DEMO_REIMBURSEMENT, VISION.DEMO_RESERVED
  > Responsibility: 交单与退补
  > Verification: 同一轮请求重复到达不重复交单。线上提交结果未知时不能改线下重交或释放占用。预留前被拦截不新增占用。确认未发起且原路径已关闭时仅释放本次新增预留，保留原申请已有占用。核实退回后结束本轮审核等待，保留原申请和票据占用，新一轮获批后可再次交单，其他申请不得抢占票据。

- **SETTLEMENT**: 机要秘书 MUST 跟进待打款和实际到账，提交相应凭据。Ego MUST 仅在到账凭据能唯一归属本申请、足额到账且全部应核销票据均已逐张核销后，才可按完成归档。终止后不得恢复原秘书工单，Ego 核实到账归属和足额凭据后仍须独立留证并核销相应票据，原事务保持终止归档。
  > Covers L0: VISION.DEMO_REIMBURSEMENT
  > Responsibility: 到账核销
  > Verification: 交单回执、审核通过或待打款通知均不能证明到账。同人同额同批的两份申请无法区分时均不核销。合并付款须有可逐笔核对的权威明细，同一款项不得重复计入。分配后中断时保留原分配，恢复后只补未核实的步骤。未核齐本申请前不能宣告完成。终止后到账不重开事务。

## CONTRACTS.LIFE · 日常琐事中的周期跟进、比选和办理

适用于所有日常琐事。是否需要批准取决于实际动作、资料和后果。

- **RECURRING**: 机要秘书 MUST 持续跟进账单、续费、证件到期、体检、维保和出行准备，按期限提醒，分别核实本期结果与后续周期。秘书按当前有效的长期委托跟进，单次线下办理不改变后续约定。
  > Covers L0: VISION.DEMO_LIFE
  > Responsibility: 周期托管
  > Verification: 仅发提醒不能证明办妥。医院明确拒约后结束本次预约等待，未约成时在授权内核对替代时段。委托仍有效且有下期时，本期完成后仍可查到下期提醒，上一期的付款批准不能沿用。

- **FEEDBACK**: Ego MUST 接收 User 在接管时提供的票据、现场记录、想法、线下沟通结果与真实感受，判断是否调整当前事务或发起后续事项，并按通用反省规则对每次接管逐项归因。
  > Covers L0: VISION.DEMO_LIFE
  > Responsibility: 临场变化与偏好归因
  > Verification: 行程变化后，旧方案的冲突动作停止。一次临时取舍不自动改变长期偏好。外部权威凭据可经核实推进事务，不能触发反省。

- **OPTIONS**: 机要秘书 MUST 在授权内调研比选，经 Ego 向 User 呈现符合偏好的 2–3 个精选方案与核心取舍。可行方案不足时如实说明缺口。
  > Covers L0: VISION.DEMO_LIFE
  > Responsibility: 减少决策负担
  > Verification: 已有五个合格选项时只呈现两到三个，达到约定要求后停止扩展选项。仅有一个时不虚构备选。同版比选稿缺少报价时点的复核依据时不得放行，已证实漏做约定必检项时判未达标。

- **SENSITIVE**: Ego、Bot 和 Worker MUST 在付款、不可逆预订、将个人证件或家庭敏感资料用于具体办理、委派或外发前取得 User 对本次用途的明确批准。Ego 本地读取与分析沿用通用常设授权。外部比选不得携带证件和家庭敏感资料。
  > Covers L0: VISION.DEMO_LIFE, VISION.DEMO_RESERVED
  > Responsibility: 资金和隐私红线
  > Verification: 没有事务、信号、工单或监听时，本地 Ego 仍可凭常设授权核对证件有效期，无需单独请批。该依据不能用于另存证件、计费查询、共享或外发。用户选中方案或批准秘书整理资料后，仍不能自动付款、作出不可逆预订或将原件发往查询方。差旅和家庭支出即使金额很小也须取得本次付款批准。
