# iOS Native Engineering Guide

Research baseline: 31 December 2026. Re-check current Xcode, SDK, App Store Connect, signing, privacy and review requirements before every release.

## 1. Required environment and stack

Native iOS builds require Apple's Xcode toolchain on macOS. A Windows or Linux development host can edit shared source, but it cannot replace a supported macOS/Xcode build and signing environment for a genuine iOS deliverable.

Greenfield default to evaluate: Swift + SwiftUI. Preserve UIKit in a stable existing app or where a required API/component has no suitable SwiftUI path. SwiftUI can interoperate with UIKit; use a hybrid intentionally rather than rebuilding complex proven behavior without reason.

Preflight:
- macOS host/runner, Xcode version and selected developer directory.
- Installed iOS SDK and simulator runtimes.
- Swift compiler/toolchain and package resolution.
- Xcode project/workspace, scheme, targets and build configurations.
- Bundle identifier, team, signing style, entitlements and deployment target.
- Device registration/provisioning availability for physical-device development.
- Required capabilities and privacy purpose strings.
- Privacy manifests for the app and included SDKs where required.

## 2. App lifecycle and state

iOS controls when an app/scene is active or in the background. Do not assume a general app can execute forever in the background. Save durable state as the app becomes inactive/backgrounded, respond to scene transitions, handle termination/relaunch and make long operations resumable where possible.

Use SwiftUI's state for view-lifetime and transient UI state. Use an intentional persistence layer such as SwiftData/Core Data/files or a service-backed repository for durable data. Choose the simplest reliable model for the app; do not make in-memory View state the database.

Use BackgroundTasks and declared capabilities only for permitted, user-justified work. Background refresh/processing tasks are scheduled by the OS; they are not a guarantee of immediate arbitrary execution.

## 3. Permissions, files and privacy

- Ask for protected-resource access only when needed and supply an accurate purpose string.
- Handle denied, restricted, limited and later-revoked authorization.
- Use document/photo/media pickers and scoped file access rather than assuming unrestricted access to the filesystem.
- Store credentials in Keychain, not UserDefaults or source code.
- Use privacy manifests for data collection and required-reason APIs as applicable to the app and third-party SDKs. Verify current required SDK lists and App Store Connect validation rules.
- Minimize collected data and third-party SDKs. Document what is collected, transmitted, retained and deleted.
- Respect user privacy and store policies. Never fabricate permission prompts or claim capabilities the user did not grant.

## 4. UI and interactions

- Recreate each HTML screen using SwiftUI or UIKit views, custom shapes/drawing and platform-specific input handling.
- Preserve visual sizes, typography, image crop, color, layout, animation and interaction states against the supplied reference.
- Support safe areas, device classes, dynamic type/accessibility needs and orientation/window behaviors without redesigning the visual specification.
- Implement navigation, sheets, alerts, keyboard behavior, gestures, focus and state restoration deliberately.
- Test screen transitions, interrupted operations, app background/foreground and low-memory termination.
- Use Swift concurrency with actor isolation and correct MainActor use for UI; avoid unsafe shared mutable state.

## 5. Xcode builds and testing

Inspect existing schemes and destinations first. Use xcodebuild or Xcode UI with the correct workspace/project, scheme, configuration and destination. Do not invent scheme names or simulator identifiers. Typical operations, after discovering valid values:
- list schemes/destinations;
- build for a simulator destination;
- run unit/UI tests on supported simulator destinations;
- archive for a generic iOS device destination;
- inspect the result bundle and build report.

Use unit tests for logic, integration tests for connected components, UI tests with XCTest/XCUIAutomation for user journeys, and performance tests for critical paths. Simulator tests are useful but do not fully represent physical-device performance or hardware. Test real devices for camera, Bluetooth, media, notifications, file provider, push, sensors, background behavior and performance where relevant.

## 6. Signing and distribution

- A unique bundle identifier is required.
- Physical-device and distribution signing depends on a valid Apple development team, certificate, entitlements and provisioning profile.
- Automatic signing can manage some profiles/certificates when a suitable account and permissions are configured.
- Do not change bundle identifiers just to silence signing errors; they affect app identity, keychain groups, associated domains, push and installed upgrade continuity.
- Keep private signing credentials outside the repository and CI logs.
- Create an Xcode archive for the chosen distribution path. Export an IPA where the applicable method supports it.
- TestFlight and App Store distribution require Apple Developer Program enrollment and App Store Connect workflow; do not claim the app was published merely because an archive exists.
- App Store Connect validates build metadata, SDK/tooling and privacy-related requirements; check current policies rather than hardcoding an old target SDK rule.

## 7. Common iOS failure patterns

| Symptom | Likely cause | Diagnostic and safe correction |
|---|---|---|
| xcodebuild not found | Xcode/command-line tools missing or developer directory points elsewhere | Check host is macOS, Xcode installation and selected developer directory. |
| No matching destination | Simulator runtime missing or destination identifier invalid | Discover available destinations and install supported simulator runtime; don't invent UDIDs. |
| No such module | Package not resolved, target membership wrong or platform/architecture unsupported | Resolve package dependencies; inspect target membership and build settings. |
| Swift package resolution fails | Network, repository auth, version conflict or stale package cache | Inspect Package.resolved and source errors; keep deterministic version pins and avoid deleting lockfiles without cause. |
| Signing requires development team | Team not configured or account not available | Configure authorized team and automatic/manual signing. Do not fabricate credentials. |
| Provisioning profile doesn't include bundle identifier | Profile App ID does not match target bundle ID | Align bundle ID/profile/capabilities using the correct team; preserve a published app's identifier. |
| Entitlement not permitted/profile mismatch | Capability not enabled for App ID or provisioning profile | Check target capabilities, App ID and profile; request only the capability the product genuinely uses. |
| Certificate/profile expired or revoked | Signing identity no longer valid | Renew through the authorized Apple account and regenerate profile; never commit private keys. |
| Archive succeeds but export/upload fails | Distribution method, signing, metadata or App Store validation problem | Inspect organizer/export/build logs and App Store Connect validation; keep archive and result artifacts for diagnosis. |
| Simulator succeeds but hardware feature fails | Simulator lacks hardware/service behavior or permissions differ | Test on physical device and implement explicit unavailable-feature fallback. |
| App rejected for privacy manifest or metadata | Missing/outdated manifest, SDK declaration or inaccurate privacy information | Audit app and third-party SDK manifests and current App Store Connect requirements; don't invent data-use declarations. |
| App background work doesn't run immediately | OS schedules eligible tasks based on its policies | Design work as opportunistic/resumable; use supported background modes only for qualifying use cases. |

## 8. Definition of iOS completion

Report source implementation, successful Xcode build, simulator tests, physical-device tests, privacy/capability review, bundle identifier, signing team/profile state, archive/IPA artifact, TestFlight/App Store status and any Apple account/device blocker separately. If no macOS/Xcode runner is available, do not label native iOS build complete.
