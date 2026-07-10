# App Dev Role Harness — Web / Mobile App Development

一套用于"每个 Claude session 扮演一个固定 role"的协作规范,面向**一般应用开发**
(Web app、mobile app 等,非游戏)。是 [`Claude_Roles`](../Claude_Roles)(独游版)的姊妹规范,
结构同构,术语换成应用领域。

## 核心思想

每个 role 都在**独立 session** 里运行,session 之间不共享对话上下文,所以
role 之间不是靠对话协作,而是靠**产物(artifact)**协作。

两类 role 性质不同,务必分清:
- **能自己交付的 role**(coding 四件套):写出代码 = 干完活。
- **规格 + 指导 + 验收型 role**(UI Spec、Release Engineer、QA):Claude 自己看不到
  渲染出的界面、进不了云控制台点部署、也无法在真机上点过一遍流程,所以它们产出的是
  **规格 / 可执行步骤 / 验收判据**,需要你执行后**把结果(截图 / 命令输出 / 录屏)回报**,
  role 再判定对错。这一层"回报闭环"是它们能用的前提。

## 完整管线

```
Product Manager (常驻,管范围) ── BACKLOG.md ──────────────────────────────┐
                                                                          │ 决定做什么/先做什么
Product Designer ── FEATURE-SPEC.md ──┐                                    │
                                      v                                    │
project-context.md (常驻,人人读)      Planner ── PLAN.md ── Implementer ── CHANGES.md(含 Interface Contract) + 代码
        │                               ^                                   │
   Explorer ── CONTEXT-FINDINGS.md ─────┘                                   v
        (进入陌生代码时)                                              Reviewer ── REVIEW.md
                                                                            │
UI Spec ── DESIGN-SYSTEM.md / UI-SPEC.md ── (Implementer 实现) ── UI-ACCEPTANCE.md │
        │                                                                   │
        └──────────────┬─────────────────────────────────────────────────┘
                       v
        Release Engineer ── DEPLOY-STEPS.md ── (你照着部署并回报)
                       │
                       v
        QA ── QA-PLAN.md ── (你照着测试并回报) ── QA-RESULTS.md
```

关键接缝:**Implementer 的 CHANGES.md 里有一节 Interface Contract**(暴露了哪些 API
端点、请求/响应形状与状态码、数据库 schema 变更与迁移顺序、env 变量与密钥、新依赖、
feature flag、发出的事件、运行时要求)。前端、Release Engineer、QA 都消费这份契约:
UI Spec 据它对界面状态(含错误态),Release Engineer 据它配 env/密钥/迁移,QA 据它测
真实接口(含错误码)。没有这节,下游只能猜。

每个 role 只对自己的产物负责,但**永远允许、且应当上报**越界发现的问题(escalation),
而不是闭眼把上游的错误执行完。

## 怎么用

1. **铺地基**:把 `templates/project-context.md` 复制到应用项目的
   `harness/project-context.md` 并填实(栈版本、目录约定、环境、禁忌)。这是所有 role
   的共享内存,空着则全员失准。**完整可勾选步骤见 [`BOOTSTRAP.md`](BOOTSTRAP.md)**。
2. **开功能**:在 `harness/features/` 下为该功能建目录 `<NN-slug>`(如 `01-user-auth`),
   从 `templates/HANDOFF.md` 复制一份 `HANDOFF.md` 进去。
3. **激活 role**:开新 session,用 `/role-<name> <NN-slug>` 命令(见下文)。
   role 会读 `harness/project-context.md` + 该功能目录里它需要的上游 artifact,产出自己的
   artifact,并更新 `HANDOFF.md`。
4. **接力**:把功能目录带到下一个 role 的 session(同一仓库里就是换个 /role 命令)。
   规格型 role(UI Spec / Release Engineer / QA)还要你把执行结果回报给它验收。

## Artifact 命名约定(session 之间真正的"共享状态")

