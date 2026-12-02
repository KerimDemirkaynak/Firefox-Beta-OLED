# Firefox Beta OLED  

[English](README.md) ∙ [Türkçe](docs/README/README_TR.md) ∙ [简体中文](docs/README/README_ZH.md)

[![Status: Archived](https://img.shields.io/badge/status-archived-red.svg)](https://github.com/kerimdemirkaynak/Firefox-Beta-OLED)
[![Arch: arm64-v8a](https://img.shields.io/badge/arch-arm64__v8a-blue.svg)](https://en.wikipedia.org/wiki/AArch64)
[![Arch: armeabi-v7a](https://img.shields.io/badge/arch-armeabi__v7a-green.svg)](https://en.wikipedia.org/wiki/ARM_architecture)
[![Arch: x86_64](https://img.shields.io/badge/arch-x86__64-orange.svg)](https://en.wikipedia.org/wiki/X86-64)

🌐 **[Official Website](https://kerimdemirkaynak.github.io/Firefox-Beta-OLED)**

> [!IMPORTANT]
> **Repository Archived — Official OLED Support Added to Firefox Beta**
>
> Mozilla has introduced native OLED (**Darkest**) theme support directly in [Mozilla Firefox Beta](https://play.google.com/store/apps/details?id=org.mozilla.firefox_beta) for Android. Because official support is now built into the browser, automated APK builds have been discontinued and this repository has been archived.

### How to Migrate & Enable the Official OLED Theme
Because the patched APK uses a different signing key than Mozilla's official release, you must uninstall the patched version first to avoid an app signature conflict:

1. *(Optional)* Back up your bookmarks, tabs, and settings using **Mozilla Account Sync**, then **uninstall the patched Firefox Beta APK** from your device.
2. Install the official **[Mozilla Firefox Beta](https://play.google.com/store/apps/details?id=org.mozilla.firefox_beta)** from the Google Play Store.
3. Open **Settings > About Firefox Beta** and tap the Firefox Beta logo **5 times** until the *"Debug menu enabled"* message appears.
4. Return to **Settings**, open **Secret Settings**, and toggle on **Show OLED Theme option**.
5. Go to **Settings > Customize > Theme** and select **Darkest**.

---

### About This Project (Historical)
Prior to Mozilla's official implementation, this project applied a true AMOLED dark mode theme (`#000000`) to Mozilla Firefox Beta for Android, addressing the lack of native pitch-black dark mode support in the official browser. Inspired by [Ironfox-OLEDDark](https://github.com/ArtikusHG/Ironfox-OLEDDark), this repository provided an automated, up-to-date patched version of the browser.

#### Former Features
- **Automated Updates:** Fetched the latest Firefox Beta builds from Mozilla's official FTP servers and released patched APKs every 5 days via GitHub Actions.
- **Multi-Architecture Support:** Provided APKs for `arm64-v8a` (most modern devices), `armeabi-v7a` (older devices), and `x86_64` (emulators/tablets).
- **Ready to Install (Signed APK):** Automatically signed released APKs during the build process for direct installation.
- **True Black Theme:** Applied an OLED-optimized `#000000` palette to reduce battery consumption on AMOLED displays and improve eye comfort in low-light environments.

#### Legacy Installation
1. Visit the archived [Releases](../../releases) page if you still need an older patched build.
2. Download the `.apk` matching your device's architecture (e.g., `fenix-oled-<version>-arm64-v8a.apk`).
3. Install the APK on your Android device (requires enabling *"Install from unknown sources"*).

---

*Note: Existing users are strongly encouraged to switch to the official Google Play release of Firefox Beta to continue receiving security patches and browser updates.*
