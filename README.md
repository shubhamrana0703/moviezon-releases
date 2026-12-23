# MovieZon Releases (मूवीज़ोन)

Official public release repository for **MovieZon** — a lightweight OTT aggregator for **Android Phone/Tablet** and **Android TV** (formerly *Entertainment World*).

> **Latest release:** [v1.2.74](https://github.com/shubhamrana0703/moviezon-releases/releases/latest) — Mobile **1.2.74** (`versionCode 1274`) · Android TV **1.2.50** (`versionCode 1250`)

This repository contains **only** public distribution files:

- `MovieZon-v1.2.74.apk` — Android Phone & Tablet APK
- `MovieZon-TV-v1.2.50.apk` — Android TV APK
- `version.json` — update manifest read by the in-app updater and the background update checker
- Release notes

No source code, signing keys, credentials, or private configuration are stored here.

## Download & Install

### Android Phone & Tablet
1. Download the latest `MovieZon-v1.2.74.apk` from the [Releases](https://github.com/shubhamrana0703/moviezon-releases/releases/latest) page.
2. Open the downloaded APK and allow **Install unknown apps** if prompted.
3. Tap **Update** (or **Install**).
   - Existing **Entertainment World** users can update **in place without uninstalling** — package ID `com.shubham.entertainmentworld`, signing certificate, and local user data remain compatible.

### Android TV
1. Download `MovieZon-TV-v1.2.50.apk` from [Releases](https://github.com/shubhamrana0703/moviezon-releases/releases/latest), or use **Settings → Check for Updates** inside the app.
2. Install the APK on your Android TV device.
   - Existing **Entertainment World TV** installations update in place with package ID `com.shubham.entertainmentworld.tv` preserved.

### Automatic Updates
- The included app checks for updates automatically every 6 hours (and after device reboot) using Android JobScheduler, and shows a native notification once per release.
- Tapping the notification opens the in-app **Update Now** dialog directly.
- After updating to MovieZon, future update checks use **`shubhamrana0703/moviezon-releases`** automatically.

## Update Manifest (`version.json`)

Raw unauthenticated URL:

```
https://github.com/shubhamrana0703/moviezon-releases/releases/latest/download/version.json
```

## Release Artifacts (v1.2.74 / TV v1.2.50)

| Platform | File | Version | Size | SHA-256 |
| --- | --- | --- | --- | --- |
| Android Phone/Tablet | `MovieZon-v1.2.74.apk` | 1.2.74 (1274) | 958,064 bytes | `70d7f2dac7dd74c0947f0595ba7e393efd6829b9098418e1855cab95b2165bac` |
| Android TV | `MovieZon-TV-v1.2.50.apk` | 1.2.50 (1250) | 773,376 bytes | `49c47f1f27592353dd32ff9a88b186ab1120567fcc421743a744a5c64d863e75` |

Both APKs are release builds signed with the existing preserved signing certificate (`CN=Shubham Rana`).

## Compatibility & Migration

- **Preserved package IDs:** `com.shubham.entertainmentworld` (mobile) and `com.shubham.entertainmentworld.tv` (Android TV).
- **Existing Entertainment World users:** legacy installations (`v1.2.71`–`v1.2.73` / TV `v1.2.48`–`v1.2.49`) receive this MovieZon update through the migration release published on the preserved legacy repository [`shubhamrana0703/entertainment-world-releases`](https://github.com/shubhamrana0703/entertainment-world-releases).
- **Preserved user data:** sessions, My List, Continue Watching, downloads, favourites, and preferences carry over across the in-place upgrade.

## Brand Note

MovieZon (मूवीज़ोन) is the new brand for Entertainment World. The Samsung Tizen TV build is distributed separately and is not included in this Android APK repository.
