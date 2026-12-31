---
version: 1.7.0
---

# L3 · 发票报销

依据业务 L1 的 REIMBURSEMENT 契约。报销采用长期清单，按 MaintainBundle 维护证据包，在交单、审核和到账环节按 Transition 核实现实结果。业务里程碑只记录办理进度。Ego 将未决条件和核实结果提交 Transition，各视角只读同一事务主状态。

## [workflow] ClaimMaterials · 按事由归集和查验

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.REIMBURSEMENT.COLLECT, CONTRACTS.REIMBURSEMENT.CHECK, CONTRACTS.REIMBURSEMENT.MATERIALS, CONTRACTS.REIMBURSEMENT.BUDGET, CONTRACTS.CROSS_SCENE.REVIEW, CONTRACTS.CROSS_SCENE.IMPACT, CONTRACTS.CROSS_SCENE.CAPACITY, CONTRACTS.CROSS_SCENE.PERIODS

**Rationale**: 收集多份文件并不代表持有多张可用发票。

**Steps**

1. 按差旅、会议、采购或测试等事由建立长期清单，列明必需项、适用条件、补件责任和月度、年度关账时间。Ego 按 WatchTiming 从关账时间倒推补件、填单、独立验收、审批和实际交单所需时间。预计不足时立即报告影响与可行补救。Daemon 按适用期限倒计时预警，列出尚未办结的申请及缺口。临近关账不等于已经超期。
2. Daemon 监听获准来源的变化，Tool 在授权内自动采集电子发票（PDF、OFD）和行程单。持续归集按 ObserveSignal 关联账期。核实本期无票时记录覆盖范围，来源中断时保留缺口，二者均不取消下期归集。User 可在接管时提交纸票、定额票、登机牌、水单与会议通知。Tool 提取字段并保留原件引用。Ego 经 AssignSecretary 委派已获批的本地机要秘书按 PrepareClaimForm 先归集票据并准备草稿，预算科目待第 5 步确认后填写。
3. 归集及交单前自动核验抬头、税号、日期、金额和票号，按 InvoiceIdentity 跨事务查重。号码不清、字段冲突或缺少依据时标为待核，不猜测补齐。确认重报或超期已不符合办理条件时，将违规申请的硬阻塞依据交 Transition 并上报，不影响原合法申请。User 可在异常处接管，解除须按 Transition 核实人工处置和原因消除的证据。
4. 按 MaintainBundle 用实体引用自动组装并更新证据包。缺件或无效时主动提示所缺项目、原因与补件责任。补件或材料变化后重新核验受影响的项目。
5. 组织提出课题与预算科目建议，关联全局原则、当前适用的报销口径及项目可用额度。Ego 优先复用具备相应经验和授权的财务专业 Bot，无合适角色时委派获授权的 Worker。需要持续积累财务专业经验时按 PromoteRole 提请 User 批准设岗，不复制秘书的办理偏好。额度不足或归属有冲突时交 User 决定。建议不产生审批或扣款效果。Ego 按 ReviewScope 核对预算建议及最终材料的验收要求。关键科目归属需要认知判断时另派独立 Worker 核实依据。科目确定后由秘书补齐草稿，Ego 复核并确认本轮交单材料版本。

**复核范围。** 任职期间、单位制度或项目预算改变时，Ego 通过 AssessImpact 按事由日期和适用版本核对抬头、资格、科目及在途申请。已交单材料保留原貌，须更正时另核退补路径和批准。

## [workflow] PrepareClaimForm · 票据整理与报销单填制

Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.REIMBURSEMENT.CLAIM_FORM, CONTRACTS.REIMBURSEMENT.EMPLOYMENT, CONTRACTS.REIMBURSEMENT.COLLECT, CONTRACTS.REIMBURSEMENT.MATERIALS

**Rationale**: 出差时的任职单位可能与填报时不同，旧表单的内容只能证明当时如何填报。

**Steps**

