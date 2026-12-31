# Native App Troubleshooting and Recovery Playbook

This is the mandatory failure-handling guide for the agent. Use it for build, runtime, UI, test, packaging, signing and release failures.

## 1. Non-negotiable debugging behavior

- Do not guess, hide errors, suppress warnings wholesale or make random dependency upgrades.
- Do not remove features, permissions, tests, security checks or source assets just to get a green build.
- Do not replace a native app with WebView, Electron, a mock screenshot, a dummy executable or a no-op control.
- Do not use destructive clean/uninstall/reset steps when they may erase user data without a verified backup and clear authorization.
- Do not expose signing keys, API keys, credentials, tokens, private logs or user data in commits/issues/reports.
- Do not say "fixed" until the original failing command/test passes and relevant regression checks pass.
- Keep the user informed of actual blockers, but do not ask them to run commands the agent can run itself.

## 2. Standard diagnostic loop

For every failure, create or update a row in templates/FAILURE_TRIAGE_LOG.md and follow this loop:

1. **Capture:** exact command/action, exit code, complete relevant log, first causal error, OS/architecture, tool versions, branch/commit and environment. Sanitize secrets and personal data.
2. **Classify:** source code defect, dependency/toolchain, environment/SDK, permissions/capability, runtime/lifecycle, data, external service/network, hardware, packaging/signing or test automation.
3. **Find first cause:** read the earliest causal error and trace subsequent cascades. Do not fix the final stack trace line if the root cause is earlier.
4. **Reproduce:** run the smallest safe command/test or isolate the failing component. Preserve a failing test or minimal reproduction.
5. **Inspect constraints:** existing lockfiles, version matrices, project conventions, previous known-good commits and official documentation.
6. **Form one hypothesis:** state why the proposed change addresses this exact cause.
7. **Patch minimally:** change one root cause at a time; avoid broad refactors while debugging.
8. **Verify:** rerun the exact failure, then adjacent tests, clean/release build as appropriate and a regression check.
9. **Record:** cause, fix, evidence, follow-up risk and commit.
10. **Escalate honestly:** after two unsuccessful attempts on the same diagnosis, stop repeating it and form a new diagnosis. If the next safe attempt still depends on unavailable access, proprietary credentials, host OS or hardware, mark BLOCKED with evidence.

## 3. Cross-platform and repository failures

| Symptom | Likely cause | Investigation / fix |
|---|---|---|
| Repository clone/fetch denied | Private repo permission, invalid token or wrong URL | Verify authenticated identity, repository permission and remote URL; do not print token. |
| Wrong source entry point | Multiple demos/build targets or generated HTML | Inspect README, build config, imports, links and user instructions; ask only if target selection remains impossible. |
| Missing asset at runtime | Case-sensitive path, relative URL assumption, build action or packaging omission | Trace import path and final package contents; preserve case and add an asset-integrity test. |
| UI differs despite same dimensions | CSS pixels vs logical units, font fallback, density, OS chrome, layout engine or missing font | Match scale and fonts, inspect bounding boxes and screenshot diff; implement custom native layout/drawing if needed. |
| Animation stutters | Work on UI thread, excessive invalidation/recomposition, expensive decode or frame timing mismatch | Profile frame trace; move non-UI work off main thread; optimize measured hotspots. |
| App opens then exits | Startup exception, missing runtime, malformed package or unsupported API | Capture OS-native crash/startup logs; test a clean package and find the first exception. |
| Works in Debug but not Release | Optimizer/shrinker, missing resource, signing, conditional compilation or environment config | Reproduce Release; inspect symbols/mapping and final resource/package inventory. |
| CI differs from local | Toolchain drift, secrets missing, case-sensitive filesystem, runner image changed | Record exact runner and version; pin compatible toolchain and reproduce on same OS. |
| Dependency supply-chain issue | Unpinned or compromised package, unexpected transitive update | Inspect lockfile, package provenance and advisory; pin or remove with tests and license review. |
| User data disappears on update | Changed app identity, storage location or migration failure | Reproduce with a copy; preserve identifiers and create verified transactional migration. |
| Source was changed unintentionally | Formatting/code generation or tool command modified original input | Compare protected source checksum/diff; revert only the unintended changes and add guard check. |
| PR/merge conflict | Default branch moved or files changed in parallel | Fetch latest base; rebase/merge safely on work branch; never force-push or overwrite new user work. |

