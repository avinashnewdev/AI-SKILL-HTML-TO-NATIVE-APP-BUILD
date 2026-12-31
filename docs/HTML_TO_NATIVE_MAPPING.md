# HTML / CSS / JavaScript to Native Mapping Guide

This guide converts browser concepts into native concepts. It is a mapping aid, not a promise that every browser API has an identical native replacement. Inspect actual source usage and select an OS-supported equivalent.

## 1. Source inventory before mapping

Trace every dependency from the actual HTML entry point:
- script/style imports, lazy-loaded modules and dynamic imports;
- CSS files, CSS variables, custom fonts, icon fonts, SVGs and pseudo-elements;
- image/video/audio resources, MIME types, codecs and external URLs;
- browser storage, cookies, IndexedDB, service workers and cache;
- DOM events, keyboard shortcuts, pointer/touch handlers and drag/drop;
- network endpoints, auth flows, CORS assumptions and browser security policy;
- window history/router, deep links and browser lifecycle;
- canvas, WebGL, WebAudio, WebRTC, file input/download, clipboard and notifications.

Build a source-reference inventory with file path, line/range or symbol, screen/control, behavior and destination in native code. Do not infer that an unused dependency is required, and do not delete source just because the native port does not consume it.

## 2. Mapping table

| Web source concept | Native target concept | Porting rule |
|---|---|---|
| HTML document / DOM tree | Native screen/view hierarchy | Build a real native view tree; no embedded web browser. |
| CSS layout: Flexbox/Grid/position | Native layout containers, constraints, stack/grid/list/layout APIs | Translate dimensions, constraints, alignment and overflow; validate at the same viewport sizes. |
| CSS px / rem / viewport units | OS logical units / density-independent units / points | Measure reference scale; do not treat CSS pixels as hardware pixels. |
| CSS variables/themes | Central native design tokens / resource dictionaries / asset catalog colors | Preserve exact values and variants; do not silently impose a new theme. |
| CSS fonts and typography | Native font resources and text styles | Preserve font file, weight, size, line height and tracking; compare actual rendering. |
| SVG / icon font | Native vector drawing, asset catalog, vector drawable, icon resource | Preserve shape and stroke; don't replace with an approximate symbol. |
| CSS transitions/keyframes | Native animation/transition system | Match event trigger, duration, delay, easing, repeat, direction and interruption. |
| DOM event listeners | Native control actions / gesture recognizers / command handlers | Keep each action's semantics and state transition. |
| JavaScript component state | ViewModel / observable model / state holder / controller | Separate transient UI state from persistent app data. |
| localStorage | Preferences/key-value persistence | Use for small non-sensitive settings, not large relational data. |
| sessionStorage | Scene/screen/session-scoped state | Define restoration and discard semantics deliberately. |
| IndexedDB | SQLite/Room/SwiftData/Core Data/other native database | Migrate schema and data; preserve IDs, indexes, relationships and transactional behavior. |
| Cookies/session tokens | Platform authentication/session storage + secure credential store | Do not put secrets in plain preferences or source code. |
| fetch / XMLHttpRequest | Platform HTTP client / URLSession / HttpClient / native networking | Preserve API contract, auth, timeout, cancellation, retry and TLS policy. |
| Browser CORS behavior | Native networking policy and server/API authorization | CORS is a browser policy, not a replacement for API authentication. Preserve server-side access controls. |
| Router/history/back | Native navigation stack, deep-link/file/protocol activation | Match routes and back behavior; account for OS back gestures and window activation. |
| input type=file | Android SAF/Photo Picker, Windows picker, iOS/macOS document/media picker | Use user-mediated scoped access, not broad permissions by default. |
| download anchor | Native save/export/share flow | Respect chosen save destination and error/overwrite semantics. |
| Clipboard API | Native clipboard/pasteboard | Request/use access according to platform rules; show user feedback if appropriate. |
| Notifications API | Android notification system / Windows notifications / Apple UserNotifications | Add only justified capability; request authorization where required. |
| Web Audio / HTML media | Platform audio/video/media frameworks | Preserve formats, playback controls, focus, routes, subtitles and metadata; hardware support differs. |
| WebGL / Canvas | Native graphics, custom drawing, Skia/DirectX/Metal/Canvas APIs | Identify exact rendering and interaction semantics; benchmark and compare frame output. |
| WebRTC | Native real-time communication stacks | Validate camera/microphone permission, transport, codec, background and network constraints. |
| Service worker/background page | Platform-specific background task/service/job model | Never assume a service worker maps to permanent mobile background execution. |
| Browser fullscreen / picture-in-picture | OS fullscreen/windowing/PiP APIs | Verify user gestures, OS chrome, orientation, multi-window and platform policy. |
| Drag/drop | Native drag-and-drop, file provider and data transfer APIs | Test file URLs, MIME/content types, hover/drop target and permissions. |
| print | Native print/document export framework | Match page layout, scale, margins and preview behavior. |

## 3. Screen and behavior mapping method

For each screen:
1. Capture original screenshot at known logical size, viewport and scale.
2. List all visible controls and their states.
3. Trace each control's event handler and called JavaScript functions.
4. Trace all storage/network reads and writes.
5. Record navigation and lifecycle side effects.
6. Map each item to one native screen/control/state holder/repository/platform adapter.
7. Create a test for each user-visible state change.
8. Compare native screenshot and interaction against the source.

Do not port only the initial static state. Include dialogs, dropdown options, validation messages, keyboard focus, disabled states, loading indicators, hover/pressed states, empty results, failure states and animation completion.

## 4. Animation fidelity

For every animation record:
- trigger condition and source event;
- initial and final property values;
- property type (position, opacity, scale, rotation, color, path, blur, scroll, audio waveform);
- duration, delay, easing/curve, spring/damping where relevant;
- repeat count, direction, autoplay and pause/resume rules;
- behavior when interrupted, app backgrounded or view removed.

Implement using the selected platform's animation APIs. A 300 ms CSS transition does not necessarily look identical to a native spring or implicit animation. Measure rendered output; do not approximate by name alone.

## 5. Browser-only feature replacement

Some web capabilities have no one-to-one native API. For each one:
1. Verify it is actually used in reachable product behavior.
2. Determine the user's intended outcome, not merely the browser method name.
3. Identify the supported native platform API and its permission/entitlement rules.
4. Build a thin adapter behind an app-owned interface.
5. Preserve user-visible behavior and provide a truthful fallback if the OS does not support the capability.
6. Add tests for supported, denied, unavailable, offline and failure cases.
7. Document any genuine unavoidable difference in KNOWN_LIMITATIONS.md.

Never silently remove the feature. Never add an unrestricted permission just to emulate an old browser API.

## 6. Data migration

Before porting browser persistence:
- identify database keys, schemas, indexes, object stores, relationships, serialized versions and data volume;
- distinguish account data from local-only data;
- define import/export and backup behavior;
- build idempotent migrations where applicable;
- preserve unknown/future fields when safe;
- verify rollback/recovery and interrupted migration;
- retain original source and original user data until migrated data is verified.

For an existing released native application, preserve application identifiers, signing continuity, install/update compatibility and existing user data. A visual rewrite must not become an accidental uninstall/data-loss event.

## 7. Final mapping rule

Every source requirement must have one of: native implementation path + test evidence, an explicitly excluded user-approved requirement, or a blocker with reason. No unmapped controls, screens, assets or JavaScript behavior may disappear from the final report.
