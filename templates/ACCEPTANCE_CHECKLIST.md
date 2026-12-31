# Native App Acceptance Checklist

Mark each item PASS, FAIL, NOT RUN, or BLOCKED. Attach evidence such as test names, screenshot paths, logs, or CI links.

## Platform selection gate
- [ ] User explicitly selected one or more targets before target-repository work began.
- [ ] Every selected platform has a separate implementation/build/test result.
- [ ] DMG requests are treated as macOS app + disk-image packaging, not as a separate OS.

## Source protection
- [ ] Original HTML/CSS/JavaScript/assets unchanged.
- [ ] Native implementation isolated from original input.
- [ ] No secrets or private signing material committed.

## Build and package
- [ ] Clean debug build passes.
- [ ] Release build passes.
- [ ] APK/installer/package produced where supported.
- [ ] App starts on target environment.
- [ ] Signing state accurately documented.

## UI fidelity
- [ ] Every original screen exists.
- [ ] Text, labels, icons, images, fonts, and colors match.
- [ ] Layout, spacing, alignment, sizes, borders, shadows, and shapes match.
- [ ] Menus, dialogs, overlays, popovers, and scrolling match.
- [ ] Window-size/orientation/responsive states match where applicable.
- [ ] Hover, focus, pressed, selected, disabled, and error states match.
- [ ] Screenshot comparison performed at matching dimensions, or marked not verified.

## Behavior and animation
- [ ] Every control works.
- [ ] Navigation and back behavior work.
- [ ] Form validation and error handling work.
- [ ] Persistence works where required.
- [ ] File, network, permission, audio/video, and hardware paths work where required.
- [ ] Animation trigger, sequence, duration, easing, and loop behavior match.
- [ ] Keyboard and accessibility behavior checked where applicable.

## Quality
- [ ] Unit tests pass.
- [ ] Integration/UI tests pass where available.
- [ ] Lint/static analysis passes.
- [ ] Security/dependency scan completed.
- [ ] No known crash, data-loss, or blocking defect remains.
- [ ] Device-only/manual checks explicitly listed.

## Per-platform result
- [ ] Windows: PASS / FAIL / NOT RUN / BLOCKED / NOT SELECTED
- [ ] Android: PASS / FAIL / NOT RUN / BLOCKED / NOT SELECTED
- [ ] iOS: PASS / FAIL / NOT RUN / BLOCKED / NOT SELECTED
- [ ] macOS .app: PASS / FAIL / NOT RUN / BLOCKED / NOT SELECTED
- [ ] macOS .dmg: PASS / FAIL / NOT RUN / BLOCKED / NOT SELECTED

## Final status — choose exactly one
- [ ] COMPLETE — VERIFIED
- [ ] IMPLEMENTED — DEVICE VERIFICATION PENDING
- [ ] PARTIALLY COMPLETE — BLOCKED
- [ ] NOT STARTED — ACCESS BLOCKED


## Platform-specific release checks
- [ ] Android: Gradle/JDK/AGP compatibility, process recreation, SAF/MediaStore, WorkManager, APK/AAB signing and install/upgrade.
- [ ] Windows: Windows SDK/VS workloads, framework-dependent/self-contained runtime, package identity, MSIX signature trust, clean VM install/update.
- [ ] iOS: macOS/Xcode, simulator and physical-device checks, bundle ID, team/profile/capabilities, privacy manifest and archive validation.
- [ ] macOS: app bundle/architectures, sandbox decision, nested code signature, Developer ID/Hardened Runtime, notarization and DMG mount/launch.
- [ ] All failures entered in FAILURE_TRIAGE_LOG.md; original failure rerun passed after fix.