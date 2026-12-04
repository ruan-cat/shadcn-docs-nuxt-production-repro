# 2026-12-05：R58 Nuxt 4 生产对齐合入记录

本文件抄录合入提交和 2026-12-05 在 main 上读到的版本。没有新的构建日志。

## 合并提交

```text
bc0c017228e66dd8859438716a9feec610dbe159
🔀 merge: 合入 Nuxt 4 文档站生产对齐

Vercel 与 Cloudflare 预览的页面和内容接口都已通过。v1 已打在合入前的 Nuxt 3 main。
```

父提交：`df2b586`（当时的 main）、`492e652`（`experiment/r58-nuxt4-production-align`）。

`492e652` 说明原文：

```text
🔧 config: 让 Nuxt 4 文档容器居中并认 Cloudflare 预设

Tailwind 4 忽略配置里的 container.center，改为在样式入口扩展 container。Cloudflare 构建同时认下划线和连字符预设名。
```

`0b05f20` 说明原文：

```text
🔧 config: 对齐 Nuxt 4 文档站的 Windows 追踪与精确 inline

Windows 且非 Cloudflare 构建才关闭依赖追踪；其余环境只内联本仓复现过的 element-plus 链路，并固定 buildDir。
```

## HEAD 上的文档站版本

读 `apps/docs/package.json`：nuxt `4.6.3`，shadcn-docs-nuxt `1.2.2`，`@ztl-uwu/nuxt-content` `2.14.1`，h3 `1.15.11`，vue `3.5.44`，tailwindcss `4.3.3`。

`git cat-file -e HEAD:experiment.json` 退出码 128。`git cat-file -e bc0c017:experiment.json` 退出码 0。
