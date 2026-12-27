# 📱 Bina APK Android — Percuma, Tanpa Android Studio

Bina APK sebenar yang boleh dipasang **tanpa memasang Android Studio**, tanpa alat berbayar, tanpa API key. Tiga cara: **GitHub Actions** (tiada pemasangan tempatan), **baris perintah** (kawalan penuh), dan **framework** (Flutter / Kivy / Capacitor).

> Semak terakhir: Disember 2026. Semua alat di bawah percuma.

## TL;DR — cara paling pantas

1. Push projek Android anda (berasaskan Gradle) ke **repo awam GitHub**.
2. Letak fail workflow di bawah (`.github/workflows/build-apk.yml`).
3. Jalankan → muat turun `app-debug.apk` dari **Actions → Artifacts**.
4. Pasang terus di telefon anda (aktifkan "pasang aplikasi tidak dikenali").

Runner GitHub (`ubuntu-latest`) **sudah sedia ada dengan Android SDK, build-tools dan beberapa versi Java** — sejak Jan 2026 imej ini menyingkirkan platform SDK lama (<34), tetapi Gradle muat turun sendiri platform yang projek anda sasarkan kerana lesen sudah diterima terlebih dahulu di runner. Jadi: tiada pemasangan, tiada kos untuk repo awam.

## ① GitHub Actions (disyorkan — tiada apa untuk dipasang)

Lihat fail [`build-apk.yml`](.github/workflows/build-apk.yml) dalam repo ini — workflow siap guna:

- `actions/checkout` → `setup-java` (Temurin 17) → `setup-gradle` → `gradle assembleDebug` → muat naik APK sebagai artifact.

Tier percuma: **repo awam dapat minit Actions tanpa had**; repo persendirian dapat elaun bulanan percuma. Tak mahu tulis YAML sendiri? Guna template sedia ada:

- [soraiyu/android-apk-template](https://github.com/soraiyu/android-apk-template) — template yang turut menjana keystore dan mendaftar secrets tandatangan untuk anda
- [Professional-X/AndroidForge](https://github.com/Professional-X/AndroidForge) — muat naik ZIP kod sumber, ia mengesan jenis projek (Gradle/Flutter/native) dan membina terus
- [guobao2333/android-builder](https://github.com/guobao2333/android-builder) — bina *mana-mana* repo Android ke APK/AAB dari CI

## ② Baris perintah (tempatan, percuma, tanpa Android Studio)

Anda hanya perlukan **Java 17+** dan **alat baris perintah Android SDK** (bukan keseluruhan Studio):

```bash
sdkmanager "platform-tools" "platforms;android-35" "build-tools;35.0.0"
yes | sdkmanager --licenses

# APK debug → app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleDebug
```

APK debug ditandatangani automatik dengan kunci debug terjana — boleh dipasang serta-merta.

## ③ Framework — bina aplikasi *dari apa-apa*

| Framework | Perintah | Catatan |
|---|---|---|
| **Flutter** | `flutter build apk --release` | SDK percuma; perlukan konfigurasi tandatangan untuk release |
| **Kivy (Python)** | `buildozer android release` | Aplikasi Python tulen; Buildozer automatikan keseluruhan rantaian alat |
| **Capacitor (aplikasi web)** | `npx cap sync android` → `./gradlew assembleRelease` | Balut aplikasi web sedia ada; cukup dengan Node.js sahaja |

## 🔏 Tandatangan APK release (cara percuma)

```bash
# 1. Cipta keystore sendiri (sekali sahaja) — keytool datang bersama JDK
keytool -genkey -v -keystore release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias myapp

# 2. Tanda + jajar dengan build-tools
zipalign -v -p 4 app-release-unsigned.apk app-release-aligned.apk
apksigner sign --ks release.jks --out app-release.apk app-release-aligned.apk
```

Dalam CI, simpan keystore sebagai **base64 GitHub Actions secret** dan nyahkod ke `$RUNNER_TEMP`, atau hantar tandatangan melalui `-Pandroid.injected.signing.*` supaya kata laluan tidak pernah masuk ke dalam repo.

## 📲 Pasang tanpa Play Store

- Salin APK ke telefon → aktifkan **"Pasang aplikasi tidak dikenali"** untuk pengurus fail anda → pasang. Ini "sideloading"; ciri biasa yang disokong.
- Agih dengan percuma: [F-Droid](https://f-droid.org) (aplikasi sumber terbuka), [Obtainium](https://github.com/ImranR98/Obtainium) (pasang terus dari GitHub releases).

## ⚠️ Catatan

- Menerbitkan di Play Store ada **fi sekali sahaja $25** — satu-satunya langkah tidak percuma, dan hanya untuk pengedaran kedai, bukan untuk membina atau sideload.
- **Jangan sesekali commit keystore anda** — jika hilang, anda tidak boleh kemas kini aplikasi di bawah identiti yang sama.

---

Kembali ke [`README.md`](README.md) (English).