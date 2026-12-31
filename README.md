# HTML-to-Native App Build Skill

This repository provides a reusable, agent-oriented workflow for converting a supplied HTML/CSS/JavaScript application into a genuine native Android or Windows application while preserving its original UI and behavior.

## Start here

1. Read the complete [SKILL.md](SKILL.md). It is the mandatory migration procedure and source-of-truth policy.
2. Read [AGENTS.md](AGENTS.md) for the repository-wide coding-agent instructions.
3. Give your coding agent this repository URL and the target application's Git repository URL.
4. Run the [one-click migration prompt](prompts/ONE_CLICK_RUN_PROMPT.md).
5. Copy [PROJECT_SPEC_TEMPLATE.md](templates/PROJECT_SPEC_TEMPLATE.md) to the target project as PROJECT_SPEC.md when project-specific choices need recording.

## What the agent must do

- Inspect the entire target repository and identify its HTML entry point, CSS, JavaScript, assets, behavior notes, screenshots, and animation references.
- Preserve the original HTML/CSS/JavaScript and user assets as read-only inputs.
- Recreate the same UI and behavior in real native Android or Windows code. WebView/WebView2/Electron are not acceptable shortcuts.
- Implement every screen and interactive control, then build, test, compare, identify gaps, fix, and repeat.
- Keep a traceability matrix and produce an honest final completion report.
- Never claim complete when required checks are failing, blocked, or unverified.

## Package layout

- SKILL.md — full agent workflow and non-negotiable rules.
- AGENTS.md — coding-agent entry point.
- CLAUDE.md — Claude Code entry point.
- .github/copilot-instructions.md — GitHub Copilot repository instructions.
- prompts/ONE_CLICK_RUN_PROMPT.md — reusable one-shot task prompt.
- templates/ — project specification, behavior notes, and acceptance checklist.

## Important limitation

A skill is an instruction set, not a remote build service. Each AI agent still needs GitHub/repository permissions, file editing and shell access, the required SDK/build tools, and a suitable emulator or device for the relevant tests. Missing capabilities must be reported as blocked or pending, never simulated or marked passed.
