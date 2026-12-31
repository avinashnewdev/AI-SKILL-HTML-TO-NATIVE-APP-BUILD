# One-click native migration prompt

Use the HTML-to-Native App Migration Skill in this repository as the mandatory procedure.

Target application repository: [PASTE TARGET GIT REPOSITORY URL]
Target platform: [ANDROID / WINDOWS / BOTH / AUTO]

Your task is to convert the complete application in the target repository into a genuine native app.

## Mandatory requirements

- Read the full SKILL.md and all project requirements before coding.
- Treat the supplied HTML/CSS/JavaScript as the visual and behavior source of truth.
- Reproduce the original UI faithfully. Do not redesign, modernize, rearrange, rename, restyle, or change text, colors, typography, icons, assets, spacing, shapes, or animation behavior.
- Recreate every supplied feature and user interaction in native code.
- Do not use WebView, WebView2, Electron, or an embedded browser as a shortcut.
- Treat original source files, assets, behavior notes, screenshots, and animation references as read-only.
- Inspect the entire repository, discover the actual entry point and all dependencies, and infer missing details from source before asking questions.
- Work autonomously: create a migration branch, plan, implement, build, test, compare, identify gaps, fix, and repeat.
- Do not stop after writing a plan or after one successful build.
- Do not ask me to run commands you can run yourself.
- Never expose or commit secrets. Never force-push or rewrite history.
- Do not merge a PR unless I explicitly authorize merging and all required checks pass.

## Execution

Read PROJECT_SPEC.md if present. Inspect all HTML, CSS, JavaScript, linked assets, user text, behavior descriptions, screenshot folders, and animation references. Identify the target framework and available SDKs. Create a UI/behavior traceability matrix mapping each original requirement to native code and verification evidence.

Implement the app in a separate native output folder. Use native controls, platform APIs, and native animation systems. For browser-only features, implement native equivalents and document unavoidable differences without changing the visible design.

Run the repository's real build, tests, lint, static analysis, security checks, startup checks, and UI comparisons where tools permit. Fix failures and regressions. Review the diff and prove that original source inputs remain unchanged. Package the app where possible.

Create reports/FINAL_COMPLETION_REPORT.md. At the end, report the exact status, implementation paths, build/test commands and results, package paths, branch/commit/PR links, UI evidence, and every remaining blocked or unverified item.

Use COMPLETE only when all required checks actually pass. If device testing or a required tool is unavailable, state that clearly and use DEVICE VERIFICATION PENDING or PARTIALLY COMPLETE — BLOCKED as appropriate. Do not invent success or a completion percentage.
