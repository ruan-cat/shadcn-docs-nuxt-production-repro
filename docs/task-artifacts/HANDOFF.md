# 交接待办：AI Agent 会话接力入口

> **定位**：短期临时交接。只放最短入、当前快照、开放项。已完成事项不写在这里。维护方式是整体重写为当前态。本版 = **2026-12-03 Nuxt 4 已在 main，Nuxt 3 实验纲领已归档**。

## 0. 30 秒上手

```powershell
cd D:\code\ruan-cat\shadcn-docs-nuxt-production-repro
memorix resume "<任务关键词>" --refresh never
```

- `--refresh never` 必带（默认 auto 触发 codegraph → Node OOM exit 134）。
- 新实验从 `experiments/control.json` 的 Nuxt 4 快照出发。不要从 `pr-roadmap.md` 或 `experiment-matrix.md` 的「待实验」行开工。

## 1. 当前快照（2026-12-03 22:40）

- `main` 是 Nuxt 4 生产基线。精确版本只认 `experiments/control.json`。文档站 H3 仍是 v1，补丁号以该文件为准。API 仍是独立 Nitro 3。
- Nuxt 3 锁版本实验纲领已归档：`docs/task-artifacts/archive/nuxt3-program/README.md`。QUEUE 表 5 收了不再继续的 R11。表 1 的已完成档案保留，不改写。
- 基线 CI 在 `a09c6ee` 已转绿。那次提交把控制组契约从 Nuxt 3 快照改到现行 Nuxt 4 快照。
- 生产文档站此前已在 Vercel 与 Cloudflare 核对过指南页与内容接口。再 push `main` 会再触发两边的生产部署。
- 标签 `v2` 停在合并提交 `bc0c017`。不要重打、不要强推。
- 隔离区 `D:\code\ruan-cat\_repro-nm-quarantine` 里的目录不要擅自删除。

## 2. 开放项

| #   | 待办                        | 备注                                                                                           |
| --- | --------------------------- | ---------------------------------------------------------------------------------------------- |
| 1   | 补 R58 台账                 | Nuxt 4 合入本身还没有 `experiments/R58.md`。这是成功记录，不是 Nuxt 3 旧队列。先写本地。       |
| 2   | 全局技能的容器居中          | `init-shadcn-docs-nuxt` 在本仓库外。Tailwind 4 不读 `theme.container.center`。                 |
| 3   | Memorix 检索配置            | 用户还没说写入或跳过。确认前不要写 `memorix.toml`。                                            |
| 4   | Cloudflare 预览 Worker      | `shadcn-docs-nuxt-production-repro-docs-r58`。删或不删等用户说。不要再对生产 Worker 同名部署。 |
| 5   | 不要把 linker 实验合进 main | `.worktrees/r55` 与 `.worktrees/r56` 的未提交改动不要收编。                                    |
| 6   | issue #36792 增补评论       | 外发，等用户授权。                                                                             |
| 7   | F50 上游                    | `buildDir: ".nuxt"` 只说明本仓内容接口恢复，不等于上游已修。                                   |

已明确不做：R11，以及路线图里其余未完成的 Nuxt 3 单变量。不要把它们重新放回表 3。

## 3. 事实源

| 要查什么       | 去哪                                                  |
| -------------- | ----------------------------------------------------- |
| 当前待办       | 本文件                                                |
| Nuxt 3 纲领    | `docs/task-artifacts/archive/nuxt3-program/README.md` |
| 现行版本       | `experiments/control.json`                            |
| 已完成实验     | `docs/task-artifacts/experiments/QUEUE.md` 表 1       |
| 不再继续的实验 | `docs/task-artifacts/experiments/QUEUE.md` 表 5       |
| 仓库纪律       | `AGENTS.md`                                           |
