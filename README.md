# Lightweight Agent Workflow (v2)

一套融合 `pstack`、`mattpocock/skills` 与跨 Agent 委派实践的极简工程工作流。设计核心：**约束结果、权限和证据，逐步放开实现过程**；零长期文档漂移、最小上下文占用、支持跨会话与多子代理协同（适配 Codex、Pi、T3 Code、Cursor、Claude Code）。

## 目录结构

```text
lightweight-agent-workflow/
├── AGENTS.md                                           # 常驻根规则（仅验证命令 + 通用委派契约，不含业务知识）
├── GLOSSARY.md                                         # 领域词典（按需读取，在 /align 中顺手维护）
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
    └── principle-redesign-from-first-principles/SKILL.md # 保留自 pstack（严格手动或经人工确认后触发）
```

## 快速部署

1. **项目根目录**：将 `AGENTS.md`、`GLOSSARY.md`、`docs/adr/` 和 `.tasks/0000-template.md` 复制到项目根目录；把 `AGENTS.md` 中的占位命令替换为真实命令，并在 `.gitignore` 中添加 `.tasks/*` 与 `!.tasks/0000-template.md`（避免临时任务状态误提交）。
2. **技能目录**：将 `skills/` 下的 6 个目录复制到你所用工具的技能目录（全局或项目级均可）：
   - Codex / 通用标准：`.agents/skills/` 或 `~/.codex/skills/`
   - Pi：`~/.pi/agent/skills/` 或项目 `.pi/skills/`
   - Claude Code：`.claude/skills/` 或 `~/.claude/skills/`
   - Cursor：`.cursor/skills/`
3. **跨工具说明**：全部 6 个技能均设置 `disable-model-invocation: true`，平时零上下文消耗。流程内引用 `principle-*` 时采用直接读取文件（Read）而非嵌套调用斜杠命令，确保在 T3 Code、Codex、Pi、Claude Code 与 Cursor 上行为一致。

## 任务分级与按需启用

- **单文件十几行内小修**：直接主对话改完并跑既有测试，跳过全部技能。
- **常规单会话跨文件任务**：依次触发 `/align` → `/implement` → `/wrap-up`（无需创建 `.tasks/` 文件，也无需 `/orchestrate`）。
- **跨会话或 2+ 子代理并行任务**：`/align` 收尾时落盘 `.tasks/<task-id>.md`，按需触发 `/orchestrate` 协调多子代理与 worktree，最终统一走 `/wrap-up` 合并清理并删除临时任务文件。
