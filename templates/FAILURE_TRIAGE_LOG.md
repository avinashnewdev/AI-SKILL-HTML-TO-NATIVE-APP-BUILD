# Failure Triage Log

Record each build, test, runtime, UI, security, package and release failure. Sanitize logs; never paste passwords, private tokens, signing-key contents or personal user data.

| ID | Date/time | Platform / environment | Command or user action | Exit code | First causal error | Category | Root-cause hypothesis | Minimal fix | Verification command/test | Result / evidence | Commit | Status |
|---|---|---|---|---:|---|---|---|---|---|---|---|---|
| ERR-001 |  |  |  |  |  |  |  |  |  |  |  | OPEN |

## Required diagnostic notes

For each failure capture:
- OS version, architecture, runner and toolchain versions.
- Branch and source commit SHA.
- Exact command/target/destination and relevant environment variables by name only.
- Complete relevant log section with secrets and personal data redacted.
- What changed since last known-good build.
- Smallest reproducible case.
- First root cause, not just downstream cascade.
- One fix at a time and the exact passing regression evidence.

## Status values
OPEN / INVESTIGATING / FIXED-VERIFIED / BLOCKED / WONT-FIX-USER-APPROVED.

Do not close an entry as FIXED-VERIFIED until the original failure reproduces as resolved and adjacent regression tests pass.
