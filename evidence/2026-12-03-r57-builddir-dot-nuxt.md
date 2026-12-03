# R57：buildDir 固定为 .nuxt

- 基线提交：`7714f5d`
- 唯一变量：`apps/docs/nuxt.config.ts` 的 `buildDir: ".nuxt"`
- 安装：pnpm 10.33.0，exit 0，33.5s
- 第一次 docs build：exit 1，缺 `packages/ui` 产物，不作为 `buildDir` 结论
- `build:packages` 之后 docs build：exit 0，`Build complete in 2m 17s`
- bundled content 条数：5
- 本地 query：`http://127.0.0.1:3467/api/_content/query` → 200 / 11927 字节，含「指南」
