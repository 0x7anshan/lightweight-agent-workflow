# Lightweight Agent Workflow

融合 `pstack`、`mattpocock/skills` 的极简工程工作流。

## 目录结构

```text
lightweight-agent-workflow/
├── AGENTS.md                                           # 常驻根规则（流程入口 + 委派契约 + 双语同步）
├── GLOSSARY.md                                         # 领域词典（按需读取，在 /align 中按需维护）
├── .tasks/
│   └── 0000-template.md                                # 复杂/跨会话/多代理临时任务状态模板（用完即删）
├── docs/
│   └── adr/
│       └── 0000-template.md                            # 极简 ADR 模板（只追加、按需查阅）
└── skills/
    ├── align/SKILL.md                                  # 阶段一：探索、复述假设、限幅追问、锁定验收标准
    ├── implement/SKILL.md                              # 阶段二：垂直切片、默认偏好与硬红线、策略熔断、全量独立验收
    ├── orchestrate/SKILL.md                            # 按需协调：仅在 2+ 子代理并行或跨切片依赖时手动启用
    ├── wrap-up/SKILL.md                                # 阶段三：清理 diff、改码重验、二犯下沉、清理临时任务
    ├── principle-minimize-reader-load/SKILL.md         # 保留自 pstack（流程内按需读取 + 可手动调用）
    ├── principle-redesign-from-first-principles/SKILL.md # 保留自 pstack（严格手动或经人工确认后触发）
    ├── how/SKILL.md                                    # 来自 pstack：讲清子系统如何运作（架构、运行流程、归属）
    ├── why/SKILL.md                                    # 来自 pstack：讲清设计取舍与原因（带引用）
    └── teach/SKILL.md                                  # 来自 pstack：串起 how + why 讲成一段通俗解释
```

## 任务分级与按需启用

- **单文件十几行内小修**：直接主对话改完并跑既有测试，跳过全部技能。
- **常规单会话跨文件任务**：依次触发 `/align` → `/implement` → `/wrap-up`（无需创建 `.tasks/` 文件，也无需 `/orchestrate`）。
- **跨会话或 2+ 子代理并行任务**：`/align` 收尾时落盘 `.tasks/<task-id>.md`，按需触发 `/orchestrate` 协调多子代理与 worktree，最终统一走 `/wrap-up` 合并清理并删除临时任务文件。
