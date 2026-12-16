# shadcn-docs-nuxt 生产级复杂场景复现实验室

这是一个**生产级 pnpm monorepo 复现仓库**，目标不是制作普通文档站，而是系统复现并量化 `shadcn-docs-nuxt` 在复杂业务环境中的依赖、运行时、构建、平台和部署边界。

仓库所有说明、任务工件和实验记录默认使用中文。

## 为什么建立这个仓库

真实业务项目中已经出现过多类互相叠加的问题：

- `shadcn-docs-nuxt` 作为 Nuxt Layer 带入大量传递依赖；
- Nuxt 3 / Nuxt 4 世代边界没有被所有上游 package metadata 完整表达；
- Nuxt Content 运行时代码对 H3 的依赖可能在 pnpm monorepo 中解析到错误实例；
- 同一 workspace 中存在独立 Nitro 3 API 时，H3 v1 / v2 可能成为需要重点审查的 sibling runtime；
- `nuxt-og-image` / `@nuxt/kit` 等传递依赖可能把 Nuxt 4 世代依赖带进 Nuxt 3 文档站；
- Vite SSR externalization、Nitro externals、`@vercel/nft`、pnpm npm alias 和 workspace symlink 可能产生 build/runtime 不一致；
- Windows 本地、Linux CI、Vercel Linux 的 file tracing 与资源表现不同；
- `nuxt build` 成功并不能证明 standalone `.output` 真实可运行；
- 根 `vercel.json` 和 `.vercel/project.json` 在同 repo 多项目部署时可能产生跨项目配置污染；
- 过宽 `noExternal` / `inline`、`trace:false`、清空 prerender 等 workaround 可能只把故障从一个阶段移动到另一个阶段。

本仓库不预设“所有失败都由 shadcn-docs-nuxt 单独负责”。实验会区分：上游依赖契约、Nuxt/Nitro/H3 代际、pnpm workspace、构建器、Windows 平台、Vercel 配置以及用户 workaround 的责任边界。

## 当前架构

文档站是 Nuxt 4 生产基线。精确版本只认 [`experiments/control.json`](./experiments/control.json)，本文件不抄一份会过期的版本号。Nuxt 3 锁版本实验纲领已归档，见 [`docs/task-artifacts/archive/nuxt3-program/README.md`](./docs/task-artifacts/archive/nuxt3-program/README.md)。

```text
repository root
│
├─ apps/docs
│  ├─ Nuxt 4（版本见 experiments/control.json）
│  ├─ shadcn-docs-nuxt
│  ├─ @ztl-uwu/nuxt-content
│  ├─ H3 v1（文档站服务端仍是这一代；补丁号见控制组文件）
│  ├─ SSR 渲染 workspace UI
│  └─ Content cache/search
│
├─ apps/api
│  ├─ 独立 Nitro 3 beta
│  ├─ 不依赖 Nuxt
│  ├─ 不依赖 shadcn-docs-nuxt
│  └─ 与 docs 共享纯 TS core
│
├─ packages/ui
│  ├─ Vue
│  ├─ Element Plus
│  ├─ VueUse
│  ├─ SCSS 构建能力（sass + tokens.scss，vite lib 产出 dist/repro-ui.css）
│  └─ workspace production package
│
├─ packages/shared-core
│  └─ 不依赖 Nuxt/Nitro/H3/Vue 的纯 TypeScript 包
│
├─ probes
│  ├─ 实际依赖树
│  ├─ H3 解析路径
│  ├─ Content HTTP
│  └─ standalone artifact HTTP smoke
│
├─ apps/docs/wrangler.jsonc
│  └─ Cloudflare Workers Builds（跟 main；不是 GitHub Actions）
│
└─ docs/task-artifacts
   └─ 完整故障目录、实验矩阵、PR 路线、门禁、证据规范
```

## 部署（全部 git 提交触发）

正式部署链只接受 GitHub push 触发，不允许本地直接上传工件。

### Cloudflare Workers（docs + api 双 Worker，Workers Builds 机制）

部署机制：**Cloudflare Workers Builds 识别 GitHub 仓库更新**（非 GitHub Actions）。Worker 配置随仓库走：

