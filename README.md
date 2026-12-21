# Moyi (app)

> The Android and iOS app for **Moyi**, a private daily gratitude journal for two people. One Kotlin Multiplatform codebase with Compose Multiplatform UI.

![Kotlin](https://img.shields.io/badge/Kotlin-2.4-7F52FF) ![Compose Multiplatform](https://img.shields.io/badge/Compose%20Multiplatform-1.12-4285F4) ![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20iOS-lightgrey)

Each day, two people write one thing they're grateful for about the other. Entries stay hidden until both have written, then they're revealed together.

## Demo

<!-- TODO (Daniel): record a 30–60s screen capture: onboarding → write today's entry → reveal → streak.
     Upload it by dragging the .mp4 into a GitHub issue or this README in the web editor, and paste the generated link here.
     Also add 3 screenshots to docs/screenshots/. -->

| Onboarding | Today | Reveal |
|---|---|---|
| _screenshot_ | _screenshot_ | _screenshot_ |

## Highlights

- **Clean, modular architecture:** `domain` is framework-free, enforced by Konsist rules and a dependency guard in CI.
- **Secure session:** access token in memory only, refresh token in Keychain / Android Keystore, one shared refresh behind a mutex.
- **Encrypted offline storage:** SQLDelight + SQLCipher on both platforms, wiped on every session change.
- **Typed API client:** generated from the backend's OpenAPI contract, with a CI check that it stays in sync.
- **Push notifications** via Firebase Cloud Messaging.

## Tech stack

Kotlin Multiplatform · Compose Multiplatform · Ktor · Koin · SQLDelight · SQLCipher · kotlinx.serialization · Firebase Messaging · Konsist

## Build and run

```bash
./gradlew :androidApp:installDebug                      # Android
./gradlew :shared:linkDebugFrameworkIosSimulatorArm64   # iOS framework, then run iosApp/ in Xcode
./gradlew check                                         # tests, architecture rules, lint
```

Try the UI without a backend: `./gradlew :androidApp:installDebug -PmoyiUiPreview=onboarding`.

Module map, contract sync and iOS notes: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Related

[moyi-backend](https://github.com/Ayodeji97/moyi-backend) (API) · [moyi-web](https://github.com/Ayodeji97/moyi-web) (website)

Built by [Daniel Ogunleye](https://www.linkedin.com/in/daniel-ayodeji/).
