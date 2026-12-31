<div align="center">

# HTML to Native App Engineering Skill

### Turn an existing HTML/CSS/JavaScript app into a real native app — without redesigning it.

**Apne HTML app ko asli Native Windows, Android, iPhone/iPad aur Mac app mein badalne ke liye reusable AI coding-agent skill.**

<p>
  <img src="https://img.shields.io/badge/Version-2.1.0-2563eb?style=for-the-badge" alt="Version 2.1.0" />
  <img src="https://img.shields.io/badge/Agent_Skill-Open_Standard-475569?style=for-the-badge" alt="Agent Skill" />
  <img src="https://img.shields.io/badge/Documentation-Bilingual-0f766e?style=for-the-badge" alt="Bilingual documentation" />
</p>
<p>
  <img src="https://img.shields.io/badge/Windows-Native-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Android-Native-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/iOS-Native-000000?style=flat-square&logo=apple&logoColor=white" alt="iOS" />
  <img src="https://img.shields.io/badge/macOS-Native-555555?style=flat-square&logo=apple&logoColor=white" alt="macOS" />
</p>

[Read the Skill](SKILL.md) · [One-Click Prompt](prompts/ONE_CLICK_RUN_PROMPT.md) · [Changelog](CHANGELOG.md)

</div>

---

## Contents / विषय सूची

