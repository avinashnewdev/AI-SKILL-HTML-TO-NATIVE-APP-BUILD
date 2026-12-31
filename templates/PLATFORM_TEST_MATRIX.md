# Platform Test Matrix

Duplicate a row for every selected OS version, architecture, device/form factor and release configuration.

| Platform | OS version | Architecture | Device / runner | Build variant | Install type | Core UI | Lifecycle | Permissions / files | Network | Media / hardware | Accessibility | Upgrade path | Package/signature | Overall result | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Windows |  | x64 / ARM64 |  | Release | EXE / MSI / MSIX | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN |  |
| Android |  | arm64-v8a / other required ABI |  | Release | APK / AAB | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN |  |
| iOS |  | arm64 |  | Release | IPA / Archive | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN |  |
| macOS |  | arm64 / x86_64 / universal |  | Release | APP / DMG | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN | NOT RUN |  |

## Result values
PASS / FAIL / NOT RUN / BLOCKED / NOT APPLICABLE.

## Rules
- Keep one row per actual combination tested.
- Do not infer hardware capability from a simulator or different architecture.
- Use clean install and upgrade testing on a clean environment.
- Capture package hash, source commit, runner image/tool versions and logs.
- Explain every NOT RUN, BLOCKED or NOT APPLICABLE result.
