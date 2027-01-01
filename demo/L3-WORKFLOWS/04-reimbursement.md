---
version: 1.21.0
---

# L3 · 发票报销

报销按事由维护长期清单。以下交单、审核与到账均为业务里程碑，主状态由 Root Transition 裁定。

## [workflow] ClaimMaterials · 按事由归集和查验

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.REIMBURSEMENT.COLLECT, CONTRACTS.REIMBURSEMENT.CHECK, CONTRACTS.REIMBURSEMENT.MATERIALS, CONTRACTS.REIMBURSEMENT.BUDGET, CONTRACTS.CROSS_SCENE.REVIEW, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 收集多份文件并不代表持有多张可用发票。

**Steps**

1. Ego 按 ObserveSignal 约定电子发票（PDF、OFD）和行程单的来源、账期、只读范围与触发条件。采集、关账告警和交单分别核权。外部采集许可不含隐私目录读写权。需收存或调取目录内票据时，按 AssignSecretary 委派秘书，缺位时保留待办，目录外获准的查询和关账告警继续。Ego 按 DecideAuthority 预先核定查询参数和告警字段各自允许的组合与取值范围。State 逐次匹配实际值，越界或需新判断时停查或停发并记录缺口。
   - 轮询或补查由 Daemon 凭有效 Watch 经 ActionGrant 和 ExecuteAction 查询。采集权限不足时停查，可补授权时按 DecideAuthority 沿原委托或 Watch 请批，无需预建报销事务。按账期区分已核实无票和缺少覆盖，两者均不取消下期归集。User 可在接管时提交纸票、定额票、登机牌、水单与会议通知。
   - 按月度、年度关账时间和补件、填单、验收、审批与交单耗时，经 [WatchTiming](../../specs/L3-RUNTIME/01-affairs.md) 约定预警点并说明告警依赖。Ego 无响应时，Daemon 按 [Watchdog](../../specs/L3-RUNTIME/01-affairs.md) 核验关账 Watch 和独立告警渠道。待 Ego 处理的提示不改变告警或交单条件。基础告警不附票据、金额或申请明细，也不授予交单许可。渠道自身受限或中断时按 Watchdog 和 WakeAgents 处理。恢复后核对漏报区间、在途交单和剩余时间，补报影响。时间不足时报告未结申请、缺口及补救。临近关账不等于超期。
2. Ego 经 Triage 按差旅、会议、采购或测试等事由核对目标，关联原件与提取字段。采集不授权填单。确认报销目标已立项后，列明材料、条件与补件责任，经 AssignSecretary 委派本地机要秘书核对票据。
3. 归集及交单前核对抬头、税号、日期、金额和票号，按 InvoiceIdentity 跨事务查重。疑似重报时暂停相关交单，确认重报时拒绝违规申请中的重复交单并上报，不影响原合法申请。仅在已确认约定明确要求人工解除时，向 Transition 提交相应硬阻塞依据。
4. 秘书按 PrepareClaimForm 归集票据并准备草稿，预算科目待第 5 步确认后填写。Ego 按 MaintainBundle 将事由清单关联到本轮交单。按适用制度标明各项证明用途及独立性要求，扫描件和电子原件引用同一票据。交单所需材料与后续到账、核销凭据分开核对。缺件或失效时提示原因和补件责任，补件后复核受影响项。
5. 组织提出课题与预算科目建议，关联全局原则、当前适用的报销口径及项目可用额度。Ego 优先复用具备相应经验和授权的财务专业 Bot，无合适角色时委派获授权的 Worker。需要持续积累财务专业经验时按 PromoteRole 提请 User 批准设岗，不复制秘书的办理偏好。额度不足或归属有冲突时交 User 决定。建议不产生审批或扣款效果。Ego 按 ReviewScope 核对预算建议及最终材料的验收要求。仅核验过制度或额度的维护依据不能证明本次支出归属。关键预算归属属于重要专业判断，另派独立 Worker 经 ProjectView 核对制度、事由和额度凭据，不交付建议者的私有分析过程或偏好档案。科目确定后由秘书补齐草稿，Ego 复核并确认本轮交单材料版本。

**复核范围。** 任职期间、单位制度或项目预算改变时，Ego 通过 AssessImpact 按事由日期和适用版本核对抬头、资格、科目及在途申请。已交单材料保留原貌，须更正时另核退补路径和批准。

## [workflow] PrepareClaimForm · 票据整理与报销单填制

Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.REIMBURSEMENT.CLAIM_FORM, CONTRACTS.REIMBURSEMENT.EMPLOYMENT, CONTRACTS.SECRETARY.PREFERENCES

