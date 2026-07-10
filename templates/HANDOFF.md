---
feature: NN-slug                 # e.g. 01-user-auth
status: in-progress              # backlog | in-progress | done | parked
updated: YYYY-MM-DD
---
# HANDOFF — <Feature 名>

> 每个功能一份,放在 `harness/features/<NN-slug>/HANDOFF.md`。
> 它是这个功能的"单一事实来源":人类只看它就知道走到哪、下一步开哪个 role session。
> 每个 role 干完活必须更新自己那一行的状态 + "下一步"。

## 管线状态
| 阶段 | Role | Artifact | 状态 |
|------|------|----------|------|
| 设计 | Product Designer | FEATURE-SPEC.md | [ ] |
| 勘探 | Explorer | CONTEXT-FINDINGS.md | [ ](进陌生代码才需要) |
| 计划 | Planner | PLAN.md | [ ] |
| 实现 | Implementer | CHANGES.md | [ ] |
| 审查 | Reviewer | REVIEW.md | [ ] |
| UI 规格 | UI Spec | UI-SPEC.md / UI-ACCEPTANCE.md | [ ](有界面才需要) |
| 部署 | Release Engineer | DEPLOY-STEPS.md | [ ] |
| 测试 | QA | QA-PLAN.md / QA-RESULTS.md | [ ] |

> 状态记号(写死,三态):
> `[ ]` 未开始 · `[~]` 进行中(含产出 draft、含被打回返工/重测中) · `[x]` 完成或确认不需要(此阶段已了结)。
> role 怎么标自己这行:还没动 = `[ ]`;正在产出 / draft / 被打回返工中 = `[~]`;
> 产物已被验收方接受、或 Planner 裁定本功能不需要此阶段 = `[x]`。
> (artifact frontmatter 里的 `status: draft|accepted|...` 是另一回事,别和这里的三态混用。)

## 验收回环(四处人机/角色来回 · 写死,严格照走)
> 每处都是同一台状态机:产出方给规格/产物 → 执行/验收方核 → 不过就"标记 todo 再打回" → 重核 → 关闭。
> 通用关闭原则:验收方那一行只有在"无未决 `[ ]`/`[~]` todo"时才 `[x]`。
>
> 1. **实现 ↔ 审查**:Implementer 出 CHANGES → Reviewer 出 REVIEW(must-fix 是 `[ ]` 复选框)。
>    verdict 非 REQUEST CHANGES 且 must-fix 全 `[x]` → 审查 `[x]`;REQUEST CHANGES → 审查 `[~]`、
>    实现退回 `[~]`,Implementer 按 must-fix 返工再交回复审。
> 2. **UI 验收**(有界面才走):UI Spec 出 UI-SPEC → Implementer 实现 → 你截图/录屏回报 →
>    UI Spec 对 UI-ACCEPTANCE 逐屏判(失败项是 `[ ]` 复选框)。全过 → UI 规格 `[x]`;
>    有失败 → UI 规格 `[~]`,你按修订重做再回报重验。
> 3. **部署 ↔ 人**:Release Engineer 出 DEPLOY-STEPS(每组带 Verify、末尾 Smoke/Rollback)→
>    你照着部署并回报命令输出/面板。全 Verify 通过 → 部署 `[x]`;某步失败 → 部署 `[~]`:
>    环境侧步骤错就改步骤、你再做;若暴露代码/计划缺口(Interface Contract 漏项)则 flag back
>    Implementer/Planner(退回实现/计划),别在部署侧糊。
> 4. **测试 QA ↔ 人**:QA 出 QA-PLAN → 你照着测并回报 → QA 出 QA-RESULTS 逐例判(缺陷是 `[ ]` 复选框)。
>    verdict 非 FAIL 且阻塞缺陷全 `[x]` → 测试 `[x]`;FAIL/有阻塞缺陷 → 测试 `[~]`、实现退回 `[~]`,
>    Implementer 修后你重测,QA 重判。

## 功能完成判据(写死)
> 所有**需要的**阶段都 `[x]`,且:审查 verdict 非 REQUEST CHANGES;(若走 UI)UI 验收全过;
> (若走部署)部署已 Verify;(若走测试)QA verdict 非 FAIL。
> 哪些阶段不需要:**Planner 在 PLAN 阶段一次裁定**——把本功能不走的可选阶段(勘探/UI 规格/
> 部署/测试)直接标 `[x]` 并在行内注「不需要」,使判据可达(别留 `[ ]` 卡住完成)。
> 满足时:完成最后一个必需阶段的那个 role 把 frontmatter `status` 翻 `done`,
> 「下一步」写「功能完成 → Product Manager 归档 + 记 Shipped」。归档动作由 Product Manager 做。

## 下一步
> 与各 role 收尾时打印的「交棒行」同款写法,人类照抄即可换棒。
> 格式:`/role-app-<next> <slug>(切换前先 /clear),喂 <artifact>`。
<例:`/role-app-planner NN-slug(切换前先 /clear),喂 FEATURE-SPEC.md`>

## 决策记录
- YYYY-MM-DD <关键决策 + 来源 artifact>

## 未决 flags
- <从各 artifact 的 "Flags / Open questions" 汇总的阻塞项;清空了就写"无">
