---
version: 1.34.0
---

# L3 · 反省、偏好、当次裁决与专业经验

偏好反映本人意愿，当次裁决决定本次适用规则。专业方法依据执行与验证结果积累。三者可引用同一事件，效力分别核实。

## [decision] AttributeInput · 反省资格与归属

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.REFLECTION.ORIGIN, CONTRACTS.REFLECTION.ATTRIBUTION, CONTRACTS.REFLECTION.SCOPE

**Rationale**: 同一次接管可能同时包含临时例外、通用意愿和特定领域的做法。

1. 核对 RecordEvent 的原始来源。仅 User_Takeover 中本人表达的内容可触发 Ego 反省。接管邀请、送达、浏览及外部核实的本人办理事实均不构成本人意愿。Ego 自主识别值得反省的意愿补充、重复纠偏或长期取舍变化，全局接管同样适用。仅补充资料或作出一次性决定时可直接处理，不另记无须反省的结论。外部消息、执行结果和异常可用于核实事实、复核目标进展、估计工期、重排工作或上报，不得据此反省。重复采纳同一安排也不产生长期意愿依据。重新检索不产生新的反省资格。
2. 把可独立判断的意图拆开。仅补充事实或提交资料时，记录事实用途，无意愿依据则不调整偏好。接管中明确表达的取舍是最高权重的反省示范。仅为本次情况作出的取舍记为当次决定，证据不足以支持长期变化时保持原偏好。
3. 按去领域判断确定归属。单域意图（含单域特化）按 DomainPlaybook 中的当前维护资格分派。业务分工不参与判断。
   - 全局或由 Ego 维护的单域交 EgoReflection。新域尚无指定维护者且无撤权历史时，Ego 可按 PreferenceWrite 提出首条建议。
   - 由 Avatar 维护的单域，Ego 向该维护者发出针对本域的验收或纠偏反馈，再由其按 DomainReflection 办理。
   - 撤权后缺位或资格不明时保留原输入和待处理范围，不自动建立 Avatar 或代写。已生效且未被否决的条目继续适用。确认或恢复资格后按当前维护者的合格来源重核，不重复采用同一依据。
4. 开展反省时关联原输入，记录用户表达与原有依据的差异、适用范围和归属依据。同一次输入可有不同归属，不能把整段输入同时写入两份档案。归档不要求补做归因或重复发起修订。

## [workflow] EgoReflection · 全局与 Ego 维护的单域反省

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.GLOBAL_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.SPECIALIZATION, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_SCOPE

**Rationale**: Ego 直接反省的依据均为 User 接管输入，适用范围并不必然跨领域。

**Steps**

1. 根据 AttributeInput 确认 User 接管输入、偏差及适用范围，区分用户画像、显式元治理原则与 Ego 维护的单域偏好。推断的画像不得冒充明确授权。
2. 按 ReviewOwnership 核对归属。单域特化只提议本域独有差异，需迁移时交 TransferPreference。
3. Ego 将受影响的原偏好、修订内容、适用范围和 User 依据交给 PreferenceWrite。首条提案须明示由 Ego 维护，获批建档前不取得写权。

## [workflow] DomainReflection · Avatar 维护的单域反省

Implements: [Role: ROLES.Action.Avatar]

> Covers L1: CONTRACTS.REFLECTION.DOMAIN_SOURCE, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.SPECIALIZATION, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_SCOPE, CONTRACTS.CONTINUITY.FACT_REFERENCE

**Rationale**: 领域细化只补充本领域特有的条件和做法。

**Steps**

1. 按 DomainPlaybook 核对领域标识、当前维护者和资格版本，再按 RunAssignment 核验本次维护绑定，维护绑定独立于业务工单。核实输入为 Ego 针对本 Avatar 及本领域发出的验收或纠偏反馈（Ego_Feedback）。外部反馈、Worker 建议、其他 Avatar 的经验或 User 原始输入均不能直接触发本 Avatar 反省。
2. 判断所述做法是否只能在本领域成立。通用问题作为反馈交回 Ego，不复制全局规则，不自行改变优先级或授权。该反馈仍不能替代 User 接管输入触发 Ego 反省。
3. 按 SPECIALIZATION 仅提议本领域独有的细化，按 DOMAIN_SCOPE 核对当前维护资格。个人事实按适用时点经 SharedRecord 引用，正式制度查原生来源，披露范围按 User 授权，不写入领域偏好或模板默认值。
4. Avatar 核对本档案中的同义项，将本域修订和对应 Ego 反馈交 PreferenceWrite。跨档案比对由 Ego 按 ReviewOwnership 完成。