| 文件 | 产出者 | 位置 | 说明 |
|------|--------|------|------|
| `project-context.md`   | 你(人工维护)     | `harness/`(常驻) | 栈、约定、环境、禁忌 |
| `BACKLOG.md`           | Product Manager   | `harness/`(常驻) | 范围与优先级 |
| `DESIGN-SYSTEM.md`     | UI Spec           | `harness/`(常驻) | 设计系统(tokens/组件/断点/a11y) |
| `FEATURE-SPEC.md`      | Product Designer  | `features/<slug>/` | 这个功能要解决什么、流程、验收标准 |
| `CONTEXT-FINDINGS.md`  | Explorer          | `features/<slug>/` | 现状勘探(进陌生代码时) |
| `PLAN.md`              | Planner           | `features/<slug>/` | 已批准的实施计划 |
| `CHANGES.md`           | Implementer       | `features/<slug>/` | 改动摘要 + **Interface Contract**(代码进 src/、server/) |
| `REVIEW.md`            | Reviewer          | `features/<slug>/` | 审查结论与必改项 |
| `UI-SPEC.md`           | UI Spec           | `features/<slug>/` | 单功能各屏的组件/状态/布局规格 |
| `UI-ACCEPTANCE.md`     | UI Spec           | `features/<slug>/` | 据你截图对渲染结果的验收结论 |
| `DEPLOY-STEPS.md`      | Release Engineer  | `features/<slug>/` | 可执行的部署清单 + 回滚 |
| `QA-PLAN.md`           | QA                | `features/<slug>/` | 跨浏览器/真机/E2E 测试用例 |
| `QA-RESULTS.md`        | QA                | `features/<slug>/` | 据你回报的 pass/fail 与缺陷 |
| `HANDOFF.md`           | 每个 role 接力更新 | `features/<slug>/` | 该功能的管线状态 + 下一步 |

（`features/<slug>/` 是 `harness/features/<NN-slug>/` 的简写。）

所有 artifact 都在应用项目的 `harness/` 下并纳入版本控制——每一步决策留痕,出问题能回溯。

## 每个应用项目的 harness/ 布局

artifact 不放本规范仓库,而是放在**每个应用项目自己**的 `harness/` 文件夹(纳入版本控制):

```
<app-project>/
  src/  server/  shared/  migrations/ ...   # 应用本体(Implementer 改的真实代码在这)
  harness/
    project-context.md             # 常驻·共享内存
    BACKLOG.md                     # 常驻·Product Manager
    DESIGN-SYSTEM.md               # 常驻·UI Spec
    features/
      01-user-auth/                # 每个功能一目录:<NN>-<kebab-slug>
        HANDOFF.md                 # 管线状态 + 交接索引
        FEATURE-SPEC.md  PLAN.md  CHANGES.md  REVIEW.md
        UI-SPEC.md  UI-ACCEPTANCE.md  DEPLOY-STEPS.md  QA-PLAN.md  QA-RESULTS.md
      02-board-crud/ ...
```

- 常驻文件跨功能共享,放 `harness/` 顶层。
- 每功能的 artifact 收进 `harness/features/<NN-slug>/`,多个功能并行互不覆盖。
- 真实代码仍进应用的 `src/`、`server/` 等;CHANGES.md 只是描述 + Interface Contract。

## 交接范式(handoff):两层

因为 session 之间不共享上下文,交接全靠文件。两个机制保证下一个 session 能冷启动接手:

1. **每个 artifact 顶部统一 frontmatter** —— 标明 `artifact / feature / role / status /
   updated / inputs / next`,一眼看清来历、状态、下一棒交给谁。完整字段见
   `templates/artifact-frontmatter.md`。
2. **每个功能一份 `HANDOFF.md`** —— 管线状态表 +"下一步"+ 决策记录 + 未决 flags。
   人类只看它就知道功能走到哪、该开哪个 role。**每个 role 干完活必须更新它**(已写进
   各 role 的 workflow,是 done 的一部分)。模版见 `templates/HANDOFF.md`。

## 功能进度记号 + 验收回环(写死,每功能严格照走)

全 harness 用**同一套三态记号** `[ ]` 未开始 · `[~]` 进行中 · `[x]` 完成或确认不需要——
PLAN 步骤、REVIEW must-fix、UI-ACCEPTANCE 修复项、DEPLOY-STEPS 步骤、QA-RESULTS 缺陷、
HANDOFF 管线状态表的每个阶段都用它,一眼可读、可冷启动接手。

会来回跑的环有**四处**,结构相同:出规格/产物 → 对方执行 → 验收 → 不过则「带记号的待办 + 退回」
→ 复验 → 闭合。**通用闭合原则:验收方那一行 `[x]` 当且仅当没有 open 待办**(待办用三态记号,
执行方逐条翻 `[x]`,复验只核待办是否真消 + 有无新问题;环可多轮)。四处分别是:

