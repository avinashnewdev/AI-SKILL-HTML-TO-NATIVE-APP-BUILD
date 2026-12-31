# One-click native migration prompt

Use the HTML-to-Native App Migration Skill in this repository as the mandatory procedure.

Target application repository: [PASTE TARGET GIT REPOSITORY URL]
Platform selection: ASK ME FIRST unless I already explicitly selected one or more platforms in this conversation.

## First action — ask and wait

Before cloning, inspecting, branching, editing, building, or converting the target application repository, ask:

**"Aap HTML app ko kis platform ke liye Native App banana chahte hain? Ek ya ek se zyada select karein:
- Windows Desktop — .exe / .msi / .msix
- Android — .apk / .aab
- iOS (iPhone/iPad) — .ipa / Xcode archive
- macOS (Mac) — .app application; optional .dmg distribution package

Aap kaunsa platform chahte hain?"**

Wait for the answer. Do not start target-repository work until the user selects. If the user has already clearly selected platform(s), do not ask them to repeat it. Accept multiple platforms and build/test each separately. Explain that DMG is a macOS disk-image package: build a native macOS .app and package it in a .dmg when the tooling permits.

## Mandatory requirements after platform selection

- Read the full SKILL.md and all project requirements before coding.
- Treat the supplied HTML/CSS/JavaScript as the visual and behavior source of truth.
- Reproduce the original UI faithfully. Do not redesign, modernize, rearrange, rename, restyle, or change text, colors, typography, icons, assets, spacing, shapes, or animation behavior.
- Recreate every supplied feature and user interaction in native code for every selected platform.
- Do not use WebView, WebView2, Electron, or an embedded browser as a shortcut.
- Treat original source files, assets, behavior notes, screenshots, and animation references as read-only.
- Inspect the entire repository, discover the actual entry point and all dependencies, and infer missing details from source before asking questions.
- Work autonomously: create a migration branch, plan, implement, build, test, compare, identify gaps, fix, and repeat.
- Do not stop after writing a plan or after one successful build.
- Do not ask me to run commands you can run yourself.
- Never expose or commit secrets. Never force-push or rewrite history.
- Do not merge a PR unless I explicitly authorize merging and all required checks pass.
- Keep separate native build outputs and verification evidence for each selected platform.
- If a platform's SDK, runner, signing, provisioning, or device is unavailable, mark that part BLOCKED/PENDING; do not fake a build or claim success.

## Execution and delivery

Inspect all HTML, CSS, JavaScript, linked assets, user text, behavior descriptions, screenshot folders, and animation references. Identify target-specific native frameworks and available SDKs. Create a UI/behavior traceability matrix mapping every original requirement to native code and verification evidence.

Implement each selected target in a separate native output folder. Use platform-native controls, APIs, and animation systems. For browser-only features, implement native equivalents and document unavoidable differences without changing the visible design.

Run the real build, tests, lint, static analysis, security checks, startup checks, and UI comparisons where tools permit. Fix failures and regressions. Review the diff and prove that original source inputs remain unchanged.

Produce platform-appropriate packages where possible:
- Windows: .exe and/or .msi/.msix
- Android: .apk and/or .aab
- iOS: .ipa and/or Xcode archive
- macOS: .app and optional .dmg

Create reports/FINAL_COMPLETION_REPORT.md. At the end, report each selected platform separately with exact implementation paths, build/test commands and results, package paths, branch/commit/PR links, UI evidence, and every remaining blocked or unverified item.

Use COMPLETE only when all required checks actually pass for all selected targets. If device testing or a required tool is unavailable, state that clearly and use DEVICE VERIFICATION PENDING or PARTIALLY COMPLETE — BLOCKED as appropriate. Do not invent success or a completion percentage.


## Required v2.0.0 research references
Read docs/ENGINEERING_FOUNDATIONS.md, docs/PLATFORM_FRAMEWORK_DECISION.md, every selected docs/PLATFORM_*.md guide, docs/HTML_TO_NATIVE_MAPPING.md, docs/TROUBLESHOOTING_PLAYBOOK.md, docs/TESTING_RELEASE_SECURITY.md, docs/AGENT_EXECUTION_PROTOCOL.md and docs/RESEARCH_SOURCES.md. Use requirement traceability and failure triage templates. Re-check official SDK and store requirements. On any error, capture first causal log, classify, reproduce, make a minimal root-cause fix, rerun the failing test and regression suite.