1. 本地机要秘书按 [HandleConfidentialAdmin](06-secretary.md) 取得与本申请有关的票据、行程及制度引用。归集原件，逐项标明票据与事由的对应关系、模糊字段和缺件。不得读取无关个人档案或将原件交给远程模型。
2. 依据该申请适用的单位制度确定取值日期。若按出差日期填报，调动前在甲单位出差、调动后在乙单位出差的两笔记录分别引用相应期间的单位。模板不得默认填写当前单位，已归档的凭证保留原貌。
3. 同期任职证明相互矛盾或缺少适用记录时，暂停受影响字段的填报，提交出处给 Ego 按 [ReconcileFact](../../specs/L3-RUNTIME/03-execution.md) 核实。秘书可继续整理无关票据。核实后仅由 Ego 维护个人事实，秘书重核关联表单，Ego 复核证据包。
4. 按适用制度和已生效的机要偏好排列发票、行程单及其他附件，生成报销单草稿。制度优先满足，用户可选的票据排序与版式才作为偏好。调整建议由秘书依据 Ego 反馈提出，按 [PreferenceWrite](../../specs/L3-RUNTIME/05-reflection.md) 逐条获批后生效。单位变化不改变风险偏好。
5. 将草稿、材料版本和缺口经 SharedRecord 交回。预算归属未定时留待核实，待 ClaimMaterials 确定科目后按决定补填。需要向专业执行者提供资料时，按权限裁剪，必要时脱敏。如需还原，按 RestoreFields 核对版本和对应关系，交单前将最终表单与原始凭证逐项核对。秘书不批准交单或付款，退补重新核实受影响字段。

## [algorithm] InvoiceIdentity · 发票身份、占用与核销

Implements: [Component: COMPONENTS.Demo.State]

> Covers L1: CONTRACTS.REIMBURSEMENT.CHECK, CONTRACTS.REIMBURSEMENT.MATERIALS, CONTRACTS.REIMBURSEMENT.SUBMIT, CONTRACTS.REIMBURSEMENT.SETTLEMENT

**Rationale**: 同一张票据可能通过多种媒介抵达，也可能被并行申请引用。

```text
claim(发票号及核实状态, 其他原生识别依据, 文件引用, 申请引用, 动作引用, 交单轮次与材料版本, 操作类型, 凭据及付款明细引用)
  → 实体引用与状态 | 身份待核 | 重复或占用冲突 | 核销结果
```

1. 以核实的发票号在全部事务中匹配候选，结合适用的原生标识核实身份。同一票据的 PDF 与照片经 SharedRecord 引用同一实体，分别保留来源。原生依据冲突时禁止自动合并或放行。不能可靠确定身份时转人工核验。
2. 重复采集、查阅和引用均不占用报销资格。State 将申请、轮次、材料版本、票据实体集合和交单方式绑定至同一 ActionRecord 动作引用。占用只引用动作记录，不另记授权或发起结果。相同请求重复到达时返回既有进度。同一申请仍有未结预留、线下安排或已交单待处理的轮次时禁止另开请求重交。结果未知时保留相应预留或正式占用并交 RecoverAffair，禁止换渠道、版本、轮次、申请或动作引用重交。
3. State 核对本轮批准及整组票据。已核销、被其他申请预留或占用、在本申请内重复计入金额时拒绝。并发申请仅一方能取得预留。原申请退补时沿用该申请已有的正式占用，仅对新增票据预留，保留各轮依据。
4. 线上由 ExecuteAction 一次核验并预留。越过发起边界时将本轮预留转为正式占用。预留前被拦截不新增占用。确认未发起且原路径已关闭时，只释放本轮新增预留。发起或结果不明时保留相应预留或占用，由 RecoverAffair 核实后再处理。
5. 线下由 State 在安排前将批准核验、冲突检查、整组新增票据预留及待核动作登记一次完成，不消费线上许可。核实 User 已实际交单后转为正式占用。仅在核实未交单且原安排已取消、不能再据此交单时释放本轮新增预留。此前已在线下办理的反馈先留证核实，不补作批准或重复安排。
6. 确认退件后保留原申请和正式占用，补正复核及重新获批后登记新轮次。仅在原申请已明确撤销或终止、确认不会产生重复报销且未核销时解除正式占用。仅有终止指令不能证明外部财务流程已经停止。
7. 核销时按 ClaimSettlement 核实到账归属。State 将付款流水及明细的去重、可分配金额核对、申请与有效交单记录匹配、票据核销作为一次不可分割的操作。重复明细只返回原结果，冲突时不新增核销。所有当前引用立即反映核销结果，历史版本保持只读。

