---
version: 1.28.0
---

# L3 · 反省、偏好与当次裁决

原始事件提供依据，长期偏好按稳定归属保存，由当前获准的唯一维护者修订，当次裁决决定本次采用哪条规则。三者分别记录。

## [decision] AttributeInput · 反省资格与归属

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.REFLECTION.ORIGIN, CONTRACTS.REFLECTION.ATTRIBUTION, CONTRACTS.REFLECTION.SCOPE

**Rationale**: 同一次接管可能同时包含临时例外、通用意愿和特定领域的做法。

1. 核对 RecordEvent 的原始来源。仅 User_Takeover 中本人表达的内容可触发 Ego 反省。接管邀请、送达、浏览及外部核实的本人办理事实均不构成本人意愿。Ego 自主识别值得反省的意愿补充、重复纠偏或长期取舍变化，全局接管同样适用。仅补充资料或作出一次性决定时可直接处理，不另记无须反省的结论。外部消息、执行结果和异常可用于核实事实、复核目标进展、估计工期、重排工作或上报，不得据此反省。重复采纳同一安排也不产生长期意愿依据。重新检索不产生新的反省资格。
2. 把可独立判断的意图拆开。仅补充事实或提交资料时，记录事实用途，无意愿依据则不调整偏好。接管中明确表达的取舍是最高权重的反省示范。仅为本次情况作出的取舍记为当次决定，证据不足以支持长期变化时保持原偏好。
3. 逐项判断有长期意义的意图的适用域，再核对当前维护资格。跨领域的及尚未分身（或已收回）的单域意图交 GlobalReflection，单域不得全局化。已分身领域由 Ego 形成有明确对象的验收或纠偏反馈交对应 Avatar。撤权后尚无维护者时保留原输入及待处理范围，不自动设岗或代写。已生效且未被否决的条目继续适用；经 Emanate 或 Reabsorb 恢复维护后按接任者合格来源与权限处理，不重复采用同一依据。
4. 开展反省时关联原输入，记录用户表达与原有依据的差异、适用范围和归属依据。同一次输入可有不同归属，不能把整段输入同时写入两份档案。归档不要求补做归因或重复发起修订。

## [workflow] GlobalReflection · Ego 反省

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.GLOBAL_WRITER

**Rationale**: Ego 直接反省的依据均为 User 接管输入，适用范围并不必然跨领域。

**Steps**

1. 根据 AttributeInput 确认 User 接管输入、偏差及适用范围，区分用户画像、显式元治理原则与 Ego 维护的单域偏好。推断的画像不得冒充明确授权。
2. 按 ReviewOwnership 核对归属，需迁移时交 TransferPreference。
3. Ego 将受影响的原偏好、修订内容、适用范围和 User 依据交给 PreferenceWrite。Ego 仅写自身具有当前资格的范围，不代写分身或缺位档案。

## [workflow] DomainReflection · 单域反省

Implements: [Role: ROLES.Action.Avatar]

> Covers L1: CONTRACTS.REFLECTION.DOMAIN_SOURCE, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.SPECIALIZATION, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_SCOPE, CONTRACTS.CONTINUITY.FACT_REFERENCE

**Rationale**: 领域细化只补充本领域特有的条件和做法。

**Steps**

1. 按 RunAssignment 核验 DomainPlaybook 的领域标识、当前维护资格版本与执行绑定，维护绑定独立于业务工单。核实输入为 Ego 针对本 Avatar 及本领域发出的验收或纠偏反馈。外部反馈、Worker 建议、其他 Avatar 的经验或 User 原始输入均不能直接触发本 Avatar 反省。
2. 判断所述做法是否只能在本领域成立。通用问题作为反馈交回 Ego，不复制全局规则，不自行改变优先级或授权。该反馈仍不能替代 User 接管输入触发 Ego 反省。
3. 按 SPECIALIZATION 仅提议本领域独有的细化，按 DOMAIN_SCOPE 核对长期职责。个人事实按适用时点经 SharedRecord 引用，正式制度查原生来源，披露范围按 User 授权，不写入领域偏好或模板默认值。
4. Avatar 核对本档案中的同义项，将本域修订和对应 Ego 反馈交 PreferenceWrite。跨档案比对由 Ego 按 ReviewOwnership 完成。

## [decision] ReviewOwnership · 跨档案核对归属

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.REVIEW_SCOPE, CONTRACTS.PREFERENCE_AUTHORITY.NO_DUPLICATION

**Rationale**: 单个维护者未必可见其他档案中的同义规则。

