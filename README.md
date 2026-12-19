# ADQfm Apps — Public Test Builds

This repository is the public **download page** for test builds of ADQfm apps.
It contains **no source code and no signing keys** — only release APKs and notes.

> **These are pre-release test builds.** On Android, download the APK, open it,
> and allow **Install unknown apps** for your browser or Files app when prompted.

---

<p align="center">
  <img src="icons/tqwa.png" width="128" alt="TQWA app icon">
</p>

## 📱 TQWA — Quran Radio

[![Download TQWA 1.7 test APK](https://img.shields.io/badge/Download-TQWA%201.7%20test%20APK-d4a94e?style=for-the-badge&logo=android&logoColor=white)](https://github.com/aladhefafalquran/ADQfm-Releases/releases/download/tqwa-v1.7-test.1/TQWA-1.7-test.apk)

- **Download:** [TQWA-1.7-test.apk](https://github.com/aladhefafalquran/ADQfm-Releases/releases/download/tqwa-v1.7-test.1/TQWA-1.7-test.apk) (9.7 MB)
- **Version:** 1.7 (versionCode 7) · Android 6.0+ (API 23+) · targetSdk 36
- **Package:** `com.adqfm.tqwa.debug` — this test build installs **alongside** the
  Google Play version of TQWA and does **not** replace it or touch its downloads.
  You can uninstall the test copy on its own at any time.
- **Test build (debug-signed).** If you previously installed a different TQWA
  test/debug build and Android reports a signature conflict, uninstall the old
  test copy first. The Play app does not need to be removed.
- **SHA-256:** `78d25e6864ef3e1408ee2baac37e5c27762f039c188c1dd7e842514874a93b2e`
- [Release notes](https://github.com/aladhefafalquran/ADQfm-Releases/releases/tag/tqwa-v1.7-test.1)

### What's fixed in TQWA 1.7

- **No more self-starting:** cold launch is silent; paused/stopped sessions never
  auto-resume after Android restarts the service. Stop and Recents swipe clean up
  the service, notification, MediaSession and saved state.
- **Reopened UI mirrors playback:** recreating/reopening the page while audio
  continues restores NOW PLAYING / PAUSED, reciter, track, progress and session
  token without starting a new Play.
- **Pause during buffering** stays paused and silent.
- **Reliable retries:** tries the original URL and alternatives in order, stops
  after finite retries, and keeps the error message visible.
- **Notification / MediaSession controls:** Play after a track ended or failed
  restarts from the beginning; next/previous, pause/resume/stop and background
  playback work.
- **Downloads & offline playback fixed:** downloads persist across restarts, play
  offline from the real local file, and delete cleanly (including the file).
- **Official TQWA app icon** (adaptive + legacy densities, replacing the placeholder).
- **UI:** bundled offline icons (no CDN), wide-screen navigation, translations
  and Arabic restore, light theme persistence, Android 15/16 edge-to-edge layout,
  rotation without recreating the WebView.

---

<p align="center">
  <img src="icons/prayertime.png" width="128" alt="PrayerTime app icon">
</p>

## 🕌 PrayerTime — prayer times & Adhan reminders

[![Download PrayerTime 0.3.5 test APK](https://img.shields.io/badge/Download-PrayerTime%200.3.5%20test%20APK-2dd4bf?style=for-the-badge&logo=android&logoColor=white)](https://github.com/aladhefafalquran/ADQfm-Releases/releases/download/prayertime-v0.3.5-test.1/PrayerTime-0.3.5-debug.apk)

- **Download:** [PrayerTime-0.3.5-debug.apk](https://github.com/aladhefafalquran/ADQfm-Releases/releases/download/prayertime-v0.3.5-test.1/PrayerTime-0.3.5-debug.apk) (13.0 MB)
- **Version:** 0.3.5 (versionCode 74) · Android 7.0+ (API 24+) · targetSdk 35
- **Package:** `net.adqfm.prayertime` (debug-signed test build). If installation
  fails with a signature conflict, uninstall the previous PrayerTime copy first.
- **SHA-256:** `61423df2860a9bae72b4c2c65ff299f782b79cf94b5ad8414326b54973cf3f98`
- [Release notes](https://github.com/aladhefafalquran/ADQfm-Releases/releases/tag/prayertime-v0.3.5-test.1)

### What's fixed in PrayerTime 0.3.5

- **Default reminder sound is the short Adhan clip** ("Adhan (short)" /
  "أذان قصير") again; a manually selected Adhan is preserved.
- **No alarm-style vibration:** the adhan plays once at prayer time instead of
  looping a vibration until Stop.
- The adhan notification channel has vibration disabled, and the alert uses the
  reminder category instead of alarm.
- Notification icon remains the white crescent; reliable Stop fixes remain.
- Selecting the explicit "Silent" sound option still posts a silent notification.

---

## 📥 All releases

See every build and its notes on the [Releases page](https://github.com/aladhefafalquran/ADQfm-Releases/releases).

## 🐞 Feedback

Found a problem? Please send a message with the app name, phone model/Android
version, and what happened so it can be fixed in the next test build.
