# 2026-12-05：五棵历史 Git worktree 退场

## 决策

`main` 已是 Nuxt 4 生产基线。R22、R32、R55、R56、R57 的工作树是升级完成前的临时现场。用户于 2026-12-05 决定：这些现场不再保留，实验文字档案保留，分支不删。

删除前 `git worktree list` 只有主工作区加下面五棵。没有锁，`git worktree prune --dry-run -v` 为空，没有 `node.exe` 占用这些路径。Junction 都指向各工作树自己的 `.pnpm`，不指向主仓 `node_modules`。

## 删除前状态

| 目录             | 删除前 HEAD                                                                                                        | 已跟踪改动                                                                 | 处置                                                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `.worktrees/r22` | `experiment/r22-linux-trace-false` @ `8be7e3c`，与 origin 同步                                                     | 无。`git status --porcelain` 空                                            | 工作树已删除。独有 1 个提交仍在该分支和 origin                                                                                   |
| `.worktrees/r32` | detached @ `6fc2398`，等于 `experiment/r32-debug-esm-cjs`                                                          | 无                                                                         | 工作树已删除。分支未被这棵树占用，仍在 origin                                                                                    |
| `.worktrees/r55` | `experiment/r55-node-linker-hoisted-nft` @ `da8945e`，无上游，0 个独有提交                                         | `pnpm-workspace.yaml` 末尾未提交的 `nodeLinker: hoisted`                   | 工作树已删除。这一行没有合入 main，原文留在 `R55.md`                                                                             |
| `.worktrees/r56` | `experiment/r56-shamefully-hoist` @ `da8945e`，无上游，0 个独有提交                                                | 未跟踪 `.npmrc`，内容只有 `shamefully-hoist=true`                          | 工作树已删除。这一行没有合入 main，原文留在 `R56.md`                                                                             |
| `.worktrees/r57` | 目录名是 r57，检出的是 `experiment/r58-nuxt4-production-align` @ `492e652`，与 origin 同步，该提交已在 main 历史中 | 无。当时 `apps/docs/nuxt.config.ts` 已有 `buildDir: ".nuxt"`，与 main 相同 | 工作树已删除。`experiment/r57-builddir-dot-nuxt` @ `7714f5d` 没有被任何工作树检出，尖端已是 main 的祖先，分支本身不含 `buildDir` |

`git stash list` 为空。

## 执行

2026-12-05 02:53:52（本机时间）。先把每棵树的 `node_modules`、`apps/docs/.nuxt`、`apps/docs/.output`、包级 `dist` 用 `Move-Item` 改名到 `D:\code\ruan-cat\_repro-nm-quarantine`，前缀 `wt-<id>-*-20261205-025352`，共 43 个目录。然后对五棵路径执行 `git worktree remove --force`，五次退出码都是 0。

r32 没有 `apps/docs/.output`。r55 没有 `packages/shared-core/node_modules`。五棵都没有 `apps/api/.output`。这些项跳过，不是删除失败。

## 删除后核验

```text
git worktree list
D:/code/ruan-cat/shadcn-docs-nuxt-production-repro  3180789 [main]

Test-Path .worktrees/r22|r32|r55|r56|r57  → 全部 False
apps/docs/node_modules/nuxt/bin/nuxt.mjs  → True
packages/shared-core/node_modules/typescript/bin/tsc → True
node_modules/.pnpm 目录数 → 1294
```

主仓仍在 `main`，与 `origin/main` 对齐。实验分支没有删除。

2026-12-05 用户确认这批目录应物理删除。`rmdir /s /q` 后，前缀 `wt-*-20261205-025352` 的剩余计数为 0。主仓 `node_modules` 未作为删除目标。

2026-12-05 随后按同一授权删掉剩下的 4 个目录：`r58-.nuxt-20261203-201711`、`r58-.output-20261203-201711`、`r58-center-.nuxt-20261203-203510`、`r58-center-.output-20261203-203510`。`Get-ChildItem` 该隔离区已无子项。
