# HTML-to-Native App Engineering Skill

**Version 2.0.0 · Research baseline: 31 December 2026**

A research-backed engineering workflow for converting HTML/CSS/JavaScript applications into genuine native Windows, Android, iOS and macOS applications while preserving the original UI and behavior.

## Start here

1. Read [SKILL.md](SKILL.md) and [PLATFORM_SELECTION.md](PLATFORM_SELECTION.md).
2. Give your coding agent this skill repository URL and the target application's Git repository URL.
3. The agent asks which OS target(s) you want — Windows, Android, iOS or macOS — unless you have already selected. It waits before touching the target app repository.
4. The agent reads the selected platform guides, discovers all screens/assets/behavior, creates a requirement matrix, implements native code, builds, tests, fixes errors and packages.
5. Review the evidence-based [final completion report template](templates/FINAL_COMPLETION_REPORT.md).

## Research and engineering guides

- [Engineering foundations](docs/ENGINEERING_FOUNDATIONS.md)
- [Native framework decision guide](docs/PLATFORM_FRAMEWORK_DECISION.md)
- [Windows Native](docs/PLATFORM_WINDOWS.md)
- [Android Native](docs/PLATFORM_ANDROID.md)
- [iOS Native](docs/PLATFORM_IOS.md)
- [macOS Native](docs/PLATFORM_MACOS.md)
- [HTML/CSS/JavaScript to native mapping](docs/HTML_TO_NATIVE_MAPPING.md)
- [Troubleshooting and automatic recovery](docs/TROUBLESHOOTING_PLAYBOOK.md)
- [Testing, security and release](docs/TESTING_RELEASE_SECURITY.md)
- [Agent execution protocol](docs/AGENT_EXECUTION_PROTOCOL.md)
- [Official research sources](docs/RESEARCH_SOURCES.md)
- [Google Android specialist skills integration](docs/ANDROID_SPECIALIST_SKILLS.md)
- [Official reference repositories (Android, Windows, Apple)](docs/OFFICIAL_REFERENCE_REPOSITORIES.md)

## Templates

- [Project specification](templates/PROJECT_SPEC_TEMPLATE.md)
- [App behavior and animation notes](templates/APP_BEHAVIOR_TEMPLATE.md)
- [Requirements traceability matrix](templates/REQUIREMENTS_TRACEABILITY_MATRIX.md)
- [Platform test matrix](templates/PLATFORM_TEST_MATRIX.md)
- [Failure triage log](templates/FAILURE_TRIAGE_LOG.md)
- [Acceptance checklist](templates/ACCEPTANCE_CHECKLIST.md)
- [Final completion report](templates/FINAL_COMPLETION_REPORT.md)

## Non-negotiable rules

- Original HTML/CSS/JavaScript, text, assets and visual references stay read-only.
- Preserve the supplied UI and full behavior; no redesign without approval.
- Build genuine native applications; no WebView/WebView2/Electron shortcut.
- Each selected OS has separate native implementation and verification.
- Diagnose errors from the first causal log, fix root causes and rerun regression tests.
- Do not fake build, UI, device, signing, package or test evidence.

## Platform outputs

| Platform | Native implementation | Common output |
|---|---|---|
| Windows | WinUI 3 / WPF / Win32 / Qt or viable existing native stack | EXE / MSI / MSIX |
| Android | Kotlin + Compose / Views or viable existing stack | APK / AAB |
| iOS | SwiftUI / UIKit | Xcode Archive / IPA |
| macOS | SwiftUI / AppKit | APP / optional DMG |

DMG is a macOS disk-image distribution package, not an operating system. A genuine macOS .app must be built before packaging it into a DMG.

## One-click meaning and limitations

After platform selection, a capable coding agent should carry out discovery, native implementation, repair, verification, packaging and reporting without repeatedly asking the user to operate tools. It still needs repository permissions, shell/build access and the relevant OS toolchain. Native iOS/macOS builds require macOS/Xcode; Windows package/runtime verification requires Windows; physical-device and production-signing checks may require authorized devices/accounts. Missing capabilities must be marked BLOCKED/PENDING, never simulated.

## Maintenance

Official APIs, SDKs, signing and store policies change. Re-check the primary sources in [RESEARCH_SOURCES.md](docs/RESEARCH_SOURCES.md) before each migration. See [CHANGELOG.md](CHANGELOG.md).


## Specialist skill and sample integrations

For Android tasks, the agent can selectively use Google's official modular skills and Android CLI when available. The repository also indexes official architecture, UI, API and testing samples across Android, Windows and Apple. It does not copy whole sample applications or force their architecture onto an existing app.