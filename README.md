```text
             .,.................;,
           ,,.                .:.
          ,.   ,,..........:,:,
        ,.    .:.                      .,.:,
        ,.          . ....,,          ,, ,,
         ,,...........    .: :,,,.., .. ,. .:,,,,.:....,...:
                   .:,   ,:..:,,:  ,,. ,  .,,,,:. ,:. ,,,,
     ................   ,,,..,,, .,,. :.....,,:  ,,  :.
   ,,.                .,.,. ,,,..::,...:;, .,,..,:..:
 .,.  ...,...,,,,,,,,,,. :,,,,,,..,.,.,..,,........,
.;::;:::.  .,,,,,,,,,...,....,;.
         ,,.                .:.
        ,,   .,..........,::,       ....          ..
       ,.    ,,........,  .        .,.:.        .:.:.
       ,,      .       .;. ,,,.,, .: ,,,,, .,.:.,:;..,,,.,,
        ,,........:.   .:.::,:: ,;, :.,, ;,,.,;, ,, ::::: :,
     .............,   ,:,,,,:, .;, :. ,. :,.,:, ,,,,,,:, .,
   ,,....            ::,. :::  ;:  ,;.,,  ,,,, ,;,. :,: .:
 ,,.   ............,, .,.,.,,.,,.,.,.,  :.,. :.,,,,...,,.,,
;+::;;:,..........
```

# Salvia-AllApiAi

