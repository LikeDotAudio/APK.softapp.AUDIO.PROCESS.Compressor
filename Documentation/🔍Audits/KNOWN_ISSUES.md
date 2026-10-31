# Known Issues & Task Tracking — AUDIO.PROCESS.Compressor

## 🔍 Active Issues & Edge Cases
- `index.html` takes its palette from `/FrontEnd/shared/apk-palette.css` (WEB.Frontend-Assets), an absolute portal path: opened from a plain checkout (`file://`) the page has no colours. Served by the portal or apk.audio it is themed.

## ✅ Resolved 2026-10-30
- The `../../APK:FrontEnd/styles/apkos.css` link, the inline hex colours and the over-promising `description` listed here before were already gone from the page; this page now says so.
- The inline two-tier palette block (one of 16 copies) is replaced by the shared sheet.
- `display.json` no longer declares `kind`, `class`, `autostart` or `app` (the first three are not read under `Softapps/`; `app` only restated the page as a portal path) and has no `topic`.
- The tile is a launcher pointer (`route` `#/compressor`) instead of a page that says "not here"; the Sampler link is its portal path, not `../AUDIO.Sampler/`.
- The tile opened the whole Sampler while the OS catalogue had no compressor entry; it now opens the OS `Compressor` dsp window (`#/compressor`).

*Checked against the code on 2026-10-30.*
