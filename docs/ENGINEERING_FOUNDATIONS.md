# Native Application Engineering Foundations

Research baseline: 31 December 2026. This guide explains the concepts every agent must understand before porting a browser application into an operating-system application. Platform-specific details live in the four platform guides.

## 1. What an application actually is

A native application is not just a screen. It is a program launched and governed by an operating system. The OS loads the executable and libraries, creates a process, grants capabilities and permissions, routes user input, schedules threads, manages windows and lifecycle events, and may suspend, terminate, or restrict the app. The application must coordinate:

1. **Entry point and lifecycle** — process startup, window/scene/activity creation, activation, deactivation, restoration, termination.
2. **Presentation layer** — native view tree, drawing, layout, focus, accessibility, navigation, animation and input.
3. **Application/domain logic** — validation, workflows, calculations, state transitions and rules.
4. **Data layer** — persistence, repositories, caches, import/export, migrations and synchronization.
5. **Platform adapters** — file dialogs, notifications, media, audio, video, Bluetooth, system integration, permissions and background work.
6. **Packaging and trust** — bundle/package identity, architecture, resources, signatures, entitlements, installer and update channel.
7. **Quality evidence** — automated tests, device/OS tests, logs, UI comparisons, release validation and rollback plan.

A native conversion is complete only when these layers work together on the selected OS. A successful compiler exit code proves only that a build step passed.

## 2. A practical native architecture

Use a layered design, adapted to the existing codebase rather than imposed mechanically:

- **UI / presentation:** native screens and controls; receives state and emits user actions.
- **State holder / view model / presenter:** transforms actions into state changes; coordinates asynchronous work; owns screen-scoped state.
- **Domain / use cases:** reusable business rules, validation and workflows where complexity warrants it.
- **Data / repositories:** the stable interface to local and remote data; owns caching and source-of-truth policy.
- **Data sources:** database, preferences, filesystem, network, operating-system service or media engine.
- **Platform adapters:** narrow interfaces for OS-specific functionality.
- **Composition root:** creates and injects concrete implementations at startup.

Keep dependencies flowing inward toward stable rules. Do not make a view directly open a database, perform a network request, or own a long-running media engine. Avoid creating an elaborate domain layer for a tiny app; architecture should match actual complexity.

### Single source of truth and state categories

Separate:
- **Transient UI state:** current focus, open menu, selected tab, animation progress, unsaved search text.
- **Restorable UI state:** current route, scroll position, selected item, draft where needed.
- **Durable user data:** preferences, library records, playlists, saved documents, profiles and history.
- **Derived state:** counts, filtered items, computed labels and playback progress; recompute from authoritative data where possible.

Do not treat an in-memory screen object as durable storage. Mobile operating systems can destroy the process. Desktop apps can be force-quit or stopped during OS updates and power loss. Save durable changes at safe boundaries and restore explicitly. SwiftUI's view state is for view-lifetime state, not a substitute for persistent storage; Android components can be launched independently and their process can be killed. See official architecture links in RESEARCH_SOURCES.md.

### UI thread and asynchronous work

- Keep UI work on the framework's required UI/main thread.
- Never block the UI thread with disk scanning, database work, network calls, media probing, image decoding, hashing or large JSON parsing.
- Use the platform's supported async/concurrency primitives. Return results to the UI through observable state or an explicit dispatcher.
- Define cancellation and ownership for work tied to a screen or playback session.
- Use bounded concurrency for scanning/importing large libraries.
- Handle races: the user may navigate away, replace a file, stop playback or start a second request while the first request is running.
- Do not share mutable state across threads without the platform's synchronization or actor/thread-safety rules.

## 3. Lifecycle is not the same on every OS

| Platform | Lifecycle model to design for | Engineering consequence |
|---|---|---|
| Android | Activities/components can be recreated; the app process can be killed under resource pressure; configuration and multi-window changes occur. | Persist durable state outside components; restore transient state deliberately; use WorkManager for reliable deferrable work. |
| Windows desktop / WinUI 3 | A desktop process generally keeps running while hidden/minimized until closed or terminated; power policies can still throttle or suspend work. | Save on meaningful state changes and shutdown; handle activation, file/protocol launch, power and unexpected termination. |
| iOS | App/scene transitions and background execution are controlled by the OS; arbitrary continuous background execution is not guaranteed. | Persist before leaving active state; request only eligible background modes/tasks; design work to pause, resume or finish within OS grants. |
| macOS | Desktop app/window/document lifecycle; windows can close while process remains alive; app may be quit or relaunched. | Separate app lifetime from window lifetime; restore windows/documents as appropriate; handle menus, multiple windows, termination and file access. |

Never transplant one OS lifecycle assumption to another. Do not promise users a permanent background task where the OS does not provide one.

## 4. Storage and secrets

Choose storage by data type and required lifetime:

| Data | Typical approach | Rules |
|---|---|---|
| Small user settings | Android DataStore / Windows app settings / UserDefaults | Version the schema; handle corruption/defaults; do not store large libraries here. |
| Structured local data | Room/SQLite / SQLite or app data / SwiftData or Core Data | Use transactions, migrations, indexes and backup/export policy. |
| User-selected files | OS file picker and scoped URI/bookmark/token | Preserve granted access only according to platform rules; revalidate when opening later. |
| Media library | Platform media APIs plus app database/index | Treat files as removable, moved, renamed, permission-revoked or unavailable. |
| Credentials and tokens | Android Keystore-backed encrypted storage / Apple Keychain / Windows Credential Manager or protected OS store | Never hardcode, log, commit or put secrets in screenshots/reports. |
| Cache and temporary files | App cache/temp locations | Safe to rebuild; define quotas and cleanup; never make the only copy of user data a cache. |

