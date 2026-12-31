# Requirements Traceability Matrix

Every source requirement must map to native implementation and verification evidence.

| ID | Source path / selector / line | Screen or behavior | Expected appearance / result | Selected platform | Native implementation path | Test ID / procedure | Evidence path or URL | Status | Notes / blocker |
|---|---|---|---|---|---|---|---|---|---|
| UI-001 |  |  |  |  |  |  |  | NOT STARTED |  |

## Status values
- NOT STARTED
- IN PROGRESS
- PASS — implementation and verification evidence exist
- FAIL — does not match or required behavior broken
- BLOCKED — external tool, permission, hardware, credential or decision prevents verification
- NOT APPLICABLE — justified and documented

## Review rules
- One requirement per row; split large features into independently testable behaviors.
- A screen existing does not prove its controls work.
- A test passing on one platform does not pass the same requirement on another platform.
- Attach a screenshot, test log, package/commit reference or reproducible test where possible.
- Explain every BLOCKED, FAIL and NOT APPLICABLE result.
- No unresolved required requirement may be hidden in prose.