1. **实现 ↔ 审查**:Reviewer REQUEST CHANGES → 审查 `[~]`、实现退回 `[~]`,must-fix 当返工单;
   Implementer 只改 must-fix(不重跑全 PLAN)→ 实现 `[x]` → Reviewer 复审。APPROVE 才 审查 `[x]`。
2. **UI 验收 ↔ 人**(有界面才走):UI Spec 出 UI-SPEC → Implementer 实现 → 你截图/录屏回报 →
   UI Spec 对 UI-ACCEPTANCE 逐屏判(每条 fail 带记号)。全过才 UI 规格 `[x]`;有失败你按修订重做再回报复验。
3. **部署 ↔ 人**:Release Engineer 的 DEPLOY-STEPS 步骤带记号,你照做并回报命令输出/面板。某步失败:
   环境侧就改步骤重做;若是代码/计划缺口(Interface Contract 漏项)则 flag back Implementer/Planner
   (退回实现/计划),别在部署侧糊。全 Verify 通过才 部署 `[x]`。
4. **测试 QA ↔ 人**:QA 出 QA-PLAN → 你照着测并回报 → QA 对 QA-RESULTS 逐例判(缺陷带记号)。
   FAIL/有阻塞缺陷 → 测试 `[~]`、实现退回 `[~]`,Implementer 修后你重测;verdict 非 FAIL 且阻塞缺陷
   全消才 测试 `[x]`。

**功能完成判据:** 所有需要的阶段都 `[x]`,且审查 verdict 非 REQUEST CHANGES、(若走)UI 验收全过、
(若走)部署已 Verify、(若走)QA verdict 非 FAIL → 完成最后一个必需阶段的 role 把 frontmatter
`status` 翻 `done`,交 Product Manager 归档 + 记 Shipped。**哪些阶段不需要由 Planner 在 PLAN 阶段
一次裁定**(把跳过的可选阶段——勘探/UI 规格/部署/测试——直接标 `[x] 不需要`),免得 `[ ]` 永远卡住完成。

## 用 /role-* 命令激活(slug 参数规范)

每个 role 对应一个全局 slash 命令(装在 `~/.claude/`,所有项目可用)。本规范统一用
`role-app-` 前缀,与独游版 `Claude_Roles` 的 `role-` 命令隔离(避免 explorer / planner /
implementer / reviewer 这四个同名 role 命令互相覆盖):

```
/role-app-product-manager  /role-app-product-designer
/role-app-explorer  /role-app-planner  /role-app-implementer  /role-app-reviewer
/role-app-ui-spec  /role-app-release-engineer  /role-app-qa
```

**参数 = 功能 slug**,即 `harness/features/` 下的目录名:

```
/role-app-planner 01-user-auth                       # Planner 在 01-user-auth 目录里读写
/role-app-implementer 01-user-auth 先跑一遍测试再开始    # slug 后面可继续跟自由指令
```

规则:
- **每功能 role**(Product Designer / Explorer / Planner / Implementer / Reviewer /
  UI Spec 出 UI-SPEC 时 / Release Engineer / QA)应带 slug 指明工作目录。
- **常驻 role**(Product Manager、UI Spec 维护 DESIGN-SYSTEM 时)可不带 slug,只动
  `harness/` 顶层文件。
- 不带 slug 且 `features/` 下恰好只有一个 `status: in-progress` 的功能时,role 自动选它;
  有多个或没有则停下来问你(防止写错目录)。
- slug 命名建议 `<两位序号>-<kebab>`,如 `01-user-auth`、`02-board-crud`,兼顾排序与可读。

## 换棒:一 session 一 role,`/clear` 再激活下一个

**一个 session 只扮演一个 role**,换棒不靠在同一对话里切角色(两份契约会打架、
Reviewer 的 fresh eyes 会失效、上下文会爆),而是**清空上下文当新 session 用**:

```
/clear                          # 同一个终端里清空上下文 = 干净的新 session(不用关窗口重开)
/role-app-reviewer 01-user-auth # 紧接着激活下一棒;它自己去读该读的上游 artifact
```

- **为什么零成本**:所有进度都在 artifact 里(HANDOFF、REVIEW/UI-ACCEPTANCE/DEPLOY-STEPS/
  QA-RESULTS 的 `[ ]/[~]/[x]` 记号、各产物),`/clear` 清掉的只是会被新 role 从文件重新读回来的
  东西——这正是"靠 artifact 不靠对话记忆"的回报。