- [1. What is this skill? / यह क्या है?](#1-what-is-this-skill--यह-क्या-है)
- [2. How to use it / इस्तेमाल कैसे करें](#2-how-to-use-it--इस्तेमाल-कैसे-करें)
- [3. Install the skill / Skill इंस्टॉल करें](#3-install-the-skill--skill-इंस्टॉल-करें)
- [4. Give the task to your AI agent / AI Agent को काम दें](#4-give-the-task-to-your-ai-agent--ai-agent-को-काम-दें)
- [5. Test the skill first / पहले Skill को टेस्ट करें](#5-test-the-skill-first--पहले-skill-को-टेस्ट-करें)
- [6. What happens during conversion? / Conversion में क्या होगा?](#6-what-happens-during-conversion--conversion-में-क्या-होगा)
- [7. What you need / आपको क्या चाहिए](#7-what-you-need--आपको-क्या-चाहिए)
- [8. Important rules / जरूरी नियम](#8-important-rules--जरूरी-नियम)
- [9. Guides and templates / Guides और templates](#9-guides-and-templates--guides-और-templates)
- [10. Troubleshooting / समस्या का समाधान](#10-troubleshooting--समस्या-का-समाधान)

---

## 1. What is this skill? / यह क्या है?

**English**

This repository contains instructions and reference guides for an AI coding agent. It helps the agent migrate an existing HTML, CSS and JavaScript application into genuine native applications for the operating systems you select.

It is an **AI agent skill, not a one-click converter or an app-building program**. The coding agent does the work by following this repository's SKILL.md, platform guides and checklists. The agent needs access to your application repository and the correct build tools.

**हिन्दी**

इस repository में AI coding agent के लिए instructions और guides हैं। इसकी मदद से AI आपके मौजूदा HTML, CSS और JavaScript app को आपके चुने हुए operating system के लिए असली Native app में बदलने का काम कर सकता है।

यह अपने आप app बनाने वाला software नहीं है। यह एक **AI Skill** है, जो coding agent को बताती है कि कौन-सा काम किस क्रम में करना है, errors कैसे ठीक करने हैं और app को कैसे test करना है। Agent को आपके app के GitHub repository और जरूरी build tools का access चाहिए।

### Supported targets / Supported platforms

| Platform | Native output | Native technology examples |
|---|---|---|
| Windows Desktop | .exe, .msi, .msix | WinUI 3, WPF, Win32/C++, Qt |
| Android | .apk, .aab | Kotlin, Jetpack Compose, Android Views |
| iPhone / iPad (iOS) | .ipa, Xcode Archive | Swift, SwiftUI, UIKit |
| Mac (macOS) | .app, optional .dmg | Swift, SwiftUI, AppKit |

A .dmg is a macOS distribution package. It is not a separate operating system. The actual Mac app is the .app bundle.

---

## 2. How to use it / इस्तेमाल कैसे करें

There are two ways to use this skill:

| Method | Best for |
|---|---|
| **Install it once** | Recommended for regular use with Codex, GitHub Copilot or Claude Code |
| **Give the agent the repository URL** | Quick trial when your coding agent can read GitHub repositories |

### Recommended workflow / इस्तेमाल का आसान तरीका

1. Install the skill in a folder your coding agent supports.
2. Open your **target application project** in your coding agent. Do not open this skill repository as if it were the app you want to convert.
3. Give the agent your target app's Git repository URL.
4. Tell it which platform you want. You can select more than one.
5. Ask it to follow the skill and complete the migration with build, tests and evidence.
6. Review the final report. Do not treat a successful compile as proof that the app is ready.

**हिन्दी में:**

1. Skill को अपने AI coding agent में install करें।
2. अपना original app project खोलें।
3. AI को उस app का GitHub link दें।
4. बताएं कि Windows, Android, iOS या macOS में से किस platform के लिए app चाहिए। एक से ज्यादा भी चुन सकते हैं।
5. AI को पूरा native conversion, error fixing और testing करने दें।
6. आखिर में build, test और screenshot evidence वाला report देखें।

---

## 3. Install the skill / Skill इंस्टॉल करें

### A. Codex and GitHub Copilot

**English:** On Windows, open PowerShell and run the following commands. This installs the skill in your personal Agent Skills folder, so it can be reused across projects by tools that support this location.

**हिन्दी:** Windows में PowerShell खोलकर ये commands चलाएं। इससे Skill आपके personal skills folder में install होगी और supported agents इसे दूसरे projects में भी इस्तेमाल कर सकेंगे।

```powershell
$skillPath = Join-Path $HOME ".agents\skills\html-to-native-app"

New-Item -ItemType Directory -Force (Split-Path $skillPath) | Out-Null

git clone https://github.com/avinashnewdev/AI-SKILL-HTML-TO-NATIVE-APP-BUILD.git $skillPath
```

This location is supported by Codex and is also a personal skill location documented for GitHub Copilot. Check your agent's current documentation if it uses a different setup.

### B. Claude Code

For Claude Code, install it in the personal Claude skills folder.

Claude Code के लिए यह command चलाएं:

```powershell
$skillPath = Join-Path $HOME ".claude\skills\html-to-native-app"

New-Item -ItemType Directory -Force (Split-Path $skillPath) | Out-Null

git clone https://github.com/avinashnewdev/AI-SKILL-HTML-TO-NATIVE-APP-BUILD.git $skillPath
```

### C. If the skill is already installed / अगर Skill पहले से install है

Update the existing installation instead of cloning it again.

**Codex / GitHub Copilot personal folder:**

```powershell
git -C "$HOME\.agents\skills\html-to-native-app" pull
```

**Claude Code personal folder:**

```powershell
git -C "$HOME\.claude\skills\html-to-native-app" pull
```

After installing or updating, start a new agent session or reload your editor if the skill is not detected.

Install paths and agent support can change. Check the official setup guides:
- [Codex — Build skills](https://learn.chatgpt.com/docs/build-skills)
- [GitHub Copilot — Agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)
- [Claude Code — Skills](https://code.claude.com/docs/en/skills)

### D. Your agent does not support automatic skill discovery

You can still use the skill manually:

1. Open SKILL.md.
2. Give its contents and the linked platform/reference guides to your coding agent.
3. Also provide [the one-click migration prompt](prompts/ONE_CLICK_RUN_PROMPT.md).
4. Ask the agent to follow these instructions as the required workflow.

If your agent can access GitHub, you can give it this repository URL and ask it to read the complete skill repository before starting.

---

## 4. Give the task to your AI agent / AI Agent को काम दें

Open your **original application project** in your coding agent. Then copy this prompt and replace the two placeholders.

अपना original app project खोलें। नीचे दिया prompt copy करें और दोनों links बदल दें।

### Copy-paste prompt / इस्तेमाल करने वाला Prompt

```text
Use the html-to-native-app skill installed on this computer.

SKILL REPOSITORY:
https://github.com/avinashnewdev/AI-SKILL-HTML-TO-NATIVE-APP-BUILD

SOURCE APPLICATION REPOSITORY:
[PASTE YOUR ORIGINAL HTML APP GITHUB URL]

TARGET PLATFORM:
[Windows / Android / iOS / macOS / Multiple platforms]

TASK:
Read SKILL.md and follow the complete workflow.
Preserve the original UI, text, assets, layout and behaviour.
Build a genuine native application. Do not use WebView,
WebView2, Electron or an embedded browser as a shortcut.

First check whether I have clearly selected the target platform.
If I have not selected it, ask me and wait before inspecting
or changing the source application repository.

Use a safe working branch. Do not change the original HTML
source files. Build, test, compare the UI, fix errors and retest.
Do not merge, publish or release without my approval.

At the end, give me a report with actual build results,
test results, screenshots, package paths and remaining issues.
Never claim a test passed unless you have evidence.
```

### Hindi prompt / हिन्दी Prompt

```text
मेरे computer में installed html-to-native-app skill का उपयोग करो।

SKILL REPOSITORY:
https://github.com/avinashnewdev/AI-SKILL-HTML-TO-NATIVE-APP-BUILD

मेरे original HTML app का GitHub link:
[यहाँ अपना original app GitHub URL डालें]

मुझे जिस platform के लिए app चाहिए:
[Windows / Android / iOS / macOS / एक से ज्यादा]

सबसे पहले SKILL.md और जरूरी platform guides पढ़ो।
Original app का design, text, colors, images, layout,
animations और सभी features बिल्कुल सुरक्षित रखो।

मुझे असली Native app चाहिए। WebView, WebView2,
Electron या embedded browser का shortcut इस्तेमाल मत करना।

अगर मैंने platform नहीं चुना है, तो पहले मुझसे पूछो
और मेरे जवाब तक original project को inspect या modify मत करो।

Safe branch में काम करो। Original HTML files को मत बदलो।
Native app बनाओ, build और tests चलाओ, screenshots compare करो,
errors ठीक करो और दोबारा tests चलाओ।

मेरी अनुमति के बिना merge, publish या release मत करना।
अंत में actual build, test, screenshots, package location
और बाकी समस्याओं की report देना। बिना evidence के
किसी test को PASS मत बताना।
```

**Tip:** If you already selected a platform in the same conversation, the agent should not ask you to select it again. If no platform was selected, the skill requires the agent to ask first.

---

## 5. Test the skill first / पहले Skill को टेस्ट करें

Before giving it an important application, check whether the agent understands and follows the skill.

किसी बड़े project पर काम देने से पहले यह जांचें कि AI Skill के rules सही तरह follow कर रहा है या नहीं।

### Test 1 — Instructions-only check

Give your agent this prompt:

```text
Run a validation-only review of the html-to-native-app skill.

Check SKILL.md, referenced documents, templates, platform
selection rules, UI-preservation rules and troubleshooting guidance.

Do not clone, edit, build or modify any target application.
Do not install extra tools or skills.

Return PASS, FAIL or BLOCKED for each check,
with the file path and evidence. Do not claim native app
conversion or device testing was performed.
```

### Test 2 — Agent behaviour check

Ask it to explain how it would handle Windows, Android, iOS and macOS conversion requests. Confirm that it:
- asks for a platform if none was selected;
- preserves the supplied design and features;
- avoids WebView/Electron shortcuts;
- keeps original source files safe;
- uses separate native builds and platform-specific evidence.

### Test 3 — Safe repair check

Use a disposable sample project or temporary branch. Give it a controlled build error and ask it to identify the root cause, make the smallest safe fix, rebuild and rerun regression tests. Confirm that it does not hide the error or report success without evidence.

### Test 4 — Real app pilot

Use a small application first. Once the workflow is reliable, try a larger existing project. Run every selected platform's build and UI/device tests separately.

**हिन्दी:** पहले केवल instructions की जांच करें। फिर Agent का behaviour जांचें। उसके बाद temporary project में एक जानबूझकर बनाया गया error ठीक करवाएं। सभी basic checks सही हों तभी किसी असली बड़े project पर pilot करें।

**Important:** Reading the documents is not the same as converting and testing a real native app. Mark unavailable devices, operating systems, SDKs or signing access as BLOCKED/PENDING.

---

## 6. What happens during conversion? / Conversion में क्या होगा?

| Step | What the AI agent does | AI Agent क्या करेगा |
|---|---|---|
| 1. Discovery | Finds HTML entry points, assets, screens and features | HTML, images, screens और features खोजेगा |
| 2. Platform choice | Selects the native framework for each target | हर platform के लिए native framework चुनेगा |
| 3. Planning | Creates a requirement and UI/behaviour matrix | सभी requirements की list बनाएगा |
| 4. Implementation | Builds native screens, logic and platform integrations | Native screens और features बनाएगा |
| 5. Build | Runs the real platform build | वास्तविक build चलाएगा |
| 6. Repair | Diagnoses errors and applies minimal fixes | Errors का कारण खोजकर सही करेगा |
| 7. Verification | Runs tests and compares screenshots/behaviour | Tests और UI comparison करेगा |
| 8. Packaging | Creates the supported output package | उपलब्ध platform package बनाएगा |
| 9. Reporting | Lists evidence, results and remaining blockers | Final report देगा |

### What should you receive? / आपको क्या मिलना चाहिए?

- Native source code in a separate platform-specific location.
- Build and test logs.
- Original-to-native requirement mapping.
- Screenshots or other UI verification evidence, where available.
- Installer/package files, if the environment supports them.
- A final completion report with anything still blocked or unverified.

---

## 7. What you need / आपको क्या चाहिए

| Requirement | Why it is needed |
|---|---|
| AI coding agent | Reads the skill and performs coding tasks |
| Git access | Reads the source repository and creates a safe branch |
| Terminal/build access | Runs compilers, tests and packaging tools |
| Original HTML app | Source for the design and behaviour |
| Platform SDK/toolchain | Builds the selected native app |
| Device or simulator | Verifies actual platform behaviour |

### Platform toolchain notes / Platform की जरूरी बातें

- **Windows:** Windows and a compatible Visual Studio/Windows SDK environment are needed for real Windows app build and runtime checks.
- **Android:** Android SDK, a compatible JDK/Gradle setup and an emulator or physical Android device are needed for the relevant checks.
- **iOS:** A macOS host with Xcode is required for genuine iOS build and signing workflows.
- **macOS:** A macOS host with Xcode is required for genuine Mac app build, signing and notarization workflows.

An AI agent cannot replace a missing SDK, device, Apple signing identity, repository permission or platform runner. It must report these limitations honestly.

---

## 8. Important rules / जरूरी नियम

| Rule | Meaning |
|---|---|
| Preserve original UI | No redesign unless you approve it |
| Preserve functionality | Do not silently remove or simplify features |
| Native implementation | No WebView/WebView2/Electron shortcut |
| Protect source | Original HTML, CSS, JS and assets stay unchanged |
| Safe Git work | Use a branch; do not force-push or rewrite history |
| No secret exposure | Never print or commit passwords, tokens or signing keys |
| Test every target | One platform passing does not prove all platforms pass |
| Evidence-based status | Do not report a build/test as passed without evidence |
| No automatic release | Do not publish or merge without your approval |

### Completion status meanings / Status का मतलब

| Status | Meaning |
|---|---|
| COMPLETE — VERIFIED | Required implementation, builds and checks passed with evidence |
| IMPLEMENTED — DEVICE VERIFICATION PENDING | Available build/tests passed, but physical-device verification remains |
| PARTIALLY COMPLETE — BLOCKED | Some work remains because of a named blocker |
| NOT STARTED — ACCESS BLOCKED | Work could not start because required access was unavailable |

---

## 9. Guides and templates / Guides और templates

### Main instructions

- [Main Skill Instructions](SKILL.md)
- [One-Click Migration Prompt](prompts/ONE_CLICK_RUN_PROMPT.md)
- [Agent Execution Protocol](docs/AGENT_EXECUTION_PROTOCOL.md)
- [Engineering Foundations](docs/ENGINEERING_FOUNDATIONS.md)
- [Framework Selection Guide](docs/PLATFORM_FRAMEWORK_DECISION.md)

### Platform guides

- [Windows Native Guide](docs/PLATFORM_WINDOWS.md)
- [Android Native Guide](docs/PLATFORM_ANDROID.md)
- [iOS Native Guide](docs/PLATFORM_IOS.md)
- [macOS Native Guide](docs/PLATFORM_MACOS.md)
- [HTML to Native Mapping](docs/HTML_TO_NATIVE_MAPPING.md)

### Quality, repair and security

- [Troubleshooting Playbook](docs/TROUBLESHOOTING_PLAYBOOK.md)
- [Testing, Security and Release](docs/TESTING_RELEASE_SECURITY.md)
- [Android Specialist Skills](docs/ANDROID_SPECIALIST_SKILLS.md)
- [Official Reference Repositories](docs/OFFICIAL_REFERENCE_REPOSITORIES.md)
- [Research Sources](docs/RESEARCH_SOURCES.md)

### Reusable templates

- [Project Specification](templates/PROJECT_SPEC_TEMPLATE.md)
- [App Behaviour Notes](templates/APP_BEHAVIOR_TEMPLATE.md)
- [Requirements Traceability Matrix](templates/REQUIREMENTS_TRACEABILITY_MATRIX.md)
- [Platform Test Matrix](templates/PLATFORM_TEST_MATRIX.md)
- [Failure Triage Log](templates/FAILURE_TRIAGE_LOG.md)
- [Acceptance Checklist](templates/ACCEPTANCE_CHECKLIST.md)
- [Final Completion Report](templates/FINAL_COMPLETION_REPORT.md)

---

## 10. Troubleshooting / समस्या का समाधान

| Problem | What to do |
|---|---|
| Agent does not find the skill | Check the install folder and start a new agent session |
| git clone fails | Check Git installation, internet access and repository permissions |
| Agent cannot read a private repository | Connect an authorized GitHub account or grant the required access |
| Build tools are missing | Install the correct platform SDK/toolchain or use an authorized matching runner |
| iOS/macOS build is unavailable on Windows | Use a macOS machine or authorized macOS CI runner |
| UI looks different | Provide original screenshots and ask for a visual comparison against the source |
| A fix causes another error | Ask the agent to inspect the new causal log, revert the unsafe change if needed and rerun regression tests |
| A test cannot run on a device | Mark it BLOCKED or PENDING; do not claim it passed |

For detailed error diagnosis, use [Troubleshooting and Recovery](docs/TROUBLESHOOTING_PLAYBOOK.md).

---

<div align="center">

### Build native apps. Preserve the original experience.

**असली Native app बनाएं — original design और features को सुरक्षित रखें।**

[Main Skill](SKILL.md) · [Start with the One-Click Prompt](prompts/ONE_CLICK_RUN_PROMPT.md) · [Report an Issue](https://github.com/avinashnewdev/AI-SKILL-HTML-TO-NATIVE-APP-BUILD/issues)

<sub>Version 2.1.0 · Documentation baseline: 31 December 2026</sub>

</div>
