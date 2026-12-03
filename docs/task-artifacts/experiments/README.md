# 实验执行管理体系（总入口）

本目录是实验执行层：负责已完成实验的记录、复现自检与发现沉淀。Nuxt 3 纲领已归档，未完成项不再从 [pr-roadmap.md](../pr-roadmap.md) 接任务。归档入口：[archive/nuxt3-program/README.md](../archive/nuxt3-program/README.md)。新实验从 `experiments/control.json` 的 Nuxt 4 快照设计。

## 文件导航

| 文件                           | 职责                                                                                                                                                                                     |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [QUEUE.md](./QUEUE.md)         | 任务清单看板：已完成 / 待重测 / 未启动，执行队列排序与 DoD                                                                                                                               |
| [SOP.md](./SOP.md)             | 标准复现 SOP + 复现自检流程（执行前/中/后清单、异常处理）                                                                                                                                |
| [FINDINGS.md](./FINDINGS.md)   | 关键技术发现台账（带实证证据的横向发现）                                                                                                                                                 |
| [_TEMPLATE.md](./_TEMPLATE.md) | 单实验档案模板（R{xx}.md 以此为骨架）                                                                                                                                                    |
| R{xx}.md                       | 单实验档案。已完成：[R02](./R02.md)、[R03](./R03.md)、[R04](./R04.md)、[R05](./R05.md)；**R09 以 PR #14 固化（无独立档案，见 [QUEUE.md](./QUEUE.md) 表 1）**；其余待实验执行后按模板新建 |
| [../HANDOFF.md](../HANDOFF.md) | 会话交接入口：memorix 取回命令 + 本阶段推进状态 + 遗留清单（新会话先读这份）                                                                                                             |

## 使用流程（三步）

1. **执行前**：读 [QUEUE.md](./QUEUE.md) 确定本次要执行的实验及其队列位置、执行平台与风险。
2. **执行中**：按 [SOP.md](./SOP.md) 执行复现（隔离 node_modules → frozen install → build → 冒烟），逐项过自检清单。
3. **执行后**：结果写入 R{xx}.md 档案，并同步更新 [QUEUE.md](./QUEUE.md) 状态与 [FINDINGS.md](./FINDINGS.md)（有横向价值的新发现）。

## 与既有文档的关系

- **设计层（已归档）**：[pr-roadmap.md](../pr-roadmap.md)、[failure-catalog.md](../failure-catalog.md)、[status-matrix.md](../status-matrix.md) 保留 Nuxt 3 纲领的原设计。新任务不从这三份文件接。归档入口见上文。
- **审计层（事实来源）**：[总检报告](../../reports/2026-10-17-branch-pr-fault-reproduction-audit.md)（2026-10-17）是本轮复现的 SOP 原始出处与队列排序依据（其 §3.3 / §4 / §5），本层文档从其扩展而成。
- **执行层（本目录，可写）**：R{xx}.md 档案承接实验证据；QUEUE.md 回写执行进度；FINDINGS.md 沉淀跨实验方法论发现（如隐藏提升层伪信号、bulk-delete 守卫约束）。
- **原则层**：实验执行仍受 [任务工件总入口](../README.md) 的四项重要原则约束（绿色 main 为 control、单变量、不归咎单一上游、build green 不是验收）。
