# R64 · 文档站后版隔离实测

对应 [R64](../docs/task-artifacts/experiments/R64.md) 和[文档站历史](27-0102-r64-doc-history.md)。本轮以 SmallAliceWeb [9c3a3ce](https://github.com/ruan-cat/SmallAliceWeb/commit/9c3a3ce2235015de43e99a2accaebbaf2965dcc1) 的文档站源码重建。结论限于 Linux 最小工作区和本次重新解析的锁文件。

## 1. 安装与构建分开记录

全仓锁解析覆盖 8 个工作区项目，首次在拉取无关部署工具的 `pathe` 时出现 `ERR_PNPM_FETCH_403`。该轮未生成锁，进程退出码未留存。降低并发的重试由操作者中止，退出 130，同样未生成锁。两轮均未运行文档构建。

实际测量改用包含 `ai-vue-doc`、`ai-vue`、`ai-rag-api`、`ai-rag-core` 的四包最小工作区，保留相关源码、清单及工作区 YAML，使用简化的根清单。Node 22.23.2、pnpm 10.29.2，构建设置 `NODE_OPTIONS=--max-old-space-size=5120`。新锁 SHA-256 为 `981cb9ca728426917f2dc710da65fc2182c5cb44fd4b154dbb3f590f34e1ee9f`。原提交未跟踪锁文件，不能据此还原当年传递依赖。

| 步骤     | 实际命令                                                                                                                                                    | 退出码 |      耗时 |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -----: | --------: |
| 解析     | `pnpm install --network-concurrency=24 --lockfile-only --ignore-scripts --no-frozen-lockfile --registry=https://registry.npmjs.org/ --reporter=append-only` |      0 | 477.970 s |
| 冻结安装 | `pnpm install --network-concurrency=24 --frozen-lockfile --ignore-scripts --registry=https://registry.npmjs.org/ --reporter=append-only`                    |      0 | 383.401 s |
| 生成类型 | `pnpm exec nuxt prepare`                                                                                                                                    |      0 |   4.592 s |
| 站点构建 | `pnpm exec nuxt build`                                                                                                                                      |      0 | 185.281 s |

后两步在文档站目录执行。构建日志依次记录 client 49.65 s、SSR 56.23 s、prerender 2 条用时 28.67 s，随后完成 final Nitro node-server 构建。构建进程树采样峰值 4,220,672 KiB，单进程采样峰值 4,083,496 KiB。采样值不代表精确瞬时峰值或系统配额。

## 2. 安装态与输出身份

安装态 Nuxt 3.21.11、shadcn-docs-nuxt 1.1.9、Content 2.13.9、nitropack 2.14.0。站点、Nuxt、Content、nitropack 的 H3 解析为 1.15.11。独立 Nitro 3.0.260610-beta 的 H3 为 2.0.1-rc.22，两条链应分别核对。站点和 Element Plus 的逻辑 `@popperjs/core` 指向物理 `@sxzz/popperjs-es` 2.11.8。

原输出和保留链接的隔离副本中，3,716 个文件、864 个目录、15 条相对链接的清单一致，链接均指向产物内部。仓内输出的 Element Plus 消费者请求逻辑名时，CJS 与 ESM 均解析到产物外的 pnpm 存储。隔离后同一消费者的逻辑名分别报 `MODULE_NOT_FOUND` 和 `ERR_MODULE_NOT_FOUND`。直接按物理包名进行 ESM 导入，两侧均得到 `createPopper` 函数。隔离副本仅保留物理包的 ESM 文件和清单，按物理包名的 CJS 解析仍因缺少 `dist/index.js` 失败。仓内解析检查没有发起 HTTP。

## 3. 隔离副本的 HTTP

隐藏构建源后启动保留链接的副本，结束后恢复源目录。以下状态与类型来自探针记录，正文大小和 SHA-256 从归档响应逐一重算。搜索和缓存正文同时与静态产物清单匹配。

| 路径                                     | 状态 |  字节 | 正文 SHA-256                                                       |
| ---------------------------------------- | ---: | ----: | ------------------------------------------------------------------ |
| `/`                                      |  500 |  4360 | `a6c5c9ccdf694243f089427b67cf1dacd0c02950cf9b25b458f9f6854e90bd44` |
| `/components/ai-chat`                    |  500 |  4360 | `a6c5c9ccdf694243f089427b67cf1dacd0c02950cf9b25b458f9f6854e90bd44` |
| `/api/_content/search-1798850294863`     |  200 | 10859 | `de4d96c690b5a9f1e3a88c6b91cc9f93dceaea25ad76cd97affc9e1c186d6850` |
| `/api/_content/cache.1798850294863.json` |  200 | 38160 | `a0cae85b73356218717b7a1e51fbf9bdc51e3f07ab8dc48747e53cdb68cba3a3` |
| `/vc-h3-known-missing-9c3a3ce`           |  500 |  4360 | `a6c5c9ccdf694243f089427b67cf1dacd0c02950cf9b25b458f9f6854e90bd44` |

三个 HTML 500 正文相同，首页和组件预期锚点均未命中。服务日志有 3 条请求错误及 3 条嵌套错误页错误，均指向 Element Plus 的 `use-popper/index.mjs` 导入 `@popperjs/core` 失败。缺页请求也因此返回 500，不能视为正常 404。搜索为 `text/plain`，正文可解析为 JSON，17 个索引条目归属 4 个文档路径。缓存中有 4 篇文档，路径为 `/`、`/components`、`/components/ai-chat`、`/getting-started`。200 的两项来自静态产物，不能证明动态页面或全部 Content 功能正常。

## 4. 结论边界

本轮发现的是隔离后逻辑别名不可解析。安装态能够解析或直接加载物理包，不能替代产物中逻辑导入的验证。未调用公共搬运工具，因此没有评价搬运前后差异。未保留完整历史锁与全仓安装态，也未验证线上部署，不能据此断定 9c3a3ce 当年的故障归因。归档保留五份响应正文、探针状态与类型及服务日志，未保留完整原始 HTTP 报文。

证据来自 `VC-H3-DOC-after-final.zip` 和 `VC-H3-DOC-after-evid.zip`。两包的文件清单与日志交叉核对，后者补充了消费者解析与静态正文计数。
