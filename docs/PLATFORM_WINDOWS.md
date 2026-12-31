# Windows Native Engineering Guide

Research baseline: 31 December 2026. Re-check the current Windows App SDK, Visual Studio workloads, Windows SDK, signing and Store distribution guidance.

## 1. Framework decision

For a new modern Windows desktop application, evaluate WinUI 3 with Windows App SDK first. It supports C#/.NET and C++ and provides native Windows UI plus windowing, activation and lifecycle APIs.

Preserve a viable existing implementation:
- WPF: keep for an existing mature desktop app; add Windows App SDK APIs where justified.
- Windows Forms: keep for an existing Forms app unless a verified product need justifies migration.
- Win32/C++: appropriate for low-level Windows integration, custom drawing, hardware/media or an existing C++ product.
- Qt: retain if the app already uses it or cross-platform native desktop UI is a requirement.
- .NET MAUI / React Native Windows: evaluate only when shared cross-platform code is an explicit priority and feature parity is proven.

Do not select a framework solely because it is fashionable. Framework and distribution decisions are expensive to reverse; document them before implementation.

## 2. Preflight and toolchain

Inspect:
- Host OS and whether native Windows build tools are actually available.
- Visual Studio/Build Tools version and installed workloads.
- Windows SDK version and target minimum Windows version.
- Windows App SDK version and deployment model.
- .NET SDK/runtime or C++ compiler, MSBuild, CMake and Qt versions as appropriate.
- Existing solution/project files, package manifest, package identity, architecture and signing configuration.
- UI automation tools and clean Windows VM/device availability.

A Linux/macOS runner cannot be treated as a Windows runtime test environment for a WinUI 3 desktop application. Use a Windows host or authorized Windows CI runner. Cross-compilation may be possible for some code, but only the actual target environment can verify Windows package installation and behavior.

## 3. App model, threading and lifecycle

WinUI/XAML UI objects are UI-thread-bound. Keep expensive work off the UI thread and marshal UI updates to the dispatcher/appropriate synchronization context. Do not update controls from worker threads.

Windows App SDK desktop apps differ from the UWP process lifecycle. WinUI 3 desktop applications generally continue running while their window is hidden/minimized until closed or the process exits; power and resource policies can still reduce background performance. Save important state, handle activation (including file/protocol activation when used), manage single-instance behavior intentionally and tolerate unexpected termination.

For file access, use Windows file pickers and known-folder APIs according to packaging model and user intent. Do not assume packaged and unpackaged applications have identical identity, APIs, access and install behavior.

## 4. UI and user interaction

- Match original HTML layout and visual details with XAML controls, templates, custom drawing and native composition as appropriate.
- Recreate the original size constraints, resize behavior, minimum window size, snapping, multiple-window behavior and DPI scaling.
- Test with pointer, keyboard, touch and high-contrast/contrast themes where applicable.
- Ensure correct tab order, focus visibility, accessible names, automation properties and Narrator announcements.
- Do not rely only on hover; keyboard users must reach every essential action.
- Reproduce animations with native Composition/XAML animation APIs or custom drawing; compare trigger and timing to source references.
- Support dark/light/high-contrast settings only as required by the original app and user specification; do not redesign automatically.

## 5. Packaging and deployment

Choose the actual distribution model deliberately:

| Deliverable | What it means | Key checks |
|---|---|---|
| EXE | App executable or self-extracting/custom bootstrapper; an EXE alone is not necessarily an installer | Dependencies, install/update/uninstall behavior and elevation requirements. |
| MSI | Windows Installer database/package | Upgrade codes, product codes, repair/uninstall, per-user/per-machine scope, rollback and prerequisites. |
| MSIX / MSIXBundle | Windows app package/bundle | Manifest identity/version/publisher, architecture, signature trust, dependencies and install/update behavior. |
| Portable ZIP | Files run without a conventional installer | Document prerequisites; test from a clean folder and account. |

