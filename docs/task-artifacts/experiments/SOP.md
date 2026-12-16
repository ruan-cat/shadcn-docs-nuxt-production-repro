# 标准复现 SOP 与自检流程

背景与污染态对照见 [总检报告 §3.2–3.3](../../reports/2026-10-17-branch-pr-fault-reproduction-audit.md)。以下流程适用于当前 Nuxt 4 control，Nuxt 3 实验见 [历史归档](../archive/nuxt3-program/README.md)。实验台账门见 [experiment-ledger-sop](../../../.agents/skills/experiment-ledger-sop/SKILL.md)。

## 环境前提

- 此前的本机复现使用 Windows / Node 22.23.1 / pnpm 10.33.0。新复现的工具链以 [根清单](../../../package.json) 为准。构建、清理、启服都在前台串行执行。同一工作区禁止并行写入 `.output` 或 `.nuxt`。被 `SAFE_DELETE_BULK_CONFIRM_REQUIRED` 拦截时停下来定位，按本 SOP 改名隔离。
- 开工前确认 Git 工作区干净、目标分支和唯一变量已明确，再独立检查 `.pnpm` 虚拟 store、`apps/docs/node_modules/nuxt/bin/nuxt.mjs` 和 `packages/shared-core/node_modules/typescript/bin/tsc`。上次报告的环境状态不能代替此次检查。

## 0.5 node_modules 隔离与重建 SOP（切分支专用）

> **第 0 步 = 体检**，本节 = **治疗**。体检不过 → 走本节；体检通过 → **不要动** `node_modules`。
> 本节命令均为 **Windows PowerShell 5.1** 语法。

### 0.5.1 判定门：先决定"要不要动"，健康就别动

本仓是 pnpm monorepo：`node_modules/.pnpm`（虚拟 store，**实测健康值 1209 个目录**）+ 根 `node_modules/.pnpm/node_modules`（隐藏提升层，**实测 843 项，属正常布局**）+ 每个 workspace 包自己的 `node_modules`（`apps/api`、`apps/docs`、`packages/shared-core`、`packages/ui`，共 4 个）。

```powershell
# ① 虚拟 store 规模：期望 ≈1209（≥1000）；== 1 或几十 = 扁平/hoisted 破损
(Get-ChildItem 'node_modules/.pnpm' -Directory -Force -ErrorAction SilentlyContinue).Count

# ② 两个关键可执行文件：任一为 False 即破损
Test-Path 'apps/docs/node_modules/nuxt/bin/nuxt.mjs'
Test-Path 'packages/shared-core/node_modules/typescript/bin/tsc'

# ③ 当前分支有没有动 linker 设置（这会让布局不可信）
git diff main -- pnpm-workspace.yaml
Select-String -Path 'pnpm-workspace.yaml' -Pattern 'nodeLinker|node-linker|publicHoistPattern|public-hoist-pattern' -Encoding UTF8

# ④ 上一轮隔离目录是否还在（还在 = 上一轮没收尾）
Get-ChildItem -Directory -Filter 'node_modules.stale-*' -ErrorAction SilentlyContinue | Select-Object -ExpandProperty Name
```

| 体检结果                                 | 判定                                                  | 动作                                |
| ---------------------------------------- | ----------------------------------------------------- | ----------------------------------- |
| ① ≥1000（≈1209）且 ② 全 True 且 ③ 无输出 | **健康**                                              | **不要动 `node_modules`**，直接开工 |
| ① == 1 或远小于 1000                     | 扁平/hoisted 破损（典型：`nodeLinker: hoisted` 残留） | 走 0.5.2 隔离重建                   |
| ② 任一 False                             | 链接悬空 / 布局破损                                   | 走 0.5.2 隔离重建                   |
| ③ 有输出                                 | 该分支改过 linker，布局与 main 不可比                 | 走 0.5.2 隔离重建                   |
| ④ 非空                                   | 上一轮没收尾                                          | 先按 0.5.5 处置，再重新体检         |

**为什么"健康就别动"**：本仓实测 **warm store 重装约 21s，但冷 store 可达 12min+**；更关键的是——重装会**掩盖真实故障**：若根因在应用层/上游依赖，被重装冲掉后就再也复现不出来了。所以"每次切分支都重装"是**错误习惯**，本节只在体检判定为不可信时才动手。

### 0.5.2 隔离：改名移出，**绝不删除**

**为什么不能 `Remove-Item`**：① 本仓硬安全策略会拦截批量删除（`.gitignore` 第 24 行注释已登记：safe-delete 守卫对 >50 文件的删除要求确认，trash 对巨型目录会超时中止）；② 隔离目录是**伪故障的可回溯证据**——出事时要把"污染态"和"干净态"摆在一起对照。

