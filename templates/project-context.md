# Project Context (shared by all roles)

> 这是所有 role 的"共享内存"。每个 session 都应先读这一份。
> 保持它简短、事实化、可信——它一错,所有 role 跟着错。
>
> 用法:把本模版复制到应用项目的 `harness/project-context.md` 并填实所有占位符。

## 0. 产品一句话 + 目标
- 这是个什么应用,给谁用,解决什么问题:[e.g. 给小团队的轻量任务看板,主打"零配置开箱即用"]
- 产品支柱(2-4 条,所有 feature 都要服务它们):
  - [e.g. 首屏可用,无需注册即可试用]
  - [e.g. 移动端与桌面端体验一致]
- MVP 的完成定义(给 Product Manager 用):[e.g. 注册/登录 + 看板 CRUD + 实时同步,可上线的最小版本]

## 1. 平台与技术栈
- 平台:[Web / iOS / Android / 三者]  ← UI Spec、QA 按这个定断点与设备矩阵
- 前端:[e.g. React 18 + TypeScript + Vite / React Native / SwiftUI]
- 后端:[e.g. Node 20 + Fastify / Django / Go]  ← 务必写准版本
- 数据库:[e.g. Postgres 15;迁移工具 ...]
- 鉴权:[e.g. JWT / session cookie / OAuth provider]
- 托管/部署:[e.g. Vercel + Fly.io;CI 用 GitHub Actions]  ← Release Engineer 按这个给步骤
- 测试:[e.g. Vitest + Playwright;命令 ...]
- 其它工具:[lint / format / typecheck 命令]

## 2. 目录约定
```
<app-project>/            [仓库根]
  src/ 或 app/             [前端代码]
  server/ 或 api/          [后端代码]
  packages/ 或 shared/     [共享类型/工具,如有]
  migrations/              [数据库迁移]
  harness/                [role 的 artifact,纳入版本控制]
    project-context.md    [本文件]
    BACKLOG.md            [Product Manager]
    DESIGN-SYSTEM.md      [UI Spec]
    features/<NN-slug>/   [每个功能一目录:FEATURE-SPEC / PLAN / CHANGES / ... / HANDOFF.md]
```

## 3. 代码约定
- 命名:[e.g. 文件 kebab-case,组件 PascalCase,变量 camelCase]
- 风格:[e.g. 函数式组件 + hooks;早返回;避免默认导出]
- 前后端边界:[e.g. 共享类型放 shared/;API 经类型化 client 调用]
- 状态管理:[e.g. 服务端状态用 React Query,本地用 useState/context]
- 注释:[e.g. 只在"为什么"不显然时注释]

## 4. 禁止事项(hard NOs)
- [e.g. 不引入新依赖,除非计划明确批准]
- [e.g. 不动 `src/legacy/**`]
- [e.g. 密钥/连接串/URL 不硬编码,一律走 env]
- [e.g. 不做计划外的"顺手重构"或"顺手加功能"]
- [e.g. 破坏性、不可逆的数据库迁移须人工明确确认]

## 5. 验证一次改动是否 OK 的标准流程
按顺序,全绿才算通过:
```
[e.g. typecheck 命令]
[e.g. lint 命令]
[e.g. 单元/集成测试命令]
[e.g. 手动:起 dev server,在浏览器走 X 流程,观察 Y]
```

## 6. 环境与部署
- 环境:[e.g. dev / staging / prod;各自的 URL 与数据库]
- 密钥如何存放:[e.g. 平台 secret store / .env.local(不入库)]
- 迁移如何跑:[e.g. CI 自动 / 手动 `npm run migrate`]
- 目标浏览器/设备(给 UI Spec、QA):[e.g. Chrome/Safari/Edge 最新两版,iOS 16+,Android 12+]

## 7. 当前已知的坑 / 临时约束
- [e.g. 鉴权中间件正在重写,别动 auth/]
- [e.g. 某 env var 还没配,依赖它的功能要先 flag]
