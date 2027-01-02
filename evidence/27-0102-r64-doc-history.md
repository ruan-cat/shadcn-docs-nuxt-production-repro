# R64 · SmallAliceWeb 文档站历史证据

对应 [R64](../docs/task-artifacts/experiments/R64.md)。以下取自固定提交的站点文件和当时的调查报告，供后续实验选择断言。

## 1. 两棵树与依赖

[afaca22 清单](https://github.com/ruan-cat/SmallAliceWeb/blob/afaca224ae7e1f2a34219f75d3dc85f46964e2cb/packages/ai-vue-doc/package.json#L15-L27) 声明 Nuxt `^3.21.2`、Content `2.13.9`、shadcn-docs-nuxt `1.1.9`、H3 `1.15.11`，未显式声明 Popper。[9c3a3ce 清单](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/packages/ai-vue-doc/package.json#L15-L27) 保留这些声明，增加 `@popperjs/core: npm:@sxzz/popperjs-es@^2.11.7`。[旧配置](https://github.com/ruan-cat/SmallAliceWeb/blob/afaca224ae7e1f2a34219f75d3dc85f46964e2cb/packages/ai-vue-doc/nuxt.config.ts#L16-L87) 使用 source alias 和宽范围 noExternal、inline，[新配置](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/packages/ai-vue-doc/nuxt.config.ts#L16-L57) 移除这些宽范围规则，保留 Windows 的 trace=false。

两棵树均未跟踪根 `pnpm-lock.yaml`。历史 E1 使用 Node 22.23.2、Nuxt 3.21.11、Nitro 2.13.4，CI 使用 pnpm 10.29.2。新安装可能重新解析范围依赖。H3 直接声明相同，不能据此确认各消费者实际使用同一版本或实例。旧 H3/Content 案涉及版本矩阵、未声明依赖和错误实例，见[历史模型](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/reports/2026-8-16-fix-shadcn-docs-nuxt/hypotheses/root-cause-model.md#L173-L191)。[397f859 的清单](https://github.com/ruan-cat/SmallAliceWeb/blob/397f8598b5f219036034709336b87269fbd78cc9/packages/ai-vue-doc/package.json#L17-L30)另列 Nuxt 4.6.4、Content ^2.14.1、H3 1.15.11 和 Popper alias ^2.11.8。缺少锁文件时不能把新解析当作旧实测。

## 2. 首错与验收边界

[E1 记录](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/reports/2026-8-16-fix-shadcn-docs-nuxt/experiments/e1-default-heap-minimal-bundle.md#L45-L80)中 server 模块约 4028 降到 2449，prerender 完成后 final Nitro 报 `FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory`，退出 134。[E5](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/reports/2026-8-16-fix-shadcn-docs-nuxt/experiments/e5-minimal-heap-headroom.md#L20-L32) 的 4608 MiB 失败，5120 和 6144 MiB 成功。5120 是最低已测试通过档位。

[E6](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/reports/2026-8-16-fix-shadcn-docs-nuxt/experiments/e6-runtime-output-package-alias.md#L24-L30) 中构建成功后首页 HTTP 500，报 `ERR_MODULE_NOT_FOUND: Cannot find package '@popperjs/core'`，来自 Element Plus 的 use-popper。显式 alias 后 build、启动和 HTTP 通过，见[对照](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/reports/2026-8-16-fix-shadcn-docs-nuxt/experiments/e6-runtime-output-package-alias.md#L60-L83)。[traceAlias](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/reports/2026-8-16-fix-shadcn-docs-nuxt/experiments/e6-runtime-output-package-alias.md#L135-L148) 未修复复制结果。CI 的[历史入口](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/.github/workflows/ci.yaml#L33-L105)运行 `pnpm run build`、`node .output/server/index.mjs` 并请求首页。

[后续 R02](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/reports/2026-8-16-fix-shadcn-docs-nuxt/next-steps/r02-isolated-nitro-output-smoke.md#L9-L19) 指出父级 node_modules 可能补齐缺包。E1/E5 构建和 E6 仓内 smoke 未见调用公共搬运工具的记录，仓库内通过不能证明产物可搬运。R02 提议复制到仓外、检查链接并启动，再验证 Content/search。历史报告和本轮云测分别保留，不能互相替代。

## 3. 复验时要保存什么

站点内容位于 `packages/ai-vue-doc/content/`，包含 `index.md`、`1.getting-started/` 和 `2.components/`。历史 CI 先执行 `pnpm install --no-frozen-lockfile`，构建步设置 `NODE_OPTIONS=--max-old-space-size=5120`，再检查首页的 HTTP 结果。该工作流接受 2xx 或 3xx，无法据此确认内容、搜索和组件路由全部正常。[R03 建议](https://github.com/ruan-cat/SmallAliceWeb/blob/9c3a3ce2235015de43e99a2accaebbaf2965dcc1/reports/2026-8-16-fix-shadcn-docs-nuxt/next-steps/r03-runtime-functional-coverage.md#L19-L29)要求补充正文锚点和服务日志。

复验 H3 时应记录实际解析版本、消费者位置和导出条件，分别检查声明与运行时实例。旧报告的版本范围和包名不能代替当前安装树的解析证据。隔离检查还应核对链接终点，隐藏构建源后再发请求，避免父目录补齐依赖。若只获得构建成功或首页状态码，须保留内容和产物可搬运性尚未验证的结论。

## 4. ✝️ 8 月 19 日勘误与 8 月 1 日现场

[8 月 1 日原报告](https://github.com/ruan-cat/SmallAliceWeb/blob/397f8598b5f219036034709336b87269fbd78cc9/reports/26-0801-nuxt-content-monorepo-build-fragility-incident.md#L23-L43)记录 Content cache/search 在开发与 Nitro prerender 返回 500。堆栈落在 `h3@2.0.1-rc.22` 的 `getQuery`，报 `TypeError [ERR_INVALID_URL]: Invalid URL`。H3 v2 尝试用无 base 的相对 URL 构造地址，随后还出现 `does not provide an export named 'sendError'`。当时 Content 2.14.1 未声明 H3，却直接导入，解析穿透到了 v2，遇到 Nuxt 3 的 H3 v1 事件和导出契约。

[恢复时的实际解析](https://github.com/ruan-cat/SmallAliceWeb/blob/397f8598b5f219036034709336b87269fbd78cc9/reports/26-0801-nuxt-content-monorepo-build-fragility-incident.md#L86-L92)为 Nuxt 3.21.2、nitropack 2.13.3、Content 2.13.9、H3 1.15.11。fresh cache/search 均返回 200。这里的版本来自当时 `pnpm list`，不能套给 9c3a3ce 的安装态。该提交的根锁文件未跟踪，重装后须重新核对解析树。

[8 月 19 日勘误](https://github.com/ruan-cat/SmallAliceWeb/blob/397f8598b5f219036034709336b87269fbd78cc9/reports/26-0801-nuxt-content-monorepo-build-fragility-incident-errata-26-0819.md#L9-L41)收窄了早期建议。8 月 1 日默认约 4144 MiB 的 OOM 发生在 prerender 初始化，8 GiB 是当时的控制组。E1 缩减生产模块图后，默认堆在 prerender 完成后的 final Nitro 打包阶段仍 OOM。两次失败阶段须分别记录。勘误也指出另一仓库的 noExternal/inline 例外不能照搬，Popper 缺包须单独检查部署包的 alias 身份与追踪结果。
