# 证据抄录：R56 根 `.npmrc` shamefully-hoist（2026-12-03）

> 关联档案：[docs/task-artifacts/experiments/R56.md](../docs/task-artifacts/experiments/R56.md)  
> 下列日志路径为本机临时文件，**正文关键信号已抄入本文件**；`%TEMP%` 文件可能随清理丢失。

## 日志路径（临时）

- `C:\Users\pc\AppData\Local\Temp\r56-install.log`
- `C:\Users\pc\AppData\Local\Temp\r56-build.log`
- `C:\Users\pc\AppData\Local\Temp\r56-build-2.log`

## 安装

- **退出码**：0
- **摘录**：`Done in 35.8s`（pnpm 10.33.0）
- **单变量**：根 `.npmrc` 仅 `shamefully-hoist=true`，未改 `pnpm-workspace.yaml`

## 布局与链接类型（实测）

- `node_modules/vue`、`node_modules/h3`、`apps/docs/node_modules/nuxt`：`LinkType` 均为 **Junction**，**Target** 指向各自 `.pnpm` 下的包目录
- `node_modules/.pnpm` 目录数：**1208**
- 根与 `apps/docs` 的 `nuxt/bin/nuxt.mjs` 路径：**True**

## 契约（baseline-safety）

- **退出码**：0
- **说明**：契约只扫描 `pnpm-workspace.yaml`，不扫描 `.npmrc`

## docs build

### 首轮（600s 等待）

- 日志**没有** Build complete；进程已结束
- **判读**：不能当作 build 故障结论采信（需与 exit 码、续跑对照）

### 续跑（`r56-build-2.log`）

- 命令：`corepack pnpm --filter @repro/docs build`（前台）
- 耗时约 **556s**
- **退出码**：0
- 日志末行：**Build complete**
- 产物：`.worktrees/r56/apps/docs/.output/server/index.mjs`，`LastWriteTime` **2026-12-03 15:09:37**，长度 **2090**
- 主仓 `apps/docs/.output/server/index.mjs` 仍为 **2026-10-31 22:07:54**（未被覆盖）

## 部署面

- 无 `.vercel/output`；未上 Vercel；Vercel NFT **未测**