**`node_modules` 有 5 个，缺一不可**：只移根目录是不够的。实测 `apps/docs/node_modules/nuxt` 是 **Junction（绝对路径）**，Target 直指根虚拟 store。

根 `node_modules` 一改名，这个**绝对路径**就悬空了 → 正好复现出 `Cannot find module 'nuxt/bin/nuxt.mjs'` 那种假故障。所以 5 个必须**一起移**。

```powershell
# —— 隔离（全程前台；Move-Item = 同卷重命名，秒级完成）——
$stamp = (Get-Date).ToString('yyyyMMdd-HHmmss')
$br    = ((git rev-parse --abbrev-ref HEAD) -replace '[^A-Za-z0-9._-]', '-')   # 分支名净化
$tag   = "stale-$br-$stamp"

# (1) 根 node_modules：虚拟 store .pnpm + 隐藏提升层 .pnpm/node_modules 都在里面
Move-Item -LiteralPath 'node_modules' -Destination "node_modules.$tag"

# (2) 4 个 workspace 包的 node_modules：绝对 junction 指向根 .pnpm，必须一起移
foreach ($pkg in @('apps/api','apps/docs','packages/shared-core','packages/ui')) {
  if (Test-Path -LiteralPath "$pkg/node_modules") {
    Move-Item -LiteralPath "$pkg/node_modules" -Destination "$pkg/node_modules.$tag"
  }
}
```

**命名必须是 `node_modules.stale-*`**（`.gitignore` 实测，判定依据用 `git check-ignore -v --no-index`）：

```text
.gitignore:1:node_modules            node_modules                    ← 忽略
.gitignore:24:node_modules.stale-*   node_modules.stale-r05-20261030  ← 忽略（根级）
.gitignore:24:node_modules.stale-*   apps/docs/node_modules.stale-…   ← 忽略（包级）
                                     node_modules.broken-20261030    ← 不忽略 → 污染 git status
                                     node_modules.stale              ← 不忽略（后缀不能为空）
                                     dist.pre-fix / dist.local-fix  ← 不忽略（`dist` 规则只匹配名为 dist 的项）
```

`.gitignore` 原文相关行：

```text
node_modules            ← 第 1 行
dist                    ← 第 8 行
node_modules.stale-*    ← 第 24 行
```

> 第 2 步完整隔离根目录和四个包的 `node_modules`。

### 0.5.3 重建

```powershell
# —— 必须在仓库根（workspace root）执行，timeout 上限 600s ——
pnpm install --frozen-lockfile
if ($LASTEXITCODE -ne 0) { Write-Output "install 失败 exit=$LASTEXITCODE —— 禁止继续，见下方归因" }
```

失败时**分类归因，不要盲目重试、更不要跳过复验**：

| 报错                                             | 归因                      | 处置                                                                                                                                                 |
| ------------------------------------------------ | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ERR_PNPM_OUTDATED_LOCKFILE`                     | lockfile 与分支不匹配     | 先确认 lockfile 变化**是不是本实验的变量**；是变量才允许 `--no-frozen-lockfile` 并把 lockfile diff 记入档案；不是变量 → 分支状态不对，回干净基线重来 |
| `ERR_PNPM_IGNORED_BUILDS` / `blockExoticSubdeps` | pnpm 10+ 拦截依赖构建脚本 | 属**依赖解析**问题，不是 `node_modules` 布局问题；按需在 `pnpm-workspace.yaml` 显式声明 `onlyBuiltDependencies` 并记入档案                           |
| store 损坏 / 网络超时                            | pnpm store 侧问题         | 先 `pnpm store status` 定位；确需清理 store 时同样**改名隔离**，不要 `Remove-Item`                                                                   |

> 冷 store 场景重装可达 12min+，timeout 必须拉长并**串行**跑，不得与其它实验并发。

### 0.5.4 复验：**全绿才准开工**

```powershell
# ① 虚拟 store 规模：期望 ≈1209（≥1000）
(Get-ChildItem 'node_modules/.pnpm' -Directory -Force -ErrorAction SilentlyContinue).Count
# ② 关键可执行文件：均须 True
Test-Path 'apps/docs/node_modules/nuxt/bin/nuxt.mjs'
Test-Path 'packages/shared-core/node_modules/typescript/bin/tsc'
# ③ 包级 node_modules 已重建
Test-Path 'apps/docs/node_modules'
# ④ pnpm 状态文件已生成
Test-Path 'node_modules/.modules.yaml'
# ⑤ 隔离目录已就位（名字都应是 node_modules.stale-*）
Get-ChildItem -Directory -Filter 'node_modules.stale-*' -ErrorAction SilentlyContinue | Select-Object -ExpandProperty Name
```

- 任一项不过 → **不许开工**，回 0.5.2 重来。
- `node_modules/.pnpm/node_modules`（隐藏提升层，实测 843 项）**存在是正常的**，别去动它，也别把它当成污染标记。

### 0.5.5 收尾：隔离目录怎么处置

**仍然不删——移出仓库**（同卷重命名，秒级；跨卷会退化成 copy+delete，几千文件极慢）：

```powershell
# 隔离区：与仓库同卷、仓库之外
$quarantine = 'D:\code\ruan-cat\_repro-nm-quarantine'
New-Item -ItemType Directory -Force -Path $quarantine | Out-Null