## [workflow] ClaimSettlement · 交单至实际到账

Implements: [Role: ROLES.Demo.Ego]
Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.REIMBURSEMENT.SUBMIT, CONTRACTS.REIMBURSEMENT.CHECK, CONTRACTS.REIMBURSEMENT.MATERIALS, CONTRACTS.REIMBURSEMENT.SETTLEMENT, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.CAPACITY

**Rationale**: 业务进度与事务等待原因分别记录。

**Steps**

**经费与票据。** 提出建议时只查询额度。确定方案后，Ego 按 AllocateResource 核对同一项目和期间内采购、差旅及实验承诺。仅在获准安排资金时预留，交单前重核。已由采购或差旅占用的同笔支出沿用原引用。冲突交 Prioritize 和 User，额度无法核实时暂停依赖该额度的交单。票据仍按 InvoiceIdentity 单独占用。退补、终止和归档不自动返还经费，取消、退款或更正须核实实际金额与归属。

1. **材料核验。** 关账或受理条件变化时撤出失效请求，核实能否跨期办理。新轮次重新请批，无可行路径时按 CloseAffair 核对退出权限并跟踪未结款项。确认超期且不符合办理条件时按 ClaimMaterials 提交硬阻塞依据，跨期处理不得绕过人工解除要求。 有必需项待核、失效或缺失时，按 ClaimMaterials 补齐。报销单与本轮材料一致、证据包通过检查、科目已确定、ReviewScope 要求的检查通过且待决冲突已解决，才向 User 申请批准本轮交单。按 DecideAuthority 汇齐本轮要求，将待批项交 Transition。
2. **待贴票或交单。** 秘书负责跟进交单、审核、退补和到账，按轮次提交实际凭据。Ego 负责审批核对、异常裁决与办结。获批后复核材料版本、验收依据、合规结果及全局预留和占用。材料改变时回到第 1 步，确认重报时按 ClaimMaterials 阻塞。按 InvoiceIdentity 核对交单方式与占用条件。线下登记成功后，列明待办动作及所需凭据，登记现实等待。仅在获准线上交单时按 ExecuteAction 提交。
3. **财务审核中。** 无论线上还是线下交单，均须核实与本轮相符的交单或签收记录。登记待核的财务审核结论。交单回执不能作为到账依据。依据实际财务凭据更新预算占用，不把交单、到账和经费支出重复计入。
4. **退回待补件。** 将退件理由关联到原申请和本轮材料，标出受影响的核验项。按 Transition 核对剩余限制。允许继续时，按第 1 步补正并重新请批。保留历次交单与退件依据，不以原批准代替本轮许可。
5. **待打款。** 审核通过后，按有效交单记录登记预期收款对象、金额和批次，作为到账候选条件。凭据冲突时保留缺口并核实，需 User 裁决时按 Transition 处理。
6. **已到账核销。** 核对收款对象、批次与应收金额。同人同额同批存在多份候选时，须依据财务申请号、付款明细或其他权威凭据唯一定位有效交单记录。合并付款按权威明细逐笔对应申请，核对明细合计与流水总额。同一款项不得重复分配。合并付款缺明细、归属不唯一或未足额时保留待核部分，不核销相应申请。确认唯一归属且足额后交 InvoiceIdentity 核销。满足全部完成标准后，由 CloseAffair 提交完成依据，经 Transition 归档。
7. **终止后到账。** 放弃或终止不计为到账。归档后收到的反馈独立留证，按 RecoverAffair 核实外部效果。符合第 6 步核销条件时，State 只更新共享票据及独立核销记录，不修改原事务、重开等待或改记完成。

活动事务的各现实断点均接受与本申请匹配且经核实的 User 接管反馈或外部权威凭据。自动取得的签收、退件、审核与到账信息保留外部来源，只推进事务，不触发反省。每次接管另按 AttributeInput 逐项归因。
