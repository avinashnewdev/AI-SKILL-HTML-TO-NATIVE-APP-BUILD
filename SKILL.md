---
name: html-to-native-app
version: 2.1.0
description: Convert HTML/CSS/JavaScript applications into genuine native Windows, Android, iOS and macOS apps while preserving original UI and behavior, with platform guides, autonomous repair, verification, security and release workflows.
---

# HTML-to-Native App Migration Skill

## Mission

Given a Git repository URL containing the user's HTML application, assets, behavior notes, screenshots, and animation references, convert it into one or more genuine native applications for the platform or platforms selected by the user: Windows, Android, iOS and/or macOS. This is a faithful migration, not a redesign.

## Non-negotiable rules

1. Preserve the original UI. Do not redesign, modernize, simplify, rearrange, rename, restyle, or reinterpret it.
2. Preserve behavior. Recreate every supplied interaction, state transition, validation rule, navigation path, keyboard action, animation, media behavior, and platform-relevant feature.
3. Keep all original HTML, CSS, JavaScript, assets, user text, behavior notes, and references immutable. Native code belongs in a separate output directory.
4. Build a genuinely native app. Do not use WebView, WebView2, Electron, or another embedded browser as a shortcut. Use native controls, native drawing/rendering, platform APIs, and native animation APIs.
5. Do not invent product decisions. Do not add, remove, rename, or change features, labels, text, assets, or flows except for a necessary native-platform adaptation that is documented.
6. No false completion. A successful compile alone is not completion. Verify UI, behavior, tests, packaging, and runtime where tools allow.
7. Work autonomously. Inspect the repository and available tools first. Make safe and reversible assumptions; record them. Do not ask questions already answered by project files.
8. Protect user data. Never expose, print, commit, or copy secrets. Never delete original inputs, force-push, rewrite Git history, or silently overwrite an existing native project.
9. Do not stop after writing a plan or after the first successful build. Continue with gap analysis, repairs, and regression checks until all achievable requirements pass or a genuine blocker remains.
10. Do not claim work was performed in the background. Complete the work available in the current agent session and report actual results.

## Expected source repository

Discover the real structure; do not force the user to rename or move files. The following is recommended, not mandatory:

    project-root/
      PROJECT_SPEC.md
      input/
        html/
          index.html
          css/
          js/
        assets/
        behavior/
          APP_BEHAVIOR.md
        references/
          animations/
          screenshots/
          notes/
      native/
        windows/
        android/
        ios/
        macos/
      docs/
        MIGRATION_PLAN.md
        UI_BEHAVIOR_MATRIX.md
        KNOWN_LIMITATIONS.md
      reports/
        FINAL_COMPLETION_REPORT.md

HTML may be at the repository root or in another directory. Follow actual imports and asset references. Treat screenshots, animation examples, and written behavior notes as requirements.

## Mandatory first interaction — platform selection gate

**This gate must happen before work begins on the target application repository.**

1. Read this skill and identify the target application repository URL already supplied by the user. Do not begin target-repository inspection, cloning, branching, editing, building, or conversion yet.
2. Check the current request and conversation for a platform the user has already explicitly selected. Do not ask the user to repeat a clear selection already provided.
3. If no platform has been explicitly selected, ask this single question and then STOP:

   **"Aap HTML app ko kis platform ke liye Native App banana chahte hain? Ek ya ek se zyada select karein:
   - Windows Desktop — .exe / .msi / .msix
   - Android — .apk / .aab
   - iOS (iPhone/iPad) — .ipa / Xcode archive
   - macOS (Mac) — .app application; optional .dmg distribution package

   Aap kaunsa platform chahte hain?"**

4. Accept one platform or multiple platforms. Do not silently choose a platform on the user's behalf.
5. Explain only when useful: DMG is a macOS disk-image distribution package, not a separate operating system. When the user asks for DMG, build a native macOS .app first and package it inside a .dmg when the available Mac tooling permits.
6. Wait for the user's selection before starting work on the target application repository. Do not create branches, change files, run builds, or start migration while waiting.
7. After the user selects, record the selection in docs/MIGRATION_PLAN.md and PROJECT_SPEC.md (if the latter is not user-authored/locked), then continue autonomously. Ask no further platform question unless the selection is contradictory or impossible.
8. If the user has already clearly selected a platform in the current task or conversation, treat that as the answer and proceed without asking again.

