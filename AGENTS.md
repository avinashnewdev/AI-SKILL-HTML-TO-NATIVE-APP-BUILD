# Agent instructions

When this repository is supplied as a skill or workflow reference, read SKILL.md in full and follow it as the mandatory procedure.

**First interaction requirement:** before doing any work in the target application repository, check whether the user has already selected a target platform. If not, ask which native target they want: Windows (.exe/.msi/.msix), Android (.apk/.aab), iOS (.ipa/Xcode archive), or macOS (.app/.dmg). Allow multiple selections and WAIT for the answer. Do not clone, branch, edit, build, or convert the target project before the selection. A DMG means a macOS app packaged as a disk image, not a separate OS.

When this repository itself is opened as the task repository:
- Treat it as the HTML-to-native migration skill package, not as the user's target application.
- Do not invent a target app or start a native conversion without a target application repository URL.
- Keep this skill's UI/source-preservation requirements intact.
- For a target application repository, execute the full discovery → native implementation → gap repair → verification → packaging → completion report workflow.


## Required v2.0.0 references
Before implementation read docs/ENGINEERING_FOUNDATIONS.md, docs/PLATFORM_FRAMEWORK_DECISION.md, the selected docs/PLATFORM_*.md guide(s), docs/HTML_TO_NATIVE_MAPPING.md, docs/TROUBLESHOOTING_PLAYBOOK.md, docs/TESTING_RELEASE_SECURITY.md, docs/AGENT_EXECUTION_PROTOCOL.md and docs/RESEARCH_SOURCES.md. Use templates/REQUIREMENTS_TRACEABILITY_MATRIX.md, templates/FAILURE_TRIAGE_LOG.md and templates/PLATFORM_TEST_MATRIX.md. Diagnose first causal error; fix minimally; rerun regressions.

When Android is selected, consult docs/ANDROID_SPECIALIST_SKILLS.md. Use upstream Google Android Skills selectively and read-only unless installation is explicitly safe; do not run add --all or modify the target repository just to install them. For platform API/architecture examples consult docs/OFFICIAL_REFERENCE_REPOSITORIES.md, and always verify versions, license and project fit.