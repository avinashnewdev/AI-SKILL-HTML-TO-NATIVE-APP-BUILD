# Official Research Sources

Research baseline checked: 31 December 2026.

These links are the authority for changing platform APIs, SDK compatibility, permissions, signing, packaging and release policies. Re-open the current official page before choosing a toolchain version or release requirement. This file is a curated index, not a substitute for reading the page relevant to the selected project.

## Android / Android Developers

- [Android skills overview](https://developer.android.com/tools/agents/android-skills) — official modular agent skills and their use.
- [Android CLI skills commands](https://developer.android.com/tools/agents/android-cli/commands/skills) — discover, install, scope and update official specialist skills.

- [Guide to app architecture](https://developer.android.com/topic/architecture) — app components, process/lifecycle concerns and architectural layers.
- [Recommendations for Android architecture](https://developer.android.com/topic/architecture/recommendations) — UI/data layers, repositories, coroutines and flows.
- [Build adaptive apps with Jetpack Compose](https://developer.android.com/develop/ui/compose/build-adaptive-apps) — foldables, tablets, desktop windowing and adaptive layouts.
- [Get started with adaptive apps](https://developer.android.com/develop/adaptive-apps/guides/get-started-with-adaptive-apps) — window size classes and input beyond touch.
- [Java versions in Android builds](https://developer.android.com/build/jdks) — Gradle JDK and Android Gradle Plugin compatibility.
- [Configure build variants](https://developer.android.com/build/build-variants) — build types, product flavors and signing configurations.
- [Sign your app](https://developer.android.com/studio/publish/app-signing) — APK signing, upload key and Play App Signing.
- [Task scheduling / WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent) — persistent and deferrable background work.
- [Access documents and other files](https://developer.android.com/training/data-storage/shared/documents-files) — Storage Access Framework and user-selected access.
- [Storage use cases and best practices](https://developer.android.com/training/data-storage/use-cases) — scoped storage and MediaStore guidance.
- [Uses SDK manifest element](https://developer.android.com/guide/topics/manifest/uses-sdk-element) — minSdk and targetSdk compatibility semantics.
- [Offline-first app architecture](https://developer.android.com/topic/architecture/data-layer/offline-first) — local source of truth, data reads/writes and network-aware behavior.
- [Animation in Compose](https://developer.android.com/develop/ui/compose/quick-guides/content/video/animation-in-compose) — native state-driven animation APIs.
- [Test in Android Studio](https://developer.android.com/studio/test/test-in-android-studio) — local and instrumented tests.
- [Compose performance tooling](https://developer.android.com/develop/ui/compose/performance/tooling) — Layout Inspector and composition tracing.

## Windows / Microsoft Learn

- [Plan your Windows app](https://learn.microsoft.com/en-us/windows/apps/get-started/plan-your-app) — select framework and distribution before project creation.
- [Windows App SDK](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk) — platform components and WinUI.
- [WinUI 3](https://learn.microsoft.com/en-us/windows/apps/winui) — recommended modern native UI framework.
- [Build your first WinUI app](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/get-started-winui3-for-desktop) — project and tooling setup.
- [Windows App SDK deployment overview](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/deploy-overview) — framework-dependent vs self-contained.
- [Packaging overview](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/packaging/) — packaged/MSIX and unpackaged models.
- [MSIX signing overview](https://learn.microsoft.com/en-us/windows/msix/package/signing-package-overview) — valid signature and device trust.
- [Sign an MSIX package end-to-end](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide) — development and production signing paths.
- [Package identity overview](https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/package-identity-overview) — package identity components.
- [Windows App SDK desktop lifecycle](https://learn.microsoft.com/en-us/windows/apps/develop/launch/app-lifecycle) — activation, running state and shutdown.
- [Test your Windows app before you ship](https://learn.microsoft.com/en-us/windows/apps/develop/test-before-you-ship) — clean machine, accessibility, certification and UI automation.
- [Test WinUI apps](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/testing/) — unit tests, UI tests and current Appium Windows-driver guidance.
- [Keyboard accessibility](https://learn.microsoft.com/en-us/windows/apps/design/accessibility/keyboard-accessibility) — focus and keyboard-first operation.

## Apple / Apple Developer Documentation

- [SwiftUI](https://developer.apple.com/documentation/swiftui) — declarative UI, app scenes and data flow.
- [Managing UI state in SwiftUI](https://developer.apple.com/documentation/swiftui/managing-user-interface-state/) — state lifetime and single source of truth.
- [AppKit](https://developer.apple.com/documentation/appkit) — native macOS windows, controls, event handling and accessibility.
- [SwiftData](https://developer.apple.com/documentation/swiftdata) — model persistence and local caching.
- [Requesting access to protected resources](https://developer.apple.com/documentation/uikit/requesting-access-to-protected-resources) — permission purpose strings and least privilege.
- [Using background tasks to update your app](https://developer.apple.com/documentation/uikit/using-background-tasks-to-update-your-app) — BGAppRefreshTask and BGProcessingTask.
- [Privacy manifest files](https://developer.apple.com/documentation/bundleresources/privacy-manifest-files) — collected data and required-reason APIs.
- [Xcode testing](https://developer.apple.com/documentation/xcode/testing) — Swift Testing, XCTest and UI automation.
- [Run on simulated or physical devices](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices) — simulator limitations and physical device testing.
- [Distribute apps to development devices](https://developer.apple.com/documentation/xcode/distributing-apps-to-your-development-devices) — device registration and development distribution.
- [Distribute apps for beta testing and releases](https://developer.apple.com/documentation/xcode/distributing-your-app-for-beta-testing-and-releases) — archive, TestFlight and App Store.
- [Development provisioning profiles](https://developer.apple.com/help/account/provisioning-profiles/create-a-development-provisioning-profile) — App ID, certificate, devices and profiles.
- [App Sandbox](https://developer.apple.com/documentation/security/app-sandbox) — macOS sandbox and entitlements.
- [Notarizing macOS software](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) — Developer ID, Hardened Runtime, secure timestamp and notarization.
- [Xcode configuration/build issues](https://developer.apple.com/documentation/xcode/resolving-common-configuration-and-build-issues) — build reports and diagnostics.
- [Asset management](https://developer.apple.com/documentation/xcode/asset-management) — assets and asset catalogs.

## Research and implementation policy

1. Official platform documentation outranks old tutorials, forum answers and agent memory.
2. Never copy a version pin or store policy from this research baseline without rechecking the linked current release notes/policy.
3. Community posts can help identify likely causes, but verify the fix against current official docs and project evidence.
4. Record the exact page consulted and date in the target project's migration report when a policy or compatibility decision affects delivery.
5. If an official API is deprecated, restricted or unavailable for the deployment target, choose a supported replacement and document the migration.


## Official sample/reference repositories

- [Android official samples and agent skills index](https://github.com/android/skills) — specialized workflows; see docs/ANDROID_SPECIALIST_SKILLS.md.
- [Android Architecture Samples](https://github.com/android/architecture-samples) — architecture and testing reference.
- [Now in Android](https://github.com/android/nowinandroid) — larger app architecture, modularization and screenshot tests.
- [Jetpack Compose Samples](https://github.com/android/compose-samples) — UI, animation, adaptive and theme examples.
- [Android Platform Samples](https://github.com/android/platform-samples) — isolated OS API examples; not production templates.
- [Android Architecture Templates](https://github.com/android/architecture-templates) — greenfield starter templates.
- [Android Testing Samples](https://github.com/android/testing-samples) — testing patterns; verify current tool compatibility.
- [Microsoft WinUI Gallery](https://github.com/microsoft/WinUI-Gallery) — WinUI controls, adaptive layout and accessibility examples.
- [Windows App SDK Samples](https://github.com/microsoft/WindowsAppSDK-Samples) — lifecycle, files, media, deployment and windowing examples.
- [Apple Food Truck sample](https://github.com/apple/sample-food-truck) — SwiftUI multiplatform app pattern; its WWDC22 context requires current-doc verification.