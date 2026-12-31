# HTML-to-Native App Build Skill

This repository provides a reusable, agent-oriented workflow for converting a supplied HTML/CSS/JavaScript application into genuine native Windows, Android, iOS, and macOS apps while preserving its original UI and behavior.

## Start here

1. Read the complete [SKILL.md](SKILL.md). It is the mandatory migration procedure and source-of-truth policy.
2. Read [AGENTS.md](AGENTS.md) for the repository-wide coding-agent instructions.
3. Give your coding agent this repository URL and the target application's Git repository URL.
4. The agent first asks which platform(s) to build: Windows, Android, iOS, or macOS. It waits for your answer before changing the target repository.
5. Run the [one-click migration prompt](prompts/ONE_CLICK_RUN_PROMPT.md); after you select the platform, the agent proceeds with migration.
6. Copy [PROJECT_SPEC_TEMPLATE.md](templates/PROJECT_SPEC_TEMPLATE.md) to the target project as PROJECT_SPEC.md when project-specific choices need recording.

## What the agent must do

- Inspect the entire target repository and identify its HTML entry point, CSS, JavaScript, assets, behavior notes, screenshots, and animation references.
- Preserve the original HTML/CSS/JavaScript and user assets as read-only inputs.
- Recreate the same UI and behavior in genuine native code for every selected Windows, Android, iOS or macOS target. WebView/WebView2/Electron are not acceptable shortcuts.
- Implement every screen and interactive control, then build, test, compare, identify gaps, fix, and repeat.
- Keep a traceability matrix and produce an honest final completion report.
- Never claim complete when required checks are failing, blocked, or unverified.

## Package layout

- SKILL.md — full agent workflow and non-negotiable rules.
- AGENTS.md — coding-agent entry point.
- CLAUDE.md — Claude Code entry point.
- .github/copilot-instructions.md — GitHub Copilot repository instructions.
- prompts/ONE_CLICK_RUN_PROMPT.md — reusable one-shot task prompt.
- templates/ — project specification, behavior, requirement matrix, failure triage, platform tests, acceptance and final report.
- docs/ — engineering foundations, platform guides, HTML mapping, troubleshooting, testing/security and official research.

## Platform/package note

DMG is a macOS disk-image distribution package, not a separate OS. A DMG request means build a native macOS .app and, when Mac tooling is available, package it into a .dmg. iOS builds and macOS packaging/runtime checks may require a macOS/Xcode runner and Apple signing setup.

## Important limitation

A skill is an instruction set, not a remote build service. Each AI agent still needs GitHub/repository permissions, file editing and shell access, the required SDK/build tools, and a suitable emulator or device for the relevant tests. Missing capabilities must be reported as blocked or pending, never simulated or marked passed.


## Deep engineering research (v2.0.0)

- [ENGINEERING_FOUNDATIONS.md](docs/ENGINEERING_FOUNDATIONS.md)
- [PLATFORM_FRAMEWORK_DECISION.md](docs/PLATFORM_FRAMEWORK_DECISION.md)
- [PLATFORM_WINDOWS.md](docs/PLATFORM_WINDOWS.md)
- [PLATFORM_ANDROID.md](docs/PLATFORM_ANDROID.md)
- [PLATFORM_IOS.md](docs/PLATFORM_IOS.md)
- [PLATFORM_MACOS.md](docs/PLATFORM_MACOS.md)
- [HTML_TO_NATIVE_MAPPING.md](docs/HTML_TO_NATIVE_MAPPING.md)
- [TROUBLESHOOTING_PLAYBOOK.md](docs/TROUBLESHOOTING_PLAYBOOK.md)
- [TESTING_RELEASE_SECURITY.md](docs/TESTING_RELEASE_SECURITY.md)
- [AGENT_EXECUTION_PROTOCOL.md](docs/AGENT_EXECUTION_PROTOCOL.md)
- [RESEARCH_SOURCES.md](docs/RESEARCH_SOURCES.md)

The agent must read the selected platform guide, diagnose errors from root-cause logs, make minimal fixes and rerun failing/regression tests. The official research source index is maintained in docs/RESEARCH_SOURCES.md; current policies must be rechecked before each migration.