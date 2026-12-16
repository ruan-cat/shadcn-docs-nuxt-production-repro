# 项目事故索引

按日期查找已验证的修复。点击标题查看原始证据。新增案例使用全局 `record-bug-fix-memory` 技能，在本目录独立存档并补充索引。

### [F47 第二层定案：探针请求了 dev-only 路径名，catch-all 把「路由不存在」渲染成 HTTP 200（2026-10-30）](./2026-10-30-f47-content-api-false-positive.md)

- 适用场景：任何 API 返回 **HTTP 200 但响应体是 HTML 错误页**；或「本机 control 与远端表现完全一致」却被归因为平台差异；或验收契约里写死了 dev-only 路径（如 Nuxt Content v2 生产构建的 `/api/_content/cache.<buildIntegrity>.json` / `search-<buildIntegrity>`，无后缀路径只在 dev 模式存在）。
- 关键约束：Nuxt Content v2 生产构建的 API 路由名带 `Date.now()` 构建指纹，**契约必须从构建产物发现真实路由，不得硬编码路径或指纹**；catch-all 页面只渲染 404 UI 而不抛 `createError` → 未注册路径返回 **200**，故必须给未注册路径加真 404 守卫并做**反向断言**；「状态码 200 + 零错误日志」**不是**通过证据（可能根本没有 handler 被调用）；验收断言要落到具体文档 `_path`/`title`，只断言「非空」「含某个词」同样是弱门。

### [Vercel 生产构建失败：TypeScript 增量缓存导致 tsc 零 emit（2026-10-30）](./2026-10-30-vercel-shared-core-incremental-no-emit.md)

- 适用场景：Vercel 构建报 `[commonjs--resolver] Failed to resolve entry for package "X"`，或 turbo 报 `no output files found for task X#build`；同 SHA 的 CI / Cloudflare / 本地全绿而只有 Vercel 红。
- 关键约束：`tsc` incremental 模式下 tsbuildinfo 存在即 **exit 0 零 emit**（哪怕输出缺失）；tsbuildinfo 落在 `node_modules/.cache/` 会被 Vercel 跨构建还原 → 以 `tsc` 产出运行时产物的包，build 必须带 `--incremental false`；取构建日志首个 error 行，别拿 `errorCode` 或"其他环境绿"当根因。

### [Bash 工具 cwd 跨调用持久 + git 成功掩盖 mv 失败（2026-10-31）](./2026-10-31-cwd-persistence-silent-mv-failure.md)

- 适用场景：多批次执行中某批执行过 `cd <子目录>` 而未归位，随后批次以相对路径操作 `node_modules`/产物目录；或复合命令里 git 与 mv/cp 混用——git 在任意子目录都能工作（向上找 repo root）而 filesystem 命令严格按 cwd，git 成功制造「环境正常」假象；`mv … && echo` 短路模式让失败零输出。
- 关键约束：filesystem 命令一律绝对路径或批次开头显式 `cd <仓库根> &&`；「工具环境状态跨调用持续」家族（cwd / `$var` 被 bash 吃 / stale read）的共同防线 = **动手前用一条只读命令实证环境假设，不靠记忆**；混用 git 与 filesystem 的批次必须逐条核对 mv/cp 输出。

### [台账编辑与验证的假信号三连：prettier 钩子 stale read / 表格插行断裂 / ANSI 日志 grep 零输出（2026-10-31）](./2026-10-31-ledger-editing-false-signal-traps.md)

- 适用场景：对 QUEUE/FINDINGS 等大对齐表格文件「编辑 → 提交 → 再编辑」穿插时 Edit 报 `File has been modified since read`；往表格尾部插行后表格渲染断裂（契约测试与 prettier 都不拦）；对 `%TEMP%` 下构建日志 `grep` 提信号时 `tail` 能看到而 `grep -E` 静默零输出；从 Git Bash 调 `powershell -NoProfile -Command` 时 `$var` 被吃导致命令散架。
- 关键约束：任何 commit（lint-staged 跑 prettier 改写 staged 文件）之后继续编辑同一文件**必须重新 Read**；markdown 表格插行锚点必须选**表格最后一行的行尾**而非后续注记的行首；本仓构建日志含 ANSI 色码**一律 `grep -a`**；多语句 PowerShell 一律先落 `.ps1`（`%TEMP%`）再 `-File` 执行；独立复核审计是这几类「工具不报错但事实错」的唯一可靠拦截层。

## 项目约定

仅在用户明确要求同步项目指令时更新根级 `AGENTS.md`。CLAUDE.md 与 GEMINI.md 不写入记忆正文。仅查阅时不写入，外部记忆另需授权。

## 中断后续做

先核对同日期、同名案例和已有链接。原文一致时只补缺失的索引，内容冲突时保留双方，核实后再继续。
