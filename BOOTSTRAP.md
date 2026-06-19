# 铺地基 Checklist — 启动一个新 App 项目(Web / Mobile)

> 这是 README「怎么用」第 1 步的**可勾选展开版**。一次性、纯人工执行,**不属于任何 role**
> ——role 们假设地基已经铺好。做完这份,就能 `/role-app-product-designer 01-<slug>` 跑通第一条链。
>
> 建议:把这份复制进应用项目 `harness/` 里边勾边做,做完留档。

## 阶段 0 · 建工程
- [ ] 在 `G:/Claude/projects/<app>/` 初始化项目(或确认仓库已就位)
- [ ] 建源码骨架(对齐你的栈):`src/` 或 `app/`、`server/` 或 `api/`、`migrations/`、`shared/`(如有)
- [ ] `git init`(所有 artifact 都要纳入版本控制,每步决策留痕可回溯)

## 阶段 1 · 装 harness 骨架(从本规范仓库 `templates/` 复制)
- [ ] `templates/project-context.md` → `<app>/harness/project-context.md`
- [ ] `templates/HANDOFF.md` → `<app>/harness/templates/HANDOFF.md`
      ⚠️ 注意路径:落到**项目内**的 `harness/templates/`(不是 `harness/` 顶层)。
      「手动建新 feature」时从这里 seed 每个功能的 HANDOFF.md。
- [ ] `templates/artifact-frontmatter.md` → `<app>/harness/templates/artifact-frontmatter.md`(各 role 写 artifact 时的字段参考)
- [ ] `BACKLOG.md` / `DESIGN-SYSTEM.md` **不用手建** —— 分别由 Product Manager / UI Spec 首次运行时产出到 `harness/` 顶层

## 阶段 2 · 填实 `harness/project-context.md`(最关键 · 空着则全员失准)
逐节填,**去掉所有占位符**:
- [ ] §0 产品一句话 + 2–4 条产品支柱 + MVP 完成定义
- [ ] §1 平台 + 前端/后端栈与版本(**写准**!Release Engineer 按这个给部署步骤)/ 数据库 / 鉴权 / 托管 / 测试命令
- [ ] §2 目录约定(对齐你阶段 0 实际建的结构)
- [ ] §3 代码约定(命名 / 前后端边界 / 状态管理 / 注释取舍)
- [ ] §4 禁止事项(hard NOs,尤其密钥不硬编码、破坏性迁移须确认)
- [ ] §5 验证一次改动是否 OK 的标准流程(typecheck / lint / test / 手动,按顺序全绿)
- [ ] §6 环境与部署(dev/staging/prod、密钥存放、迁移如何跑、目标浏览器/设备)
- [ ] §7 当前已知的坑 / 临时约束

## 阶段 3 · 起第一个 feature
- [ ] 选一个**最小、可独立验证**的功能起手(如 `01-user-auth`),slug 用 `<两位序号>-<kebab>`
- [ ] 手动建 `harness/features/01-<slug>/`,复制 `harness/templates/HANDOFF.md` 进去,再 `/role-app-product-designer 01-<slug>`

## 阶段 4 · 跑通第一条链(验证脚手架真的通)
按顺序**换 session、换 `/role`**,每步读上游 artifact、产出自己的:
- [ ] Product Designer → `FEATURE-SPEC.md`
- [ ] (进陌生/既有代码时)Explorer → `CONTEXT-FINDINGS.md`
- [ ] Planner → `PLAN.md`
- [ ] Implementer → `CHANGES.md`(含 **Interface Contract**)+ 真实代码进 `src/`、`server/` 等
- [ ] Reviewer → `REVIEW.md`
- [ ] (有界面时)UI Spec → `UI-SPEC.md` →(Implementer 照着实现)→ `UI-ACCEPTANCE.md`(你截图回报)
- [ ] Release Engineer → `DEPLOY-STEPS.md` →(你照着部署并回报)
- [ ] QA → `QA-PLAN.md` →(你照着测试并回报)→ `QA-RESULTS.md`
- [ ] 每步结束确认对应 role 已更新 `HANDOFF.md`(是各 role「done」的一部分)
- [ ] 第一条链顺了,再把 **Product Manager** 拉起来常驻管范围(scope creep 比代码烂更致命)

## 完成判据(地基算铺好了)
- [ ] `harness/project-context.md` 已无任何占位符
- [ ] `harness/templates/HANDOFF.md` 就位
- [ ] 至少一个 `harness/features/01-<slug>/` 跑完一条完整链,`HANDOFF.md` 状态一眼可读