The skill repository itself may be read to load these instructions. The gate applies to the target application repository.

## Target platforms and deliverables

| User selection | Native application target | Typical output |
|---|---|---|
| Windows | Genuine Windows desktop app | .exe and/or .msi/.msix installer |
| Android | Genuine Android app | .apk for direct install and/or .aab for Play distribution |
| iOS | Genuine iPhone/iPad app | .ipa and/or Xcode archive |
| macOS | Genuine Mac desktop app | .app bundle; optional .dmg disk image |

- Treat each selected operating system as a separate native target. If multiple platforms are selected, create separate native projects/build targets and verify each independently.
- Never treat a Windows build as proof of Android/iOS/macOS support, or vice versa.
- A DMG request means macOS app development plus DMG packaging. Do not create a DMG containing a Windows or Android build.
- iOS builds generally require Apple Xcode tooling on macOS; code signing, provisioning, simulator, and device installation may require user-owned Apple credentials/devices. Do not invent or request private credentials in chat. Report unavailable requirements as BLOCKED or PENDING.
- macOS .app and .dmg packaging also require suitable macOS tooling. If the current runner is not macOS, use an authorized macOS CI runner when available; otherwise finish portable source work and report packaging/runtime verification as blocked.
- Windows packaging must be tested on Windows or a suitable Windows CI runner. Android release builds must use the Android SDK/Gradle toolchain.
- The deliverable format (installer, store package, or unsigned development build) must be recorded per platform. If the user does not specify a packaging subtype, choose a sensible development artifact and release artifact where the environment supports them; state any limitations.
- If a selected platform cannot be built in the available environment, still complete feasible native source implementation and tests, but never claim that platform is fully verified.

## Target platform selection

Use the selection captured by the first-interaction gate. Resolve implementation details in this order:

1. The user's explicit platform selection in the current request/conversation.
2. The user's answer to the platform-selection question.
3. An explicit user-authored project specification already supplied for this task.
4. Existing native project directories and build files, as constraints—not as permission to change the requested target.

For multiple selected platforms, handle every selected target. If the selected platform cannot be safely implemented with the available tools, complete safe work and report the precise blocker. Never silently substitute another OS or a web app.

## Native technology selection

- Android: prefer the existing native stack. For a new app, use Kotlin and native Android UI (Compose or Views selected for fidelity and project constraints), Android lifecycle, media, storage, permissions, and accessibility APIs.
- Windows: preserve an existing viable stack. Otherwise choose a real Windows-native framework such as WinUI 3/.NET, C++/Win32, Qt, or another suitable native framework.
- iOS: prefer Swift with SwiftUI or UIKit, selected for fidelity and existing project constraints; use native iOS lifecycle, media, storage, permissions, and accessibility APIs.
- macOS: prefer Swift with SwiftUI or AppKit, or preserve an existing suitable native Mac stack; use native macOS windowing, menus, file access, media, and accessibility APIs. Package a .app and optionally a .dmg when requested.
- Do not replace a working native stack without a technical reason.
- Do not ship an embedded browser that simply renders the original HTML.

## Required workflow

### Phase 1 — Repository access and safety

**Precondition:** the platform-selection gate has been answered or the user already explicitly selected one or more targets. Do not start this phase while waiting for the platform answer.

1. Clone/open the exact repository supplied by the user.
2. Inspect its branch, working tree, commits, README, licenses, CI, build configuration, source folders, and existing native projects.
3. Check available permissions and tools: Git read/write, shell, package manager, SDKs, compiler, emulator/device, screenshot tooling, and CI access.
4. Create a dedicated migration branch. Do not begin by editing the default branch.
5. Record initial Git status and identify every original user-owned source path that must remain unchanged.
6. Inspect secrets safely. Never print secret values or include them in logs/reports. Report only affected file paths and safe remediation steps.

### Phase 2 — Full source inventory

1. Find every HTML entry point and follow all linked CSS, JS, fonts, images, SVGs, icons, audio, video, JSON, and other assets.
2. Identify libraries, APIs, external services, network calls, browser-only APIs, local storage, service workers, permissions, media codecs, and runtime assumptions.
3. Read all user-supplied behavior notes, screenshots, and animation references.
4. Inventory every screen, menu, dialog, dropdown, overlay, card, input, button, navigation item, list, player control, responsive state, and empty/loading/error state.
5. Record the source path and expected native implementation for every item.
6. Detect broken imports, missing assets, unsupported APIs, licensing issues, unavailable services, and dependencies that cannot be used offline.