For Windows App SDK, explicitly choose framework-dependent or self-contained deployment:
- Framework-dependent is smaller and uses the installed/runtime package; packaged apps can manage framework dependencies, while unpackaged/external-location cases may require a runtime installer.
- Self-contained carries the Windows App SDK framework dependencies with the application, increasing package size but reducing separate-runtime requirements.

Do not claim "portable" until it has been tested on a clean machine with only documented prerequisites. Do not assume an MSIX package installs merely because it was generated: Windows requires a valid signature and the certificate must be trusted by the target device. The certificate Publisher identity must match package metadata. Self-signed certificates are suitable for controlled development testing only when explicitly trusted; production distribution requires an appropriate trusted signing/distribution channel.

## 6. Architecture and compatibility

- Decide x64, ARM64 and any required x86 support from the real user/device target.
- Ensure native DLLs, runtimes, codecs and third-party libraries match the package architecture.
- Verify minimum OS version and API guards.
- For unpackaged WinAppSDK apps, verify bootstrapper/runtime initialization requirements for the selected SDK version.
- Use app data directories and file pickers according to packaging/identity model.
- Avoid writing to protected install directories; separate app binaries, mutable data, cache and user documents.

## 7. Tests and release validation

Recommended checks:
- build Debug and Release configurations;
- unit and integration tests for business logic;
- UI automation using supported tooling; current Microsoft WinUI guidance describes Appium with its Windows driver plugin and notes that WinAppDriver is no longer actively developed;
- Windows App Certification Kit where relevant;
- keyboard-only and Narrator passes;
- clean VM/device install, launch, update and uninstall;
- architecture and Windows-version compatibility;
- crash/startup logs, file associations, protocol activation and notifications if used;
- packaging signature and certificate trust.

For WinUI, keep XAML controls on the UI thread. Test non-UI logic independently from UI-thread-only objects.

## 8. Common Windows failure patterns

| Symptom | Likely cause | Diagnostic and safe correction |
|---|---|---|
| MSBuild cannot find a Windows SDK/workload | Visual Studio workload or SDK missing | Inspect installed workloads and project target; install the exact supported workload/SDK on a Windows runner. |
| NuGet restore fails | Package source, network, credential or version conflict | Inspect restore diagnostics and NuGet.Config; don't commit credentials or disable package verification. |
| XAML/WinUI initialization crash | Incorrect app bootstrap, Windows App SDK version or startup ordering | Compare project template and SDK deployment guidance; inspect earliest startup exception. |
| Xaml object accessed from non-UI thread | UI-thread affinity violation | Move non-UI work to a worker; marshal UI mutations through dispatcher. |
| App runs on developer PC but not clean PC | Missing Windows App SDK runtime, VC++ runtime, .NET runtime or other dependency | Test the chosen framework-dependent/self-contained deployment and include only documented supported prerequisites. |
| MSIX package won't install: certificate not trusted | Signature chain not trusted by target | Verify signature and trust chain; use a controlled test certificate only for development; configure proper production signing. |
| Publisher/certificate mismatch | Manifest Publisher differs from signing certificate subject | Align package manifest identity and certificate subject through an authorized signing configuration. |
| Package fails on ARM64/x64 | Wrong architecture or native dependency | Build/test each intended architecture with matching native libraries. |
| File access works unpackaged but fails packaged | Package identity/capability or file-picker assumptions differ | Use supported pickers/capabilities and test installed package, not just F5. |
| App fails after update | Package version/identity, upgrade path or data schema regression | Test upgrade from previous shipped package with a copy of user data; preserve identity and migration compatibility. |
| High-DPI layout clips or scales badly | Hard-coded physical pixels or missed resize/DPI event | Use framework layout units, test at several scale factors and window sizes, and inspect minimum-size behavior. |
| Keyboard/screen-reader test fails | Controls missing focusability, labels or automation properties | Inspect UI Automation tree, tab order, Narrator output and Accessibility Insights. |

## 9. Definition of Windows completion

Report build, architecture, runtime dependency strategy, clean-machine install, package signature/trust, upgrade/uninstall, keyboard/screen-reader accessibility, UI automation, certification checks and release artifact separately. A developer-machine launch is not a clean-machine release test.
