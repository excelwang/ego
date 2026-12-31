---
version: 1.15.0
---

# L3 · 反省、偏好与当次裁决

原始事件提供依据，长期偏好由唯一维护者修订，当次裁决决定本次采用哪条规则。三者分别记录。

## [decision] AttributeInput · 反省资格与归属

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.REFLECTION.ORIGIN, CONTRACTS.REFLECTION.ATTRIBUTION, CONTRACTS.REFLECTION.SCOPE, CONTRACTS.PREFERENCE_AUTHORITY.EVIDENCE_ONLY

**Rationale**: 同一次接管可能同时包含临时例外、通用意愿和特定领域的做法。

1. 核对 RecordEvent 的原始来源。仅 User_Takeover 可触发 Ego 反省。每次接管均须归因，包括未关联事务的全局接管。外部消息、执行结果和异常仅用于当前事务的处理、重调度或上报。重新检索不产生新的反省资格。
2. 把可独立判断的意图拆开。仅补充事实或提交资料时，记录事实用途，无意愿依据则不调整偏好。接管中明确表达的取舍是最高权重的反省示范。仅为本次情况作出的取舍记为当次决定，证据不足以支持长期变化时保持原偏好。
3. 逐项判断有长期意义的意图在去掉具体领域后是否仍然成立。仍然成立的交 GlobalReflection。只在该领域成立的，由 Ego 形成有明确对象的验收或纠偏反馈，交给对应 Bot。无对应维护者时按 PromoteRole 判断，未获晋升批准时保留原始依据，不临时写入全局。获批登记后，Ego 按当前适用范围和资料许可补发仍有效的反馈，不重复处理同一依据。
4. 按原始事件关联各项归因结论及理由，区分无须调整、仅当次纠偏、全局反省和单域反馈。无新决定或无长期偏差也要留下判断依据。同一次输入可有不同归属，不能把整段输入同时写入两份档案。归档时已有归因的事件沿用原结论，不重复发起修订。

## [workflow] GlobalReflection · 全局反省

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.GLOBAL_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.NO_DUPLICATION, CONTRACTS.REFLECTION.ATTRIBUTION

**Rationale**: 通用偏好应跨事务生效，并且只维护一次。

**Steps**

1. 根据 AttributeInput 确认 User 接管输入、偏差及适用范围，区分用户画像与显式元治理原则。推断的画像不得冒充明确授权。
2. 按 ReviewOwnership 核对归属，需迁移时交 TransferPreference。
3. Ego 将受影响的原偏好、修订内容、适用范围和 User 依据交给 PreferenceWrite。Ego 不直接改写 Bot 档案。

## [workflow] DomainReflection · 单域反省

Implements: [Role: ROLES.Action.Bot]

> Covers L1: CONTRACTS.REFLECTION.DOMAIN_SOURCE, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.SPECIALIZATION, CONTRACTS.PREFERENCE_AUTHORITY.NO_DUPLICATION, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_SCOPE, CONTRACTS.CONTINUITY.FACT_REFERENCE

**Rationale**: 领域细化只补充本领域特有的条件和做法。

**Steps**

1. 按 RunAssignment 核验当前维护资格与执行绑定，维护绑定独立于业务工单。核实输入为 Ego 针对本 Bot 及本领域发出的验收或纠偏反馈。外部反馈、Worker 建议、其他 Bot 的经验或 User 原始输入均不能直接触发本 Bot 反省。
2. 判断所述做法是否只能在本领域成立。通用问题作为反馈交回 Ego，不复制全局规则，不自行改变优先级或授权。该反馈仍不能替代 User 接管输入触发 Ego 反省。
3. 按 SPECIALIZATION 仅提议本领域独有的细化，按 DOMAIN_SCOPE 核对长期职责。个人事实按适用时点经 SharedRecord 引用，正式制度查原生来源，披露范围按 User 授权，不写入领域偏好或模板默认值。
4. Bot 核对本档案中的同义项，将本域修订和对应 Ego 反馈交 PreferenceWrite。跨档案比对由 Ego 按 ReviewOwnership 完成。

## [decision] ReviewOwnership · 跨档案核对归属

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.REVIEW_SCOPE, CONTRACTS.PREFERENCE_AUTHORITY.NO_DUPLICATION, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_SCOPE, CONTRACTS.ASSURANCE.SIMPLICITY

**Rationale**: 单个维护者未必可见其他档案中的同义规则。

1. 每项提案在请批前由本地 Ego 比对全局和各领域的有效项、待审项及否决记录。比较适用对象、条件、实际约束与预期效果。待审项仅用于发现冲突，不参加事务决策。
2. 同义项指向唯一原项，重复提案合并为一个待审目标，由有权者提案。条件交叠且效果冲突时先厘清范围，无法判断则暂缓请批。领域特化只保留引用及独有差异。改变维护者走 TransferPreference，按迁移整体检查。
3. 记录归属结论、对应差异、职责登记及相关条目版本。Ego 按顺序组织获批变更生效，每次结合上次审查后的变动复核，涉及重叠时重审归属。无法确定变化范围时重新比对。只向提案者反馈必要的归属结论，不开放其他档案或替其改写。

