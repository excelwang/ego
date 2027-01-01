---
version: 1.20.0
---

# L3 · 科学研究与学术成果

依据业务 L1 的 RESEARCH 契约。独立研究按 Investigate，论文按 ResearchCycle，专利技术材料按 PrepareInvention。Ego 按 Triage 核实各业务目标及立项范围，分别验收。投稿回执、审稿意见和最终决定分别记录。

## [workflow] ResearchCycle · 论点、投稿与返修

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.RESEARCH.THESIS, CONTRACTS.RESEARCH.SUBMISSION, CONTRACTS.RESEARCH.REVISION, CONTRACTS.CROSS_SCENE.CONDITIONS, CONTRACTS.CROSS_SCENE.PERIODS, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 研究结论、匿名评审材料与公开提交稿需要分别核实。

**Steps**

1. 围绕科学问题明确检索范围。持续检索按 ObserveSignal 关联主题、来源、期次与上次覆盖时点。来源更新只产生信号。首次检索、更新或约定复查经 Triage 确认当期办理范围后，按需委派 Worker 筛选文献并更新研究脉络。周期调整后，按来源和检索条件比对已查区间，复用仍适用的结果，补查遗漏、更新和新增范围。Ego 从截稿与返修期限倒推修改、出处核查、双盲评审、格式检查和审批耗时，按 WatchTiming 设定提醒，预计来不及时说明影响和补救。
2. 组织整理已有研究、拟主张的贡献、论证链、实验依据与缺口。Ego 按 SharedRecord 核实预印本与正式发表版本的对应关系，出处核查仍以实际引用的版本为准。User 可在立意或逻辑推演处接管。按 ReviewScope 记录各阶段验收安排。核心立意获 User 确认、必要论据齐备且所需验收通过后，按 Handoff 交付写作依据，撰写、出处核查与双盲评审分别委派。优先复用已获批且合格的写作 Bot，无此角色时由 Worker 承担一次性写作。确需长期积累才按 PromoteRole 请批。待批或驳回不建档，不中断获准的写作工单。依据修正时按 AssessImpact 追查受影响的稿件、技术材料和项目报告。已投稿的版本单独留证，撤稿或发出更正均须 User 另批。
3. 写作者提交稿件与证据映射后，先由独立 Worker 按 ResearchEvidence 核查出处。通过后按 [AssignSecretary](06-secretary.md) 分工，在本地按 [RedactMaterials](../../specs/L3-RUNTIME/07-confidential-admin.md) 处理作者身份、单位及附件属性。按 ResearchEvidence 核实双向隔离条件，另派 Worker 评审匿名稿件和证据。两项检查均以原稿版本为目标。Ego 在本地关联匿名副本、图表、证据和对应标准，按 ReviewGate 逐项核对保真依据。隐去的数据或改变含义的图表不能沿用副本结论。内部初审与复审按 TrackReview 留证。内部评审意见按 ResearchEvidence 匿名回传，返修轮次同样适用。匿名证据不足按 ResearchEvidence 处理。
4. 按目标格式检查稿件。按 MaintainBundle 为本轮投稿关联同版稿件的出处核查、双盲评审和格式检查凭据，返修时另列修改对照及回复信。任一必要检查未通过或提交材料不齐时不得投稿。修订后按 AssessImpact 复核受影响的结论，内部评审按 TrackReview 追踪问题并提交验收依据。需机械排版时按 AssignSecretary 派工，已锁定版本的修改须先经 RequestChange。
5. 投稿需恢复作者信息时，由现任机要秘书在重新核对本次权限后按 [RestoreFields](../../specs/L3-RUNTIME/07-confidential-admin.md) 生成独立还原件，按稿件对应的时点引用 Ego 核实的任职信息，核对作者、单位和附件。Ego 另行安排核实专业内容未变并复查受影响的验收项。按 Handoff 交付核验通过的版本。首次投稿和每轮返修均向 User 呈现目标、稿件版本与附件清单，返修时附修改对照及回复信。按 PrepareInvention 核对跨成果限制。Ego 按 DecideAuthority 结合期刊已见版本核对正文、回复信、图表和附件的组合披露。获本次明确批准后，经 ExecuteAction 重核实际内容再提交。目标或材料改变须重新核验与请批。
6. 投稿回执只证明已提交。跟进外部审稿状态和最终决定，外部通知不能触发反省。返修通知只结束对应轮次的审稿等待，仍须跟进约定的最终决定。逐条记录意见原文及拟议取舍，User 可在此接管。涉及冻结内容时先按 RequestChange 办理，改变核心立意须重新取得 User 确认。
7. 逐条关联实际修改位置或不采纳理由、回复信段落及复核结果。遗漏答复或回复与稿件不符时不放行。返修稿回到第 3 步，沿用仍适用的证据，复核受影响的内容。
8. 仅委托提交时核对目标、版本和正式提交回执。跟进决定时，按投稿编号、期刊和稿件版本匹配正式决定，经 Transition 结束相应等待。拒稿可满足取得最终决定的目标，不能满足录用目标。其他稿件和仍有效的跟踪委托各自继续。
9. 截稿后先核实延期及实际提交情况。窗口关闭或拒稿时撤出失效选项，按 CloseAffair 评估原目标、剩余投入及退出权限。转投须按新目标重核格式、评审适用性和披露限制，再请 User 批准本次提交。

