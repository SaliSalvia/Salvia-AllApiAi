<div align="center">

# Salvia-AllApiAi

**Provider-neutral personal AI workspace for Android — connect several LLM providers at once and drive all of their models from one native app.**

[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)](#)
[![Kotlin](https://img.shields.io/badge/Kotlin-Native-7F52FF?logo=kotlin&logoColor=white)](#)
[![UI](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4)](#)
[![Providers](https://img.shields.io/badge/LLM-14%2B%20providers-8B5CF6)](#)
[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](.github/workflows/build-apk.yml)
[![Release](https://img.shields.io/badge/Release-v1.3-blue)](https://github.com/SaliSalvia/Salvia-AllApiAi/releases)

[Releases](https://github.com/SaliSalvia/Salvia-AllApiAi/releases) · [Building the APK](#-building-the-apk) · [Documentation](#-documentation) · [خلاصه فارسی](#-خلاصه-فارسی)

</div>

> **Naming note:** this project was previously developed under the working titles `SALi-HCNSEC` / `SalviaAllApi`. The product is now aligned with its repository name: **Salvia-AllApiAi**.

---

## Overview

Salvia-AllApiAi is a native Android workspace for using many AI providers at the same time. There is no single "active" provider: every API key you configure stays live, and models from all connected providers appear together in one picker. Built with Kotlin, Jetpack Compose, Coroutines & Flow, OkHttp + Moshi, Room and Android Keystore security — no backend of its own, no account required.

The app was previously released under the titles SALi-HCNSEC / SalviaAllApi (see the [Releases](https://github.com/SaliSalvia/Salvia-AllApiAi/releases) history); the code, application identity and this documentation now use the repository-exact name **Salvia-AllApiAi**.

## Verified capabilities

Everything below is implemented in this repository and exercised by the committed CI workflow (`build-apk.yml`):

- **Simultaneous multi-provider AI** — add any number of API keys side by side: Google AI Studio/Gemini, HCNSEC, Groq, OpenRouter, Cerebras, SambaNova, Together AI, DeepInfra, Fireworks, Mistral, Cohere, NVIDIA NIM, Hugging Face and OpenAI, plus any HTTPS OpenAI-compatible base URL from Settings. Most profiles share the OpenAI-compatible contract; Gemini uses its native streaming API.
- **Aggregated, hierarchical model picker** — models are loaded from every configured provider's `/models` endpoint, tagged with their provider, and shown as provider → model; manual model IDs remain available for endpoints without a catalog.
- **Best-model auto routing** — in auto mode the agent classifies each request, picks the strongest model across your connected APIs, then streams through the provider that owns it.
- **Reasoning display** — collapsible visual accordion for DeepSeek-R1-style `reasoning_content` tokens.
- **Durable ZIP workspaces** — every accepted ZIP is copied into app-private storage, protected with Zip Slip / size limits and fingerprinted with SHA-256; the provider owning the selected model receives a bounded, labelled deep-analysis context (project tree, summaries, code, Markdown, PDF and DOCX extracts) only when you explicitly ask for analysis. Originals are never overwritten.
- **Remote-context consent** — before sharing extracted project context the app asks for confirmation, omits known credential-file paths and redacts common inline secrets (best-effort, review before sending).
- **Android Keystore security** — API keys for every provider are encrypted on-device with AES-GCM and the Android Keystore (hardware backing depends on the device). Keys are never bundled in the APK and never sent to a provider other than the one selected.
- **Bilingual UI (EN / فارسی)** — dependency-free localization layer with automatic RTL layout, switchable from Settings.
- **Material 3 design** — edge-to-edge support, custom dark theme (`#0B0C10` / `#14151F` / `#8B5CF6`), smooth auto-scrolling of streamed answers.

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Kotlin (Compose-first, single-activity) |
| UI | Jetpack Compose, Material 3 |
| Async | Kotlin Coroutines + Flow |
| Network | OkHttp + Moshi (direct, no Retrofit) |
| Persistence | Room |
| Security | Android Keystore, AES-GCM |
| Document parsing | PDFBox-Android |
| Tests | JUnit, Robolectric (SDK 36) |
| Build | Gradle 9.3.1 (CI-provisioned), AGP 9.1.1, JDK 21, R8 + resource shrinking |

Application identity: `applicationId com.aistudio.salihcnsec.kxvqnm` · `minSdk 24` (Android 7.0+) · `targetSdk 36` · `versionName 1.3`.

## Status and verification boundaries

- **What is verified:** unit tests (`:app:testDebugUnitTest`) and the release build run on every push to `main` via GitHub Actions; each release note carries the build report (commit, APK size, SHA-256, signature, R8 keep-rule check, test results, build-log tail).
- **What is not yet done:** Android lint is currently diagnostic/non-blocking in CI due to an AGP/KSP toolchain crash — tracked in the [Product Readiness Scorecard](docs/PRODUCT_READINESS_SCORECARD.md) and required before any commercial release. ZIP-derived workspaces are created **unvalidated** (no build/tests run on them). Device-coverage testing is documented in the readiness plan, not yet exhausted.
- **Honest metrics:** no user counts, download numbers or stars are claimed anywhere in this README.

## 🚀 Building the APK

### Method 1 — GitHub Actions (recommended)

Every push to `main` runs [`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml), which:

1. Installs JDK 21 + Android SDK packages (JDK 21 is required by Robolectric 4.16 to emulate SDK 36).
2. Runs blocking unit tests and attempts Android lint (diagnostic, see status above).
3. Builds a minified, resource-shrunk, signed release APK (`:app:assembleRelease`).
4. Verifies the signature with `apksigner` and uploads the `SalviaAllApiAi-Release-APK` artifact. A public GitHub Release is created only when a stable `RELEASE_KEYSTORE_BASE64` signing secret is configured; otherwise the APK is a test artifact, not an updateable commercial release.

Download `app-release.apk` from the **Actions** tab (artifact), or from a GitHub **Release** when stable signing is configured.

> This repository has no `gradlew` wrapper jar, so the workflow provisions Gradle 9.3.1 directly instead of calling `./gradlew`.

### Method 2 — Stable signing key (optional, for in-place updates)

Without configuration the workflow signs with a freshly generated key on every run, so a new APK has to be installed over a clean uninstall. To keep one stable identity, configure these repository secrets (Settings → Secrets and variables → Actions):

| Secret | Description |
| --- | --- |
| `RELEASE_KEYSTORE_BASE64` | `base64 -w0 release.keystore` |
| `STORE_PASSWORD` | keystore password |
| `KEY_PASSWORD` | key password |
| `KEY_ALIAS` | key alias (defaults to `upload`) |

### Method 3 — Local Android Studio

1. Clone the repository and open it in **Android Studio**.
2. Let Gradle sync (Gradle 9.3.1 / AGP 9.1.1, JDK 21).
3. **Build → Generate Signed Bundle / APK**, or `gradle :app:assembleRelease`.
4. Output: `app/build/outputs/apk/release/app-release.apk`.

## Architecture

```mermaid
flowchart LR
    U["Compose UI (EN/FA, RTL)"] --> VM["ViewModels · Coroutines/Flow"]
    VM --> R["Repositories"]
    R --> N["OkHttp + Moshi"]
    N --> P1["Google AI Studio (Gemini native streaming)"]
    N --> P2["HCNSEC · Groq · OpenRouter · Cerebras · SambaNova · Together · DeepInfra · Fireworks · Mistral · Cohere · NVIDIA NIM · HF · OpenAI"]
    N --> P3["Custom OpenAI-compatible HTTPS endpoint"]
    R --> DB[("Room — workspaces & history")]
    R --> KS["Android Keystore (AES-GCM)"]
```

## Security, privacy and licensing

- Provider keys are entered by the user, encrypted at rest, and never leave the device except to the provider they belong to. The app does not proxy requests through any third-party server.
- Uploaded ZIPs stay in app-private storage; each requested analysis sends only the bounded extracted context to the provider that owns the selected model.
- Full policies: [Privacy Policy](PRIVACY.md) · [Terms](TERMS.md) · [Security Policy](SECURITY.md) · [Contributing](CONTRIBUTING.md)
- **License:** this repository does not currently commit a `LICENSE` file; rights are reserved by the author by default. Third-party dependencies carry their own licenses (see the Gradle files). Do not redistribute the source or APK without written permission.

## Documentation

| Document | Contents |
| --- | --- |
| [Product Quality Roadmap](docs/PRODUCT_QUALITY_ROADMAP.md) | Product principles, workflow, and engineering workstreams (P0–P3) |
| [Product Readiness Scorecard](docs/PRODUCT_READINESS_SCORECARD.md) | Current readiness assessment and the 30/60/90-day plan |
| [Onboarding Spec](docs/UX_ONBOARDING_SPEC.md) | First-run UX: welcome → privacy notice → provider setup → first success |
| [Localization Guide](docs/LOCALIZATION.md) | How the dependency-free EN/FA layer works and how to add languages |
| [Release Checklist](docs/RELEASE_CHECKLIST.md) | Reproducible release readiness checklist |

## Author

**Salar Farzaneh** — engineer behind the Salvia projects.

[GitHub](https://github.com/SaliSalvia) · [Website](https://salisec.ir) · [LinkedIn](https://www.linkedin.com/in/salarfarzaneh) · [ORCID](https://orcid.org/0009-0008-7236-9241)

---

## خلاصه فارسی

<div dir="rtl">

**Salvia-AllApiAi** یک فضای کار هوش مصنوعی شخصی برای اندروید است که چند ارائه‌دهنده هوش مصنوعی را هم‌زمان پشتیبانی می‌کند. کلیدهای API خود را از Google AI Studio، HCNSEC، Groq، OpenRouter و ده‌ها سرویس دیگر در کنار هم وارد کنید و همه مدل‌ها را از یک ایجنت واحد استفاده کنید.

نکات کلیدی:

- انتخاب سلسله‌مراتبی مدل‌ها از همه سرویس‌های متصل، همراه با مسیریابی خودکار به بهترین مدل.
- تحلیل پروژه‌های ZIP با موافقت صریح شما، اثر انگشت SHA-256 و محافظت Zip Slip.
- رمزنگاری کلیدها با Android Keystore (AES-GCM) — کلیدها هرگز در APK قرار نمی‌گیرند.
- رابط کاربری دوزبانه (فارسی/انگلیسی) با چیدمان راست‌به‌چپ خودکار.
- ساخت خودکار APK امضاشده با GitHub Actions و انتشار گزارش کامل ساخت.

برای دستورهای دقیق ساخت و سیاست‌های حریم خصوصی، به بخش‌های انگلیسی همین سند مراجعه کنید.

</div>