- **用 `/clear`,别用 `/compact`**:compact 会残留上一个角色的上下文,正好犯"契约打架 /
  fresh eyes 失效"的毛病;clear 才是干净切。
- **回上游验收也照此办**:复审 / re-accept / 重测就是"该上游 role 的又一次 session"——`/clear` →
  `/role-app-reviewer <slug>`,新 role 读带 `[x]` 的产物即识别为复验,从断点接判。
- **同一 role 续做**同理:`/clear` → 再开同名 role,靠 `[~]/[x]` 记号冷启动。
- **两条命令不能合并成一次提交**(slash 命令只在消息开头生效),但 `/clear` 是即时的,连敲
  `/clear`↵ 再 `/role-app-*`↵ 基本就是一个连贯动作,没有可感知停顿。

为减少记忆负担,**每个 role 干完都会在末尾打印一条明确的接棒命令**,形如:
`已完成 — 下一步:/role-app-xxx 02-xxx(切换前先 /clear)`。照着复制即可,不用自己回忆该开谁。

**开场先握手,确认再干活**:用 `/role-app-xxx <slug>` 激活后,role **不会**直接闷头产出/改
artifact,而是先用中文 1-3 行汇报"这是哪个功能、本 session 准备干什么",再问一句「有什么要先补充
或调整的吗?」,**等你确认后才开始**。这样你激活时想先交代两句,不必等它跑完一轮才插得上话。
握手只在 session 开头一次(不是每步都打断);纯查状态的提问会直接回答。

## 建议的起手顺序(别一上来全铺开)

solo dev 的瓶颈是你切换 role 的精力,不是 role 数量。先把**一个**功能完整跑通一遍:

```
Product Designer → Planner → Implementer → Reviewer → UI Spec → Release Engineer → QA
```

进陌生代码再加 Explorer;确认这条链顺了,再把 **Product Manager** 拉起来常驻管范围
(应用死于 scope creep 远多于死于代码烂)。之后按实际痛点扩 Debugger / Performance /
Data 等。

## 与架构规范(arch-guard)的关系

数据模型与模块边界这类**项目级架构事实**可由 `/arch-guard` skill 维护成 `harness/ARCHITECTURE.md`
(对应用而言:数据模型 = §2)。Planner / Product Designer 已接好预防回路——若一个功能要
破坏架构不变量或越过模块边界,它们会 STOP 并转 `/arch-guard`,而不是把计划悄悄掰弯。
(注:独游版的 `/num-smith` 数值策划 skill 是游戏专用,本规范不引用。)

## 文件清单

- `README.md` ........................ 本文件
- `BOOTSTRAP.md` .................... 启动新应用项目的「铺地基」可勾选 checklist(README 第 1 步的展开版)
- `role-template.md` ................ 通用 role 模版(造新 role 时复制)
- `templates/` ..................... 复制进应用项目的骨架
  - `project-context.md` ........... 共享上下文模版(填好放 `harness/`)
  - `HANDOFF.md` ................... 每功能交接文件模版
  - `artifact-frontmatter.md` ...... artifact frontmatter 字段说明
- `roles/direction/` ............... 决定做什么 / 什么体验
  - `product-manager.md`
  - `product-designer.md`
- `roles/engineering/` ............. coding 四件套(自交付型)
  - `explorer.md`
  - `planner.md`
  - `implementer.md` ............... 含 Interface Contract
  - `reviewer.md`
- `roles/production/` .............. 规格 + 验收型(需回报闭环)
  - `ui-spec.md` ................... 设计系统 + 界面规格 + 视觉验收
  - `release-engineer.md` .......... 部署/DevOps 清单 + 回滚
  - `qa.md` ........................ 跨浏览器/真机/E2E 测试

## 还可以加的 role(按需,目前未生成)

- **Debugger** — 假设驱动、先取证据再改,与 Implementer 思维不同。
- **Performance** — 把"卡/慢"翻成可测指标(LCP、bundle size、query 时间)与可调项。
- **Data / Analytics** — 埋点、指标口径、看板;数据驱动产品时需要。
- **Security** — 量大时从 Reviewer 的安全轴里独立出来,做威胁建模与渗透清单。