- docs：`apps/docs/wrangler.jsonc`（worker `shadcn-docs-nuxt-production-repro-docs`，入口 `.output/server/index.mjs` + ASSETS 资产绑定 + 自定义域名 route `shadcn-docs-nuxt-production-repro-docs.cf.ruan-cat.com`）
- api：`apps/api/nitro.config.ts` 的 `cloudflare.wrangler` 配置（worker `shadcn-docs-nuxt-production-repro-api`，nitro 3 生成 `.output/server/wrangler.json`，含自定义域名 route `…-api.cf.ruan-cat.com`）

历史记录：2026-09-30 曾以 GitHub Actions + wrangler-action 完成一版部署（F47 远端 workerd 证据产生于此），后按方向修正整体回退，GHA 工作流与运行记录已删除； Workers Builds 连接在 Dashboard 完成。已知边界：**F47** Content API 200 + 404 shell 假阳性在 workerd 本地/远端与 Vercel 三处一致复现（node-server control 正常），详见 [`evidence/2026-09-29-scss-ui-cloudflare-worker-baseline.md`](./evidence/2026-09-29-scss-ui-cloudflare-worker-baseline.md)。

### Vercel（docs + api 双 Project，已验收）

`use-vercel-deploy-in-monorepo` 技能指导完成，Git Integration 主链（团队 `ruancat-projects`）：

| Project                                | Root Directory | Framework | 部署                             |
| -------------------------------------- | -------------- | --------- | -------------------------------- |
| shadcn-docs-nuxt-production-repro-docs | apps/docs      | nuxtjs    | 生产 READY（SHA `e710f86`，3m）  |
| shadcn-docs-nuxt-production-repro-api  | apps/api       | nitro     | 生产 READY（SHA `e710f86`，50s） |

Install 均为 `pnpm install --frozen-lockfile`（仓库根执行），Build 均为 `turbo run build --filter=@repro/<pkg>...`（Turbo DAG 表达 workspace 依赖闭包），Output 均为 `.vercel/output`，Node 22.x。E2E：`Cloning github` 日志 + SHA 精确匹配 + 冒烟——api `/v1/health` 返回健康 JSON；docs 页面/SCSS/UI 全部存活，**Content API 200 + 404 shell 假阳性（F47 双平台复现，见下）**。完整证据：[`evidence/2026-09-30-vercel-deploy-e2e.md`](./evidence/2026-09-30-vercel-deploy-e2e.md)。部署 URL 受团队 SSO 保护；公网访问需接入自定义域名（用户决策）。

## 控制组

现行精确版本只认 [`experiments/control.json`](./experiments/control.json)，并与 `apps/docs/package.json`、根 `package.json` 的 `pnpm.overrides` 对齐。它是 Nuxt 4 生产基线的当前快照，用来防止清单悄悄漂移。它不是「必须锁回 Nuxt 3」的设计。新的版本变动从这份快照起新开实验。

## 初始化冻结控制组（已退役）

正式 control 使用 committed `pnpm-lock.yaml`，普通 CI 全部执行：

```bash
pnpm install --frozen-lockfile
```

控制依赖树 SHA256：

```text
1373193329c18cd55e6c6d81da08683ec39ce6c34bd8da1db96730b55be752a8
```

GitHub Actions run `33171057923` 已验证：

- Ubuntu 静态契约 / dependency tree / H3 resolution：✅
- Ubuntu fresh production build：✅
- Docs standalone `/`：HTTP 200
- Content cache：HTTP 200
- Content search：HTTP 200
- 独立 Nitro 3 API `/v1/health`：HTTP 200
- Windows frozen install / Nuxt prepare / dependency probes：✅
- Windows Nitro 3 build + artifact HTTP：✅

Linux docs build 基线：

```text
5005 client modules
3581 SSR modules
18.6 MB Nitro output
```

上面的 SHA256、run `33171057923` 和模块计数只属于 2026-08-28 的 Nuxt 3 初始化快照，不再是现行契约。完整证据见 [`evidence/2026-08-28-init-control-baseline.md`](./evidence/2026-08-28-init-control-baseline.md)。

## 故障目录

故障目录登记了 F01 起的历史故障。Nuxt 3 时期的待办实验已归档，不再从下面的清单挑未做项。目录覆盖：

