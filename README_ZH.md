# Agent Skill Quality Suite（Agent 技能质检与工程套件）

[English](README.md) | [简体中文](README_ZH.md)

面向 AI 编程与通用 Agent（Claude Code、OpenAI Codex、Cursor、Gemini CLI 等兼容 `SKILL.md` 规范的生态）的**安全审计、确定性评测、架构导师与第一性原理升维**四件套。

仓库内所有技能均采用**渐进式披露架构**（精简 `SKILL.md` + 按需加载 `references/` + 零外部依赖的 Python 3 标准库确定性门禁脚本，全部内置 `--selftest` 自检）。

## 包含技能

| 技能名称 | 核心用途 | 确定性校验脚本 |
| :--- | :--- | :--- |
| **`skill-security-auditor`** | 第三方 Skill / 脚本 / MCP 配置安装前安全安检门禁（排查提示词注入、Unicode/Base64/AST 混淆、高危 Shell 逃逸、`toolAliases` 绕过与插件侧载）。 | `scripts/static_scan.py`（内置 23 项 `--selftest`） |
| **`skill-eval-bench`** | Skill 结构与字节数审计、触发词冲突检测、预注册三臂盲测消融（`/no-prose`）与 v1-vs-v2 防退化回归门禁。 | `scripts/eval_skill_bench.py`（内置 `--selftest`） |
| **`architect-mentor`** | 面向自然语言编程用户的架构对齐、技术黑话词典、深模块蓝图与防重复副作用交接门禁。 | `scripts/arch_blueprint_gate.py`（内置 12 项 `--selftest`） |
| **`be-ambitious`** | 第一性原理任务升维（Altitude/Depth/Range）、动态方法矩阵、四角色跨模型盲审与权限隔离门禁。 | `scripts/ambition_plan_gate.py`（内置 5 项 `--selftest`） |

## 快速开始

### 1. 安装到你的 Agent 技能目录

克隆仓库并将所需技能复制到对应客户端的 `skills/` 目录（如 `.claude/skills/`、`.codex/skills/` 等）：

```bash
git clone https://github.com/<your-username>/agent-skill-quality-suite.git
cp -r agent-skill-quality-suite/skills/* ~/.claude/skills/
```

### 2. 本地一键运行全部确定性门禁自检（仅需 Python 3 标准库）

```bash
PYTHONDONTWRITEBYTECODE=1 python3 skills/skill-security-auditor/scripts/static_scan.py --selftest
PYTHONDONTWRITEBYTECODE=1 python3 skills/skill-eval-bench/scripts/eval_skill_bench.py --selftest
PYTHONDONTWRITEBYTECODE=1 python3 skills/architect-mentor/scripts/arch_blueprint_gate.py --selftest
PYTHONDONTWRITEBYTECODE=1 python3 skills/be-ambitious/scripts/ambition_plan_gate.py --selftest
```

### 3. 示例：安装第三方 Skill 前先做安全扫描

```bash
PYTHONDONTWRITEBYTECODE=1 python3 skills/skill-security-auditor/scripts/static_scan.py /path/to/untrusted-skill --fail-on-amber
```

## 仓库目录

```text
agent-skill-quality-suite/
├── LICENSE
├── README.md
├── README_ZH.md
└── skills/
    ├── skill-security-auditor/
    ├── skill-eval-bench/
    ├── architect-mentor/
    └── be-ambitious/
```

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。