## [decision] ReviewOwnership · 跨档案核对归属

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.REVIEW_SCOPE, CONTRACTS.PREFERENCE_AUTHORITY.NO_DUPLICATION

**Rationale**: 单个维护者未必可见其他档案中的同义规则。

1. 请批前按 ReviewScope 核对所依赖的专业判断，本地 Ego 通过 [TrackQuery](06-records.md) 取得全局和各领域的有效项、待审项及否决记录，按同一快照比较适用对象、条件、实际约束与预期效果。待审项仅用于发现冲突，不参加事务决策。
2. 同义项指向唯一原项，重复提案合并为一个待审目标，由有权者提案。条件交叠且效果冲突时先厘清范围，无法判断则暂缓请批。领域特化只保留引用及独有差异。同一领域不得按条目分配写权。仅维护者变化按 Emanate/Reabsorb 核对资格切换条件，条目实际适用域迁移按 TransferPreference 整体检查。
3. Ego 保留审查所用的快照引用和归属结论，列明可能重叠的对象与条件、排除依据及所涉条目与维护资格版本。State 按 TrackQuery 从该快照起跟踪可能影响归属、适用范围、唯一性或否决效力的候选集合，含空集。不能仅按档案划界。Ego 按序复核相关差异，范围不清时全面比对。仅向提案者反馈必要的归属结论，不开放其他档案或替其改写。

## [algorithm] PreferenceWrite · 唯一写入权校验

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.GLOBAL_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.APPROVAL, CONTRACTS.PREFERENCE_AUTHORITY.REVIEW_SCOPE, CONTRACTS.PREFERENCE_AUTHORITY.PENDING, CONTRACTS.PREFERENCE_AUTHORITY.WORKER_READ_ONLY

**Rationale**: 审阅、指挥、引用与持久修订具有不同权限。

State 在 RecordContracts 提交时一并核验以下偏好专有条件。反省与拟订建议直接沿用合格来源，无须已有提案。User 的当次裁决和否决经 Takeover 生效后按 PreferenceReview 与 ResolveRules 即时适用，无需等待档案修订。

```text
write(维护者, 偏好归属, 目标与原版本或新建标记, 反省依据, 拟议变更, 逐项审批依据)
  → 已生效版本或删除记录 | 保留待批建议 | 拒绝(原因)
```

1. 核对来源与维护者。GlobalPreferences 与 Ego 当前维护的单域仅接受 Ego 基于 User 接管输入的反省。Avatar 维护的单域仅接受对应 Avatar 基于 Ego 对其反馈的反省。拒绝 Worker、跨域代写和直接以历史事件为规则。新域无指定维护者且无撤权历史时，可接受 Ego 依据 User 接管输入提出的首条建议。存在业务 Avatar 不改变该条件。后续资格切换按 Emanate/Reabsorb，撤权按 Takeover，语义适用域迁移按 TransferPreference。
2. 采用无事务核验依据时按 ReviewGate 重核。核对修订目标、现有归属和 ReviewOwnership 的结论。未审查时先交 Ego 核对。执行环境、工单归属或原文访问权都不能代替偏好维护权。已有归属的规则不能另建可写副本。归属不明、基准变化或与 User 的有效否决冲突时不写入，退回相应维护者重新判断。
3. **逐条审批。** 新增（含首条）、修改、删除、迁移均须逐条列明条目、维护者、范围、来源、操作、基准版本或新建标记及前后差异。按实际差异形成或复用提案，缺少明确批准时仅保留待批建议。Ego 按 DecideAuthority 核实待决项，经 RequestTakeover 邀请本人按 PreferenceReview 审阅。删除待批期间旧项仍可适用，已否决的除外。
4. State 依据 Ego 按 Takeover 提交的处理结果及真实 User_Takeover 记录核对逐条审批所列具体变更。按 APPROVAL 和 PENDING 区分明确批准与其他输入。同次接管已明确批准完全匹配的变更时无需重复请批。
5. State 在同一提交中核对 ReviewOwnership 确定的候选集合及相关条目版本、唯一维护者、逐条批准和最新否决。按 TrackQuery 核对新增、修改、删除和迁移。已有依据证实无关的变化不触发复核。相关版本变化或不能排除影响时，暂停相应写入，交 Ego 按 ReviewOwnership 复核后重验。User 否决现行项不等待此流程。生效变化涉及旧引用或 ResolveRules 确定的适用集合时同步按 AssessImpact 标记。待生效提案只有在所批基准、维护者、范围或差异改变时才须重新请批。Emanate/Reabsorb 仅切换维护资格不改变已生效条目的批准和版本。普通变更由唯一维护者提交。已有领域档案时，按 DomainPlaybook 重核维护者、资格版本及有效期间，缺位时停写。Avatar 另按 RunAssignment 重核绑定。由 Ego 按首条偏好建档时重核该域仍无指定维护者及撤权历史，确认本人对首条偏好及 Ego 维护的明确批准，与条目同次建立唯一 DomainPlaybook 和初始资格。State 同步更新版本和审计依据。删除保留历史，同一批准只生效一次。迁移按 TransferPreference 整体切换。