1. Layer 传递依赖复杂度；
2. theme / Content minor 漂移；
3. Nuxt 3 / Nuxt 4 世代；
4. H3 幽灵 runtime import；
5. 独立 Nitro 3 sibling runtime；
6. `nuxt-og-image` / `@nuxt/kit` 跨代；
7. pnpm fresh resolve / hoist / workspace topology；
8. Element Plus / VueUse SSR；
9. source alias 与 server graph 放大；
10. Vite `noExternal` / Nitro `inline`；
11. Popper npm alias / standalone 缺包；
12. Nitro `traceAlias`、hoisted linker、targeted public hoist；
13. NFT tracing 与 Windows 长尾；
14. V8 heap OOM；
15. Windows-only `trace:false` 的生产副作用；
16. Content prerender workaround 破坏索引；
17. ESM/CJS hydration；
18. `entities` / `@vueuse/core` / `@intlify` 多版本；
19. `.nuxt` generated state；
20. Turbo/cache 对 fresh evidence 的遮蔽；
21. Windows orphan process / native addon EPERM；
22. Vercel 多项目配置污染；
23. `.vercel/output` 搬运与 symlink；
24. 构建顺序和并发；
25. workaround 把错误从一个 gate 移到另一个 gate；
26. Nuxt 4 整体迁移必须按兼容矩阵处理。

完整说明：[`docs/task-artifacts/failure-catalog.md`](./docs/task-artifacts/failure-catalog.md)。

## 任务工件

- [Nuxt 3 实验纲领归档](./docs/task-artifacts/archive/nuxt3-program/README.md) ← 旧路线不再执行
- [任务总入口](./docs/task-artifacts/README.md)
- [AI 会话交接入口（HANDOFF）](./docs/task-artifacts/HANDOFF.md) ← 新会话起点：memorix 取回命令 + 推进状态 + 遗留清单
- [架构与边界](./docs/task-artifacts/architecture.md)
- [完整故障目录](./docs/task-artifacts/failure-catalog.md)
- [F01-F46 当前状态矩阵](./docs/task-artifacts/status-matrix.md)
- [实验矩阵](./docs/task-artifacts/experiment-matrix.md)
- [PR 路线图](./docs/task-artifacts/pr-roadmap.md)
- [验收门禁](./docs/task-artifacts/acceptance-gates.md)
- [证据与结论规范](./docs/task-artifacts/evidence-policy.md)
- [真实项目事故映射](./docs/task-artifacts/real-world-incidents.md)
- [CI 策略](./docs/task-artifacts/ci-strategy.md)
- [初始化进度](./docs/task-artifacts/progress.md)
- [历史文档存档](./docs/history/README.md)（源目录 4 份迁移副本：Lucide 排除调研 + 复用计划 + Vercel spec/plan）

## 本地运行

要求：

```text
Node 24.24.0 或更高版本
pnpm 10.33.0
```

安装 control：

```bash
pnpm install --frozen-lockfile
```

构建 workspace 包：

```bash
pnpm build:packages
```

启动 docs：

```bash
pnpm dev:docs
```

启动独立 Nitro 3 API：

```bash
pnpm dev:api
```

输出依赖证据：

```bash
pnpm probe:deps
pnpm probe:h3
```

强制串行 fresh production build：

```bash
pnpm build:fresh
```

## 验收不是“build 成功”

本仓要求分层判断：

```text
frozen install
-> dependency resolution
-> nuxt prepare
-> Content cache/search
-> docs production build
-> docs artifact startup
-> docs real HTTP
-> Nitro API build
-> Nitro API artifact HTTP
-> Windows/Linux cross-check
```

因此，单独看到 `nuxt build` exit 0 不足以宣布修复成立。

## GitHub Actions

### 基线 CI

普通 PR 自动运行：

- Ubuntu 静态契约与依赖/H3 探针；
- Ubuntu 完整生产构建 + docs/API artifact HTTP smoke；
- Windows install、workspace build、Nuxt prepare、H3 解析和独立 Nitro API runtime。

### Windows 全量压力实验

手动 workflow 支持设置 old-space MiB，专门测 Windows Nuxt/NFT/内存边界。

### Fresh dependency resolution

手动 workflow 删除 lockfile 后重新解析，保存新的 lockfile、依赖树和 H3 路径作为 artifact。它是唯一允许 `--no-frozen-lockfile` 的依赖漂移实验。

## PR 实验政策

`main` 负责稳定 control。故障复现通过独立实验 PR 完成：

```text
control SHA
-> 一个关键变量
-> CI / artifact evidence
-> 结论
-> 关闭且不合并，或进入候选修复
```

失败 PR 是实验资产，不需要为了“看起来绿色”而偷偷加入多个 workaround。