**Rationale**: 出差时的任职单位可能与填报时不同，旧表单的内容只能证明当时如何填报。

**Steps**

1. 本地机要秘书按 [HandleConfidentialAdmin](06-secretary.md) 取得与本申请有关的票据、行程及制度引用。归集原件，逐项标明票据与事由的对应关系、模糊字段和缺件。不得读取无关个人档案或将原件交给远程模型。
2. 依据该申请适用的单位制度确定取值日期。若按出差日期填报，调动前在甲单位出差、调动后在乙单位出差的两笔记录分别引用相应期间的单位。模板不得默认填写当前单位，已归档的凭证保留原貌。
3. 同期任职证明相互矛盾或缺少适用记录时，暂停受影响字段的填报，提交出处给 Ego 按 [ReconcileFact](../../specs/L3-RUNTIME/03-execution.md) 核实。秘书可继续整理无关票据。核实后仅由 Ego 维护个人事实，秘书重核关联表单，Ego 复核证据包。
4. 先核对制度规定的附件顺序和表单格式。可选部分按 HandleConfidentialAdmin 处理。若本次已确认按行程排序，秘书须标明与按金额排序偏好的冲突及本次选择依据，按 ResolveRules 核验后生成草稿。单位变化不改变风险偏好。
5. 将草稿、材料版本和缺口经 SharedRecord 交回。预算归属未定时留待核实，待 ClaimMaterials 确定科目后按决定补填。需要向专业执行者提供资料时，按权限裁剪，脱敏或还原按 AssignSecretary 分工。明确映射按 AssignSecretary 的机要步骤分工调用本地 Tool，还原后按 RestoreFields 核对版本和字段差异。隐私目录内的票据仅由秘书提供获准的脱敏协作版本，财务判断或独立核验缺证时不得直接取原件。交单前秘书仍须将最终表单与原始凭证逐项核对。秘书不批准交单或付款，退补重新核实受影响字段。

## [workflow] InvoiceIdentity · 核实票据、交单与到账归属

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.REIMBURSEMENT.CHECK, CONTRACTS.REIMBURSEMENT.SETTLEMENT, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.IMPACT

**Rationale**: 同一票据可有多份文件，同一笔付款也可能覆盖多份申请。

**Steps**

1. 需秘书协助时，仅在本次获准范围内按发票号整理候选。Ego 按 SharedRecord 比对原生标识、开票方和原件。核实为同一张票的截图与 PDF 共用实体，分别保留出处。字段冲突时暂停相关交单，采集和引用不占用资格。
   - 纠正重复登记或误合并前，逐张核对申请、交单轮次、退补、付款分配和核销凭据。按 SharedRecord 纠正后，已核销的票不得再用。未能定位的占用继续限制相关候选。按 AssessImpact 复核受影响申请的证据包、金额与交单批准，独立补件可继续。
2. Ego 按申请事由、票据实体、受理方和退补轮次比对线上与线下交单。按 [DecideAuthority](../../specs/L3-RUNTIME/02-control.md) 核对效果归属，经 RecordContracts 查重登记。同轮共用效果引用，分渠道留存请求和凭据。财务退补轮次与材料验收轮次分别记录，退补本身不计作正式验收失败。未决轮次先按 RecoverAffair 查证，不换渠道、申请号或材料重交。同单重复计入、已核销或被其他申请占用的票据不得交单。
3. 每张票的报销资格独占，整组新增票据按 AllocateResource 预留。线上随 ExecuteAction 办理，发起后正式占用。线下按原请求核准，由 State 对同一效果一次核对并登记待核安排、预留新增票据。已有线上预留、在途结果或线下待核安排时不再安排交单。通知 User 前重核本轮材料和许可，待核期间拦截同一效果的线上提交。中断时先核对原请求和线下进度，不能因登记缺失重复安排。核实已交单才转正式占用，不消费线上许可。发现此前已自行交单时先核实，不补造授权。
4. 退补沿用原申请的正式占用。新增预留按 RecoverAffair 处理，线下须核实未交单且原安排已取消才可释放。解除正式占用须确认原申请已撤销或终止、外部流程不再产生重复报销且尚未核销。
5. 按 ClaimSettlement 第 6 步确认归属和足额后，Ego 以原流水、权威明细和有效交单记录为依据，按 AllocateResource 逐笔核对并记录分配。以流水金额为总上限，每笔以原流水及明细引用复用同一请求，核对申请、金额与历次分配。同一明细只分配一次。重复送达沿用原分配，归属冲突或余额不足时暂停相关核销。
6. 本申请分配合计与应收一致后，Ego 按原申请的票据引用逐张核对正式占用，经 SharedRecord 记录核销依据，沿用 Root 的实体互斥。逐张回读核销结果，核齐后才返回本申请核销完成。
7. 中断后按 RecoverAffair 查明已有分配和已核销票据。状态不明先查证，确认缺失才补办。保留已分配金额和未核销票据的占用，不重分、不重交。其他申请按各自依据独立核实。