Create explicit data migrations when the web app already has localStorage, IndexedDB, downloaded files or account state. Do not silently discard or rename user data. Ask only if a destructive conversion or irreversible format change is unavoidable.

## 5. Networking, permissions and privacy

- Use HTTPS/TLS and platform networking APIs. Set explicit timeouts, cancellation, bounded retries, exponential backoff with jitter for transient failures, and clear offline/error states.
- Do not retry permanent errors, authentication failures or invalid input endlessly.
- Never embed private API keys, signing keys, service credentials or administrator tokens in client code. Client binaries can be inspected.
- Request only permissions/capabilities needed for a user-visible feature. Explain the reason close to the moment of use; handle denial, limited access and later revocation.
- Treat user-selected file access differently from broad library access. Prefer system pickers and least privilege.
- Validate untrusted files, network responses, media metadata, filenames and deep links. Set resource limits for large media and archive inputs.
- Record data collection and third-party SDK behavior. Follow current store privacy declarations and platform manifest requirements.
- Avoid broad certificate pinning unless there is an explicit threat model and safe certificate rotation strategy.

## 6. Native UI fidelity and design preservation

The original HTML/CSS/JS is the visual and behavioral specification, not the implementation that will be shipped.

For every source screen, record:
- reference viewport, aspect ratio, device scale/density, orientation and window size;
- exact text, font files, font weight, line-height, letter spacing and text alignment;
- colors, alpha, gradients, borders, radii, shadows, icon glyphs and image crop;
- layout dimensions, spacing, alignment, scroll physics, overflow and z-order;
- hover, focus, pressed, selected, disabled, loading, empty, validation and error states;
- animation triggers, sequence, duration, delay, easing, repeats and interruption behavior;
- mouse, touch, keyboard, controller, accessibility and system navigation behavior.

Implement the same design using native controls, custom native drawing or a mix. Standard system controls may have different metrics and default styling; customize them or draw a native component when required to match the reference. Do not use WebView or an embedded browser to obtain superficial parity.

Compare screenshots at matching logical dimensions and scale factors. A pixel comparison is meaningful only when the reference and capture conditions match. Use image diff/perceptual comparison plus manual inspection; investigate all material differences. Native font rasterization, OS chrome and system-owned surfaces may differ; document unavoidable differences instead of falsely claiming pixel-perfect parity.

Preserve responsive behavior, not merely one screenshot. Recreate the source breakpoints and add only the native window-size/form-factor handling required to keep the same intended design usable.

## 7. Framework selection rules

The user's platform selection determines the deliverable. The framework is a technical choice the agent should make from repository evidence:

| Target | Greenfield default to evaluate | Keep existing when viable | Important alternatives |
|---|---|---|---|
| Windows | WinUI 3 + Windows App SDK | WPF, WinForms, Win32, Qt or existing C++ app | .NET MAUI / React Native Windows only when shared cross-platform code is a stated priority. |
| Android | Kotlin + Jetpack Compose | Existing Views / Java / Kotlin architecture | Kotlin Multiplatform for shared logic; Flutter only when its rendering model and product constraints are accepted. |
| iOS | Swift + SwiftUI | UIKit / existing Swift project | Shared domain code where it does not compromise platform behavior. |
| macOS | Swift + SwiftUI | AppKit / existing native desktop project | SwiftUI + AppKit interop for desktop-specific needs. |

Do not migrate a healthy native project to a fashionable framework. Do not assume a cross-platform framework creates identical platform UI or removes OS packaging, permissions, signing and testing. Shared business logic is often safer than forcing one shared visual layer.

## 8. Performance and resource management

- Measure before optimizing. Establish startup, interaction, scrolling, memory, CPU, I/O, battery and media baselines.
- Virtualize large lists; paginate/index large libraries; decode thumbnails at display size; cache by stable identity.
- Avoid main-thread file scans and unbounded parallel media probes.
- Use cancellation, backpressure and bounded queues.
- Release media, camera, audio and hardware resources when focus/lifecycle changes require it.
- Test low-memory, low-storage, slow-network, thermal and older-device conditions where the app requires them.
- Do not remove required features or quality checks to make a benchmark look better.

## 9. Version and dependency discipline

Before choosing versions, inspect the existing lockfiles and official compatibility matrices for the currently installed IDE, SDK, compiler, runtime and plugins. Do not write stale version numbers into generated projects. Pin compatible versions, commit lockfiles where appropriate, and record the tested toolchain. Upgrade one dependency layer at a time. Check maintenance status, license, security advisories, transitive dependencies and platform support before adoption.

## 10. Research and change control

Official platform documentation is the source of truth for APIs, policies, SDK compatibility, signing and distribution. The source list is in RESEARCH_SOURCES.md. Re-check it at the start of each real migration because OS/store requirements and SDK versions change. If official documentation conflicts with an old example, follow the current official documentation and record the change.
