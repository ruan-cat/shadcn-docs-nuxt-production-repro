# 实验证据目录

本目录用于保存可复核的实验结果说明。

原则：

- 自动生成的大型依赖树、日志和 artifact 优先保存在 GitHub Actions artifact；
- 需要长期引用的摘要再提交到本目录；
- 每份摘要必须写 control SHA、experiment SHA、OS、Node、pnpm、lockfile hash、首个失败门；
- 不提交密钥、完整环境变量或个人本机路径。

建议命名：

```text
YY-MMDD-rXX-实验名称.md
```

## 归档索引（2026-10-30 建立）

| 文件                                                         | 对应实验 / 主题                                                                                           | 状态                                           |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| `26-0828-init-control-baseline.md`                           | 初始 control 基线                                                                                         | ✅ 现行                                        |
| `26-0828-r09-ui-exports-dist-control.md`                     | R09：UI exports/dist 控制组固化                                                                           | ✅ 现行                                        |
| `26-0829-r15-element-plus-popper-alias.md`                   | R15：复现 F17（Element Plus Popper npm alias standalone 缺包）                                            | ✅ 现行（2026-10-30 自上游旧分支移植，见下注） |
| `26-0829-r18-targeted-public-hoist-insufficient.md`          | R18（首轮）：targeted `publicHoistPattern` 不足以修复 alias closure                                       | ✅ 现行（2026-10-30 自上游旧分支移植，见下注） |
| `26-0929-scss-ui-cloudflare-worker-baseline.md`              | SCSS/UI 在 Cloudflare Worker 的构建基线                                                                   | ✅ 现行                                        |
| `26-0930-vercel-deploy-e2e.md`                               | Vercel 双 Project 部署端到端                                                                              | ✅ 现行                                        |
| `26-1016-push-788630b-production-verify.md`                  | `788630b` 推送后的生产部署验证                                                                            | ✅ 现行                                        |
| `26-1030-f47-content-api-false-positive-fix.md`              | F47 第二/三层：「HTTP 200 假阳性」定案与修复                                                              | ✅ 现行                                        |
| `26-1030-r22-runtime-portability.md`                         | R22 遗留项闭合：`trace:false` 产物的运行时可移植性（`file://` 绝对路径）                                  | ✅ 现行                                        |
| `26-1030-r32-debug-entry-axis.md`                            | R32：`debug` 真实入场轴（clean negative）+ 上游 `optimizeDeps` 悬空                                       | ✅ 现行                                        |
| `26-1030-r34-vercel-control-readonly.md`                     | R34：部署 control 只读核验（零新增部署，零额度消耗）                                                      | ✅ 现行                                        |
| `26-1030-r35-r36-root-vercel-json-no-cross-contamination.md` | R35 / R36：根 `vercel.json` 作用域（判负）+ R37 搬运位对照                                                | ✅ 现行                                        |
| `26-1030-r42-r44-build-order-parallel.md`                    | R42 / R43 / R44：构建顺序与并行矩阵（null）                                                               | ✅ 现行                                        |
| `26-1030-r45-nuxt4-generation-migration.md`                  | R45：Nuxt 4 同代整组迁移（❌ 判负：生产内容库为空）                                                       | ✅ 现行                                        |
| `26-1030-r46-nitro-2135-attribution.md`                      | R46：nitro 2.13.5 → `unstorage@1.17.6` 单变量归因（✅ 阳性复现）                                          | ✅ 现行                                        |
| `26-1030-vercel-shared-core-hotfix-verify.md`                | shared-core 增量 tsc「exit 0 零 emit」hotfix 验证                                                         | ✅ 现行                                        |
| `26-1031-r48-r50-r46-mitigation-directions.md`               | R48 / R49 / R50：R46 三规避方向实证（A ✅ 全保真 / B ❌ 同签名 500 / C ✅ 调用点消除）                    | ✅ 现行                                        |
| `26-1031-r51-axis-a-renderer-byte-diff.md`                   | R51 轴 A：Nuxt4/Nuxt3 生成 renderer 字节级对比（键形态 `"/.json"` 实锤 / 包裹否定）                       | ✅ 现行                                        |
| `26-1031-r52-content-cache-axis.md`                          | R52：Nuxt 4 buildDir 改写 × content 预热错位（**F50**，R45 真因闭合）                                     | ✅ 现行                                        |
| `26-1031-r54-prerender-write-loss.md`                        | R54：prerender storage 内存态定性（F50 最后一环——回写随构建消亡）                                         | ✅ 现行                                        |
| `26-1031-cf-deploy-10500-transient.md`                       | CF api 流水线 deploy 阶段 10500 平台瞬时错误取证（wrangler 调 CF API 内部错误，后继 push 自愈；判别知识） | ✅ 现行                                        |
| `26-1203-r55-node-linker-hoisted.md`                         | R55：当前 main 重测 nodeLinker hoisted（本地构建通过，HardLink，未上 Vercel）                             | ✅ 现行                                        |
| `26-1203-r56-shamefully-hoist.md`                            | R56：shamefully-hoist 仍为 Junction（本地构建通过，契约不扫 .npmrc）                                      | ✅ 现行                                        |
| `26-1203-r57-builddir-dot-nuxt.md`                           | R57：Nuxt 4 只加 buildDir .nuxt，内容库恢复 5 条                                                          | ✅ 现行                                        |
| `26-1205-worktree-retirement.md`                             | 五棵历史 worktree 退场：删除前状态、隔离目录、删除后核验                                                  | ✅ 现行                                        |
| `26-1205-r58-nuxt4-production-align.md`                      | R58：Nuxt 4 生产对齐合入 `bc0c017` 的提交说明与 main 上的版本                                             | ✅ 现行                                        |
| `26-1231-r59-closure-pilot.md`                               | R59：Dot Linux 合成矩阵，隐藏源后默认复制可能退回顶层错版                                                 | ✅ 现行                                        |
| `26-1231-r60-notes.md`                                       | R60：Dot Linux 真实 notes 产物闭包冷导入                                                                  | ✅ 现行                                        |
| `26-1231-r61-eams.md`                                        | R61：Dot Linux eams 搬运前原件缺别名首错                                                                  | ✅ 现行                                        |
| `26-1231-r62-eams-history.md`                                | R62：Dot Linux eams 历史产物真实消费者复核                                                                | ✅ 现行                                        |
| `27-0101-r63-history.md`                                     | R63：Dot Linux 历史实验复核                                                                               | ✅ 现行                                        |
| `27-0101-r63-lab.md`                                         | R63：Vercel 原件隐藏源后的实验记录                                                                        | ✅ 现行                                        |
| `27-0101-r63-http.csv`                                       | R63 的 49 次请求、响应状态与正文断言                                                                      | ✅ 现行                                        |
| `27-0102-r64-api-history.md`                                 | R64：SmallAliceWeb API 历史与变更边界                                                                     | ✅ 现行                                        |
| `27-0102-r64-api-gate.md`                                    | R64：API 首错与纯函数合同                                                                                 | ✅ 现行                                        |
| `27-0102-r64-api-matrix.md`                                  | R64：API J 诊断搬运与 HTTP 矩阵                                                                           | ✅ 现行                                        |
| `27-0102-r64-doc-history.md`                                 | R64：文档站历史证据                                                                                       | ✅ 现行                                        |
| `27-0102-r64-doc-after.md`                                   | R64：文档站后版构建与 Popper 解析                                                                         | ✅ 现行                                        |
| `27-0102-r64-doc-compare.md`                                 | R64：文档站前后版保真隔离对照                                                                             | ✅ 现行                                        |
| `27-0102-r64-doc-http.csv`                                   | R64：文档站前后版逐请求 HTTP 记录                                                                         | ✅ 现行                                        |
| `27-0102-r64-candidates.md`                                  | R64：实验候选台账                                                                                         | ✅ 现行                                        |
| `27-0102-r64-entries.csv`                                    | R64：150 个函数入口逐项记录                                                                               | ✅ 现行                                        |
| `27-0102-r64-groups.csv`                                     | R64：30 组复制状态与独立性                                                                                | ✅ 现行                                        |