1. 请批前按 ReviewScope 核对所依赖的专业判断，由本地 Ego 比对全局和各领域的有效项、待审项及否决记录。比较适用对象、条件、实际约束与预期效果。待审项仅用于发现冲突，不参加事务决策。
2. 同义项指向唯一原项，重复提案合并为一个待审目标，由有权者提案。条件交叠且效果冲突时先厘清范围，无法判断则暂缓请批。领域特化只保留引用及独有差异。仅维护者变化按 Emanate/Reabsorb 核对资格切换条件，条目实际适用域迁移按 TransferPreference 整体检查。
3. 记录归属结论、对应差异、职责登记及相关条目版本。Ego 依次复核上次审查后的变化，重叠时重审归属，范围不清时全面比对。只向提案者反馈必要的归属结论，不开放其他档案或替其改写。

## [algorithm] PreferenceWrite · 唯一写入权校验

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.GLOBAL_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.APPROVAL, CONTRACTS.PREFERENCE_AUTHORITY.PENDING, CONTRACTS.PREFERENCE_AUTHORITY.WORKER_READ_ONLY

**Rationale**: 审阅、指挥、引用与持久修订具有不同权限。

State 在 RecordContracts 提交时一并核验以下偏好专有条件。User 的当次裁决和否决经 Takeover 生效后按 PreferenceReview 与 ResolveRules 即时适用，无需等待档案修订。

```text
write(维护者, 偏好归属, 目标与原版本, 反省依据, 拟议变更, 逐项审批依据)
  → 已生效版本或删除记录 | 保留待批建议 | 拒绝(原因)
```

1. 核对来源与维护者。全局与 Ego 当前维护的单域仅接受 Ego 基于 User 接管输入的反省；Avatar 维护的单域仅接受对应 Avatar 基于 Ego 对其反馈的反省。拒绝 Worker、跨域代写和直接以历史事件为规则。维护资格变化只由 Emanate/Reabsorb 核对；语义适用域迁移按 TransferPreference 核对撤出和接收。未分身领域首条获批偏好可建立以领域为标识、Ego 为维护者的 DomainPlaybook，不建立具名 Avatar；已撤权形成缺位时不得以此取得资格。
2. 采用无事务核验依据时按 ReviewGate 重核。核对修订目标、现有归属和 ReviewOwnership 的结论。未审查时先交 Ego 核对。执行环境、工单归属或原文访问权都不能代替偏好维护权。已有归属的规则不能另建可写副本。归属不明、基准变化或与 User 的有效否决冲突时不写入，退回相应维护者重新判断。
3. **逐条审批。** 新增（含首条）、修改、删除、迁移均须逐条列明条目、维护者、范围、来源、操作、基准版本或新建标记及前后差异。缺少明确批准时仅保留待批建议。Ego 按 DecideAuthority 核实待决项，经 RequestTakeover 邀请本人按 PreferenceReview 审阅。删除待批期间旧项仍可适用，已否决的除外。
4. State 依据 Ego 按 Takeover 提交的处理结果及真实 User_Takeover 记录核对逐条审批所列具体变更。按 APPROVAL 和 PENDING 区分明确批准与其他输入。同次接管已明确批准完全匹配的变更时无需重复请批。
5. State 在一次提交中核对 Ego 复核所依据的最近一次生效记录、相关版本、唯一维护者、逐条批准及最新否决。若已有其他变更先行生效，交 Ego 仅复核新增差异。User 否决现行项不等待此流程。生效变化涉及旧引用时同步按 AssessImpact 标记。待生效提案只有在所批基准、维护者、范围或差异改变时才须重新请批。Emanate/Reabsorb 仅切换维护资格不改变已生效条目的批准和版本。普通变更由唯一维护者提交，Avatar 的维护资格版本及绑定按 RunAssignment 重核。State 同步更新版本和审计依据。删除保留历史，同一批准只生效一次。迁移按 TransferPreference 整体切换。

## [workflow] PreferenceReview · 审阅、纠正与否决

Implements: [Role: ROLES.Action.User]

> Covers L1: CONTRACTS.CONTROL.CHANNELS, CONTRACTS.REFLECTION.CONTROL, CONTRACTS.PREFERENCE_AUTHORITY.APPROVAL, CONTRACTS.PREFERENCE_AUTHORITY.PENDING

**Rationale**: 用户需要知道一项决定受哪些偏好影响，并能停止错误偏好的影响。

**Steps**

