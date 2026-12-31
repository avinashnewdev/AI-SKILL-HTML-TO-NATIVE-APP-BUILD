# Native App Acceptance Checklist

Mark each item PASS, FAIL, NOT RUN, or BLOCKED. Attach evidence such as test names, screenshot paths, logs, or CI links.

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

## Final status — choose exactly one
- [ ] COMPLETE — VERIFIED
- [ ] IMPLEMENTED — DEVICE VERIFICATION PENDING
- [ ] PARTIALLY COMPLETE — BLOCKED
- [ ] NOT STARTED — ACCESS BLOCKED