## [workflow] PreferenceReview · 审阅、纠正与否决

Implements: [Role: ROLES.Action.User]
Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTROL.CHANNELS, CONTRACTS.REFLECTION.CONTROL, CONTRACTS.PREFERENCE_AUTHORITY.APPROVAL, CONTRACTS.PREFERENCE_AUTHORITY.PENDING

**Rationale**: 用户需要知道一项决定受哪些偏好影响，并能停止错误偏好的影响。

**Steps**

1. User 可在统一视图浏览所有全局偏好与领域档案，含暂时无人维护的档案和本次决定未引用的条目。区分生效项、待批建议、已驳回或否决项和历史版本。可按决定查看实际引用、维护者及变更依据。只读审阅及展开原始依据按 [InspectAffair](02-control.md) 的本人带外查阅条件办理。
2. User 可从选中条目直接接管，确认、手动提交纠正内容或一键否决，也可在接管时补充新的依据。Ego 按 Takeover 区分否决现行项、驳回提案和提出替代内容。否决按本人所见条目及版本核对，不将旧版否决自动套用到另一版本。单纯保存或送达提示不改变偏好效力。

   **否决现行项。** State 在本人否决决定生效的同次提交中关联原输入、条目与版本，按 ResolveRules 立即排除该项并按 AssessImpact 限制受影响的引用。无须待审提案、当前维护者或档案修订。保留原文和历史，不转移写权。更换或恢复维护者不恢复已否决项。

3. 按 PreferenceWrite 的逐条审批要求展示建议和依据。每项批准或驳回均经 Takeover 核实生效，未表态项保持待批。驳回替代建议不改变原项效力，也不恢复已否决项。
4. 长期修订按 AttributeInput 归属与分派。只提出替代内容不自动否决原项。维护者缺位时保留纠正依据，后续写入仍须按 PreferenceWrite 核实合格来源、当前维护资格和逐条批准。确认不转移写入权，旧记录再次出现也不能撤销否决。

## [decision] ResolveRules · 本次适用规则

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.REFLECTION.PRECEDENCE, CONTRACTS.REFLECTION.APPLICATION, CONTRACTS.PREFERENCE_AUTHORITY.PENDING, CONTRACTS.CONTINUITY.IMPACT

**Rationale**: 解决具体冲突不会改变偏好的归属。

- State 按 RecordContracts 筛选有效规则。Ego、Avatar 和 Worker 自主应用日常惯例，按任务关联所用偏好版本，无需为每处措辞或操作单独说明。关键取舍、涉及授权边界或存在冲突时，记录实际适用项及版本、范围、选择与理由。仅加载不代表实际采纳。
- 取舍依赖当前适用的偏好时，沿原任务或决定明确对象、用途、领域和适用条件。State 按 TrackQuery 核对相关全局与领域偏好的动态集合，包括空集。沿原决定保存范围、集合版本及实际引用，按 ProjectView 仅提供获准内容。新增、迁移、适用范围或效力变化时，按变化前后的范围核对待采纳决定及仍依赖该取舍的待执行步骤。不能排除影响时按 AssessImpact 限制相关使用并复核，已证实无关的继续。
- State 在采纳决定和依此执行前核对适用集合、条目版本及效力，对已判明的冲突按 PRECEDENCE 核验所选项。违反顺序、依据缺失或过期、冲突未决时拒绝相关决定并退回判断者。较低层可补充不冲突的细节。同级冲突由责任角色厘清范围或按下述流程上报。不得借推断、模板、摘要或历史记录恢复已排除内容。
- Ego 将已核实的现实处境与仍适用的用户决定、获批偏好一并用于本次取舍。避免要求 User 重述。处境变化重新判断适用性，不自动产生新的意愿或授权。ReviewGoals 和 Prioritize 引用当次决定与适用的已批准偏好，目标记录不得另存通用取舍规则。偏好变化不改写历史决定、已成立的约定或义务。
- 无法消解的冲突由执行者报告 Ego，确需 User 判断时按 DecideAuthority 处理。Ego 向下传达适用约束，无需开放无关档案。
- 裁决只在本次范围内有效，保留所依据的规则引用。即使接管指令优先，改变冻结约定仍须经过 RequestChange，对外动作仍要通过 ExecuteAction。