## [algorithm] PreferenceWrite · 唯一写入权校验

Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.GLOBAL_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.NO_DUPLICATION, CONTRACTS.PREFERENCE_AUTHORITY.WORKER_READ_ONLY, CONTRACTS.PREFERENCE_AUTHORITY.EVIDENCE_ONLY, CONTRACTS.REFLECTION.CONTROL, CONTRACTS.PREFERENCE_AUTHORITY.APPROVAL, CONTRACTS.PREFERENCE_AUTHORITY.PENDING, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_SCOPE, CONTRACTS.PREFERENCE_AUTHORITY.REVIEW_SCOPE

**Rationale**: 审阅、指挥、引用与持久修订具有不同权限。

PreferenceWrite 复用 RecordContracts 的版本与权限校验。以下专有条件随提交一并核对，通用写入不能跳过。User 的当次裁决和否决按 PreferenceReview 与 ResolveRules 即时适用，无需等待档案修订。

```text
write(维护者, 偏好归属, 目标与原版本, 反省依据, 拟议变更, 逐项审批依据)
  → 已生效版本或删除记录 | 保留待批建议 | 拒绝(原因)
```

1. 核对来源和维护者。身份交替中的接收确认仅按 TransferPreference 核验候任关系，不作为独立写入请求。全局只接受 Ego 基于 User 接管输入的反省。单域只接受对应具名 Bot 基于 Ego 给它的反馈所作的反省。Worker、跨域代写和直接把历史事件用作规则的请求均拒绝。
2. 核对修订目标、现有归属和 ReviewOwnership 的结论。未审查时先交 Ego 核对。执行环境、工单归属或原文访问权都不能代替偏好维护权。已有归属的规则不能另建可写副本。归属不明、基准变化或与 User 的有效否决冲突时不写入，退回相应维护者重新判断。
3. 新增（含首条）、修改、删除、迁移均须逐条列明条目、维护者、范围、来源、操作、基准版本或新建标记及前后差异。缺少明确批准时仅保留待批建议，按 PreferenceReview 审阅。删除待批期间旧项仍可适用，已否决的除外。
4. State 从真实 User_Takeover 记录核对第 3 步所列具体变更。按 APPROVAL 和 PENDING 区分明确批准与其他输入。同次接管已明确批准完全匹配的变更时无需重复请批。
5. State 在一次提交中核对 Ego 复核所依据的最近一次生效记录、相关版本、唯一维护者、逐条批准及最新否决。若已有其他变更先行生效，交 Ego 仅复核新增差异。User 否决现行项不等待此流程。生效变化涉及旧引用时同步按 AssessImpact 标记。无关变化不重新请批，所批基准、维护者、范围或差异改变须重新批准。普通变更由唯一维护者提交，Bot 还须具备当前有效的维护执行绑定，State 同步更新版本和审计依据。删除保留历史，同一批准只生效一次。迁移按 TransferPreference 整体切换。

## [workflow] PreferenceReview · 审阅、纠正与否决

Implements: [Role: ROLES.Action.User]

> Covers L1: CONTRACTS.REFLECTION.CONTROL, CONTRACTS.PREFERENCE_AUTHORITY.EVIDENCE_ONLY, CONTRACTS.PREFERENCE_AUTHORITY.APPROVAL, CONTRACTS.PREFERENCE_AUTHORITY.PENDING

**Rationale**: 用户需要知道一项决定受哪些偏好影响，并能停止错误偏好的影响。

**Steps**

1. User 可在统一视图浏览全部全局偏好与各具名 Bot 的领域档案，包含尚未被本次决定引用的内容。区分生效项、待批建议、已驳回或否决项和历史版本。可按决定查看实际引用、维护者及变更依据。只读审阅无需接管。
2. User 可从选中条目直接接管，确认、手动提交纠正内容或一键否决，也可在接管时补充新的依据。State 保留对象与决定，否决现行项时立即将其排除并按 AssessImpact 同步标记受影响引用，等待长期修订期间也不得继续支配新决定。
3. 按 PreferenceWrite 第 3 步逐条展示建议和依据，分别记录批准或驳回，未表态项保持待批。驳回替代建议不改变原项效力，也不恢复已否决项。
4. 涉及长期修订时，全局由 Ego 反省，领域由 Ego 提供纠偏反馈后交对应 Bot 反省。用户纠正涉及的新内容仍须按 PreferenceWrite 核验批准。确认不转移写入权，旧记录再次出现也不能撤销否决。

## [decision] ResolveRules · 本次适用规则

