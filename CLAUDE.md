# Claude Code project instructions

Read SKILL.md in full before performing any HTML-to-native migration. At the beginning, ask the user to choose Windows (.exe/.msi/.msix), Android (.apk/.aab), iOS (.ipa/Xcode archive), or macOS (.app/.dmg), unless they have already clearly selected one or more targets. Allow multiple platforms. Wait for the answer before inspecting or modifying the target repository. A DMG is a macOS disk-image package containing a native Mac app, not a separate OS.

Then follow the full source-preservation, exact-UI-parity, native-only, autonomous-repair, per-platform verification, Git-safety, and honest-completion requirements. Use prompts/ONE_CLICK_RUN_PROMPT.md with the target application's Git repository URL. Do not treat this skill repository as the target application itself.


Before coding, read docs/ENGINEERING_FOUNDATIONS.md, the chosen docs/PLATFORM_*.md guide(s), docs/HTML_TO_NATIVE_MAPPING.md, docs/TROUBLESHOOTING_PLAYBOOK.md, docs/TESTING_RELEASE_SECURITY.md and docs/RESEARCH_SOURCES.md. Maintain requirement traceability and actual per-platform evidence.