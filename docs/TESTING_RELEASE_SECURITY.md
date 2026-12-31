# Testing, Security and Release Engineering

## 1. Verification levels

Use a testing pyramid and add platform/device checks where the product requires them:

1. **Static / build checks:** formatter, compiler, linter, type checker, security scan, dependency audit, license scan.
2. **Unit tests:** deterministic business logic, validation, parsing, state transitions and data migration.
3. **Integration tests:** repositories, database, network clients, platform adapters and media/file boundaries.
4. **UI tests:** navigation, controls, keyboard/gesture use, visual state, validation and primary user journeys.
5. **System/device tests:** lifecycle, permissions, background work, file providers, notifications, camera/audio/video/Bluetooth, orientation/windowing and physical hardware.
6. **Release tests:** clean install, upgrade, uninstall, architecture, signature, trust, notarization/store validation and update channel.

Test critical business logic without launching the entire UI. Use UI automation for a focused set of end-to-end journeys; these tests are slower and may be more brittle. Preserve test evidence for each release.

## 2. Required test matrix

For each selected platform, define:
- minimum supported OS version and a current supported version;
- target architecture(s);
- device form factor / screen size / display scale;
- clean install and upgrade from previous version;
- permission granted/denied/revoked;
- offline/slow network/timeouts when network is used;
- empty, large and malformed data;
- app background/foreground/restart/process termination;
- accessibility, keyboard and screen reader;
- release build and packaged installation.

Do not claim every device is covered by one emulator. State exactly which OS, architecture, emulator/device and package were tested.

## 3. Visual parity testing

- Store baseline screenshots and expected dimensions in the target repository, not in the skill repository.
- Capture original HTML in a reference browser and the native app at matching logical size, density/scale and state.
- Compare screen geometry, text line breaks, image crop, colors, shadows, overlays, states and scrolling.
- Use image diff/perceptual tools, but inspect results; antialiasing and OS chrome can create noise.
- Add interaction recordings or deterministic UI automation for animations.
- Compare all main states and not only the home screen.
- Preserve original screenshots untouched; write native captures and diff artifacts into a separate evidence directory.

## 4. Platform-specific validation

| Target | Minimum release evidence |
|---|---|
| Android | Gradle debug/release build, unit/lint, instrumented/UI tests where configured, APK/AAB signature, install/upgrade on compatible emulator/device, permissions/storage and required hardware checks. |
| Windows | Debug/Release build, unit/UI automation, package architecture and dependencies, MSIX/installer signature, clean VM install/upgrade/uninstall, keyboard/Narrator and certification checks where applicable. |
| iOS | Xcode simulator build/tests, archive/export validation, signing/team/profile/capability checks, physical-device tests for hardware-sensitive features, privacy manifest/App Store Connect validation if distributing. |
| macOS | Xcode build/tests, architecture checks, app bundle and nested code signature verification, sandbox/entitlement review, notarization/stapling for direct distribution, DMG mount/install/launch on clean Mac. |

## 5. Security baseline

- No secrets or private keys in source, Git history, logs, artifacts, sample configs or generated reports.
- Use least-privilege permissions and entitlements.
- Validate inputs and imported content; avoid unsafe dynamic library or plugin loading.
- Use HTTPS/TLS and secure credential storage.
- Review open-source licenses and distribution obligations.
- Check direct and transitive dependencies for known vulnerabilities, maintenance and provenance.
- Protect local databases and exported files according to product sensitivity.
- Ensure logging excludes tokens, personal files and full private payloads.
- Keep debug endpoints, test credentials and debug flags out of release builds.
- Verify package signatures and identity after the final package is created.

## 6. CI and repeatability

- Use a target-OS runner for native build and runtime checks. Typical runner families are Windows for Windows packaging, macOS for Xcode/iOS/macOS, and an Android SDK-capable Linux/macOS/Windows runner for Android.
- Pin or explicitly provision the toolchain based on official compatibility documentation.
- Cache dependencies safely but do not depend on stale caches to hide a broken clean build.
- Keep signing credentials in the CI secret store; expose only limited scopes and only to authorized release jobs.
- Build each selected platform/architecture as a separate matrix leg.
- Save build logs, test results, screenshots, artifact hashes and package metadata.
- Make release jobs gated on required verification. Do not merge or publish automatically without authorization.

## 7. Artifact and report integrity

Record:
- output path, filename, byte size and cryptographic hash;
- platform, OS minimum, architecture, build configuration and version;
- package ID / bundle ID / publisher identity;
- signing status and certificate identity (never private key);
- prerequisite/runtime requirements;
- exact build and test commands, exit codes and logs;
- CI run URL and source commit SHA;
- install/launch verification environment;
- remaining manual or hardware-only acceptance.

A file extension is not proof of a valid package. Inspect its structure, signature, architecture and installability where possible.
