# Official Reference Repositories for Native App Engineering

Reviewed: 31 December 2026. Use these repositories as focused references, not as automatic replacement projects. Confirm the current branch, license, toolchain and last-updated information before adopting code.

## Android

| Repository | Best use in a migration | Do not do this |
|---|---|---|
| https://github.com/android/skills | Install/read focused official Android agent skills for CLI, build upgrades, testing, adaptive Compose, permissions, security, ANR and R8. | Do not treat it as a one-click HTML converter or install every skill by default. |
| https://github.com/android/architecture-samples | Compare layered UI/ViewModel, Flow/coroutines, repositories, Room/local data, fake remote data and test patterns. | Do not assume its sample architecture must replace an existing healthy project. |
| https://github.com/android/nowinandroid | Study a larger Kotlin/Compose app, modularization, architecture learning journey, build variants, screenshot tests and baseline profiles. | Do not assume every prod flavor/backend is publicly runnable; the repository documents demo and production differences. |
| https://github.com/android/compose-samples | Find focused examples for custom layouts, animations, themes, text input, adaptive UI and Compose UI tests. | Do not copy the demo app's design into a project whose supplied UI must be preserved. |
| https://github.com/android/platform-samples | Find isolated OS API examples for accessibility, camera, connectivity, graphics, location, privacy, storage and UI/input. | Its README explicitly says examples can be simplified and are not production-ready; use as API reference, then add lifecycle/security/tests. |
| https://github.com/android/architecture-templates | Bootstrap a new greenfield Android project with single- or multi-module layered architecture. | Do not overlay a greenfield template on an existing user app and overwrite its identity, UI, build files or data. |
| https://github.com/android/testing-samples | Understand Espresso, UI Automator, test synchronization, multi-window and screenshot testing patterns. | Some README examples use old SDK/build-tool versions; re-check current AndroidX/Gradle docs before copying setup. |

## Windows

| Repository | Best use in a migration | Do not do this |
|---|---|---|
| https://github.com/microsoft/WinUI-Gallery | Inspect WinUI 3 control behavior, XAML/code-behind, responsive UI, accessibility guidance and Fluent control examples. | It demonstrates controls and may include experimental Windows App SDK APIs; do not treat experimental samples as stable release contracts. |
| https://github.com/microsoft/WindowsAppSDK-Samples | Look up focused lifecycle/activation, storage picker, deployment, unpackaged app, media controls, notifications, input, windowing, printing and composition examples. | Do not copy a sample without checking package identity, Windows minimum version, dependencies and current Windows App SDK version. |
| https://github.com/microsoft/WindowsAppSDK | Verify framework releases, issues, APIs and supported deployment models. | Do not use GitHub issues as a substitute for current Microsoft Learn documentation or compatibility notes. |

## Apple

| Repository | Best use in a migration | Do not do this |
|---|---|---|
| https://github.com/apple/sample-food-truck | Study SwiftUI's multi-platform app target for iPhone, iPad and Mac, NavigationSplitView, custom Layout, widgets and signing setup. | It is a WWDC22 sample; use it to understand patterns, not as authority for current SDK/store policy or a drop-in app template. |
| https://developer.apple.com/tutorials/sample-apps | Find current Apple-maintained sample code by API, UI framework and platform. | Do not assume an old sample's deployment target, signing or API use is still current. |
| https://developer.apple.com/documentation/swiftui and https://developer.apple.com/documentation/appkit | Check current API semantics, lifecycle, layouts, menus, windowing and accessibility. | Do not rely on sample code alone for release or App Store policy. |

## Reference selection procedure

1. Start with official API/framework documentation for the selected OS.
2. Choose the smallest relevant reference: an architecture sample for structure, a focused platform sample for an API, a UI gallery for controls, a testing sample for test mechanics, or a specialist skill for a specific workflow.
3. Check README, license, current branch/commit, toolchain and whether the example is experimental, deprecated or deliberately simplified.
4. Read the complete source file and its nearby tests/configuration before adapting a snippet.
5. Adapt to the target's current project conventions and supported OS version; do not replace user code wholesale.
6. Add required permissions, lifecycle handling, error states, security, accessibility and tests.
7. Record source URL, commit/ref, license and changed native files in the migration report.

## License and attribution

Reference repositories have their own licenses and notices. Do not copy substantial source code or assets into the target app without confirming that repository's license and preserving required notices. Prefer using documented API concepts and writing project-specific code. The Android Skills repository is Apache-2.0; verify every other source repository's current LICENSE/NOTICE file independently before reusing its code.
