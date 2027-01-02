[R64 实验档案](../docs/task-artifacts/experiments/R64.md)

# R64 API 历史核查

## 1. 版本与变更

[0f3f719](https://github.com/ruan-cat/SmallAliceWeb/commit/0f3f71940878abbe8826528da4c09a034cd2f40c) 相对 [cc0730a](https://github.com/ruan-cat/SmallAliceWeb/commit/cc0730afebaf257ddb270703909090a045c1f71b) 修改根清单。根 Node 范围由 `>=22.14.0` 改为 `22.x`，`@ruan-cat/utils` 由 `^4.20.0` 升至 `^4.26.0`，部署工具由 `^1.2.3` 升至 `^2.0.3`，并新增 `vercel ^58.9.2`。根声明 pnpm 10.29.2。

[0509a6f](https://github.com/ruan-cat/SmallAliceWeb/commit/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a) 相对 0f3f719 在 [API 清单](https://github.com/ruan-cat/SmallAliceWeb/blob/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a/packages/ai-rag-api/package.json#L12-L30) 将子包 utils 从 `^4.24.0` 升至 `^4.26.0`，在 `build:vercel` 末尾给共享搬运命令增加 `--dereference`。[边界测试](https://github.com/ruan-cat/SmallAliceWeb/blob/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a/packages/ai-rag-api/tests/package-boundary.test.ts#L47-L57) 同步更新断言，Nitro 固定为 `3.0.260610-beta`。该提交没有受 Git 跟踪的 `pnpm-lock.yaml`，无法确认实际解析版本。

## 2. 路径与复制语义

[8 月 10 日历史设计复核](https://github.com/ruan-cat/SmallAliceWeb/blob/397f8598b5f219036034709336b87269fbd78cc9/reports/26-0810-vercel-output-move-script-design-review.md#L22-L98) 记录的 Root Directory 留空，Install Command 为 `pnpm install`，Build Command 为 `pnpm --filter @ruan-cat-drill-doc/ai-rag-api run build:vercel`，Output Directory 为 `.vercel/output`。Nitro 原始输出在 `packages/ai-rag-api/.vercel/output`。报告中的四个入口 `v1/chat.func`、`v1/search.func`、`v1/knowledge/sync.func`、`v1/knowledge/sync-runs.func` 复用 `__server.func`。

报告称 utils 4.24.0 的真实共享 CLI 使用 `fs.cpSync`，未指定解引用，且拒绝 `--dereference`。报告中的项目内临时脚本使用异步 `await cp(..., { dereference: true, force: true, recursive: true })`，记录了链接复制为实体目录的本地观察。该异步实现和共享同步 CLI 分属不同实现。0509a6f 的参数与测试只证明提交了调用契约，不能单凭它们确认新版 CLI 的实测行为。根与子包先前的版本范围不同，命令究竟解析到哪个 bin 还受安装布局和执行目录影响。报告记录的 4.24.0 安装态不能充当 4.26 范围的解析证据。

## 3. 只读合同与边界

旧版 [聊天路由](https://github.com/ruan-cat/SmallAliceWeb/blob/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a/packages/ai-rag-api/server/routes/v1/chat.post.ts#L6-L20)和[搜索路由](https://github.com/ruan-cat/SmallAliceWeb/blob/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a/packages/ai-rag-api/server/routes/v1/search.post.ts#L6-L17)从事件上下文读取注入的 provider，缺失时返回 503。检索和流式模型可能访问外部服务，历史源码不能证明生产配置已装配。知识准备另调用[共享分块实现](https://github.com/ruan-cat/SmallAliceWeb/blob/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a/packages/ai-rag-core/src/markdown-chunk.ts#L46-L64)。

[同步记录路由](https://github.com/ruan-cat/SmallAliceWeb/blob/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a/packages/ai-rag-api/server/routes/v1/knowledge/sync-runs.get.ts#L6-L17) 调用 [处理器](https://github.com/ruan-cat/SmallAliceWeb/blob/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a/packages/ai-rag-api/server/contracts/handlers.ts#L65-L76)。[查询 schema](https://github.com/ruan-cat/SmallAliceWeb/blob/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a/packages/ai-rag-api/server/contracts/schemas.ts#L13-L16) 的 limit 默认为 20，范围 1–100。处理器只向 provider 传 limit。schema 也接受 cursor，但该处理器没有向 provider 转交它。未装配时路由返回 503，[当时插件](https://github.com/ruan-cat/SmallAliceWeb/blob/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a/packages/ai-rag-api/server/plugins/rag.ts#L88-L94) 的 syncRuns 返回空数组。

合成例仅用于解释合同。输入 `limit=2`，假 provider 返回 `[{"id":"fixture-1"},{"id":"fixture-2"}]`，响应为 `{"success":true,"code":200,"message":"ok","data":{"items":[{"id":"fixture-1"},{"id":"fixture-2"}]}}`。这两条记录是虚构数据，历史插件本身返回空数组。未访问 sync、数据库或模型。同步入口的 [dryRun 默认值为 false](https://github.com/ruan-cat/SmallAliceWeb/blob/0509a6f8f46bb7208f4120a5c9e26b3b0051bb7a/packages/ai-rag-api/server/contracts/schemas.ts#L9-L11)，本次禁止调用。历史报告没有证明后续远程部署结果，本节也不记录本轮云端实验结果。
