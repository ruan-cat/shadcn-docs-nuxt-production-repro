# R57：buildDir 固定为 .nuxt

- 基线提交：`7714f5d`
- 唯一变量：`apps/docs/nuxt.config.ts` 的 `buildDir: ".nuxt"`
- 安装：pnpm 10.33.0，exit 0，33.5s
- 第一次 docs build：exit 1，缺 `packages/ui` 产物，不作为 `buildDir` 结论
- `build:packages` 之后 docs build：exit 0，`Build complete in 2m 17s`
- bundled content 条数：5
- 本地 query：`http://127.0.0.1:3467/api/_content/query` → 200 / 11927 字节，含「指南」
- 2026-12-03 复测：同一产物改在端口 3468 启动，`/api/_content/query` 仍是 200 / 11927 字节，正文以 `"title":"指南"` 开头
- 对照：eams `packages/vue-element-cui-nuxt/nuxt.config.ts` 与 SmallAliceWeb `packages/ai-vue-doc/nuxt.config.ts` 都使用 `buildDir: ".nuxt"`；两边 Nuxt 为 4.6.4，本仓这一行为 4.6.3
