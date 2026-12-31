# macOS Native Engineering Guide

Research baseline: 31 December 2026. Re-check the current macOS SDK, Xcode, signing, App Sandbox and notarization policies before distribution.

## 1. Native stack and project model

Greenfield default to evaluate: Swift + SwiftUI. Preserve or use AppKit when the app needs deep desktop window/document/menu integration, long-established AppKit controls, complex responder-chain behavior or APIs better served by AppKit. SwiftUI and AppKit can be combined.

Do not confuse macOS with iOS. A Mac app has desktop concepts: multiple windows, menu commands, keyboard shortcuts, document workflows, file associations, window restoration, status/menu bar integration, drag-and-drop, resizable layouts and long-running process behavior. Do not simply enlarge an iPhone screen.

Preflight:
- macOS host/runner and Xcode/macOS SDK versions.
- project/workspace, schemes, targets, deployment target and architecture settings.
- bundle identifier, entitlements, sandbox mode, signing identity and hardened runtime.
- helper tools, plug-ins, dynamic libraries, frameworks and embedded executables.
- distribution choice: Mac App Store or direct Developer ID distribution.
- target architectures (Apple silicon arm64, Intel x86_64 if required, or universal).
- app data, file access and security-scoped bookmark needs.

## 2. Lifecycle, windows and documents

Separate process/app lifetime from individual window lifetime. Closing a window does not necessarily quit a macOS app. Handle application activation, menu commands, window creation/restoration, document open/save, file URL activation and graceful termination. Persist user documents and settings separately from transient window/UI state.

Support mouse, keyboard, trackpad gestures, drag/drop, menu bar commands, focus and accessibility. Test window resizing, full-screen, multiple windows, display changes and high-DPI scaling. Keep all AppKit UI work on the main thread and use supported Swift concurrency for non-UI tasks.

## 3. File access and sandbox

Choose a distribution model before deciding entitlements:
- Mac App Store distribution requires App Sandbox.
- Direct distribution still needs a clear permission and privacy model; do not disable sandboxing casually.
- Use user-selected file/folder access and security-scoped resource handling where required.
- Persist scoped bookmarks only when future access is a real product need and manage stale/failed bookmark resolution.
- Request only necessary network, camera, microphone, Bluetooth and file capabilities.
- Never write user files into the signed application bundle or assume a fixed install path.

## 4. App bundle and DMG packaging

A .app is the actual macOS application bundle. A .dmg is a disk-image container used to distribute the .app (and possibly documentation/license items); it is not a separate OS, application framework or installer by itself.

For direct distribution, the expected release chain generally includes:
1. Build the macOS app for the intended architecture(s).
2. Ensure all embedded executables, helpers, plugins and libraries are correctly signed.
3. Sign with an appropriate Developer ID Application identity.
4. Enable Hardened Runtime and use only justified entitlements.
5. Include a secure timestamp.
6. Submit the distributable app/disk image/package through Apple's notary service using the supported Xcode/notarytool workflow.
7. Review notarization result and staple the ticket where supported.
8. Create or finalize the DMG and verify its contents, signature/notarization and clean-machine launch.
9. Test Gatekeeper behavior on a clean Mac account or machine.

Notarization is an automated security scan and signing check, not App Review. Mac App Store distribution has a different workflow and requires App Sandbox. Never describe an unsigned development .app or unnotarized DMG as ready for general public distribution.

## 5. Testing

- Build Debug and Release for each intended architecture.
- Unit and integration tests for logic and OS adapters.
- UI automation where the selected framework/tooling supports it.
- Verify menu items, keyboard shortcuts, accessibility, multiple windows, file associations and drag/drop.
- Test file permissions and security-scoped resource behavior.
- Test a clean install and upgrade path, not just launching from Xcode.
- Verify all embedded binaries are signed consistently and the final app passes signature/notarization checks.
- Test on actual Intel or Apple silicon hardware when those are supported targets; simulator-style assumptions do not replace a Mac runtime test.

## 6. Common macOS failure patterns

| Symptom | Likely cause | Diagnostic and safe correction |
|---|---|---|
| Xcode/macOS SDK unavailable | Build running on non-Mac host or Xcode missing | Use an authorized macOS runner; source edits on another OS do not prove a native macOS build. |
| Undefined symbols / missing framework | Target linkage or architecture mismatch | Inspect linker command, framework search paths and architecture slices; fix the dependency for the target. |
| App launches locally but not on another Mac | Missing embedded dependency, wrong architecture or signing issue | Inspect bundle contents, architecture slices, library load paths and codesign verification on a clean machine. |
| Sandbox denies file/network access | Missing entitlement or improper user-selected access handling | Add only justified entitlements and use security-scoped access; retest both allow and deny cases. |
| Helper/plugin fails under Hardened Runtime | Embedded code not signed correctly or unjustified runtime exception missing | Sign nested code in the correct order, verify entitlements and use only documented exceptions with a security rationale. |
| Gatekeeper says app is damaged/unidentified | Invalid Developer ID signature, quarantine/notarization or altered contents | Verify all signatures and notarization; do not tell users to bypass Gatekeeper as a product fix. |
| Notarization rejected | Invalid signature, wrong certificate, missing hardened runtime, timestamp or disallowed content | Inspect notarytool log; correct each reported issue and submit again. Do not repeatedly upload without changing the root cause. |
| DMG opens but app won't launch | DMG merely contains an invalid, unsigned or incompatible .app | Verify the .app independently before DMG creation, then test the mounted DMG on a clean Mac. |
| App Store submission fails | Sandbox, entitlements, bundle metadata, privacy or distribution configuration | Inspect Xcode/App Store Connect validation; resolve the exact requirement instead of weakening sandbox blindly. |
| Intel-only or Apple-silicon-only crash | Missing architecture slice or incompatible native dependency | Build/test the selected architectures and verify every nested binary. |

## 7. Definition of macOS completion

Report the actual .app bundle, architectures, signing identity, hardened runtime, sandbox/entitlements, notarization status, DMG path, signature checks and clean-machine launch separately. A DMG file existing is not evidence that the app is signed, notarized, installable or safe to run.