**写作与版式反馈。** Ego 将论述风格反馈交写作 Bot，将可选的机械排版反馈交秘书。对应岗位尚未建立时只保留获准依据，设岗后补发仍适用的反馈。按 Root 的 AttributeInput 分送反馈，按 DomainReflection 办理修订。

## [workflow] WriteManuscript · 围绕证据撰写

Implements: [Role: ROLES.Demo.Bot]
Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.RESEARCH.WRITING

**Rationale**: 写作偏好只能约束表达，不能补足缺失证据。

**Steps**

1. 写作者读取获准的核心问题、证据和已确认标准。写作 Bot 引用自己的档案，临时 Worker 仅使用获准视角。User 同时调整风险取舍、论述风格与稿件版式时，由 Ego 归因。全局取舍归 Ego。领域反馈按 ResearchCycle 和 AttributeInput 分送，写作者不维护版式偏好。按目标投稿规范核对强制格式。可选版式沿用秘书获准的规则，遇到本稿已确认约定与偏好冲突时，按 ResolveRules 提交依据，不覆盖长期档案。
2. 以克制的表达组织论证，为每条引用、实验数据、对比结论关联可定位的原文、记录或计算依据。材料不足时标明缺口，不将推测写成已证事实。
3. 经 SharedRecord 交付正文、图表及证据映射。写作档案与辩护不进入双盲评审。

## [decision] ResearchEvidence · 文献、出处与双盲核查

Implements: [Role: ROLES.Demo.Worker]
Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.RESEARCH.LITERATURE, CONTRACTS.RESEARCH.SOURCES, CONTRACTS.RESEARCH.BLIND, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 不同委派具有各自的信息边界。

| 委派 | 允许输入 | 结果 |
|---|---|---|
| 文献跟踪 | 研究问题、检索范围、原始来源 | 筛选理由、相关发现及原文位置，标出重复来源和版本差异，说明脉络变化 |
| 写作工单 | 已确认立意、获准证据和只读写作要求 | 按 WriteManuscript 的成果要求交付，不引入私有档案 |
| 出处核查 | 当前稿件、引用原文、实验记录与比对依据 | 原文不支持结论或漏交必交出处时列明偏差。访问中断时记录待核引文、原文位置和补核条件 |
| 双盲评审 | 含可核验证据的匿名稿件及冻结标准 | 逐项审查创新性、实验漏洞、逻辑跳跃和图表自洽性，按 VerifyResult 给出通过依据、未达标项或证据缺口 |

