# 📱 Build an Android APK — Free, No Android Studio

Build a real, installable APK **without installing Android Studio**, without a paid tool, and without an API key. Three routes: **GitHub Actions** (zero local installs), the **command line** (full control), and **frameworks** (Flutter / Kivy / Capacitor).

> Last checked: December 2026. All tools below are free.

## TL;DR — the fastest path

1. Push your Android project (Gradle-based) to a **public GitHub repo**.
2. Drop in the workflow below (`.github/workflows/build-apk.yml`).
3. Run it → download `app-debug.apk` from **Actions → Artifacts**.
4. Sideload it on your phone ("install unknown apps" → allow).

GitHub-hosted runners (`ubuntu-latest`) ship with the **Android SDK, build-tools, and several Java versions preinstalled** — since Jan 2026 the images trim old SDK platforms (<34), but Gradle auto-downloads whichever your project targets because licenses are pre-accepted on the runner. So there is nothing to install: zero setup, zero cost on public repos.

## ① GitHub Actions (recommended — nothing to install)

```yaml
# .github/workflows/build-apk.yml
name: Build Android APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v6
        with:
          gradle-version: '9.1.0'
          cache-provider: basic
      - name: Build debug APK
        run: gradle assembleDebug --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: android-debug-apk
          path: app/build/outputs/apk/debug/*.apk
```

Free tier: **public repos get unlimited Actions minutes**; private repos get a free monthly allowance. Don't want to write YAML yourself? Existing template repos do it for you:

- [soraiyu/android-apk-template](https://github.com/soraiyu/android-apk-template) — template that even generates a keystore and registers signing secrets for you
- [Professional-X/AndroidForge](https://github.com/Professional-X/AndroidForge) — upload a source ZIP, it detects the project type (Gradle/Flutter/native) and builds it
- [guobao2333/android-builder](https://github.com/guobao2333/android-builder) — build *any* Android repo to APK/AAB from CI

## ② Command line (local, free, no Android Studio)

You need **Java 17+** and the **Android SDK command-line tools** (not the whole Studio):

```bash
# Install the SDK cmdline-tools from developer.android.com/studio#command-line-tools-only
sdkmanager "platform-tools" "platforms;android-35" "build-tools;35.0.0"
yes | sdkmanager --licenses

# Debug APK → app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleDebug
```

Debug APKs are auto-signed with a generated debug key — installable immediately.

## ③ Frameworks — build an app *from anything*

| Framework | Build command | Notes |
|---|---|---|
| **Flutter** | `flutter build apk --release` | Free SDK; needs signing config for release |
| **Kivy (Python)** | `buildozer android release` (`p4a` also works) | Pure-Python apps; Buildozer automates the whole toolchain |
| **Capacitor (web app)** | `npx cap sync android` → `./gradlew assembleRelease` | Wrap an existing web app; needs only Node.js locally |
| **React Native** | `./gradlew assembleRelease` in `android/` | Standard Gradle under the hood |

## 🔏 Signing a release APK (the free way)

```bash
# 1. Create your own keystore (one time) — keytool ships with the JDK
keytool -genkey -v -keystore release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias myapp

# 2. Sign + align with build-tools (apksigner / zipalign)
zipalign -v -p 4 app-release-unsigned.apk app-release-aligned.apk
apksigner sign --ks release.jks --out app-release.apk app-release-aligned.apk
```

In CI, store the keystore as a **base64 GitHub Actions secret** and decode it into `$RUNNER_TEMP`, or pass signing via `-Pandroid.injected.signing.*` Gradle properties so passwords never touch the repo.

## 📲 Installing without the Play Store

- Copy the APK to your phone → enable **"Install unknown apps"** for your file manager → install. This is sideloading; it's a normal, supported feature.
- Distribute freely: [F-Droid](https://f-droid.org) (open-source apps), [Obtainium](https://github.com/ImranR98/Obtainium) (install straight from GitHub releases).

## ⚠️ Fine print

- Play Store publishing itself costs a **one-time $25** developer fee — that's the only non-free step, and you only need it for store distribution, not to build or sideload.
- Free Actions minutes are for public repos; private repos use a metered free allowance.
- Keep your keystore safe and **never commit it** — losing it means you can't update your app under the same identity.

## 🇲🇾 Versi Bahasa Melayu

Terjemahan ringkas di [`README_ms.md`](README_ms.md) — cara bina APK Android percuma tanpa Android Studio.

## ☕ Support

Find this useful? You can support continued work via PayPal — every little bit helps: **[Donate via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=suhaimibakri%40rocketmail.com&currency_code=USD)**.

## License

[MIT](LICENSE).