# 根级 stale 目录
Get-ChildItem -Directory -Filter 'node_modules.stale-*' -ErrorAction SilentlyContinue | ForEach-Object {
  Move-Item -LiteralPath $_.FullName -Destination (Join-Path $quarantine $_.Name)
}
# 包级 stale 目录（加父目录名防重名）
Get-ChildItem -Path 'apps','packages' -Directory -Filter 'node_modules.stale-*' -Recurse -Depth 1 -ErrorAction SilentlyContinue | ForEach-Object {
  Move-Item -LiteralPath $_.FullName -Destination (Join-Path $quarantine ("$($_.Parent.Name)-$($_.Name)"))
}
```

| 时机                                                             | 动作                                                                                                |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| 单变量实验的"污染态 vs 干净态"对照**还没跑完**                   | **保留**，别动                                                                                      |
| 该隔离目录是上一轮伪故障的**回溯证据**（对应 `R{xx}.md` 待复核） | **保留**到档案结案                                                                                  |
| 对照跑完 + 结论已写入 `R{xx}.md` + QUEUE/FINDINGS 已同步         | 移出仓库进隔离区                                                                                    |
| 物理删除                                                         | **交给用户 / 主代理**（`.gitignore:24` 注释已登记"等用户批量删除确认后物理清理"）。agent 侧一律不删 |

收尾后重跑 `git status --short`：**必须干净**——出现未忽略的 `node_modules.stale-*` / `dist.pre-fix` 之类残留，说明命名或位置错了。

### 0.5.6 禁止事项清单

- **不得手改 `node_modules` 里的文件当修复**（基线纪律已定）。内容模块 / app 依赖的问题必须在 **app 层或上游**解决；改 `node_modules` 会被下一次 `pnpm install` 悄悄抹掉。
- **不得把 `node_modules` 的问题当成应用层 bug 去改业务代码**。先按 0.5.1 判定：是布局问题就重建，是应用问题才改代码——顺序反了会造出"改了一堆代码但根因在环境"的假修复。
- **不得在同一工作区并发跑构建**（会污染 `.output` / `.nuxt` 产物，实验结论失效）。切分支实验必须**串行**。
- **不得用 `Remove-Item -Recurse -Force` 之类永久删除命令**（会被运行时硬安全策略拦截）。一律 `Move-Item` 改名隔离。
- **不得因为 `pnpm install` 报错就静默跳过复验**。报错就停，按 0.5.3 归因。
- **不得在健康态下"预防性"重装**（理由见 0.5.1 末段）。
- **不得用 `Copy-Item` 代替 `Move-Item`** 做隔离（会复制几千文件，且 junction 语义被破坏）。

### 0.5.7 Windows / PowerShell 5.1 实测坑（本机 `windows-powershell 5.1.19041.6456`）

- `Get-Content` / `Select-String` 读 UTF-8 文件**必须显式 `-Encoding UTF8`**。PS 5.1 默认按系统 ANSI 代码页读无 BOM 的 UTF-8 → 中文乱码；**更阴的是中文正则会静默匹配失效**（不报错，只是匹配不到），极易误判成"配置没写"。
- PS 5.1 **不支持 `&&` / `||`**。用 `;` 分隔 + 检查 `$LASTEXITCODE`。
- **禁止嵌套 `powershell -NoProfile -Command "..."`**：外层会先吃掉 `$var`（`$stamp` 变空串 → 隔离目录名残缺）。直接在当前 shell 执行。
- `Remove-Item` 被运行时硬安全策略拦截 → 一律改用 `Move-Item` 隔离。
- `.gitignore` 的 `dist` 规则**不匹配** `dist.pre-fix` / `dist.local-fix`。同理，`node_modules.broken-*`、`node_modules.stale`（无后缀）也**不被忽略** → 隔离目录只能用 `node_modules.stale-<分支>-<日期>`。
- `Move-Item` 目标已存在会失败（`node_modules.stale-xxx` 重名）→ 换 `$stamp` 重跑，别退化成删除。
- `Get-ChildItem -Filter` 配 `-Directory` 才只出目录；跨目录扫包级残留用 `-Recurse -Depth 1`（`apps`、`packages` 各一层）。
- 路径含中文/空格时一律用 `-LiteralPath`，避免通配符误伤。
- **从 Git Bash 调 `powershell -NoProfile -Command "…$var…"` 同样会被 bash 先吃掉 `$var`**（§0.5.5 搬移脚本实测：`$q`/`$before` 全变空串、命令散架）→ 多语句 PowerShell 一律先写成 `.ps1`（放 `%TEMP%`，不放仓库）再 `powershell -NoProfile -ExecutionPolicy Bypass -File` 执行。
- **本仓构建日志含 ANSI 色码，`grep` 按 binary 处理且静默零输出**（`tail` 能看到 `✨ Build complete!` 而 `grep -E` 无结果，不报错）→ 对 `%TEMP%\r{xx}-*.log` 提取信号一律加 `-a`。

### 0.5.8 自检清单（复制到会话里逐条打勾，全绿才准开工）

- [ ] `.pnpm` 目录数 ≈ 1209（≥1000），不是 1、不是几十
- [ ] `apps/docs/node_modules/nuxt/bin/nuxt.mjs` 存在
- [ ] `packages/shared-core/node_modules/typescript/bin/tsc` 存在
- [ ] `git diff main -- pnpm-workspace.yaml` 无输出（无 `nodeLinker` / `node-linker` / `publicHoistPattern` / `public-hoist-pattern`，camelCase 与 kebab **双拼写**都要查）
- [ ] 根 + `apps/api` + `apps/docs` + `packages/shared-core` + `packages/ui` 共 5 个 `node_modules` 都在，链接不悬空
- [ ] 本轮隔离目录已登记（名称 + 去向），命名全是 `node_modules.stale-*`
- [ ] `git status --short` 干净（无未忽略的 `node_modules.stale-*` / `dist.pre-fix` 残留）
- [ ] 构建**串行**执行，未与其它 agent / 实验并发

## 标准流程（7 步）

1. 从当前 clean `main` 建实验分支或切到预定干净实验分支，记录 control SHA 和唯一变量。
2. 按 §0.5 检查依赖。布局不可信时把根和四个包的依赖目录一起改名隔离。
3. 在仓库根完成必要的 `pnpm install --frozen-lockfile` 并复验。保证被测分支的锁文件与依赖布局匹配。
4. 串行运行 `pnpm build:packages` 和 `pnpm --filter @repro/docs build`，或执行实验预设的冷构建；记录各步的实际退出码、超时和缓存命中。默认构建超时 480s，必要时可增大。R18/R19 首轮的 exit 124 是超时信号，不能当作故障结论。
5. 启动 `node apps/docs/.output/server/index.mjs`，先看 `Listening`，再做真实 Content cache/search、HTTP 响应体与专属路由断言，核对依赖解析、产物闭包与 Windows/Linux 差异。HTTP 200 可为假阳性（F47），结论与 CI 对照。记录真实日志原文，明确实测、推断和未覆盖的平台。
6. 按台账技能立即完善 `R{xx}.md` 的执行表与 `candidate` / `verified`、[QUEUE](QUEUE.md)、[FINDINGS](FINDINGS.md)以及 [证据索引](../../../evidence/README.md)。保存原始日志关键原文，交叉引用编号逐字核对；有实验分支时在同批更新 [BRANCH-MERGE-EVALUATION](BRANCH-MERGE-EVALUATION.md) §2。分支落档时，main 的 QUEUE/FINDINGS 随同步档案的同批提交更新。
7. 回到 `main`，按 F36 只查本仓路径的孤儿 Node 进程，记录 PID 和命令行。切回分支不会还原被 Git 忽略的依赖。如果实验改变 linker 或 hoist，必须隔离并重装后复验默认 symlink 布局。收尾时按 §0.5.5 移出隔离目录，复核 Git 状态。

## 异常与验收边界

- 首轮出现 `exit 1 + Invalid URL` 判废，按现行 control 建干净新分支做污染态和 clean 态对照。保留原始信号，勿复用污染分支，勿为通过契约修改单变量。OOM / 长尾实验（如 R20–R26）必须设超时并串行运行。
- [基线安全契约](../../../tests/baseline-safety.test.mjs)用纯文本检查四种拼写：`nodeLinker: hoisted`、`node-linker: hoisted`、`publicHoistPattern`、`public-hoist-pattern`。pnpm 10.33.0 的实证为 camelCase 可读，kebab-case 警告并忽略。双拼写用于纵深防御。pnpm 对危险的 camelCase 键可能无警告，契约命中仍违约。
