# Integrating Google's Official Android Specialist Skills

Research checked: 31 December 2026. Upstream: https://github.com/android/skills

## What this repository is

Google's Android Skills repository is an official collection of modular, AI-optimized SKILL.md instruction packages for specific Android workflows. It is not an HTML-to-native converter and does not replace this repository's cross-platform migration workflow.

It follows the open Agent Skills format and is licensed Apache-2.0. Its stated purpose is to improve agent performance on specialized Android workflows where evaluation shows models need more precise instructions. It currently contains focused areas such as build-system upgrades, Android CLI, adaptive Compose, media, testing, performance, security, navigation, system APIs, Wear OS, TV, automotive and XR.

Official documentation:
- Android skills overview: https://developer.android.com/tools/agents/android-skills
- Android CLI skills commands: https://developer.android.com/tools/agents/android-cli/commands/skills
- Upstream repository: https://github.com/android/skills
- Upstream license: https://github.com/android/skills/blob/main/LICENSE.txt

## Recommended specialist skills by task

Use the specific upstream skill only when the target Android project and task match its scope. Check the current upstream metadata.last-updated and references before applying version-sensitive advice.

| Upstream skill ID | Use it when | Important guard |
|---|---|---|
| android-cli | Need to manage SDKs/emulators, inspect device UI, capture screenshots, evaluate journeys or inspect Android artifacts. | Optional tool; use only if installed and available. Keep Gradle/ADB/Android Studio fallback. |
| testing-setup | Auditing or creating Android unit, UI, screenshot and end-to-end test strategy. | First inventory existing tests and dependency injection; do not automatically add Hilt, Robolectric or new test stacks to a mature app. |
| adaptive | Android UI must support phone/tablet/foldable/resizable/desktop form factors and is implemented in Compose. | Its current workflow has Compose and Navigation 3 prerequisites; do not force Views/XML migration or change navigation merely to satisfy the skill. |
| jetpack-compose-performance | Compose recomposition, dropped frames, jank, state stability or rendering performance is a demonstrated issue. | Profile Release builds and read the linked detailed reference before applying a specific optimization. Avoid micro-optimizing without evidence. |
| anr-audit-and-fix | Static ANR risk audit or actual ANR traces/stack dumps need diagnosis. | Prove the execution thread and blocking call; distinguish app defects from external bottlenecks. |
| r8-analyzer | Release shrinker/keep-rule bloat or R8 configuration analysis is in scope. | Follow its read-only analysis constraints; never apply its recommendations blindly. Tool/version requirements are AGP-dependent. |
| android-permissions-security | Manifest permissions, runtime permissions, URI grants, providers, receivers, services or Binder IPC are being audited. | Validate API-level requirements and threat model before changing exported components or permissions. |
| android-intent-security | Intent spoofing, deep links, pending intents or exported-component security needs review. | Test legitimate external integrations after changes. |
| agp-9-upgrade | User explicitly requests AGP 9 migration or a verified compatibility blocker requires it. | Do not upgrade the build stack just because a newer version exists. Check AGP/Gradle/JDK/Kotlin/KSP/Hilt compatibility and existing KMP limitations first. |
| navigation-3 | The project already uses or intentionally adopts Navigation 3. | Do not rewrite working navigation or UI flows as an unrelated side effect of HTML conversion. |
| migrate-xml-views-to-jetpack-compose | The user explicitly wants a Views-to-Compose migration or a verified product requirement needs it. | Not required for native Android; classic Views can be genuine native UI. |

Other upstream modules may be relevant for CameraX, Media3/Cast, Play policies, profiling, edge-to-edge, media, Wear OS, TV, automotive or XR. Discover them by task; do not preload all specialist modules.

## Installation and update workflow

Use the Android CLI only when it is available and the environment permits it. First inspect:

    android --version
    android skills list

Find relevant modules and install only the chosen specialist:

    android skills add android-cli
    android skills add testing-setup
    android skills add android-permissions-security

Update a previously installed specialist when needed:

    android skills update testing-setup

The Android CLI also supports scoping to selected agent(s) or a project root. Verify the installed CLI's current help output before using optional flags such as --agent or --project.

**Do not run android skills add --all by default.** It can add unnecessary instructions and files to an agent environment. Do not install skills into the target application repository unless that exact repository modification is authorized and useful. Prefer the agent's user-level skill directory when supported.

If Android CLI is unavailable:
1. Continue with the Android SDK, Gradle Wrapper, ADB, Android Studio and available emulator/device.
2. Read the relevant public upstream SKILL.md and linked references in read-only mode.
3. Record the upstream URL and checked date in the migration report.
4. Do not pretend a specialist skill or CLI command was executed when it was not available.

Upstream instructions state that a customized installed skill can be overwritten by an update. Treat Google's installed skills as upstream-managed; add project-specific guidance in the target repository's own docs/AGENTS.md instead of editing the installed upstream copy.

## Android CLI UI inspection workflow

When the Android CLI is installed, it can provide device/UI inspection in addition to traditional Gradle/ADB:

1. List connected devices/emulators and select the intended device explicitly when more than one is attached.
2. Use android layout to inspect accessible/interactive UI hierarchy, text, content descriptions, enabled states, scrollability and bounds.
3. Use android screen capture -o <path> to capture a screenshot; use android screen capture --annotate -o <path> when visual coordinates are needed.
4. **Visually inspect every captured PNG** before making decisions. A layout dump alone may omit visual-only content or custom drawing.
5. Use the documented UI resolution/input mechanisms or ADB to interact; confirm fields are focused before text input and scroll slowly.
6. Treat a journey's written expected state as the test oracle. A crash, freeze, missing required control or incorrect state is a failed step.
7. Preserve screenshots and journey reports in the target project's evidence folder, never overwrite original HTML reference screenshots.

Check current Android CLI documentation for exact syntax and supported subcommands; do not invent commands from memory.

## Rules when upstream guidance meets an existing project

- Read the complete relevant upstream skill and the detailed reference it points to before applying a non-trivial recipe.
- Inspect the target's actual Android framework (Compose, Views or hybrid), Navigation version, Gradle/AGP/JDK, dependency injection, tests, permissions and min/target SDK.
- Do not apply a Compose-only or Navigation-3-only workflow to an existing Views app by assumption.
- Do not upgrade AGP/Kotlin/Gradle just to match a skill recipe.
- Do not add test libraries or dependency-injection frameworks unless the project needs them and the resulting tradeoff is justified.
- Preserve the user's exact UI and behavior; adaptive behavior must maintain the intended design rather than silently redesign it.
- Re-run the exact failed command and regression checks after each change.
- Official platform documentation and the target project's compatibility constraints take priority over stale sample versions or broad checklists.
