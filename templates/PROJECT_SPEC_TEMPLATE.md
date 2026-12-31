# Project Migration Specification

## Project
- App name: [APP NAME]
- Repository: [TARGET GIT REPOSITORY URL]
- Selected target platform(s): [WINDOWS / ANDROID / IOS / MACOS — choose one or more]
- Windows package: [EXE / MSI / MSIX / AUTO / NOT SELECTED]
- Android package: [APK / AAB / BOTH / AUTO / NOT SELECTED]
- iOS package: [IPA / XCODE ARCHIVE / BOTH / AUTO / NOT SELECTED]
- macOS package: [APP / DMG / APP + DMG / AUTO / NOT SELECTED]
- Minimum Android version: [VERSION OR AUTO]
- Minimum iOS version: [VERSION OR AUTO]
- Minimum Windows version: [VERSION OR AUTO]
- Minimum macOS version: [VERSION OR AUTO]
- Preferred native stack: [KEEP EXISTING / PLATFORM DEFAULT / SPECIFY]

## Source inventory
- HTML entry file: [PATH OR AUTO-DISCOVER]
- CSS and JavaScript: [PATHS OR AUTO-DISCOVER]
- User assets: [PATH OR AUTO-DISCOVER]
- Behavior notes: [PATH OR NONE]
- Animation references: [PATH OR NONE]
- Screenshot references: [PATH OR NONE]

## Strict UI and source rules
- Reproduce the original UI faithfully; no redesign or modernization.
- Preserve text, labels, layout, spacing, colors, typography, icons, images, borders, shadows, shapes, and animation behavior.
- Do not add/remove visible UI or features unless a native platform requirement demands an equivalent adaptation; document it.
- Original HTML/CSS/JavaScript/assets are read-only.
- Put native code in separate per-platform directories.
- WebView/WebView2/Electron/embedded browser: NOT ALLOWED.
- Document every unavoidable visual or behavior difference.

## Platform/tooling notes
- Windows: use a Windows build environment for final runtime/package verification.
- Android: use Android SDK/Gradle; verify on emulator/device when available.
- iOS: Xcode/macOS runner is required for native iOS builds; signing/provisioning may be required for installation/distribution.
- macOS: build a native .app; create a .dmg when selected and Mac packaging tools are available. DMG is packaging, not a distinct OS.
- For multiple platforms, verify and report each target independently.

## Delivery
- Native output: native/windows, native/android, native/ios, native/macos as selected
- Required artifacts: platform-appropriate debug/release builds and packages where supported
- Automated tests: YES
- UI screenshot comparison: YES WHEN TOOLING IS AVAILABLE
- Real device/OS acceptance: run when available; otherwise report pending

## Git policy
- Work on a new migration branch: YES
- Push and open PR when authorized and supported: YES
- Auto-merge: NO unless explicitly authorized
- Never force-push, rewrite history, or commit secrets

## Special requirements
- Required features: ALL FEATURES IN SOURCE unless listed otherwise
- Excluded features: NONE unless listed
- Offline/network requirements: infer and document
- Media/hardware requirements: infer and document
- Other constraints: [DETAILS OR NONE]


## OS-specific environment
- Windows SDK / Visual Studio / Windows runner / signing:
- Android SDK / Gradle JDK / emulator or device / keystore:
- iOS macOS / Xcode / simulator and physical device / team and provisioning:
- macOS Xcode / App Sandbox / Developer ID / Hardened Runtime / notarization:
- Required architecture(s) and minimum OS version per target:
- User data migration and backup:
- Background task/lifecycle requirements:
- Accessibility/keyboard/screen-reader requirements:
- Release channel and authorized signing owner: