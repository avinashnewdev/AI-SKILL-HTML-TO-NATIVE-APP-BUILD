# Android Native Engineering Guide

Research baseline: 31 December 2026. Re-check Android release notes, Play Console requirements, Gradle/JDK compatibility and permission behavior at migration time.

## 1. Native stack and project shape

Preferred greenfield evaluation: Kotlin, Android Studio, Android SDK, Gradle Wrapper, Android Gradle Plugin, Jetpack Compose and Jetpack libraries. Use Compose for new declarative UI when appropriate. Keep an existing Views/Java/Kotlin project if it is stable or if specialized view integration makes it the safer choice.

Typical structure (adapt to the actual project; do not force a rename):
- app module: application entry point, manifest, resources and platform wiring.
- feature packages/modules: screens and feature state.
- data: repositories, local/remote data sources and migrations.
- domain: reusable use cases if warranted.
- core/platform: media, files, permissions, networking, analytics and shared utilities.
- src/test: local JVM tests.
- src/androidTest: instrumented tests on emulator/device.

Use one Activity as a host where it suits the app, with navigation and screen state managed by the selected UI architecture. Do not keep all business logic in Activity or Composable functions.

## 2. Preflight before coding

Inspect:
1. Gradle Wrapper version and distribution.
2. Android Gradle Plugin version and its official Gradle/JDK compatibility.
3. JDK used by Gradle; Android Studio JBR and shell JAVA_HOME may differ.
4. compileSdk, targetSdk and minSdk; compare targetSdk with current Play policy if publishing.
5. Kotlin, Compose compiler/plugin, KSP/KAPT, NDK and native dependency versions if present.
6. Build variants, flavors, signing config, app ID, manifest placeholders and resource overlays.
7. Required ABI/device features, media codecs, permissions and hardware.
8. Whether an Android SDK and emulator/device are available on the current runner.

Never copy a new AGP/Kotlin/JDK version from a random sample. Follow the compatibility table for the actual toolchain. The official JDK guide shows that a Gradle JDK mismatch produces explicit build failures; its example is not a permanent version rule.

## 3. Runtime and lifecycle

Android may recreate activities and may kill the process to recover resources. A component can be launched independently; do not rely on activity fields as durable storage.

- Put durable data in repositories backed by an appropriate database or file store.
- Save small restorable UI state with supported saved-state mechanisms.
- Restore navigation and scroll state intentionally.
- Handle rotation, fold/unfold, multi-window, process recreation and activity recreation.
- Keep services and receivers narrowly scoped and manifest declarations accurate.
- Avoid assuming an app that moves to the background can execute arbitrary continuous work.

For reliable work that must survive app exit or device reboot, evaluate WorkManager. Use coroutines for in-process async work that does not need persistent scheduling. Select the API by task urgency, duration, constraints and platform policy; WorkManager is not a universal immediate-background-execution mechanism.

## 4. UI, layouts and animation

- Build reusable native components and explicit screen state.
- Match HTML measurements using density-aware layout values; do not equate CSS pixels directly with physical pixels.
- Adapt to compact/medium/expanded window sizes, orientation, foldables, tablets and desktop windowing while preserving the original design intent.
- Support touch and input methods available to the target device.
- Add semantics/content descriptions, focus order and accessible state; verify TalkBack behavior.
- Map CSS transitions/keyframes to Compose animation APIs or native View animation/drawing. Preserve trigger, duration, delay, easing, interruption and repeat rules.
- Avoid expensive recompositions and huge image decoding on the UI thread. Measure using Layout Inspector, tracing and benchmarks.

## 5. Permissions, files and storage

- Declare only permissions actually needed.
- Request runtime permissions at the point a feature needs them; explain the user benefit.
- Handle deny, deny-with-don't-ask-again, one-time/limited access and revocation.
- Prefer the Storage Access Framework for user-selected documents/folders and persistable URI grants when appropriate.
- Prefer the Photo Picker for user-selected images/video when appropriate.
- Use MediaStore for public media collection use cases and app-specific storage for private app data.
- Do not assume a raw filesystem path is always available or durable. Use content URIs and handle missing/unreadable files.
- Do not request broad all-files access just to simplify porting a web file picker.
- Use DataStore for small preferences and Room/SQLite for relational data; define migrations and corruption recovery.

## 6. Network, media and device capabilities

- Use Android platform networking and media APIs or a vetted library with a supported license.
- Handle network changes, airplane mode, DNS/TLS failures, captive portals, timeouts, cancellation and background constraints.
- For audio/video, test supported codecs, containers, DRM restrictions, audio focus, route changes, Bluetooth, media session integration and lifecycle behavior on real target hardware.
- Do not infer a hardware decoder exists because an emulator plays the sample.
- Check device API and feature availability at runtime; provide safe fallback paths and clear errors.

## 7. Android CLI and specialist skills (optional)

When the Google Android CLI is installed, use it as an additional inspection and device-verification tool, not as a replacement for Gradle, Android Studio or ADB.

