# MovieZon Releases (मूवीज़ोन)

Official public release repository for **MovieZon** — a lightweight OTT aggregator for **Android Phone/Tablet** and **Android TV** (formerly *Entertainment World*).

> **Latest TV release:** [v1.2.51-tv](https://github.com/shubhamrana0703/moviezon-releases/releases/latest) — Android TV **1.2.51** (`versionCode 1251`)
> **Latest mobile release:** [v1.2.74](https://github.com/shubhamrana0703/moviezon-releases/releases/tag/v1.2.74) — Android Phone/Tablet **1.2.74** (`versionCode 1274`, unchanged)

This repository contains **only** public distribution files:

- `MovieZon-TV-v1.2.51.apk` — Android TV APK (latest TV release `v1.2.51-tv`)
- `MovieZon-v1.2.74.apk` — Android Phone & Tablet APK (current mobile release `v1.2.74`)
- `version.json` — update manifest read by the in-app updater and background update checker (contains both `mobile` and `tv` channels plus cumulative release history)
- Release notes (`RELEASE_NOTES_TV_v1.2.51.md` and GitHub release notes)

No source code, signing keys, credentials, or private configuration are stored here.

## Download & Install

### Android TV
1. Download `MovieZon-TV-v1.2.51.apk` from the [latest TV release](https://github.com/shubhamrana0703/moviezon-releases/releases/latest), or use **Settings → Check for Updates** inside the Android TV app.
2. Install the APK on your Android TV device.
   - Existing **Entertainment World TV** / **MovieZon TV** installations update in place with package ID `com.shubham.entertainmentworld.tv` and the existing signing certificate preserved (`v1.2.51`, `versionCode 1251` > `1250`).

### Android Phone & Tablet
1. Download `MovieZon-v1.2.74.apk` from the [v1.2.74 release](https://github.com/shubhamrana0703/moviezon-releases/releases/tag/v1.2.74) page (mobile version remains **1.2.74**; this TV update did not overwrite mobile metadata).
2. Open the downloaded APK and allow **Install unknown apps** if prompted.
3. Tap **Update** (or **Install**).
   - Existing **Entertainment World** users can update **in place without uninstalling** — package ID `com.shubham.entertainmentworld`, signing certificate, and local user data remain compatible.

### Automatic Updates
- The included apps check for updates automatically every 6 hours (and after device reboot) using Android JobScheduler, and show a native notification once per release.
- Tapping the notification opens the in-app **Update Now** dialog directly.
- After updating to MovieZon, future update checks use **`shubhamrana0703/moviezon-releases`** automatically (with the legacy repository fallback preserved).
- Android TV v1.2.51 fixes ranked-row five-across tiles, natural-scroll Hero motion, player aspect/zoom/fullscreen, sleep timer, Up Next countdown, per-title track memory, Info overlay, Cast search/filters, trailer/share modals and refreshed bilingual TV settings/guide.

## Update Manifest (`version.json`)

Raw unauthenticated URL:

```
https://github.com/shubhamrana0703/moviezon-releases/releases/latest/download/version.json
```

`version.json` keeps separate `mobile` and `tv` channels plus cumulative `history`. The TV channel points to `MovieZon-TV-v1.2.51.apk`; the mobile channel remains at `MovieZon-v1.2.74.apk`.

## Release Artifacts

| Platform | File | Version | Size | SHA-256 |
| --- | --- | --- | --- | --- |
| Android Phone/Tablet | `MovieZon-v1.2.74.apk` | 1.2.74 (1274) | 958,064 bytes | `70d7f2dac7dd74c0947f0595ba7e393efd6829b9098418e1855cab95b2165bac` |
| Android TV | `MovieZon-TV-v1.2.51.apk` | 1.2.51 (1251) | 814,336 bytes | `2280508440b147b2b81a78ff19b4c06c86fb508d92d0899457aabcec4d1f93aa` |

Both APKs are release builds signed with the existing preserved signing certificate (`CN=Shubham Rana`).

## Compatibility & Migration

- **Preserved package IDs:** `com.shubham.entertainmentworld` (mobile) and `com.shubham.entertainmentworld.tv` (Android TV).
- **Existing Entertainment World users:** legacy installations receive updates through the migration metadata published on the preserved legacy repository [`shubhamrana0703/entertainment-world-releases`](https://github.com/shubhamrana0703/entertainment-world-releases).
- **Preserved user data:** sessions, My List, Continue Watching, favourites, and preferences carry over across the in-place upgrade.

## Brand Note

MovieZon (मूवीज़ोन) is the new brand for Entertainment World. The Samsung Tizen TV WGT build is distributed privately only and is not included in this public APK repository.
