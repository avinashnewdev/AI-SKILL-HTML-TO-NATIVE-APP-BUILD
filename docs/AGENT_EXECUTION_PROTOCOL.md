# AI Agent Execution Protocol

This file defines how an autonomous coding agent must execute a migration with minimum user interruption and maximum evidence.

## 1. First message: platform gate

If the current task/conversation has no explicit platform selection, ask exactly one question and stop before target-repository work:

"Aap HTML app ko kis platform ke liye Native App banana chahte hain? Ek ya ek se zyada select karein:
- Windows Desktop — .exe / .msi / .msix
- Android — .apk / .aab
- iOS (iPhone/iPad) — .ipa / Xcode Archive
- macOS (Mac) — .app / .dmg

Aap kaunsa platform chahte hain?"

Treat DMG as a macOS distribution package. Accept multiple platform selections. Do not re-ask if the user already clearly selected. Do not inspect, clone, branch, edit, build or convert the target app until this gate has an answer.

## 2. What the agent may infer

Infer from source and project context:
- exact HTML entry point and dependency graph;
- existing native framework and build commands;
- visual values and all reachable interaction states;
- app data models and current serialization;
- reasonable minimum OS targets from current project and usage evidence;
- safe debug build and test procedures;
- output folders and release report structure.

Do not infer:
- permission to destroy user data or overwrite an existing native app;
- new features, product redesign or altered visible copy;
- private signing identities, Apple team, keystore, passwords or tokens;
- release/store publication, PR merge or force-push authorization;
- unsupported hardware capability or test success without evidence.

## 3. User-interruption policy

- Read repository requirements and conversation before asking anything.
- Ask only the first platform question when not already answered.
- Use sensible safe defaults for non-destructive technical choices and record them.
- Continue autonomously through discovery, implementation, fixing and available verification.
- Ask one focused question only if a destructive operation, irreversible data conversion, ambiguous required platform, private owner credential or product decision makes safe progress impossible.
- Never ask the user to run a command that the agent can run with its tools.
- Do not promise background or future work. Report only work actually completed in the current run.

## 4. Repository protocol

1. Inspect repository identity, visibility, permissions, branch, status, CI and existing files.
2. Protect original HTML/CSS/JS/assets and existing native project.
3. Create a named work branch; never start with force push.
4. Build a requirement inventory and source-to-native matrix.
5. Read the selected platform guides and troubleshooting guide.
6. Implement in per-platform folders/targets.
7. Build and test after each major feature; retain failure logs.
8. Run the full regression and release checklist.
9. Review exact diff and user data paths.
10. Commit logically; open a PR if the workflow requires it and permissions exist. Do not merge unless specifically authorized.
11. Publish a report with actual evidence and artifact links.

## 5. Efficient implementation order

Prioritize:
1. Build system and native app startup.
2. Navigation and complete screen skeleton.
3. Data model and persistence.
4. Core user workflows and every control.
5. Native platform adapters and permissions.
6. Visual detail, assets and animations.
7. Error handling, accessibility and performance.
8. Packaging, signing and release validation.

Do not postpone all testing until the end. Run fast checks after each coherent increment.

## 6. Completion vocabulary

Use only:
- COMPLETE — VERIFIED: all required source features implemented; native build/package and required automated, UI, and platform checks actually passed.
- IMPLEMENTED — DEVICE VERIFICATION PENDING: implementation and available builds/tests passed; physical hardware or final end-user device verification remains.
- PARTIALLY COMPLETE — BLOCKED: work remains because of named blocker(s); list exact evidence and required next step.
- NOT STARTED — ACCESS BLOCKED: required repository or tool access prevented implementation.

Report per platform. If Android passes but iOS cannot build, do not call the multi-platform deliverable COMPLETE. Avoid invented progress percentages.
