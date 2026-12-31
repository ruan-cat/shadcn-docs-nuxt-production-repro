# R62 · eams 两份历史原件与真实消费者

[实验判决与自检](../docs/task-artifacts/experiments/R62.md) · [11 月原件 R61](26-1231-r61-eams.md) · [复制对照 R60](26-1231-r60-notes.md)

## 1. 如何分清原件故障和复制故障

Dot Linux 在两棵独占目录中依次还原 `packages/vue-element-cui-nuxt`。固定 Node 24.24.0、pnpm 10.32.1、Nuxt 3.21.2、Nitro 2.13.1、历史 utils 4.25.0。使用 R61 NET2 的系统信任库与平台代理，保留 TLS 校验。在去除敏感环境变量的进程内核实子进程实际设置。此处只给出核心命令，不执行含部署的工作流。

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm exec turbo run build:vercel --filter=@eams-monorepo/vue-element-cui-nuxt --force --concurrency=1 --env-mode=loose --dry=json
# 核对计划。只允许子包 build:vercel 和原图已有的组件库前置任务。
pnpm exec turbo run build:vercel --filter=@eams-monorepo/vue-element-cui-nuxt --force --concurrency=1 --env-mode=loose
```

在子包 `.vercel/output` 处截断，保留同一原件的目录、链接文本、文件哈希和真实入口。将原件按原样置于仓库外，检查解析结果是否仍在产物内。入口冷导入、直接 SSR 导入、调用同一个函数监听器、静态文件适配器分别记分。只有独立原件通过才能进入搬运比较。隔离准备不计入策略 A0。未调用真实 Vercel 部署或浏览器页面。

## 2. 8 月的编译器请求可以成功，渲染仍然失败

- [部署源码 1a46cc9 与重建输入 d22d89a 的差异](https://github.com/ruan-cat/eams-component-lib/compare/1a46cc9df9b654974194b380661721701fc485a2...d22d89a215c0f4fd3fb09e7031126ec3f8f562bb) 只有 3 份 OpenSpec 文档，增加 11 行、删除 5 行。可比较业务源码，历史云端产物仍未知。锁文件 643,010 字节，SHA-256 为 `9e287246f4266d05165875beb0c7ea6b4816c8fa220413e2daa1fa90456123a6`。
- H3 1.15.11。`951272d` 已修复组件库缺 `dist` 的顺序问题。本次先 build 组件库，再执行文档站 nuxi。任务图 2 项均通过。冻结安装 383.053 秒，Turbo 耗时 89.308 秒。Linux 上 Windows 专用的 `SHADCN_DOCS_SKIP_NFT_TRACE` 条件未生效。`sharp` 警告没有阻止生成原件，未测图片处理。
- 原件 4,052 文件、928 目录、27,948,178 字节。21 个相对链接，无绝对、越界或断链。清单 SHA-256 为 `839786e51f453f6915ab6c1233215afa4173c9b8eba7db5698a1651d58ed92d4`。
- 锁内 `entities` 同时有 4、6、7。`@vue/compiler-core@3.5.30/dist/compiler-core.cjs.prod.js` 实际发出 `require('entities/decode')`。原件对应链接文本 `../../../.nitro/entities@7.0.1`，解析到 7.0.1，`decodeHTML` 等导出可调用。另做的 ESM 条件探针报 `ENOENT`，没有证据表明此处曾发起 ESM 请求。[27cb1ae](https://github.com/ruan-cat/eams-component-lib/commit/27cb1aebdfff50e8e21722b6376ad44c8690ea50) 增加内联，尚不能判断它对搬运后的影响。
- 入口可调用，SSR 导入退出 3。`element-plus@2.13.6/es/hooks/use-popper/index.mjs` 抛出 `ERR_MODULE_NOT_FOUND: Cannot find package '@popperjs/core'`。能直接找到 `@sxzz/popperjs-es@2.11.8`，实际消费者仍需要前一个逻辑名字。

| 8 月请求                                 | 来源     | HTTP |    字节 | 断言                 |
| ---------------------------------------- | -------- | ---: | ------: | -------------------- |
| `/`                                      | 原始函数 |  500 |   4,364 | 与下行错误页哈希相同 |
| `/components/data-display/table`         | 原始函数 |  500 |   4,364 | 无目标表格           |
| `/api/_content/cache.1798716757974.json` | 静态文件 |  200 | 464,378 | 字节一致             |
| `/api/_content/search-1798716757974`     | 静态文件 |  200 |  71,607 | 字节一致，82 项      |

8 月 ZIP 的 SHA-256 为 `5d290cdf13ded1575f69bdfb18ddc299cec5495b3ba79a9dc298bca3610ee5b1`。核对清单内 67 项、构建前后 9 个输入文件与 Git 对象。原件未通过，18 格停测、6 格旧 CLI 不适用。没有测出 8 月实际部署的 `entities` 错误，也无法据此排除搬运后另有断链。

## 3. 4 月的三代 VueUse 需要按父模块逐条查

- 输入 [1b7778f](https://github.com/ruan-cat/eams-component-lib/tree/1b7778ffd8c939733dd2a3e5e2662810dc5baf30/packages/vue-element-cui-nuxt)，H3 1.15.9。锁文件 660,944 字节，SHA-256 为 `1485b06ba8a94513530dfb1bb85276c06675a429436b420e182ec3c8a405b5b4`。安装用时 375.812 秒，Turbo 耗时 80.509 秒，零缓存命中。仅文档站一个目标，无 `^build`。
- `workspace-aliases.ts` 把组件库和样式分别指向 `src/index.ts`、`src/styles/index.scss`。Vite 的 `ssr.noExternal` 仅含 `debug`。Nitro 已有覆盖 Element Plus、VueUse 和 Popper 等依赖的正则内联。Windows 直接设 `trace: false`，本次 Linux 保留追踪。[159fabd](https://github.com/ruan-cat/eams-component-lib/commit/159fabd0e4ff7f825b2c7b8099995083c35f348f) 同时扩大多项 Vite SSR 规则，只用来定位历史处置范围，未逐项证明必要性。
- 原件 4,054 文件、915 目录、26,856,166 字节，13 个相对链接，无绝对、越界或断链。清单 SHA-256 为 `7578f276865c4cf3e672920197e90cb7d09a978c2b4850d62b0b92d774e6583c`。

| 观察位置                     | 实际结果                                                                                                                                                 | 可以下的结论                                                                           |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 安装树的 8 次检查            | Element Plus → core 12、core 12 → shared 12 均测 ESM 与 CJS。core 13.9 和 14.2.1 各到同版 shared，另有 integrations → core 13.9、Nuxt 插件 → core 14.2.1 | 8 个检查通过，含同一请求的不同模块条件                                                 |
| 未搬运原件的 3 个 ESM 上下文 | Element Plus 的 affix → core 12.0.0，两份 core 分别到 shared 12.0.0 和 14.2.1                                                                            | 3 次目标和版本均正确。未产出 core 13.9。12 声明的 CJS 文件缺失，未观察到此处实际走 CJS |
| 真实 SSR 加载轨迹            | `use-calc-input-width/index.mjs` → core 12 → shared 12。14.2.1 的 `setSSRHandler` 仅由单独导入确认是函数                                                 | 不能据独立探测声称本次渲染执行了 14 的插件                                             |
| 同一原件监听器               | `/`、`/components/data-display/table` 均为 500，各 4,364 字节，未出现目标正文                                                                            | 配置清空预渲染路由，本次未生成带后缀的静态 Content 文件，没有套用 8 月 URL             |

实际 SSR 导入退出 3，首错与 8 月一致。下列错误仅去掉机器相关的路径前缀。

```log
ERR_MODULE_NOT_FOUND
Cannot find package '@popperjs/core' imported from …/functions/__fallback.func/node_modules/element-plus/es/hooks/use-popper/index.mjs
```

4 月 ZIP 的 SHA-256 为 `04c2eb3e162739912971c3a956ef1ba35b47bcaa3366eca46b6bb718aeda29f7`。清单内 67 项哈希一致，构建前后 9 个源文件均匹配 Git 对象。两轮 HTTP 后的原件清单均未变。4 月同样停止 18 格、旧 CLI 不适用 6 格。实际没有运行复制或模拟，无法从本轮判断链接离开原目录后是否仍然有效。

## 4. 证据能否推翻原假设

如果先按消费者名称核对，两个版本都能找到物理包 `@sxzz/popperjs-es@2.11.8`，但顶层和 Element Plus 的嵌套逻辑入口都缺失。若只统计目录或检查函数入口，会漏掉这次真实的 SSR 故障。若只查额外 ESM 或 CJS 路径，则会把另一项检查的失败误当成历史事故。

原件在进入公共工具前已经失败，单改复制选项无法补出当前缺少的逻辑入口。原始生产故障仍缺同构部署产物或能单独复现相应请求失败的样本。后续如要考察额外断链，需要独立保留当前失败基线，再对已能独立运行的输入进行单变量比较。