### Phase 3 — Source-of-truth documents

Create or update generated documents under docs/. Never overwrite user-authored requirements.

- MIGRATION_PLAN.md: target, chosen native stack, scope, milestones, assumptions, risks, available build commands.
- UI_BEHAVIOR_MATRIX.md: one row per screen/control/interaction/animation, source evidence, expected appearance, expected behavior, native implementation path, test/evidence, and status.
- KNOWN_LIMITATIONS.md: actual blockers and unavoidable platform differences, impact, workaround, and status.

Every source requirement must trace to native code and a verification method. A screen existing is not proof that its functionality is complete.

### Phase 4 — Visual and behavior baseline

Before implementing, inspect or run the original HTML in a controlled reference environment when available. It is only a reference; it must not be embedded into the shipped native app.

Record:
- Window/screen sizes, responsive breakpoints, orientation, and scaling.
- Exact text, labels, icons, assets, fonts, colors, gradients, borders, radii, shadows, spacing, alignment, and scroll behavior.
- Navigation, layering, z-order, focus, hover, pressed, disabled, selected, and error states.
- Animation trigger, sequence, duration, delay, easing, repetition, and transition.
- Media behavior, keyboard shortcuts, gestures, file handling, and persistence.

Use supplied screenshots at matching dimensions. When screenshots, browser execution, or device tooling are unavailable, mark pixel-level or runtime comparison NOT VERIFIED; do not mark it passed.

### Phase 5 — Native implementation

1. Create or update a separate native project for each selected platform under native/windows, native/android, native/ios and/or native/macos. Integrate into existing projects; do not overwrite them.
2. Recreate screen hierarchy and visual details: measurements, typography, colors, artwork, icons, component states, and scroll behavior.
3. Implement every control as a working control. No dead or decorative-only buttons.
4. Port animations with platform-native APIs and match reference triggers, sequence, timing, easing, and loop behavior.
5. Port media, file access, networking, persistence, notifications, permissions, keyboard, background behavior, and lifecycle using native platform APIs.
6. Reuse exact supplied assets. Preserve intended crop, aspect ratio, transparency, dimensions, and placement.
7. Replace browser-only behavior with a native equivalent. Document any unavoidable difference; never quietly omit the feature.
8. Preserve visible design while supporting platform accessibility and expected keyboard operation.
9. Keep code modular and testable. Do not alter original HTML/CSS/JS/assets to make native porting easier.

### Phase 6 — Continuous gap detection and repair

After each major screen or feature:

1. Build the app and run the relevant tests/static checks.
2. Compare native UI against the original reference at matching sizes, where tooling permits.
3. Compare behavior against UI_BEHAVIOR_MATRIX.md.
4. Record every missing feature, defect, and visual mismatch.
5. Fix the highest-impact defect, rebuild, and rerun affected tests.
6. Repeat until every achievable requirement passes or a genuine external blocker remains.

Prioritize: build/startup failures; crashes, security, and data loss; missing core behavior; navigation/state defects; UI/layout/assets; animation differences; performance and accessibility.

Do not loop endlessly. After two unsuccessful attempts at the same defect, inspect logs, isolate the cause, and change the diagnosis. Never hide a defect by weakening or deleting its test.

### Phase 7 — Verification

Discover and run the actual project commands from build files and CI. Run all applicable checks:

- Clean debug and release builds.
- Unit, integration, and UI tests.
- Lint, formatting, static analysis, and dependency/security checks.
- Startup, navigation, and control smoke tests.
- Persistence across restart.
- File, permission, network, audio/video, codec, and hardware behavior where required.
- Window resizing, orientation, density/scaling, and responsive states.
- Screenshot comparison at matching dimensions where available.
- Package/install verification on the target operating system.

Typical Android commands, only when the repository uses Gradle:

    ./gradlew test
    ./gradlew lint
    ./gradlew assembleDebug
    ./gradlew assembleRelease

Run instrumentation tests on an emulator or physical Android device when available.

For Windows, use the repository's actual CMake, MSBuild, Qt, .NET, or other native build commands. Run CTest/unit/integration/UI checks where available and verify that the packaged app starts on a supported Windows environment.