## [workflow] ClaimSettlement · 交单至实际到账

Implements: [Role: ROLES.Demo.Ego]
Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.REIMBURSEMENT.SUBMIT, CONTRACTS.REIMBURSEMENT.SETTLEMENT, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 业务进度与事务等待原因分别记录。

**Steps**

**经费与票据。** 提出建议时只查询额度。确定方案后，Ego 按 AllocateResource 核对同一项目和期间内采购、差旅及实验承诺。仅在获准安排资金时预留，交单前重核。已由采购或差旅占用的同笔支出沿用原引用。冲突交 Prioritize 和 User，额度无法核实时暂停依赖该额度的交单。票据仍按 InvoiceIdentity 单独占用。退补、终止和归档不自动返还经费，取消、退款或更正须核实实际金额与归属。

1. **材料核验。** 关账或受理条件变化时撤出失效请求。超期停止本期交单，核实跨期资格。允许跨期时重新安排，否则按 CloseAffair 核对退出权限和未结款项。材料与报销单一致、MaintainBundle 确认交单证据齐备、科目已定、必要验收通过且冲突解决后，按 DecideAuthority 核对受理方、渠道和用途。结合受理方已见的退补材料核查表单、行程单、附件名与属性，排除组合披露风险后交 User 批准本轮交单。
2. **待贴票或交单。** 秘书负责跟进交单、审核、退补和到账，按轮次提交实际凭据。Ego 负责审批核对、异常裁决与办结。获批后将本轮交单证据包关联到线上提交或线下安排，复核齐备结论、材料版本、验收与合规依据及已有占用。必需附件失效时停止尚未发起的提交或通知，已通知或发起的先核实实际进度。材料改变时回到第 1 步，发现重报风险时按 ClaimMaterials 处理。按 InvoiceIdentity 核对交单方式与占用条件。线下登记成功后，列明待办动作及所需凭据，登记现实等待。线上提交经 ExecuteAction 在预留和发起时重核实际材料、接收范围与许可。
3. **财务审核中。** 无论线上还是线下交单，均须核实与本轮相符的交单或签收记录。登记待核的财务审核结论。交单回执不能作为到账依据。依据实际财务凭据更新预算占用，不把交单、到账和经费支出重复计入。
4. **退补或拒付。** 按申请号、本轮交单记录和财务凭据核实结论。明确退补或最终拒付时按 Transition 结束对应审核等待，保留其他待核款项。退补关联原申请、退件理由和历次版本，按 InvoiceIdentity 保留占用，允许继续时回到第 1 步补正并重新请批。最终拒付不作到账或核销，按 CloseAffair 复核剩余路径和退出权限。
5. **待打款。** 审核通过后，按有效交单记录登记预期收款对象、金额和批次，作为到账候选条件。凭据冲突时保留缺口并核实，需 User 裁决时按 Transition 处理。
6. **已到账核销。** 核对收款对象、批次与应收金额。同人同额同批存在多份候选时，须依据财务申请号、付款明细或其他权威凭据唯一定位有效交单记录。合并付款按权威明细逐笔对应申请，核对明细合计与流水总额。同一款项不得重复分配。合并付款缺明细、归属不唯一或未足额时保留待核部分，不核销相应申请。确认唯一归属且足额后按 InvoiceIdentity 第 5–7 步分配并核销。按 MaintainBundle 关联本申请的有效交单、到账分配与逐张核销凭据。满足全部完成标准后按 CloseAffair 办结。
7. **终止后到账。** 已立项的申请不能按立项前放弃处理。终止不计为到账。归档时按 Transition 停用本次填单、交单与跟进工单，保留必要监听和原申请占用依据。后续到账反馈独立留证，由 Ego 按 RecoverAffair 核实。确需秘书另行办理时，经 Triage 对新目标立项并单独核权派工。符合第 6 步核销条件时，Ego 仅按 InvoiceIdentity 第 5–7 步补记分配、共享票据及核销依据，不修改原事务、重开等待或改记完成。

各断点由 Ego 按 Root Transition 核实与本申请匹配的 User 接管反馈或外部权威凭据。
