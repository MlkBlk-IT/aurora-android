<div align="center">

<img src="assets/aurora-banner.svg" width="100%" alt="Aurora — Native Android Command Center for Hermes Agent" />

<br/>

<img src="assets/aurora-logo.jpg" width="112" alt="Aurora Logo" />

<br/><br/>

**Native Android Command Center for [Hermes Agent](https://github.com/NousResearch/hermes-agent)**<br/>
Built from scratch in **Kotlin + Jetpack Compose** with an **iOS Premium Glass** design system (Light & Dark), native SSE token streaming, inline command approvals, and a **100% self-hosted, zero third-party** architecture.

<p>
  <img src="https://img.shields.io/badge/Version-v1.4.0--preview-6be04b?style=for-the-badge&labelColor=0b1f4d" alt="v1.4.0 preview" />
  <img src="https://img.shields.io/badge/Android-12%E2%80%9316_(API_31--36)-2fa2ff?style=for-the-badge&logo=android&logoColor=white&labelColor=0b1f4d" alt="Android 12-16" />
  <img src="https://img.shields.io/badge/Kotlin_2.1_+_Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white&labelColor=0b1f4d" alt="Kotlin Compose" />
  <img src="https://img.shields.io/badge/Zero_3rd--Party_Cloud-ffc61a?style=for-the-badge&labelColor=0b1f4d" alt="Zero 3rd-party" />
  <img src="https://img.shields.io/badge/License-All_Rights_Reserved-ff4a3d?style=for-the-badge&labelColor=0b1f4d" alt="All Rights Reserved" />
  <a href="https://github.com/MlkBlk-IT/aurora-android/releases"><img src="https://img.shields.io/github/downloads/MlkBlk-IT/aurora-android/total?style=for-the-badge&logo=github&label=Downloads&labelColor=0b1f4d&color=34a853" alt="Downloads" /></a>
  <a href="https://github.com/MlkBlk-IT/aurora-android"><img src="https://komarev.com/ghpvc/?username=MlkBlk-IT-aurora-android&style=for-the-badge&color=4285f4&label=PAGE+VIEWS&labelColor=0b1f4d" alt="Page Views" /></a>
</p>

</div>

> **Part of the [MLKBLK-IT ecosystem](https://github.com/MlkBlk-IT)** — local-first AI infrastructure, native apps & security, CPU-only, `$0` budget, runtime-verified.
>
> **Ecosystem:** [ACT-AI](https://github.com/MlkBlk-IT/ACT-AI) · [Aurora](https://github.com/MlkBlk-IT/aurora-android) · [Smart RAM Booster](https://github.com/MlkBlk-IT/smart-ram-booster) · [Hermes](https://github.com/MlkBlk-IT/hermes-environment) · [KYRX](https://github.com/MlkBlk-IT/kyrx) · [IcyLoom](https://github.com/MlkBlk-IT/icy-loom) · [Osiris](https://github.com/MlkBlk-IT/osiris) · [IcyCache](https://github.com/MlkBlk-IT/icycache)

> **Public Preview Showcase (Proprietary Source)**  
> This repository is the official **public preview & engineering showcase** for **Aurora**. Source code is kept private (`All Rights Reserved` — see [LICENSE](LICENSE)) while the mobile app and self-hosted `Aurora-Relay` backend are finalized for a **free public release**.

---

## Real Device Gallery (Redmi Note 14 · Android 16 / API 36)

Every screenshot below is an unedited `screencap` captured directly from a physical **Redmi Note 14 (`1080×2400`, Android 16)** running **Aurora v1.4.0**.

| Home — Light Mode | Home — Dark Mode | Navigation Drawer (Dark) |
| :---: | :---: | :---: |
| <img src="screenshots/home-light.png" width="250" /> | <img src="screenshots/home-dark.png" width="250" /> | <img src="screenshots/drawer-dark.png" width="250" /> |

| Hermes Console Hero | Rich Markdown & Actions | Tools & MCP Skills |
| :---: | :---: | :---: |
| <img src="screenshots/chat-hero-dark.png" width="250" /> | <img src="screenshots/chat-markdown-dark.png" width="250" /> | <img src="screenshots/tools-dark.png" width="250" /> |

| Chats (Smart Empty State) | Settings (Dark Mode) | Navigation Drawer (Light) |
| :---: | :---: | :---: |
| <img src="screenshots/chats-dark.png" width="250" /> | <img src="screenshots/settings-dark.png" width="250" /> | <img src="screenshots/drawer-light.png" width="250" /> |

---

## Why Aurora Exists

**Hermes Agent** runs autonomously on your workstation with full terminal, filesystem, and MCP tool access — yet there has been **no native Android client** built specifically for it.

| Without Aurora | With Aurora |
|---|---|
| Bound to a desktop terminal or clunky mobile SSH | Native **Kotlin + Jetpack Compose** app with 60 fps glass UI |
| Plain text shell output | **Native SSE streaming** with rich Markdown, syntax code blocks & 1-tap Copy |
| Risky commands stuck waiting on desktop CLI | **Inline Approval Guard** (`Allow once / Session / Deny`) right inside the chat |
| No mobile workflow integration | **Share-to-Aurora** (`ACTION_SEND`), on-device **Voice & TTS**, **Prompt Shortcuts** |
| Hard to demo or onboard | **Interactive Offline Demo Mode** — test streaming & approvals in 5 seconds |

---

## Key Capabilities

### 1. Flagship "iOS Premium Glass" Interface
- **Light & Dark Themes** driven by a unified `GlassTokens` design system (`Pm.OnInk`, `Pm.CodeBg`, WCAG contrast ≥ 4.5:1, adaptive system status bars).
- **Cut-Out Floating Bottom Bar (`NotchedBarShape`)** with real hardware `RenderEffect` frost, labeled tabs (`Home`, `Chats`, `Tools`, `Settings`), and an RGBY-ringed central FAB with live approval alert badge.
- **Snappy 600 ms Splash** + smooth fade transitions + `Reduced Effects` toggle for low-RAM devices.

### 2. Built for Daily Mobile Use (Zero Third-Party SDKs)
- **Rotation-Safe `ChatViewModel`**: `StateFlow` architecture with `30 fps` SSE UI throttling so active streams survive screen rotation.
- **Model & Reasoning Control**: Live provider-grouped model picker (`/api/model/options`), thinking depth selector (`Auto / Fast / Reasoning / Deep`), and live context token gauge.
- **Native Markdown + Message Actions**: Pure-Kotlin Markdown block & inline renderer with **Copy**, **Share**, **Read Aloud (on-device Android `TextToSpeech`)**, **Retry**, and **Export Conversation as Markdown**.
- **On-Device Voice Dictation**: Native Android `RecognizerIntent` — zero cloud speech APIs.
- **Share to Aurora**: Share links or text from Chrome, YouTube, or Notes directly into the Hermes console.
- **Customizable Prompt Shortcuts**: 1-tap prompt pills on Home and in the Chat composer, persisted locally.

### 3. Security & Self-Hosted Architecture

<p align="center">
  <img src="assets/aurora-architecture.svg" width="100%" alt="Aurora 100% Self-Hosted Architecture" />
</p>

- **Hardware-Backed Secret Storage**: Hermes Bearer keys live exclusively in Android Keystore (`EncryptedSharedPreferences` AES-256-GCM/SIV), never in plaintext.
- **Deep-Link Confirmation Guard**: `hermes://connect` (and upcoming `aurora://pair`) links are validated and require explicit user confirmation before touching stored endpoints.
- **Strict Network Hygiene**: Cleartext HTTP restricted to loopback (`127.0.0.1` / `localhost`); remote connections enforce `HTTPS` or end-to-end encrypted `WSS`.
- **Zero Third-Party Dependency**: No Firebase/FCM, no Google analytics, no cloud account, no telemetry.

---

## Verified Engineering Metrics (`v1.4.0`)

| Metric | Measured Value |
|---|---|
| Platform & Stack | Kotlin `2.1.20` · Jetpack Compose BOM `2025.01.00` · Material 3 · OkHttp SSE · minSdk `31` / targetSdk `36` |
| Codebase Structure | `28` Kotlin modules · `0` `!!` unsafe casts · `0` hardcoded secrets or personal endpoints |
| Automated JVM Unit Tests | **`12/12` passing** (`ProvisioningParserTest`, `DemoSimulatorTest`, `PromptShortcutsCodecTest`, `MarkdownParserTest`) |
| Device Verification | Installed & visually verified on **Redmi Note 14 (`24117RN76E`, Android 16 / API 36, `1080×2400`)** |

---

## Roadmap

- [x] **v1.4.0 — Flagship Frontend & Daily Utility**: Non-blocking onboarding, Interactive Demo Mode, Light & Dark glass themes, `ChatViewModel`, Markdown, TTS, Voice, Inline Approvals, Share-to-Aurora, Prompt Shortcuts, real device verification.
- [ ] **Phase 2 — Self-Hosted `Aurora-Relay` (4G/5G Anywhere)**: Go blind WebSocket relay + outbound connector with E2E `AES-256-GCM`, anti-replay sequence counters, mid-stream `cancel`, and ZXing QR pairing (zero Google Play Services).
- [ ] **Phase 3 — Public Free Release**: Background approval notifications (100% self-hosted ForegroundService), APK size reduction (`~49 MB → ~10 MB`), and free signed release APK on GitHub Releases.

---

## Feedback & Contact

Designed & orchestrated by **Malik Belkacemi ([MlkBlk-IT](https://github.com/MlkBlk-IT))** — IT student & hybrid AI systems/product builder in Montréal (CPU-only, `$0` budget, AI-assisted & runtime-verified).  
Open an [Issue](https://github.com/MlkBlk-IT/aurora-android/issues) with ideas, feature requests, or questions.

## License

**All Rights Reserved** — see [LICENSE](LICENSE).