Preflight:
- Check the installed CLI/version and its help output before relying on a newer subcommand.
- Use the CLI's skills listing/search to discover focused official Android skills.
- Install only relevant specialists (for example testing setup, adaptive Compose, permissions security, ANR audit or R8 analysis) when the agent environment supports it.
- Do not install every skill by default and do not add skill files to the target app repository unless that repository change is authorized.

Useful documented device inspection capabilities:
- Android UI hierarchy/layout inspection, including text, content descriptions, states, interactions and bounds.
- Device screenshot capture and annotated screenshots.
- UI interaction/journey evaluation and artifact inspection.
- SDK/emulator/device management and official Android documentation lookup.

For UI parity, combine hierarchy inspection with screenshot capture. Visually inspect every screenshot before deciding the UI matches; custom drawing, image-only labels or system UI can be absent from a hierarchy dump. Preserve reference HTML screenshots and place device captures under a separate evidence directory.

If Android CLI is unavailable, use the Android SDK, Gradle Wrapper, ADB, emulator/device and Android Studio tools already present. Do not install or upgrade toolchains automatically when the change could destabilize a working project; inspect compatibility first.

See [ANDROID_SPECIALIST_SKILLS.md](ANDROID_SPECIALIST_SKILLS.md) for specialist selection and installation rules.

## 8. Build, tests and packaging

Use the repository's Gradle Wrapper. Typical tasks, only when those tasks exist:
- inspect: ./gradlew tasks
- unit tests: ./gradlew test
- lint: ./gradlew lint
- debug package: ./gradlew assembleDebug
- release APK: ./gradlew assembleRelease
- release bundle: ./gradlew bundleRelease
- connected tests: ./gradlew connectedCheck (requires configured test device/emulator).

On Windows hosts use gradlew.bat with equivalent tasks. Run clean builds after diagnosing incremental-build anomalies, not as a ritual after every small edit.

Packaging:
- APK is an installable package; it must be signed before installation.
- AAB is a publishing artifact for Google Play; sign it with the upload key and use Play App Signing for distribution according to current Play workflow.
- Protect keystore files, passwords and signing properties. Never commit them. Do not generate a release key and pretend it belongs to the user; document who owns it and where it is stored securely.
- Check package ID, versionCode/versionName, minSdk, targetSdk, ABI, resource shrinking, ProGuard/R8 rules, native libraries, permissions and release build type.
- Verify the actual artifact can be installed/upgraded on a clean compatible device.

## 9. Common Android failure patterns

| Symptom | Likely cause | Diagnostic and safe correction |
|---|---|---|
| AGP says JDK version too old | Gradle is running on an incompatible JDK | Inspect ./gradlew --version and IDE Gradle JDK; use a JDK supported by the project's AGP. |
| SDK location not found | SDK missing or local path not configured | Install the required SDK packages; set SDK environment/local config without committing machine-specific paths. |
| Could not resolve plugin/dependency | Network, repository, version or credentials issue | Check repository URL, proxy, TLS, artifact coordinates and version catalogs; do not blindly upgrade all dependencies. |
| Manifest merger failed | Conflicting manifests, permission or provider declarations | Inspect the manifest-merger report and dependency manifests; reconcile intentionally. Never delete permissions blindly. |
| Duplicate class | Multiple incompatible transitive artifacts | Inspect dependency tree; exclude or align only the conflicting dependency and rerun tests. |
| Resource linking/AAPT failure | Invalid resource name, malformed XML, missing resource or duplicate resource | Fix the first resource error; check lowercase naming, qualifiers and module source sets. |
| Unresolved reference / Compose compiler mismatch | Kotlin, Compose plugin/compiler or library version mismatch | Align using current official compatibility guidance; retain lock/version catalog discipline. |
| App crashes after rotation or return | State wrongly held in Activity/Composable or lifecycle leak | Reproduce with rotation/process recreation; move durable data out of UI objects and restore state. |
| File import works only for one path | Code assumes raw path or broad storage access | Use content URI/SAF/MediaStore correctly; test cloud providers, removable storage and revocation. |
| Background task never runs | Wrong API, constraints, battery policy or expectation of immediate execution | Use WorkManager for persistent deferrable work; inspect work state/constraints and document OS scheduling. |
| APK install fails on update | Signing certificate differs or package identity changed | Compare signing certificate and application ID; preserve original signing key. Uninstall only with explicit backup/data-loss approval. |
| Release crashes but debug works | R8 shrink/obfuscation, resource shrinking, missing native library or release-only config | Reproduce release build, inspect mapping/logcat and add narrow keep rules backed by evidence. |
| Media fails on certain devices | Unsupported codec/profile, missing permission, audio focus or hardware decoder path | Collect device/API/codec details; test fallback and real hardware; don't claim universal decode support. |

## 10. Definition of Android completion

A successful build is not a device acceptance test. Report separate results for unit tests, lint, instrumented/UI tests, install/upgrade, lifecycle recreation, permissions/storage, network, media/hardware, accessibility, release artifact and signing. If no physical device exists, mark hardware/device checks pending. Never say the Android app is complete when required API policy, signing or install checks are unverified.
