# Project Migration Specification

## Project
- App name: [APP NAME]
- Repository: [TARGET GIT REPOSITORY URL]
- Target platform: ANDROID / WINDOWS / BOTH / AUTO
- Minimum Android version: [VERSION OR AUTO]
- Minimum Windows version: [VERSION OR AUTO]
- Preferred native stack: [KOTLIN / C++ / Qt / WinUI 3 / .NET / KEEP EXISTING / AUTO]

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
- Put native code in a separate directory.
- WebView/WebView2/Electron/embedded browser: NOT ALLOWED.
- Document every unavoidable visual or behavior difference.

## Delivery
- Native output: native/android and/or native/windows
- Required artifacts: debug build, release build, APK/installer where supported
- Automated tests: YES
- UI screenshot comparison: YES WHEN TOOLING IS AVAILABLE
- Real device/Windows machine acceptance: run when available; otherwise report pending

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
