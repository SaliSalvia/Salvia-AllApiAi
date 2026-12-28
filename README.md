# Salvia-AllApiAi

**Provider-neutral personal AI workspace for Android — connect several AI providers at once and use all of their models from one agent.**

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&logoColor=white)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4)
![CI](https://img.shields.io/badge/Build-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Languages](https://img.shields.io/badge/UI-EN%20%7C%20FA-2D8A62)

---

## 1. Overview

Salvia-AllApiAi is a modern Android app — Jetpack Compose, Kotlin Coroutines & Flow, Android KeyStore security — that turns multiple AI provider accounts into one aggregated assistant. There is no single "active" provider: every configured API stays live, models are loaded from every provider's `/models` endpoint into one hierarchical picker, and auto mode can route each request to the strongest model available on any connected API.

Designed and built by [SaliSalvia](https://github.com/SaliSalvia). The interface is bilingual (English / فارسی) with automatic RTL support and Material 3 design.

## 2. Key Features

- **Simultaneous multi-provider AI** — add any number of API keys side by side: Google AI Studio / Gemini, HCNSEC, Groq, OpenRouter, Cerebras, SambaNova, Together AI, DeepInfra, Fireworks, Mistral, Cohere, NVIDIA NIM, Hugging Face and OpenAI. Most profiles share the OpenAI-compatible contract; Gemini uses its native streaming API.
- **Custom provider endpoints** — add any HTTPS OpenAI-compatible base URL (with optional model) from Settings; self-hosted gateways and new providers work without an app update.
- **Aggregated, hierarchical model picker** — models from every configured provider's `/models` endpoint, tagged with their provider, shown as a provider → model dropdown; manual model IDs remain available for endpoints without a catalog.
- **Best-model auto routing** — auto mode classifies each request, picks the strongest model from any connected API and streams through the provider that owns it.
- **Reasoning Process Display** — collapsible visual accordion for DeepSeek-R1 / HCNSEC reasoning tokens (`reasoning_content`).
- **Durable ZIP workspace and deep analysis** — accepted ZIPs are copied into app-private storage, indexed as independent project versions, protected with Zip Slip / size limits and fingerprinted with SHA-256. A bounded, labelled deep-analysis context (project tree, summaries, code, Markdown, PDF and DOCX extracts) is sent only to the provider that owns the selected model; the original archive stays reusable offline until deleted.
- **Reviewable derived versions** — compare two versions with deterministic SHA-256 file changes, select individual added/removed/changed paths and create a separate unvalidated derived workspace; original archives and imported versions are never overwritten.
- **Remote context consent** — before sharing extracted project context the app shows a confirmation, omits known credential-file paths and redacts common inline secrets (best effort, not a guarantee; review projects before sending).
- **Android KeyStore security** — API keys for every provider are encrypted on-device with AES-GCM and Android Keystore (hardware backing depends on device support); keys are never bundled in the APK or sent to a different provider than the one selected.
- **Bilingual UI (EN / فارسی) and Material 3** — dependency-free localization with automatic RTL layout, edge-to-edge, custom dark theme (`#0B0C10`, `#14151F`, `#8B5CF6`) and smooth auto-scrolling.

## 3. Architecture and Tech Stack

| Layer | Technology |
| --- | --- |
| Language | Kotlin, Coroutines & Flow |
| UI | Jetpack Compose, Material 3 |
| Networking | OkHttp + Moshi directly (Retrofit, Moshi converter and request-logging interceptor are not packaged) |
| Security | Android Keystore, AES-GCM |
| Build | Gradle 9.3.1 / AGP 9.1.1, JDK 21, R8 + resource shrinking |
| CI | GitHub Actions (`.github/workflows/build-apk.yml`) |

## 4. Get the APK — GitHub Actions (recommended)

Every push to `main` or the current Arena work branch runs the workflow, which:

1. Installs JDK 21 and the Android SDK packages on the runner (JDK 21 is required by Robolectric 4.16 to emulate SDK 36).
2. Runs blocking unit tests (`:app:testDebugUnitTest`) and attempts Android lint (`:app:lintDebug`); lint is currently diagnostic/non-blocking due to an AGP/KSP toolchain crash and must be fixed before a commercial release.
3. Builds a **minified, resource-shrunk, signed release APK** (`:app:assembleRelease`).
4. Verifies the signature with `apksigner` and uploads the `SalviaAllApi-Release-APK` artifact. A public GitHub Release is created only when a stable `RELEASE_KEYSTORE_BASE64` signing secret is configured; otherwise the APK is a test artifact, not an updateable commercial release.

Download `app-release.apk` from the **Actions** tab (artifact), or from a GitHub **Release** when stable signing is configured. Each release note carries the build report for that run: commit, APK size, SHA-256, signature, R8 keep-rule check, test results and the tail of the release build log.

> This repository has no `gradlew` wrapper jar, so the workflow provisions Gradle 9.3.1 directly instead of calling `./gradlew`.

## 5. Stable Signing and Local Build

**Stable signing key (optional, for in-place updates).** Without configuration the workflow signs with a freshly generated key on every run, so a new APK has to be installed over a clean uninstall. To keep one stable identity, add these repository secrets (Settings → Secrets and variables → Actions):

| Secret | Description |
| --- | --- |
| `RELEASE_KEYSTORE_BASE64` | `base64 -w0 release.keystore` |
| `STORE_PASSWORD` | keystore password |
| `KEY_PASSWORD` | key password |
| `KEY_ALIAS` | key alias (defaults to `upload`) |

**Local Android Studio.** Clone the repository and open it in **Android Studio**; let Gradle sync (Gradle 9.3.1 / AGP 9.1.1); then **Build → Generate Signed Bundle / APK**, or `gradle :app:assembleRelease`. Output: `app/build/outputs/apk/release/app-release.apk`.

## 6. Performance Engineering

The release build is tuned for smooth playback of streamed answers on mid/low-end phones:

- R8 + resource shrinking are enabled for `release`.
- Streamed tokens are batched (~25 fps) instead of recomposing per token, and the assistant bubble recomposes in its own scope.
- Markdown / syntax highlighting patterns are pre-compiled; inline markdown is cached.
- Large launcher artwork is stored as WebP; the unused Firebase/AppCheck stack is gone.
- The HTTP layer speaks OkHttp + Moshi directly, so Retrofit, the Moshi converter and the request-logging interceptor are no longer packaged.
- The API key is decrypted from the AndroidKeyStore once per process, not per request.

## 7. Security and Privacy

- User API keys for every provider are encrypted on-device with AES-GCM and Android Keystore; they are never bundled in the APK and never sent to a different provider than the one selected.
- The app does not proxy requests through a third-party server: requests go from the device to the provider you chose.
- Remote context sharing requires explicit consent; the app omits known credential-file paths and redacts common inline secrets (best effort — review projects before sending).
- Uploaded ZIPs are retained only in the app's private storage and are not silently uploaded; each requested analysis sends only the bounded extracted context to the provider that owns the selected model.

## 8. Provider and Free-Tier Notes

The catalog provides connection profiles, not free credits. Each provider controls its own free quota, eligibility, region, model availability, rate limits and billing terms; verify those terms on the provider's official dashboard before use. No provider key is required unless you choose to connect that provider, and any combination of providers can be connected at the same time. For custom endpoints, use HTTPS and include the API's version path (usually `/v1`).

## 9. Documentation

| Document | Contents |
| --- | --- |
| [Product Quality Roadmap](docs/PRODUCT_QUALITY_ROADMAP.md) | Product principles, workflow and engineering workstreams (P0–P3) |
| [Product Readiness Scorecard](docs/PRODUCT_READINESS_SCORECARD.md) | Current readiness assessment and the 30/60/90-day plan to production + global |
| [Onboarding Spec](docs/UX_ONBOARDING_SPEC.md) | First-run UX: welcome → privacy notice → provider setup → first success |
| [Localization Guide](docs/LOCALIZATION.md) | How the dependency-free EN/FA layer works and how to add languages |
| [Release Checklist](docs/RELEASE_CHECKLIST.md) | Reproducible release readiness checklist |
| [Privacy Policy](PRIVACY.md) · [Terms](TERMS.md) · [Security Policy](SECURITY.md) | Legal and security policies (store-ready) |
| [Contributing](CONTRIBUTING.md) | Setup, ground rules, PR and testing expectations |

## 10. Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, ground rules, and PR and testing expectations. Lint is currently diagnostic/non-blocking (AGP/KSP toolchain crash); it must be fixed before a commercial release.

## خلاصه فارسی

**Salvia-AllApiAi** یک فضای کاری هوش مصنوعی شخصی برای اندروید است که چند ارائه‌دهنده هوش مصنوعی را هم‌زمان در یک برنامه جمع می‌کند. همه کلیدهای API شما (Gemini، Groq، OpenRouter، HCNSEC و موارد دیگر) هم‌زمان فعال می‌مانند؛ مدل‌ها از همه ارائه‌دهندگان به‌صورت سلسله‌مراتبی فهرست می‌شوند و عامل می‌تواند هر درخواست را خودکار به قوی‌ترین مدل مسیردهی کند. کلیدها با AES-GCM و Android Keystore روی دستگاه رمزنگاری می‌شوند، بایگانی‌های ZIP به‌صورت نسخه‌های مستقل با اثر انگشت SHA-256 نگهداری می‌شوند و پیش از اشتراک زمینه پروژه، رضایت صریح کاربر گرفته می‌شود. رابط کاربری دوزبانه (انگلیسی/فارسی) با چیدمان راست‌به‌چپ خودکار و طراحی Material 3 ارائه می‌شود و APK امضاشده از GitHub Actions ساخته و منتشر می‌شود.

---

<div align="center">

**Salvia-AllApiAi — one agent, every provider, all models.**

Designed and developed by [SaliSalvia](https://github.com/SaliSalvia)

</div>
