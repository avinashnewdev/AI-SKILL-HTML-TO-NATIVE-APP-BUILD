# Native Framework Decision Guide

The user chooses the operating system. The agent chooses a framework only after inspecting the source, existing native projects and platform requirements.

## Decision order

1. Keep a working native framework already used by the target repository unless a concrete requirement cannot be met.
2. If no native implementation exists, choose the platform's native-first framework from the table.
3. Evaluate existing dependencies, licensing, performance, rendering, hardware/media APIs, accessibility, deployment footprint and team/toolchain reality.
4. For multi-platform targets, share stable domain logic and data contracts where possible; permit separate UI and OS adapters.
5. Document the decision and alternatives rejected before large implementation work.

| Platform | First choice to evaluate | Preserve/evaluate alternatives | Avoid when |
|---|---|---|---|
| Windows | WinUI 3 + Windows App SDK | WPF, WinForms, Win32/C++, Qt, Avalonia | The repo already has a stable framework or requires a different compatibility/hardware model. |
| Android | Kotlin + Jetpack Compose | Views, Kotlin/Java legacy, Kotlin Multiplatform shared logic | Existing screen stack is stable or a view-based API is materially better. |
| iOS | Swift + SwiftUI | UIKit, SwiftUI/UIKit hybrid | Required behavior is better served by mature UIKit implementation. |
| macOS | Swift + SwiftUI | AppKit, SwiftUI/AppKit hybrid | Desktop menus, windows, documents or responder behavior require AppKit. |

## Cross-platform technology notes

- **Kotlin Multiplatform:** can share business logic, networking and data layers while retaining native UI per platform. It does not remove each OS's signing, packaging and testing.
- **.NET MAUI:** may be suitable when the project needs shared .NET UI/business code across supported targets; verify that controls, platform APIs and pixel-level visual requirements can be satisfied.
- **React Native:** uses native platform UI components rather than embedding a web page by default; verify available native modules and UI parity.
- **Flutter:** uses its own rendering/widget model and compiles to native machine code; it is not a WebView. It may not satisfy a requirement for platform-native system controls without custom integration.
- **Qt:** a mature native cross-platform framework; choose based on existing code, licensing, platform APIs and packaging.
- **Avalonia:** can be suitable for .NET desktop cross-platform interfaces; verify native integration and control/rendering needs.
- **WebView/Electron/Tauri browser shell:** prohibited by this skill for native conversion. A wrapper does not meet the native-only requirement.

## Exact UI parity

The word "native" does not mean the default system theme must replace the supplied design. Build native screens and controls, customize their rendering and preserve the user's appearance. If a chosen framework cannot preserve the required visual states or capabilities, select another supported native implementation or disclose the limitation before claiming success.
