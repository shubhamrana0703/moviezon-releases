# MovieZon TV v1.2.51 (Build 1251) — Release Notes

## Summary
Modern 10-foot UI/UX overhaul and feature parity release for **Android TV** (`com.shubham.entertainmentworld.tv`) and **Samsung Tizen TV** (`entworld01` / `entworld01.EntertainmentWorld`).

## Highlights
- Enlarged TV splash logo: the neon TV + speakers artwork now renders in a 70x56rem frame — 700x560 px at 1080p and 1400x1120 px at 4K (~1.72x larger visible graphic) — with `image-rendering: high-quality`, rebalanced top/bottom spacing and zero overlap or clipping against the single-line tagline, subtitle, 3 OTT pills, progress bar and bottom Powered badge. Phone/tablet splash sizing is unchanged.
- Modern 10-foot TV overhaul: five-across 16:9 cinema tiles at 1920x1080 and 3840x2160, portrait poster detection, natural scrolling Hero banner, and a clean MovieZon header (Hindi, Search, My List, Change OTT, Settings).
- Top-6 smart HD Hero carousel with HIN+ENG / HINDI language badges, smooth Banner Motion on/off, and up to 20 Continue Watching titles per active OTT.
- Coming Soon release calendar for Netflix, Prime Video and JioHotstar, plus Watch Trailer 16:9 modal, interactive Cast & Director chips, Mark Season Watched, and Share card.
- Player upgrades: dimension-aware Fit / Fill / Zoom (1.25x) / Zoom+ (1.42x) / Stretch modes, fullscreen state with feedback, real network stats, Sleep Timer (15/30/60 min or End of Episode), Up Next in 5s countdown, end-credits Next Episode pill, Auto-Skip Intro using real timing only, per-title audio/subtitle memory, and Info overlay.
- TV search adds Cast & People mode, remote-friendly IMDb / Year / multi-genre Filters sheet, Recent Searches pills, and TV QWERTY keyboard. Settings adds Auto-Play Next, Auto-Skip Intro, Stream Buffer Profile (Data Saver 10s / Wi-Fi Smooth 35s), version info, and a refreshed bilingual English/Hindi TV App Guide. Connect Phone QR/PIN pairing is removed.
- Android TV keeps com.shubham.entertainmentworld.tv and its existing signing certificate for in-place upgrades; Samsung Tizen keeps entworld01 / entworld01.EntertainmentWorld, icon-moviezon.png and household profiles.

## Bug Fixes
- Fixed ranked-row Top 10 tiles so every catalogue row fits five complete 16:9 tiles without clipping.
- Fixed audio/subtitle track validation when a title’s track list changes, and restored focus to the originating control when TV overlays close.
- Preserved existing storage keys, sessions, Continue Watching, My List and settings across in-place upgrades; Samsung WGT remains local/private only.

## Compatibility
- Android TV package ID, signing certificate and version progression preserved (`v1.2.51`, versionCode `1251` > `1250`).
- Samsung Tizen widget ID, icon `icon-moviezon.png`, household profiles and local storage remain compatible.
- Existing mobile release **v1.2.74** (`MovieZon-v1.2.74.apk`) is unchanged.
- Samsung Tizen WGT is distributed privately only and is not published in this public release repository.
