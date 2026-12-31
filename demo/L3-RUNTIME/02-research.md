---
version: 1.4.0
---

# L3 · 论文写作

依据业务 L1 的 RESEARCH 契约。投稿回执、审稿意见和最终决定分别记录。

## [workflow] ResearchCycle · 论点、投稿与返修

Implements: [Role: ROLES.Demo.Ego]

> Covers L1: CONTRACTS.RESEARCH.THESIS, CONTRACTS.RESEARCH.SUBMISSION, CONTRACTS.RESEARCH.REVISION, CONTRACTS.RESEARCH.LITERATURE, CONTRACTS.RESEARCH.SOURCES, CONTRACTS.RESEARCH.BLIND, CONTRACTS.CROSS_SCENE.REVIEW

**Rationale**: 研究结论、匿名评审材料与公开提交稿需要分别核实。

**Steps**

1. 围绕一个科学问题确定检索范围。首次检索、获准来源更新或约定复查时间到达时，按需委派 Worker 筛选文献并更新研究脉络。确定投稿目标后，Ego 按 WatchTiming 为修改、出处核查、双盲评审、格式检查和审批预留时间。Daemon 跟踪截稿与返修期限，预计来不及完成时立即上报。
2. 组织整理已有研究、拟主张的贡献、论证链、实验依据与缺口。User 可在立意或逻辑推演处接管。按 ReviewScope 记录各阶段验收安排。核心立意获 User 确认、必要论据齐备且所需验收通过后，按 Handoff 交付写作依据，撰写、出处核查与双盲评审分别委派。优先复用已获批且合格的写作 Bot，无此角色时由 Worker 承担一次性写作。确需长期积累才按 PromoteRole 请批。待批或驳回不建档，不中断获准的写作工单。
3. 写作者提交稿件与证据映射后，先由独立 Worker 按 ResearchEvidence 核查出处。通过后如需处理作者身份、单位或附件属性，由[机要秘书](06-secretary.md)按 [RedactMaterials](../../specs/L3-RUNTIME/07-confidential-admin.md) 在本地脱敏。由 State 按 ProjectView 提供含匿名证据的匿名稿件，另派 Worker 双盲评审。两项检查均关联稿件版本。内部评审意见按 ResearchEvidence 匿名回传，返修轮次同样适用。无法同时满足匿名与可核实时退回补充，不能开放写作上下文。
4. 组织核对目标格式。出处核查、双盲评审或格式检查未通过时不得进入投稿。修订后复核受影响的结论，按 RetryLimit 处理连续失败。需机械排版时按 AssignSecretary 派工，已锁定版本的修改须先经 RequestChange。
5. 投稿需恢复作者信息时，由同一机要秘书在重新核对本次权限后按 [RestoreFields](../../specs/L3-RUNTIME/07-confidential-admin.md) 生成独立还原件，按稿件对应的时点引用 Ego 核实的任职信息，核对作者、单位和附件。Ego 另行安排核实专业内容未变并复查受影响的验收项。按 Handoff 交付核验通过的版本。首次投稿和每轮返修均向 User 呈现目标、稿件版本与附件清单，返修时附修改对照及回复信。取得本次明确批准并核对实际提交内容后才可按 ExecuteAction 提交。目标或材料改变须重新核验与请批。
6. 投稿回执只证明已提交。跟进外部审稿状态和最终决定，外部通知不能触发反省。收到返修意见时逐条记录原文及拟议取舍，User 可在此接管。涉及冻结内容时先按 RequestChange 办理，改变核心立意须重新取得 User 确认。
7. 逐条关联实际修改位置或不采纳理由、回复信段落及复核结果。遗漏答复或回复与稿件不符时不放行。返修稿回到第 3 步，沿用仍适用的证据，复核受影响的内容。
8. 目标为跟进投稿结果时，只有核实与本次投稿匹配的最终决定并满足整体完成标准，才按 CloseAffair 办结。

**写作与版式反馈。** 无论由谁写作，Ego 均按职责分送反馈。将论述风格反馈交给已获批的写作 Bot，将可选的机械排版反馈交给已获批的机要秘书。对应角色尚未建立时，按 AttributeInput 保留依据，不转为全局规则或 Worker 私有档案。设岗获批后仅补发仍适用且获准的反馈。各 Bot 只依据 Ego 的定向反馈按 DomainReflection 提案，经过 ReviewOwnership 和 PreferenceWrite 逐条批准后才生效。

## [workflow] WriteManuscript · 围绕证据撰写

Implements: [Role: ROLES.Demo.Bot]

> Covers L1: CONTRACTS.RESEARCH.WRITING, CONTRACTS.RESEARCH.THESIS

**Rationale**: 写作偏好只能约束表达，不能补足缺失证据。

**Steps**

1. 写作 Bot 读取获准的核心问题、证据和已确认标准，引用自己的写作档案。User 同时调整风险取舍、论述风格与稿件版式时，由 Ego 归因。全局取舍归 Ego。领域反馈按 ResearchCycle 和 AttributeInput 分送，写作者不维护版式偏好。期刊硬性要求引用目标投稿规范。
2. 以克制的表达组织论证，为每条引用、实验数据、对比结论关联可定位的原文、记录或计算依据。材料不足时标明缺口，不将推测写成已证事实。
3. 经 SharedRecord 交付正文、图表及证据映射。写作档案与辩护不进入双盲评审。

## [decision] ResearchEvidence · 文献、出处与双盲核查

Implements: [Role: ROLES.Demo.Worker]

> Covers L1: CONTRACTS.RESEARCH.LITERATURE, CONTRACTS.RESEARCH.SOURCES, CONTRACTS.RESEARCH.BLIND, CONTRACTS.RESEARCH.WRITING

**Rationale**: 不同委派具有各自的信息边界。

| 委派 | 允许输入 | 结果 |
|---|---|---|
| 文献跟踪 | 研究问题、检索范围、原始来源 | 筛选理由、相关发现及原文位置，合并重复来源，说明脉络变化 |
| 写作工单 | 已确认立意、获准证据和只读写作要求 | 按 WriteManuscript 的成果要求交付，不引入私有档案 |
| 出处核查 | 当前稿件、引用原文、实验记录与比对依据 | 逐条核对引用、数据及对比结论，区分原始依据与结论不符、缺少可核实出处，任一情况均不通过 |
| 双盲评审 | 含可核验证据的匿名稿件及冻结标准 | 逐项审查创新性、实验漏洞、逻辑跳跃和图表自洽性，按 VerifyResult 给出通过依据、未达标项或证据缺口 |

不得由写作者自验。出处核查者只取得核实所需的原始依据，不能把核查上下文交给双盲评审者。双盲评审另派未接触作者身份、草稿、作者辩护和偏好档案的 Worker。存在反查线索时停止并报告隔离失败。缺证时只要求补充可独立核实的匿名证据，不向作者索取辩护。

Ego 保留评审原件和版本，交由 State 按 ProjectView 为写作者生成匿名反馈，只提供获准的评审意见、证据缺口和修改要求。交付前及后续读取时均检查正文、批注、附件属性、署名和可解析引用。能反查评审者或暴露评审私有上下文时停止交付，重新隔离后复核。已发生身份泄露时报告并另行安排符合隔离要求的评审。User 与 Ego 仍可追溯原始记录。