## 4. Android failure patterns

| Error/symptom | First checks | Safe fix |
|---|---|---|
| Gradle/AGP requires a newer JDK | Gradle JVM, JAVA_HOME, Android Studio JBR, AGP compatibility | Select a compatible JDK; do not blindly downgrade Gradle or AGP. |
| SDK components missing | ANDROID_HOME/SDK path, compileSdk/build-tools/NDK | Install project-required components using supported SDK manager. Keep local machine paths uncommitted. |
| Dependency resolution failure | Maven repositories, proxy/TLS/auth, coordinates, version catalog | Fix repository/connectivity or exact coordinate. Don't disable TLS or use unknown mirrors. |
| Manifest merger conflict | Merged manifest report and library manifest | Correct only conflicting declarations with a clear permission/provider rationale. |
| Duplicate class | dependency graph and transitive versions | Align versions or exclude the duplicate transitive module. Test dependent features. |
| Kotlin/Compose incompatibility | Kotlin Gradle plugin, Compose plugin/compiler, compiler extensions | Align exact compatibility set from current docs. |
| Resource linker failure | first AAPT error, resource filename/qualifier/XML | Correct invalid/missing resource; inspect generated resource overlays. |
| Activity loses state | rotation, process kill, saved-state and repository boundaries | Persist durable state and restore screen state explicitly. |
| Permission/storage failure | API level, declared permission, runtime grant, URI access | Use SAF/Photo Picker/MediaStore and handle denial/revocation. |
| WorkManager delayed/not running | constraints, battery, work state, network requirement | Check scheduler state and use appropriate task API; never assume exact start time. |
| Install/update signature mismatch | package ID and signing certificate fingerprint | Use the original authorized key; do not uninstall a user's only data copy as first fix. |
| Release-only crash | R8 rules, reflection, resources, native library/ABI | Inspect mapping and release log; add a narrowly scoped keep rule only when evidence supports it. |
| Media/codec error | device/API, MIME/container, codec profile, surface, audio focus | Add supported fallback and test on target hardware; report unsupported codecs. |

## 5. Windows failure patterns

| Error/symptom | First checks | Safe fix |
|---|---|---|
| MSBuild/project SDK unavailable | Visual Studio workload, MSBuild, Windows SDK | Install required tools on a Windows runner; don't fabricate successful cross-build. |
| NuGet restore error | package source, lockfile, proxy, credentials | Fix source/credentials securely and preserve deterministic versions. |
| XAML type/thread exception | dispatcher/UI-thread affinity | Keep framework UI objects on UI thread; move only business/I/O work to worker. |
| WinAppSDK DLL/runtime missing | framework-dependent/self-contained and bootstrapper setup | Configure a supported deployment model and test its documented prerequisite path. |
| MSIX signature invalid/untrusted | signature, certificate chain, device trust | Sign with authorized cert and verify trust on test device. |
| Publisher mismatch | package manifest identity vs certificate subject | Align through authorized package identity/signing settings. |
| Install fails on clean machine | runtime, framework package, architecture, capabilities | Reproduce in clean VM and install only documented prerequisites; choose correct dependency deployment. |
| Packaged file picker/access denied | package identity, capabilities and picker APIs | Use supported picker and grant model; test packaged install. |
| ARM64/x64 load failure | native DLL and package architecture | Build matching architecture and check all transitive native binaries. |
| Window/rendering/thread hang | UI thread blocked, dispatcher deadlock, synchronous I/O | Capture dump/log, isolate blocking call and use asynchronous path. |
| App update breaks data | package version, identity and migration | Test upgrade with copied prior-version data; don't change identity casually. |
| UI automation fails | wrong AUMID/exe path, automation tree or driver | Follow current Appium Windows driver docs; old WinAppDriver is not the preferred maintained path. |