## [workflow] TransferPreference · 长期偏好的归属迁移

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.TRANSFER

**Rationale**: 一条规则的适用范围可以变化，任一时刻只能有一个有效归属。

**Steps**

1. 仅在单域与全局之间或不同领域间实际改变条目适用域时迁移。Ego 重做去领域判断，记录原归属、目标归属、相关版本、证据和引用范围。仅属单域特化时按 AttributeInput 分派，域不变而维护者变化时按 Emanate/Reabsorb 办理。
2. 涉及全局时须有 User 接管输入支撑 Ego 反省，Avatar 反馈或多个领域相似不能代替。涉及单域的撤出与接收均按该域当前维护资格分别核实来源，缺位按 AttributeInput 保留依据。
3. 原维护者提出撤出，目标维护者提出接收，均须提供 PreferenceWrite 要求的合格来源。State 核实双方维护资格和 Avatar 的独立维护绑定。接收方需由 Ego 按首条偏好建档时，以 PreferenceWrite 的建档条件核验接收资格，随迁移同次生效。合并同一条目的撤出与接收，列明新旧归属、范围、版本与差异，经 ReviewOwnership 核对后由 User 按 PreferenceReview 逐条批准。仅批准 Emanate/Reabsorb 的维护资格切换不能改变条目适用域。
4. State 按 PreferenceWrite 核对批准、来源、双方资格、原版本、唯一归属、范围及最新否决。将该条目的撤出、接收和当前引用一次切换。保留历史及否决，仅在新范围内解析引用，不改变历史决定或扩大授权。
5. 依据不全、资格失效或版本过期时保留原归属与已生效的撤权，待重新核实。否决不受迁移进度影响。

## [workflow] MaintainExperience · 专业方法的验证、复用与收回

Implements: [Role: ROLES.Action.Avatar]
Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.CONTINUITY.PROFESSIONAL_EXPERIENCE, CONTRACTS.CONTINUITY.COMMAND, CONTRACTS.CONTINUITY.REABSORB, CONTRACTS.CONTINUITY.IMPACT, CONTRACTS.ASSURANCE.REVIEW_REQUIRED

**Rationale**: 执行结果能检验一种做法在什么条件下有效。本人愿意采纳何种取舍仍须有合格的意愿依据。

**Steps**

1. 提炼候选。获准负责该项专业工作的 Avatar 在有效委派内引用实际执行、结果与验收依据，说明方法、适用条件、限制和失效条件。候选保留版本和待核项，未验证的部分仅供获准验证。Worker 可经 HandleReport 报告观察，不提交长期方法。Ego 据反馈调整规划与验收安排，专业判断仍交执行者。涉及本人偏好、授权或冻结约定的部分分开交 AttributeInput、DecideAuthority 或 RequestChange，不能随方法生效。
2. 验证或重验。Ego 明确候选版本、待核项及获准材料，按 RunAssignment 委派获准负责该方法的 Avatar。旧验证依据已失效时仍可据其定位待核项，不得沿用失效结论。Avatar 按适用条件给出可复核的样例、检查标准与实测结果。Ego 按 ReviewScope 确认覆盖，须独立核验时另派合格 Worker，按 ReviewGate 核实结论。State 按 RecordContracts 核对职责版本、执行绑定及方法基准，仅登记有效结论覆盖的候选版本和适用范围，其余部分保留待核或未通过的依据。纯方法改进无需逐条请批，不改变既定标准，也不替代实际成果的验收。
3. 按需引用。后续执行者按本次任务核对适用条件。State 核实方法版本和验证依据仍有效、已验证范围覆盖本次用途后，经 ProjectView 仅提供获准的必要内容，保留方法版本与使用方的依赖。跨工单引用不开放原件、私有上下文或评审禁传信息。引用不授予写权、业务权限或资源。依据不足、条件不符时不得沿用。
4. 复核影响。来源、适用条件、权限或验证依据变化时，State 按 AssessImpact 限制受影响的使用，沿引用标明待核结论。Ego 组织复核，必要时按 TrackContinuation 接续。以新证据核清前不恢复依赖，修订后重新验证相应版本，历史据实保留。
5. 收回与移交。职责缩减、移交或撤销生效时立即终止相应写权，保留获准留存的方法版本、来源和限制。仍有效的方法可由另获授权的执行者只读复用。只有获准负责该方法且具备有效委派的 Avatar 可提交后续版本。无人接任时保留历史，Ego 继续按 AssignWork 委派认知执行。
