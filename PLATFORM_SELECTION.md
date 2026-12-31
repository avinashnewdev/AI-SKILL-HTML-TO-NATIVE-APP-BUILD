# Choose your native app platform

The AI agent must ask this before starting work in the target application repository, unless the user has already clearly selected a platform in the current task/conversation.

**Question to ask:**

"Aap HTML app ko kis platform ke liye Native App banana chahte hain? Ek ya ek se zyada select karein:
- Windows Desktop — .exe / .msi / .msix
- Android — .apk / .aab
- iOS (iPhone/iPad) — .ipa / Xcode archive
- macOS (Mac) — .app application; optional .dmg distribution package

Aap kaunsa platform chahte hain?"

## Important clarification

DMG means Apple macOS Disk Image. It is a way to distribute a Mac application, not a separate operating system. If the user requests DMG, make a genuine native macOS .app and place/package it in a .dmg when macOS build tools are available.

## Gate behavior

- Ask once, allow one or more selections, then wait.
- Do not inspect/clone/branch/edit/build the target project while waiting for the answer.
- Do not ask again when the user has already explicitly selected platform(s).
- After selection, create a separate native target and separate verification record for each platform.
- If required SDKs, OS runners, signing, provisioning, or devices are unavailable, record the exact limitation. Never fabricate an artifact or PASS result.