不得由写作者自验。来自隐私目录的出处、证据和稿件均按 AssignSecretary 由秘书提供获准的脱敏协作版本。不能证明原文或隐藏字段时，对应项保持缺证，不向核查者开放原件。其余出处核查经 ProjectView 取得必要的原文、数据和证据映射，不接收写作者的私有过程，也不向双盲评审者传递核查上下文。双盲评审另派未接触作者身份、草稿、作者辩护和偏好档案的 Worker。存在反查线索时停止并报告隔离失败。双盲评审缺证时先补匿名证据。无法匿名时，Ego 按 ReviewScope 在原目标和轮次内划分原始凭据核对与双盲判断的范围，仅将约定允许分离且符合目录限制的凭据核对交给获准的独立核验者。不得以其结论代替双盲学术判断。双盲判断仍缺证时不放行。

**双向隔离。** 向评审者发稿和向写作者回传意见前，本地 Ego 按 DecideAuthority 结合各自已见内容核查正文、批注、署名、附件属性和可解析引用。经 ProjectView 提供获准版本，若另用获准的远程服务，实际输入还须经 ExecuteAction 核验。身份可反查或保密范围不明时停交。

**匿名回传。** Ego 保留原件和版本，核对写作者获准查看的意见、证据缺口及修改要求。涉及隐私目录的读取、处理和写回统一按 AssignSecretary 办理，以下免设岗及直调仅适用于不涉及隐私目录的步骤。按实际材料选择办理方式。
- 已有匿名反馈且当前版本的隔离依据齐备时，按 ProjectView 回传。无需设岗或另派秘书。
- 署名、批注或文档属性须清理时，按 AssignSecretary 分工。固定字段可直调获准的本地 Tool。需判断批注意图或文书指代时委派本地秘书，秘书不可用则暂停依赖该判断的交付。专业内容可能暗示评审者身份时，由另派的获准本地专业执行者核验，不得代办秘书文书工作。
- 处理后由 Ego 复核新版本。缺少隔离依据、仍有反查线索或包含评审私有上下文时不交付。已发生身份泄露时停止该次评审并上报。Ego 核实旧执行已隔离、匿名条件已恢复后，按 RunAssignment 另派合格的独立评审者。User 与 Ego 仍可追溯原件。

## [workflow] Investigate · 检验科学主张

Implements: [Role: ROLES.Demo.Bot]
Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.RESEARCH.EXPERIMENT, CONTRACTS.CROSS_SCENE.IMPACT, CONTRACTS.CROSS_SCENE.CAPACITY

**Rationale**: 研究可能排除原假设，约定的研究问题仍可得到回答。

**Steps**

1. 明确待检验主张、假设、已知结果和最有力的反例。列出替代解释及可区分它们的观测。理论研究保留推导、适用条件和反例检查。实验研究在观察结果前明确对照、样本或数据划分、指标与判据。执行者提交预计机时、设备时段、经费及已用额度，Ego 按 AllocateResource 核对并安排。复现使用本地设备时也要计入约定机时，标明工单已预留量和追加量，不因免计费而并发占用同一名额。达到约定上限时停止超额实验，保留负面结果和未解问题，追加投入交 User。
2. 需要工程协作时由 Ego 按 AssignWork 委派，按 SharedRecord 关联获准输入、方法版本、环境、参数、重复次数、原始结果及偏离计划的原因。同次观测的导出表和原始记录只算一份观测。按 [MaintainBundle](../../specs/L3-RUNTIME/03-execution.md) 关联各份分析采用的原始观测和运行凭据。要求独立复现时，两份分析即使由不同人员完成，只要共用被要求独立的实验运行，就不能据此认定已复现。复现即使数值相同也单列运行依据与条件差异，不覆盖首轮记录。观测归属、数据或统计口径更正时标明受影响的观察及结论，交 Ego 按 AssessImpact 复核下游引用。已归档项目的共享指标更正按 [ReportOutputs](07-program.md) 核实，原研究结论与更正依据分别留存。
3. 研究执行者核对贡献归属、统计口径和证据支持范围，区分支持、否定和仍无法判断，保留异常和负面结果。列明局限、未复现项和下一项最有价值的验证。Ego 按 ReviewScope 和 CloseAffair 核对研究目标，未做论文或未取得正向结果本身不阻止独立研究办结。

