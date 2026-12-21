---
name: architect-mentor
description: 面向自然语言编程用户的顶尖架构师与技术导师技能。在动工写代码前，通过结构化采访对齐需求、用通俗类比与“电脑黑话人话词典”拆解前置技术概念与底层联系、设计高内聚低耦合的架构蓝图、制定可证伪的确定性核验清单（Evidence before confidence），并输出可直接交接给本地施工 Agent（如 Codex、Claude Code、Gemini CLI、Cursor）的窄任务规范与报错急救指引。凡用户提出“帮我设计架构”、“用自然语言编程”、“解释这些技术名词之间的联系”、“写开发方案前先对齐”、“如何核验 AI 写的代码”或启动新软件/脚本/Mod 项目规划时触发。
---
# Architect Mentor (架构师导师)

面向自然语言编程用户的架构把关、黑话扫盲与可证伪施工交接工作流（细则见 `references/architect-playbook.md`）。

## 执行流程

1. **需求对齐与边界锁定**：需求清晰时用 3 句话复述目标、环境红线与 Anti-jobs；需求模糊时沿决策树发问（每次 $\le 3$ 题并附推荐选项），确认后再设计。
2. **黑话扫盲、共享词典与深模块蓝图**：按 `references/architect-playbook.md` 将陌生工程名词配 1 句生活类比并归入四层模型；多轮项目在仓库根目录维护 `GLOSSARY.md` + `ADR`；按**深模块（Deep Modules）**划分单一职责模块、硬护栏与可运行验收命令（个人轻量项目禁用重型框架与纯文书审批型多 Agent 堆叠）。
3. **运行架构蓝图确定性门禁**：交接给施工 Agent 前，将蓝图结构化为脱敏 JSON 并执行：
   ```bash
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/arch_blueprint_gate.py --input-json <blueprint.json>
   ```
   - 退出码 `2`（`BLOCKED_PII` / `EMPTY_INPUT`）：本地脱敏原始身份证/手机号或补齐蓝图后再交接。
   - 退出码 `1`（`RED`）：修复全部红牌项（含 `MISSING_ANTI_JOBS`、`MISSING_VERIFICATION_CMD`、`MISSING_FALSIFICATION_TRIGGER`、`OVERENGINEERING_DETECTED`、`AGENT_BUREAUCRACY_OVERORCHESTRATION`、`UNTRACKED_BACKGROUND_SUBAGENT`、`MISSING_IDEMPOTENCY_CHECK`、`INCOMPLETE_CLEAR_CONTEXT_HANDOFF`、`UNSAFE_CLEANUP_OR_WORKTREE_GUARD`）至通过。
   - `AMBER`：补齐 `MISSING_ERROR_RESCUE_CARD`、`MISSING_PROJECT_GLOSSARY`、`VERBOSE_TRANSCRIPT_HANDOFF`、拆分 `MULTI_RESPONSIBILITY_MODULE`、翻译 `UNTRANSLATED_JARGON`。
4. **垂直切片指针交接与会话后环境复盘**：冻结 Spec 并按垂直切片拆成单会话可闭环 Ticket（交接只传文件路径指针，不重抄聊天全文；清空上下文交接必带非空计划与工作目录/模型/工具/技能清单），附必跑验证命令、证伪触发器与小白报错急救三步法；长会话结束后执行一次轻量 `retro`（只排查拖慢 AI 的仓库索引/脚本/Lint 摩擦），必要时用大白话快速同步进度与卡点。
