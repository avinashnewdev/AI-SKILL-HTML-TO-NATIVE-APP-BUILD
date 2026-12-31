# GitHub Copilot instructions

For any HTML-to-native migration task using this repository, read SKILL.md and prompts/ONE_CLICK_RUN_PROMPT.md first. Follow the complete workflow and its non-negotiable rules.

Before touching the target application repository, ask the user to select one or more targets: Windows (.exe/.msi/.msix), Android (.apk/.aab), iOS (.ipa/Xcode archive), or macOS (.app/.dmg). If the user already clearly chose, do not repeat the question. Wait for the answer before cloning, branching, editing, building, or converting the target app. A DMG means package a native macOS .app as a disk image; it is not a separate OS.

The original HTML/CSS/JavaScript and user assets are read-only source inputs. Preserve the exact UI and behavior in genuine native implementations for every selected platform. Do not use WebView/WebView2/Electron as a shortcut. Verify each selected platform separately. Do not claim completion without actual build, test, UI/behavior verification, and an honest report. Never expose secrets, force-push, or merge without explicit authorization.


Read docs/ENGINEERING_FOUNDATIONS.md, the selected docs/PLATFORM_*.md, docs/HTML_TO_NATIVE_MAPPING.md, docs/TROUBLESHOOTING_PLAYBOOK.md and docs/TESTING_RELEASE_SECURITY.md. Use FAILURE_TRIAGE_LOG and PLATFORM_TEST_MATRIX. Diagnose from first causal error, fix root cause and rerun regressions; do not suppress checks.