Implements: [Role: ROLES.Action.Ego]
Implements: [Component: COMPONENTS.Infrastructure.State]

> Covers L1: CONTRACTS.REFLECTION.PRECEDENCE, CONTRACTS.PREFERENCE_AUTHORITY.SPECIALIZATION, CONTRACTS.AUTHORITY.LIMITS, CONTRACTS.REFLECTION.APPLICATION, CONTRACTS.PREFERENCE_AUTHORITY.PENDING, CONTRACTS.ASSURANCE.SIMPLICITY

**Rationale**: 解决具体冲突不会改变偏好的归属。

- State 按 RecordContracts 筛选有效规则。Ego、Bot 和 Worker 在获准范围内判断适用性及语义冲突，提交本次作用范围、适用项与版本、冲突关系、实际选择及理由。仅有一项适用规则时直接引用，无须另建冲突记录。
- State 在采纳决定时核对当前版本及效力，对已判明的冲突按 PRECEDENCE 核验所选项。违反顺序、依据缺失或过期、冲突未决时拒绝相关决定并退回判断者。较低层可补充不冲突的细节。同级冲突由责任角色厘清范围或按下述流程上报。不得借推断、模板、摘要或历史记录恢复已排除内容。
- Ego 将已核实的现实处境与仍适用的用户决定、获批偏好一并用于本次取舍。避免要求 User 重述。处境变化重新判断适用性，不自动产生新的意愿或授权。
- 无法消解的冲突由执行者报告 Ego，确需 User 判断时按 DecideAuthority 处理。Ego 向下传达适用约束，无需开放无关档案。
- 裁决只在本次范围内有效，保留所依据的规则引用。即使接管指令优先，改变冻结约定仍须经过 RequestChange，对外动作仍要通过 ExecuteAction。

## [workflow] TransferPreference · 长期偏好的归属迁移

Implements: [Role: ROLES.Action.Ego]

> Covers L1: CONTRACTS.PREFERENCE_AUTHORITY.TRANSFER, CONTRACTS.PREFERENCE_AUTHORITY.NO_DUPLICATION, CONTRACTS.PREFERENCE_AUTHORITY.GLOBAL_WRITER, CONTRACTS.PREFERENCE_AUTHORITY.DOMAIN_WRITER, CONTRACTS.REFLECTION.SCOPE, CONTRACTS.PREFERENCE_AUTHORITY.APPROVAL, CONTRACTS.PREFERENCE_AUTHORITY.PENDING, CONTRACTS.CONTINUITY.SUCCESSION

**Rationale**: 一条规则的适用范围可以变化，任一时刻只能有一个有效归属。

**Steps**

1. 更换同一职责的维护身份时先按 PromoteRole 核对现任或最后有效登记、撤权依据（如适用）、档案版本和候任关系，保持原适用范围。其他迁移在新依据表明现有规则的适用范围改变时，Ego 重做去领域判断，记录原归属、目标归属、相关版本、证据和引用范围。仅属单域特化时按 DomainReflection 办理，无须迁移。
2. 领域转全局必须有 User 接管输入支撑全局反省。Bot 反馈或多个领域相似不能代替这一依据。全局转领域时，Ego 也须依据 User 接管输入反省并向目标 Bot 给出明确反馈。无合适维护者时先按 PromoteRole 判断。
3. 原维护者提出撤出，目标维护者提出接收。双方按 PreferenceWrite 提供合格来源。Bot 提交撤出或接收时由 State 按 RunAssignment 核验独立维护绑定，切换时复核其资格及确认依据。涉及多个领域时逐一核实。同一职责交替时，候任者仅核对获准的 Ego 反馈与逐条依据，以接收确认为提案，不提前取得写入权。
   - 仅在 PromoteRole 已核实 SUCCESSION 例外时，State 可用 User 接管中的明确撤出决定代替原任本次提交，逐条比对留存档案、来源、版本与范围。不得借此修改偏好、改变适用范围或补造缺失依据。接收侧要求不变。
   - 合并同一条目的撤出与接收，列明新旧归属、范围和版本。经 ReviewOwnership 核对，由 User 按 PreferenceReview 逐条批准迁移。仅批准设岗、撤出或接收均不足以迁移。
4. State 将撤出、接收与引用切换视为一次不可分割的变更。按 PreferenceWrite 核对逐项批准、来源、原版本、目标唯一性、适用范围和否决记录。同一职责交替时逐条批准仅作为整次交替的依据，State 在切换时重核涉及的全部条目及最新否决，集合变化须重新审查。全部通过才同时切换，保留历史版本与变更依据。仅在新适用范围内解析引用，范围外停止使用。
5. 所需依据不全、版本过期或校验失败时不切换，按 PromoteRole 保留原归属及已生效的撤权。User 的否决始终即时有效，不能因迁移失败恢复旧规则。迁移不改变历史决定或扩大授权。
