# shadcn-docs-nuxt 生产复现实验仓

## 基线与开工

- 开工前读 [交接](docs/task-artifacts/HANDOFF.md)、[Nuxt 3 归档](docs/task-artifacts/archive/nuxt3-program/README.md)、[验收门](docs/task-artifacts/acceptance-gates.md)和[证据规则](docs/task-artifacts/evidence-policy.md)。现行结论以 `docs/task-artifacts/` 和 `evidence/` 为准，[历史存档](docs/history/README.md)和 Nuxt 3 的故障目录、矩阵、PR 路线图仅供溯源。
- `main` 保持 Nuxt 4 生产 control，精确版本见 [control.json](experiments/control.json)。Nuxt 3 队列已归档，不再启动。新实验从当期 control 开始，核心依赖变更独立实验。
- 禁止向基线加入 blanket `noExternal`、blanket `inline`、`routes.clear()`、hoisted linker，或随意关闭 tracing。`trace: false` 只允许文档站已登记的 Windows 非 Cloudflare 条件，见 `baselineSafetyPatterns`。禁止手改 `node_modules` 或用 Turbo 缓存命中充当冷构建证据。

## 实验与证据

- 实验开工、验收、落档、批次收口走 [实验台账技能](.agents/skills/experiment-ledger-sop/SKILL.md)。每个 PR 优先只改变一个主要变量，说明 control SHA、唯一变量、首个失败门、解析结果与跨平台证据。失败实验可关闭，不为过 CI 改实验变量。
- [复现 SOP](docs/task-artifacts/experiments/SOP.md)包含原 §0.5 依赖隔离与重建、七步复现、污染判废与台账同步。前台串行并记录实际超时和退出码。独立体检 `.pnpm`、Nuxt、tsc；必要时改名隔离根和四个包的 `node_modules`，禁止删除隔离目录。
- 根命令见 [package.json](package.json)。构建用 `pnpm build:fresh` 或 `pnpm build:packages` 配合对应站点构建，基线契约用 `pnpm test:contracts`。构建成功后须检查 Content cache/search、standalone 启动、HTTP 响应体、实际 H3 和 @nuxt/kit 解析，记录 Windows/Linux 差异与缺失证据。
- 工件、实验报告、PR 和 Conventional Commits 默认中文，提交 type/emoji 以 `git-commit` 的 `commit-types.ts` 为准。已解决问题见 [事故索引](docs/incidents/README.md)。新增复盘用全局 `record-bug-fix-memory` 技能记录。

## 云端触发与取证

- `main` 推送进入 Vercel Git Integration 与 Cloudflare Workers Builds，涉及 docs、api 两套生产目标。按验收里程碑推送，操作云资源前确认目标与动作。Cloudflare 部署由 Workers Builds 负责，禁止改回 GitHub Actions。
- [Vercel 双项目证据](evidence/2026-09-30-vercel-deploy-e2e.md)记录团队 `ruancat-projects`、`apps/docs`（Nuxt）和 `apps/api`（Nitro）独立根目录和 link 单槽。勿用根 `vercel.json`。SSO 环境的取证、零额度配置作用域回读及产物路径见 [R35/R36](evidence/2026-10-30-r35-r36-root-vercel-json-no-cross-contamination.md) 和 [R37](docs/task-artifacts/experiments/R37.md)。零额度取证用仓库外沙箱。
- Cloudflare 配置见 [docs Worker](apps/docs/wrangler.jsonc)和 [api Worker](apps/api/nitro.config.ts)。自定义域名用 `routes.custom_domain` 声明。Workers Builds 按 script-tag 寻址，使用 `cf builds repos connections upsert`、`cf builds workers create` / `update` 管理，勿用 Dashboard 改配置。
- F47 的 200 假阳性结论见 [跨平台证据](evidence/2026-10-30-f47-content-api-false-positive-fix.md)。Vercel 与 Cloudflare，以及本地 node-server 对照，都应断言路由响应体，不能只记录状态码。