## 6. iOS failure patterns

| Error/symptom | First checks | Safe fix |
|---|---|---|
| xcodebuild unavailable | Host OS, Xcode install, selected developer directory | Use a real macOS/Xcode runner. |
| No matching destination | Installed simulator runtime, scheme, destination list | Select an available destination or install the correct runtime. |
| Package resolution/module missing | Package.resolved, target membership, platform support | Resolve exact dependency issue; retain lockfile. |
| Bundle ID/profile mismatch | Bundle ID, team, App ID, selected profile | Align profile and app ID; preserve existing production bundle ID. |
| Signing certificate invalid | team/account, certificate expiry/revocation | Renew through authorized account; never put private key in repo. |
| Entitlement not provisioned | App ID capability, team approval and profile | Configure only the required supported capability. |
| Archive validates but App Store upload fails | export method, metadata, privacy manifest, SDK requirements | Inspect Xcode/App Store Connect validation logs and address exact failing rule. |
| Simulator-only success | missing physical hardware/service behavior | Verify on actual device when feature depends on hardware or device services. |
| Background work doesn't run | wrong background mode/task expectation | Use supported background tasks and design for OS scheduling. |
| Privacy manifest validation error | app/SDK PrivacyInfo.xcprivacy and required-reason declaration | Audit app and SDK manifests against current Apple requirements. |

## 7. macOS failure patterns

| Error/symptom | First checks | Safe fix |
|---|---|---|
| No Xcode/macOS SDK | runner OS, Xcode install and SDK | Use authorized macOS runner; do not claim macOS build from source-only checks. |
| Wrong architecture / missing library | lipo/architecture, embedded frameworks and helper binaries | Rebuild or replace dependency with matching architecture slices. |
| Sandbox permission denied | entitlements and security-scoped bookmark lifecycle | Use correct user-selected access and add only necessary entitlement. |
| Code signature invalid | nested code signing order, resources changed after signing | Sign all nested executables/frameworks correctly, then verify final bundle. |
| Hardened runtime blocks helper/plugin | nested code, runtime exception, library validation | Sign helper and apply only justified documented entitlements. |
| Notarization rejection | notarytool log, Developer ID identity, hardened runtime, timestamp | Resolve first reported issue and submit again; do not bypass Gatekeeper. |
| DMG exists but app doesn't open | verify .app separately before disk image packaging | Correct app bundle, signature and notarization before regenerating DMG. |
| App Store rejects sandbox | App Sandbox entitlement/capabilities and file access | Meet App Store sandbox requirements and test scoped file access. |

## 8. Signing and secret-safety incident response

If a secret or signing key is accidentally committed:
1. Stop further publishing and inspect exposure scope without copying the secret into chat/logs.
2. Tell the owner which credential category and repository path was exposed, not the credential value.
3. Ask the owner to revoke/rotate the credential through its issuer.
4. Remove it from current code and prevent reintroduction using secure storage and secret scanning.
5. Treat Git history and forks/caches as potentially exposed. History cleanup is not a substitute for revocation.
6. Do not perform credential revocation or rewrite repository history unless explicitly authorized and the proper tool/access is available.

## 9. Blocker vs defect

- **Defect:** code/build/package behavior can be corrected with available source and tools. Fix it.
- **Environment blocker:** missing SDK, OS runner, emulator, device, toolchain or network service. Complete safe source work; record exact missing prerequisite.
- **Credential blocker:** signing/team/store credential is unavailable. Never ask for a private key in chat; request secure owner-managed setup or leave unsigned artifact.
- **Product decision blocker:** requirement cannot be inferred and choosing wrong would destroy data, violate policy or change user-visible product scope. Ask one targeted question.
- **Hardware acceptance blocker:** cannot verify physical codec, Bluetooth, camera, sensor or device behavior. Mark pending.

No blocker may be converted into PASS by changing the checklist.