**Provider-neutral personal AI workspace for Android — connect several AI providers at once and use all of their models from one agent.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Stack](https://img.shields.io/badge/Stack-Kotlin%20%7C%20Jetpack%20Compose-7F52FF)
![Providers](https://img.shields.io/badge/Providers-13%2B%20simultaneous-8B5CF6)
![UI](https://img.shields.io/badge/UI-Material%203%20%7C%20EN%2FFA-4285F4)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

---

## Overview

Salvia-AllApiAi is a native Android multi-provider AI agent built with Kotlin, Jetpack Compose, Coroutines & Flow, and Android KeyStore security. Several providers can be connected side by side — **Google AI Studio/Gemini, HCNSEC, Groq, OpenRouter, Cerebras, SambaNova, Together AI, DeepInfra, Fireworks, Mistral, Cohere, NVIDIA NIM, Hugging Face, and OpenAI** — and there is no single "active" provider: every configured API stays live at the same time. Most profiles use the shared OpenAI-compatible contract, while Gemini uses its native streaming API.

All provider keys are entered by the user inside the app, encrypted on-device with Android KeyStore (AES-GCM), never bundled in the APK, and never sent to any provider other than the one that owns the selected model.

## Verified Features

- **Simultaneous multi-provider AI:** Add any number of API keys side by side. There is no single "active" provider — every configured API stays live.
- **Custom provider endpoints:** Add any HTTPS OpenAI-compatible base URL and optional model from Settings (self-hosted gateways, new providers — no app update needed).
- **Aggregated, hierarchical model picker:** Models are loaded from every configured provider's `/models` endpoint, tagged with their provider, and shown in a provider → model dropdown. Manual model IDs remain available for endpoints without a catalog.
- **Best-model auto routing:** In auto mode the agent classifies each request and picks the strongest model from any connected API, then streams through the provider that owns it.
- **Reasoning Process Display:** Collapsible visual accordion for DeepSeek-R1 / HCNSEC reasoning tokens (`reasoning_content`).
- **Reviewable derived versions:** Compare two versions with deterministic SHA-256 file changes, select individual paths, confirm the plan, and create a separate **unvalidated** derived workspace. Original archives and imported versions are never overwritten.
- **Remote context consent:** Before sharing extracted project context, the app shows a confirmation, omits known credential-file paths, and redacts common inline secrets (best effort, not a guarantee).
- **Durable ZIP Workspace & Deep Analysis:** Every accepted ZIP is copied into app-private storage, indexed as an independent project version, protected with Zip Slip/size limits, and fingerprinted with SHA-256. Deep analysis sends a bounded, labelled context (project tree, summaries, code, Markdown, PDF and DOCX extracts) to the provider that owns the selected model — only when you explicitly ask for it.
- **Android KeyStore Security:** User API keys for every provider are encrypted on-device with AES-GCM and Android Keystore (hardware backing depends on device support).
- **Bilingual UI (EN / فارسی):** Dependency-free localization layer with automatic RTL layout, switched from Settings.
- **Material 3 Design:** Edge-to-edge support, custom dark theme (`#0B0C10`, `#14151F`, `#8B5CF6`), smooth auto-scrolling.

## Status & Verification Boundaries

| Area | Status |
|---|---|
| Android app (Kotlin / Jetpack Compose) | Implemented — release APK built by CI (R8 + resource shrinking, signed) |
| Unit tests | Run in CI as **blocking** (`:app:testDebugUnitTest`) |
| Android lint | Diagnostic / non-blocking — documented AGP/KSP toolchain crash, must be fixed before a commercial release |
| Stable signing | Only when the `RELEASE_KEYSTORE_BASE64` secret is configured; otherwise the APK is a test artifact, not an updatable release |
| Gradle wrapper | No `gradlew` jar in the repository — CI provisions Gradle 9.3.1 directly |
| Store / commercial release | Not yet — see `docs/PRODUCT_READINESS_SCORECARD.md` |

This README lists only what the repository source and CI workflows actually implement.

## Build the APK

### Method 1: Automatic GitHub Actions (recommended)
Every push to `main` or the current Arena work branch runs `.github/workflows/build-apk.yml`, which:

1. Installs JDK 21 + the Android SDK packages on the runner (JDK 21 is required by Robolectric 4.16 to emulate SDK 36).
2. Runs blocking unit tests (`:app:testDebugUnitTest`) and attempts Android lint (`:app:lintDebug`) — lint is currently diagnostic/non-blocking due to an AGP/KSP toolchain crash.
3. Builds a **minified, resource-shrunk, signed release APK** (`:app:assembleRelease`).
4. Verifies the signature with `apksigner` and uploads `SalviaAllApi-Release-APK`. A public GitHub Release is created only when a stable `RELEASE_KEYSTORE_BASE64` signing secret is configured.

Download `app-release.apk` from the **Actions** tab (artifact), or from a GitHub **Release** when stable signing is configured.

> This repository has no `gradlew` wrapper jar, so the workflow provisions Gradle 9.3.1 directly instead of calling `./gradlew`.

### Method 2: Stable signing key (optional, for in-place updates)
Without configuration the workflow signs with a freshly generated key on every run, so a new APK must be installed over a clean uninstall. To keep one stable identity, add these repository secrets (Settings → Secrets and variables → Actions):

| Secret | Description |
| --- | --- |
| `RELEASE_KEYSTORE_BASE64` | `base64 -w0 release.keystore` |
| `STORE_PASSWORD` | keystore password |
| `KEY_PASSWORD` | key password |
| `KEY_ALIAS` | key alias (defaults to `upload`) |

### Method 3: Local Android Studio
1. Clone the repository and open it in **Android Studio**.
2. Let Gradle sync (Gradle 9.3.1 / AGP 9.1.1).
3. **Build** → **Generate Signed Bundle / APK**, or `gradle :app:assembleRelease`.
4. Output: `app/build/outputs/apk/release/app-release.apk`.

## Performance Notes

- R8 + resource shrinking are enabled for `release`.
- Streamed tokens are batched (~25 fps) instead of recomposing per token; the assistant bubble recomposes in its own scope.
- Markdown/syntax highlighting patterns are pre-compiled; inline markdown is cached.
- Large launcher artwork is stored as WebP; the unused Firebase/AppCheck stack is gone.
- The HTTP layer speaks OkHttp + Moshi directly, so the unused Retrofit, Moshi converter and request-logging interceptor are no longer packaged.
- The API key is decrypted from the AndroidKeyStore once per process, not per request.

## Providers & Free-Tier Notes

The catalog provides connection profiles, not free credits. Each provider controls its own free quota, eligibility, region, model availability, rate limits, and billing terms; verify those terms on the provider's official dashboard before use. No provider key is required unless you choose to connect that provider, and any combination of providers can be connected at the same time.

All provider keys are entered by the user in the app and stored locally. The app does not proxy requests through a third-party server. For custom endpoints, use HTTPS and include the API's version path (usually `/v1`). Uploaded ZIPs are retained only in the app's private storage and are not silently uploaded or permanently stored by an AI provider; each requested analysis sends only the bounded extracted context to the provider that owns the selected model.

## Documentation

| Document | Contents |
| --- | --- |
| [Product Quality Roadmap](docs/PRODUCT_QUALITY_ROADMAP.md) | Product principles, workflow, and engineering workstreams (P0–P3) |
| [Product Readiness Scorecard](docs/PRODUCT_READINESS_SCORECARD.md) | Current readiness assessment and the 30/60/90-day plan |
| [Onboarding Spec](docs/UX_ONBOARDING_SPEC.md) | First-run UX: welcome → privacy notice → provider setup → first success |
| [Localization Guide](docs/LOCALIZATION.md) | How the dependency-free EN/FA layer works and how to add languages |
| [Release Checklist](docs/RELEASE_CHECKLIST.md) | Reproducible release readiness checklist |
| [Privacy Policy](PRIVACY.md) · [Terms](TERMS.md) · [Security Policy](SECURITY.md) | Legal and security policies (store-ready) |
| [Contributing](CONTRIBUTING.md) | Setup, ground rules, PR and testing expectations |

## خلاصه فارسی

**Salvia-AllApiAi** یک ایجنت هوش مصنوعی شخصی چندارائه‌دهنده برای اندروید است: چند سرویس (Google AI Studio/Gemini، HCNSEC، Groq، OpenRouter و ۱۰ سرویس دیگر) را **هم‌زمان** متصل می‌کند و همه مدل‌ها را از یک فضای کاری مشترک به کار می‌برید — بدون «ارائه‌دهنده فعالِ» واحد.

- انتخاب سلسله‌مراتبی مدل‌ها از همه ارائه‌دهنده‌ها + مسیریابی خودکار «بهترین مدل»
- افزودن اندپوینت دلخواه سازگار با OpenAI برای سرویس‌های خودمیزبان
- نمایش فرایند استدلال (توکن‌های reasoning مانند DeepSeek-R1) در آکاردئون جمع‌شونده
- فضای کاری ZIP بادوام با تحلیل عمیق، محافظت Zip Slip و اثر انگشت SHA-256؛ نسخه‌های مشتق قابل‌بازبینی‌اند و آرشیو اصلی هرگز بازنویسی نمی‌شود
- رضایت آگاهانه پیش از ارسال زمینه پروژه به سرور، همراه با حذف مسیرهای اعتبارنامه (best-effort)
- کلیدهای API با Android KeyStore (AES-GCM) روی خود دستگاه رمز می‌شوند؛ هرگز در APK قرار نمی‌گیرند
- رابط کاربری دوزبانه انگلیسی/فارسی با چینش خودکار راست‌به‌چپ و طراحی Material 3

**وضعیت و مرزها:** اپ پیاده‌سازی‌شده است و CI تست‌های واحد را به‌صورت مسدودکننده اجرا می‌کند؛ lint اندروید فعلاً غیرمسدودکننده است (خطای مستند AGP/KSP). انتشار تجاری پایدار هنوز انجام نشده و نیازمند پیکربندی امضای پایدار است. این فهرست فقط قابلیت‌های واقعی کد و CI مخزن را شامل می‌شود.

## License & Contact

- This repository does not currently include a `LICENSE` file — contact the author before redistribution.
- Author: **Salar Farzaneh** ([SaliSalvia](https://github.com/SaliSalvia)) · [salisec.ir](https://salisec.ir)
