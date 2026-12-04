# 交接待办：AI Agent 会话接力入口

> **定位**：短期临时交接。只放最短入、当前快照、开放项。已完成事项不写在这里。维护方式是整体重写为当前态。本版 = **2026-12-05 Nuxt 4 已在 main，五棵历史 worktree 已退场**。

## 0. 30 秒上手

```powershell
cd D:\code\ruan-cat\shadcn-docs-nuxt-production-repro
memorix resume "<任务关键词>" --refresh never
```

- `--refresh never` 必带（默认 auto 触发 codegraph → Node OOM exit 134）。
- 新实验从 `experiments/control.json` 的 Nuxt 4 快照出发。不要从 `pr-roadmap.md` 或 `experiment-matrix.md` 的「待实验」行开工。

## 1. 当前快照（2026-12-05 02:53）

- `main` 是 Nuxt 4 生产基线。精确版本只认 `experiments/control.json`。文档站 H3 仍是 v1，补丁号以该文件为准。API 仍是独立 Nitro 3。
- `.worktrees/r22`、`r32`、`r55`、`r56`、`r57` 已删除。Nuxt 4 合入记录在 `docs/task-artifacts/experiments/R58.md`（合并提交 `bc0c017`）。隔离区 `D:\code\ruan-cat\_repro-nm-quarantine` 里本轮点名的目录已物理删除，目录本身是空的。
- 实验结论仍看各 `Rxx.md` 与 `evidence/`。分支未删。
- Nuxt 3 锁版本实验纲领已归档：`docs/task-artifacts/archive/nuxt3-program/README.md`。QUEUE 表 5 收了不再继续的 R11。表 1 的已完成档案保留，不改写。
- 基线 CI 在 `a09c6ee` 已转绿。那次提交把控制组契约从 Nuxt 3 快照改到现行 Nuxt 4 快照。
- 生产文档站已在 Vercel 与 Cloudflare 提供服务。Cloudflare 生产脚本 `shadcn-docs-nuxt-production-repro-docs` 与 `shadcn-docs-nuxt-production-repro-api` 仍在。预览脚本 `shadcn-docs-nuxt-production-repro-docs-r58` 已于 2026-12-05 删除。再 push `main` 会再触发两边的生产部署。
- `init-shadcn-docs-nuxt` 技能源与已安装副本都是 `1.9.5`。容器居中写在 CSS `@utility container`。已安装路径：`C:\Users\pc\.agents\skills\init-shadcn-docs-nuxt`。
- 不写 `memorix.toml`。本会话没有约定的检索配置。
- issue #36792 的 R54 增补已发出：https://github.com/nuxt/nuxt/issues/36792#issuecomment-7421951062 。`buildDir: ".nuxt"` 仍只说明本仓恢复，不等于上游已修。
- 标签 `v2` 停在合并提交 `bc0c017`。不要重打、不要强推。
- 隔离区 `D:\code\ruan-cat\_repro-nm-quarantine` 里的目录不要擅自删除。

## 2. 开放项

| #   | 待办                  | 备注                                                                |
| --- | --------------------- | ------------------------------------------------------------------- |
| 1   | 本仓本地提交尚未 push | push `main` 会触发 Vercel 与 Cloudflare 生产部署。等用户说再 push。 |

已明确不做：R11，以及路线图里其余未完成的 Nuxt 3 单变量。不要把它们重新放回表 3。不新增 `memorix.toml`。不删实验分支。

## 3. 事实源

| 要查什么       | 去哪                                                  |
| -------------- | ----------------------------------------------------- |
| 当前待办       | 本文件                                                |
| Nuxt 3 纲领    | `docs/task-artifacts/archive/nuxt3-program/README.md` |
| 现行版本       | `experiments/control.json`                            |
| 已完成实验     | `docs/task-artifacts/experiments/QUEUE.md` 表 1       |
| 不再继续的实验 | `docs/task-artifacts/experiments/QUEUE.md` 表 5       |
| 仓库纪律       | `AGENTS.md`                                           |