1. User 可在统一视图浏览所有全局偏好与领域档案，含暂时无人维护的档案和本次决定未引用的条目。区分生效项、待批建议、已驳回或否决项和历史版本。可按决定查看实际引用、维护者及变更依据。只读审阅无需接管。
2. User 可从选中条目直接接管，确认、手动提交纠正内容或一键否决，也可在接管时补充新的依据。一键否决同样作为提示插入 Ego 推理。State 在 Ego 提交的否决决定生效时保留对象与依据，立即排除该项并按 AssessImpact 同步标记受影响引用，等待长期修订期间也不得继续支配新决定。
3. 按 PreferenceWrite 的逐条审批要求展示建议和依据。每项批准或驳回均经 Takeover 核实生效，未表态项保持待批。驳回替代建议不改变原项效力，也不恢复已否决项。
4. 涉及长期修订时，全局及 Ego 当前维护的单域由 Ego 反省；已分身领域由 Ego 提供纠偏反馈后交对应 Avatar 反省；缺位按 AttributeInput 保留依据。用户纠正涉及的新内容仍须按 PreferenceWrite 核验批准。确认不转移写入权，旧记录再次出现也不能撤销否决。

## [decision] ResolveRules · 本次适用规则

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.REFLECTION.PRECEDENCE, CONTRACTS.REFLECTION.APPLICATION, CONTRACTS.PREFERENCE_AUTHORITY.PENDING

**Rationale**: 解决具体冲突不会改变偏好的归属。

- State 按 RecordContracts 筛选有效规则。Ego、Avatar 和 Worker 自主应用日常惯例，按任务关联所用偏好版本，无需为每处措辞或操作单独说明。关键取舍、涉及授权边界或存在冲突时，记录实际适用项及版本、范围、选择与理由。仅加载不代表实际采纳。
- State 在采纳决定时核对当前版本及效力，对已判明的冲突按 PRECEDENCE 核验所选项。违反顺序、依据缺失或过期、冲突未决时拒绝相关决定并退回判断者。较低层可补充不冲突的细节。同级冲突由责任角色厘清范围或按下述流程上报。不得借推断、模板、摘要或历史记录恢复已排除内容。
- Ego 将已核实的现实处境与仍适用的用户决定、获批偏好一并用于本次取舍。避免要求 User 重述。处境变化重新判断适用性，不自动产生新的意愿或授权。ReviewGoals 和 Prioritize 引用当次决定与适用的已批准偏好，目标记录不得另存通用取舍规则。偏好失效按 AssessImpact 复核依赖它的安排。
- 无法消解的冲突由执行者报告 Ego，确需 User 判断时按 DecideAuthority 处理。Ego 向下传达适用约束，无需开放无关档案。
- 裁决只在本次范围内有效，保留所依据的规则引用。即使接管指令优先，改变冻结约定仍须经过 RequestChange，对外动作仍要通过 ExecuteAction。

## [workflow] TransferPreference · 长期偏好的归属迁移

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.TRANSFER

**Rationale**: 一条规则的适用范围可以变化，任一时刻只能有一个有效归属。

**Steps**

1. 仅在单域与全局之间或不同领域间改变条目归属时使用本流程。Ego 重做去领域判断，记录原归属、目标归属、相关版本、证据和引用范围。仅属单域特化时按 DomainReflection 办理。仅 Emanate、Reabsorb 或联合变更造成维护者变化而适用域不变时按共同规则办理。
2. 领域转全局必须有 User 接管输入支撑全局反省。Avatar 反馈或多个领域相似不能代替这一依据。全局转领域时，Ego 须依据 User 接管输入反省；已有分身时向目标 Avatar 给出明确反馈，未分身时由 Ego 按合格来源处理。已撤权且无人维护时保留依据，待获准接任后重新核对。
3. 原维护者提出撤出，目标维护者提出接收，均须提供 PreferenceWrite 要求的合格来源。State 核实双方维护资格和 Avatar 的独立维护绑定。尚未分身且暂无档案的目标领域，可在迁移获批时由 Ego 按唯一归属登记档案，不另设岗。合并同一条目的撤出与接收，列明新旧归属、范围、版本与差异，经 ReviewOwnership 核对后由 User 按 PreferenceReview 逐条批准。仅批准 Emanate/Reabsorb 的维护资格切换不能改变条目适用域。
4. State 按 PreferenceWrite 核对批准、来源、双方资格、原版本、唯一归属、范围及最新否决。将该条目的撤出、接收和当前引用一次切换。保留历史及否决，仅在新范围内解析引用，不改变历史决定或扩大授权。
5. 依据不全、资格失效或版本过期时保留原归属与已生效的撤权，待重新核实。否决不受迁移进度影响。
