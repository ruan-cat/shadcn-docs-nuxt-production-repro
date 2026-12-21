# 证据抄录：R55 `nodeLinker: hoisted` 重测（2026-12-03）

> 关联档案：[docs/task-artifacts/experiments/R55.md](../docs/task-artifacts/experiments/R55.md)  
> 下列日志路径为本机临时文件，**正文关键信号已抄入本文件**；`%TEMP%` 文件可能随清理丢失。

## 日志路径（临时）

- `C:\Users\pc\AppData\Local\Temp\r55-install.log`
- `C:\Users\pc\AppData\Local\Temp\r55-build.log`

## 安装

- **退出码**：0
- **摘录**：`Done in 51.7s`（corepack pnpm 10.33.0，`pnpm install --frozen-lockfile`）

## 布局与链接类型（实测）

| 探针                                                   | 结果                                 |
| ------------------------------------------------------ | ------------------------------------ |
| `apps/docs/node_modules/nuxt/bin/nuxt.mjs`             | **False**                            |
| `packages/shared-core/node_modules/typescript/bin/tsc` | **False**                            |
| 根 `node_modules/nuxt/bin/nuxt.mjs`                    | **True**                             |
| `node_modules/nuxt` / `node_modules/vue`               | 普通 Directory，`ReparsePoint=False` |
| `vue/package.json`、`h3/package.json`                  | `LinkType=HardLink`                  |
| `node_modules/.pnpm` 子目录数                          | **0**                                |

## 契约（baseline-safety）

- **退出码**：1
- **断言原文**：

```text
控制组不应包含未声明的危险配置：nodeLinker: hoisted
```

## docs build

- 日志出现：**Build complete**
- 产物：`.output/server/index.mjs` 存在，时间 **2026-12-03 14:40**
- Nitro preset：**node-server**
- 无 `.vercel/output`；未上 Vercel

## 构建告警（一条）

```text
file:///.../@nuxt/nitro-server/dist/runtime/utils/cache-driver.js is imported by virtual:#nitro-internal-virtual/storage, but could not be resolved – treating it as an external dependency
```

## 主仓对照

- 实验工作树在 `.worktrees/r55`；主仓 `node_modules` 未动，`.pnpm` 仍约 **1294**。