## [workflow] TrackReview · 内部初审与逐项复审

Implements: [Role: ROLES.Demo.Worker]
Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.RESEARCH.BLIND, CONTRACTS.RESEARCH.REVIEW_TRACK, CONTRACTS.CROSS_SCENE.REVIEW

**Rationale**: 保留每轮判断可以看清修改解决了哪些问题。

**Steps**

1. 初审只读 ResearchEvidence 允许的输入，不含任何先前判断。记录稿件版本、范围、主要贡献、最强支持和反例、总体建议与置信度。按适用标准检查假设、推导、对照、统计和复现条件。对实质缺陷、证据缺口、表达建议分别编号，说明位置、影响和可核实的解决条件。不得改稿、代写回复或投稿。
2. Ego 按 ResearchEvidence 组织匿名回传。作者按编号交付修改位置、证据或异议，Ego 记录采纳、反驳或待核理由。复审仍按 ProjectView 隔离。把可验证的修改和证据纳入匿名成果，评审者只取得匿名成果与冻结标准，不传作者自评、辩护或往轮结论。
3. 待核时沿用原问题编号。补足待核出处或在待核期间修订稿件时，Ego 按 RetryLimit 核对版本及可复用依据，经 RunAssignment 同轮补核，只交付当前版本获准的匿名材料。稿件修订后，评审 Worker 对新版本独立给出逐项判断。Ego 依据位置、判据和对应证据映射到原编号，记录已解决、部分解决、未解决或无法核实。映射不清时保留待核，新问题另编号。保留分歧和各轮原文，不以总体建议替代 VerifyResult 或放行失败的必要检查。Ego 按原验收目标与轮次核齐分项依据，交 ReviewGate 汇总裁定。正式失败后按 RetryLimit 安排修正与复验。同次修正中的格式重查改用直调不另扣次，格式通过不能代替双盲结论。意见条数、复审次数、期刊返修轮次均不直接计作重试，也不产生新额度。

## [workflow] PrepareInvention · 技术材料与披露核对

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.RESEARCH.INVENTION, CONTRACTS.CROSS_SCENE.SCOPE, CONTRACTS.CROSS_SCENE.REPORT

**Rationale**: 同一研究成果可用于不同材料，允许披露的内容和时间各不相同。

**Steps**

1. 仅核对投稿或汇报的披露限制时沿用原办理依据，直接进入第 2 步。另需交付技术材料时，核实立项范围后委派专业执行者整理技术问题、已知方案及出处、区别特征、实施条件和技术效果。逐项关联实测证据、推导或预测，标明贡献来源和待核事项，不以技术差异直接宣称可获专利。
2. 交付技术材料时按 ReviewScope 复核技术内容。对拟投稿、汇报或公开的版本，按 DecideAuthority 核对共享技术细节、接收范围、允许披露时点和跨版本组合后可推知的内容。限制不清或相互冲突时暂停有关披露，列明可删减内容及延期影响交 User，禁令未解除不得放行。
3. 只核对限制时将判断及依据交回原任务。交付技术材料时提交获准版本、证据和缺口。材料完成不产生专利代理、正式申请或外发权限。

披露范围或允许公开的时点变化时，Ego 按 AssessImpact 重核已排期的投稿、项目汇报和公开版本。暂停相关发布，保留原有受限材料和已披露记录。
