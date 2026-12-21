# Agent Skill Quality Suite

[English](README.md) | [简体中文](README_ZH.md)

Production-grade **security auditing, deterministic benchmarking, architecture mentoring, and first-principles reframing** skills for AI coding agents (Claude Code, OpenAI Codex, Cursor, Gemini CLI, and compatible `SKILL.md` ecosystems).

Every skill in this repository follows **4-layer progressive disclosure** (lean `SKILL.md` + on-demand `references/` + zero-dependency Python 3 `scripts/` with built-in `--selftest`).

## Included Skills

| Skill | Purpose | Deterministic Gate Script |
| :--- | :--- | :--- |
| **`skill-security-auditor`** | Pre-installation security gate for third-party `SKILL.md`, scripts, and MCP configs (Unicode/Base64/AST evasion, destructive shell escapes, `toolAliases` Bash bypass, plugin sideloading). | `scripts/static_scan.py` (23-case `--selftest`) |
| **`skill-eval-bench`** | Hygiene & byte-size text audit, trigger/collision check, pre-registered 3-arm blind ablation (`/no-prose`), and v1-vs-v2 regression gate. | `scripts/eval_skill_bench.py` (`--selftest`) |
| **`architect-mentor`** | Architecture alignment, jargon-to-plain-language glossary, Deep Modules blueprint, and crash-safe handoff gate for natural-language / vibe-coding workflows. | `scripts/arch_blueprint_gate.py` (12-case `--selftest`) |
| **`be-ambitious`** | Reframe surface tasks with Altitude/Depth/Range, dynamic method selection, 4-role cross-model blind review, and governance isolation. | `scripts/ambition_plan_gate.py` (5-case `--selftest`) |

## Quick Start

### 1. Install into Your Agent Workspace

Copy any skill folder (or all four) into your agent's skills directory (for example `.claude/skills/`, `.codex/skills/`, or your custom skills path):

```bash
git clone https://github.com/<your-username>/agent-skill-quality-suite.git
cp -r agent-skill-quality-suite/skills/* ~/.claude/skills/
```

### 2. Verify All Deterministic Gates Locally (Zero External Dependencies)

```bash
PYTHONDONTWRITEBYTECODE=1 python3 skills/skill-security-auditor/scripts/static_scan.py --selftest
PYTHONDONTWRITEBYTECODE=1 python3 skills/skill-eval-bench/scripts/eval_skill_bench.py --selftest
PYTHONDONTWRITEBYTECODE=1 python3 skills/architect-mentor/scripts/arch_blueprint_gate.py --selftest
PYTHONDONTWRITEBYTECODE=1 python3 skills/be-ambitious/scripts/ambition_plan_gate.py --selftest
```

### 3. Example: Audit a Third-Party Skill Before Installing

```bash
PYTHONDONTWRITEBYTECODE=1 python3 skills/skill-security-auditor/scripts/static_scan.py /path/to/untrusted-skill --fail-on-amber
```

## Repository Structure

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

## License

Released under the [MIT License](LICENSE).