> **2026-10-30 索引补登记追记**：上表建立时只登记了 9 份，仓内实际已有 16 份 —— **R22 / R32 / R34 / R35-R36 / R42-R44 / R45 / R46 七份漏登记**（文件本身都在，缺的是索引行）。本次按「索引即目录」的约定补齐，避免「证据存在但检索不到」。
>
> **2026-10-30 移植追记**：上表标「自上游旧分支移植」的两份归档，原先**只存在于**
> `experiment/r18-targeted-public-hoist` / `experiment/r19-node-linker-hoisted`，
> main 与 retry 分支均无副本。这两个旧分支已于同日经用户授权删除，为避免
> **销毁唯一证据载体**，先把两份归档移植入 main，再执行删除。
> 关联：R15 机理在 FINDINGS 台账中**已有独立条目**——[FINDINGS #21](../docs/task-artifacts/experiments/FINDINGS.md)
> 「F17 机理定案：externalize Element Plus 切断 `@popperjs/core` 的 npm alias 链」
> （2026-10-30 用户授权 A1 补建；此前此处记载的「尚无独立条目」缺口**已消解**）。
>
> **2026-10-31 追记**：R48-R50 批次证据 `26-1031-r48-r50-r46-mitigation-directions.md` 补登记——初版落档时**再次漏登记索引**（上一条 2026-10-30 追记的同款教训），由用户质询触发的台账落地回查捕获。**新证据文件的索引登记自此纳入实验收尾检查项**（与「R{xx}.md 必须被 FINDINGS 或 QUEUE 登记」同级的 DoD）。
>
> **2026-10-31 字节保真纪律追记（obs 6121 落档）**：`.prettierignore` 中排除的两份 2026-08-29 移植证据（`26-0829-r15-element-plus-popper-alias.md` / `26-0829-r18-targeted-public-hoist-insufficient.md`）**不得移出排除清单**——prettier 重排会破坏「移植副本 == 被删分支原件」的唯一字节级凭据（上游旧分支已删，副本即原件）。该纪律此前只存在于 `.prettierignore` 注释（配置非文档），2026-10-31 总盘点时发现未落任何 markdown，特此补记。
>
> **2026-11-08 补登记追记**：`26-1031-cf-deploy-10500-transient.md` 补登记——2026-10-31 批次 5 份证据中该份漏登记（磁盘 21 份 vs 索引 20 行，「证据存在但索引检索不到」同款缺口第 5 次发生形态），由 2026-11-08 memorix ↔ markdown 交叉复核审计捕获。证据本体：CF deploy 阶段 `code 10500`（`Internal authentication error: internal server error`）= CF API 服务端瞬时内部错误——同 commit docs worker deploy success、前后 push 的 api deploy 均 success、docs-only push 期间 api 构建输入不变 ⇒ 非本仓代码/配置问题，后继 push（ddff7a0）自愈。
>
> **2026-12-05 工作树退场**：`26-1205-worktree-retirement.md` 登记五棵 `.worktrees` 的删除前状态与删除后核验。R22 / R32 / R55 / R56 / R57 的文字证据仍是历史结论，对应工作树路径不再是现行现场。