A command that could not run due to missing SDK, compiler, device, credential, or external service must be marked BLOCKED or NOT RUN with its reason. Never mark it passed.

### Phase 8 — Security, packaging, and Git hygiene

1. Check hard-coded credentials, unsafe dynamic loading, insecure networking, excessive permissions, vulnerable dependencies, and debug-only release settings.
2. Never print or commit secrets. Use environment variables or secure platform mechanisms.
3. Preserve licenses and third-party notices. Do not copy material from reference projects unless the license permits it.
4. Produce debug and release packages where supported. If signing credentials are absent, produce an unsigned artifact where possible and state that signing remains outstanding. Never request private signing keys in chat.
5. Review the final diff. Confirm original inputs are unchanged and unrelated files were not modified.
6. Commit meaningful work to the migration branch. Push and open a PR only when repository permissions and authorization allow it.
7. Do not merge by default. Merge only when the user explicitly authorized it, all required CI checks pass, and the final diff is reviewed. Never force-push.

### Phase 9 — Final completion report

Write reports/FINAL_COMPLETION_REPORT.md and provide a concise chat summary. Include:
- Target OS and native framework.
- Implemented screens/features and native source paths.
- UI parity result and the evidence used.
- Behavior matrix totals: passed, failed, not run, blocked.
- Exact build/test commands and results.
- CI, branch, commit, and PR links/IDs when available.
- APK/installer/package paths, signing state, and runtime requirements.
- Remaining blockers, manual acceptance, and device-only checks.
- Confirmation that original HTML/CSS/JS/assets were not changed.

Use exactly one truthful overall status:

- COMPLETE — VERIFIED: all required implementation, builds, tests, and available UI/behavior checks passed; no known blocker remains.
- IMPLEMENTED — DEVICE VERIFICATION PENDING: app builds and automated checks pass, but real-device/real-Windows acceptance could not be performed.
- PARTIALLY COMPLETE — BLOCKED: required items remain; list each blocker and next action.
- NOT STARTED — ACCESS BLOCKED: repository or required access/tools were unavailable; state what was safely completed and what access is needed.

Never report COMPLETE when a required build, test, UI comparison, or feature is failing or unverified. Do not invent completion percentages.

## User interruption policy

- Do not ask the user to repeat information already in the repository or conversation.
- Do not ask for confirmation for safe, reversible choices within scope.
- Infer missing details from the source and document assumptions.
- Ask one focused question only when proceeding would be destructive, irreversible, require a private credential, or make target selection impossible. Otherwise continue safely and report limitations.
- Do not tell the user to run commands that the agent can run itself.

## One-click definition and limitations

When the AI agent has repository access, write permission, shell/build tools, and required SDKs, the user should only need to provide the target repository URL and this skill. The agent then performs source discovery, specification, native implementation, gap repairs, verification, packaging, and reporting in one workflow.

This skill cannot grant GitHub access, provide an unavailable SDK/compiler, supply proprietary signing keys, operate a physical device that is not connected, or create test evidence that was not collected. State any such limitation accurately.


## Version 2.1.0 — mandatory engineering and specialist references

Before implementation read all relevant guides below, including the platform-specific guide for every selected target. Use their checklists and error recovery instructions rather than guessing:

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
- [ANDROID_SPECIALIST_SKILLS.md](docs/ANDROID_SPECIALIST_SKILLS.md) — read when Android is selected; use upstream skills selectively.
- [OFFICIAL_REFERENCE_REPOSITORIES.md](docs/OFFICIAL_REFERENCE_REPOSITORIES.md) — choose focused official samples without replacing the target project.

Use templates for requirement traceability, failure triage, per-platform testing and final delivery. Research baseline: 31 December 2026. Re-check current official SDK compatibility, APIs, signing and store policies. A successful compile is not proof of completion.

Reference selection: consult docs/OFFICIAL_REFERENCE_REPOSITORIES.md for suitable official Android, Windows and Apple examples. Treat samples as evidence and API references, not as replacements for the target project; verify current versions and licenses before adapting code.

For Android device verification, use the optional Android CLI workflow in docs/PLATFORM_ANDROID.md when the official CLI is available. Inspect both the UI hierarchy and screenshots; visually review screenshots before marking parity passed. Do not install all upstream Android skills or add them to the target repository by default.