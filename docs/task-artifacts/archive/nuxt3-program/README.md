# 归档：Nuxt 3 实验纲领

状态：**已归档，不再执行。** 归档日：2026-12-03。

## 为什么归档

这套纲领的控制组是 Nuxt 3 文档站：精确锁定 `nuxt@3.21.2`、`shadcn-docs-nuxt@1.1.9`、`@ztl-uwu/nuxt-content@2.13.9`，再逐个放宽或拆变量。

2026-12-03 起，`main` 的文档站已经是 Nuxt 4 生产基线。Vercel 与 Cloudflare 上的页面和内容接口已核对通过。继续把未做完的 Nuxt 3 单变量当作待办，是在已经换代的控制组上重做旧题。

新实验从当前 Nuxt 4 基线设计。精确版本只认 `experiments/control.json`，那是当前快照，用来防止清单悄悄漂移，不是要求锁回 Nuxt 3 那一组。

## 什么算这套纲领

- 立项设计：`docs/task-artifacts/pr-roadmap.md`、`experiment-matrix.md`、`failure-catalog.md` 里以 Nuxt 3 控制臂写成的条目。
- 执行记录：`docs/task-artifacts/experiments/` 下已完成的 `R{xx}.md`、`QUEUE.md` 表 1、`FINDINGS.md`。这些是历史证据，结论保留，不改写成「当时没发生」。
- 未完成项：一律不再启动。代表项是 QUEUE 里长期阻塞的 R11（等第一个 SSR externalization 错误）。路线图里还空着、但表 1 没有完成行的 Nuxt 3 变量，同样不再排期。

## 文件为什么不搬家

`R{xx}.md`、`FINDINGS.md`、`QUEUE.md` 仍留在 `docs/task-artifacts/experiments/`。契约测试和交叉引用按这个路径查找。归档是状态，不是把历史证据搬去另一个目录。

本目录是这套纲领的归档入口。要查某次实验的原始结论，仍去原来的档案。

## 以后怎么开工

1. 读 `docs/task-artifacts/HANDOFF.md` 的当前待办。
2. 新实验的控制组是 `experiments/control.json` 里的 Nuxt 4 快照。
3. 不要从 `pr-roadmap.md` 或 `experiment-matrix.md` 里挑「待实验」行来做。那些行属于本归档。
