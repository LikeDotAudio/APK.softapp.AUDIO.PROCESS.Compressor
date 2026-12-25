# Architecture — AUDIO.PROCESS.Compressor

How to use this entry, and how it works inside.

## Using it

* **Open it**: the application menu lists it as *Compressor & Limiter* (built from `display.json` by the
  OsApi's project walker). Clicking the tile opens the desk window that owns the effect (`#/compressor`,
  below), not this folder's page.
* **The page** ([published](https://apk.audio/APK%3ASoftapps/AUDIO/AUDIO.PROCESS.Compressor/index.html)) is what a browser shows when it
  opens the folder directly: a notice naming where the effect runs and a link to the Sampler
  (`/APK:Softapps/AUDIO/AUDIO.Sampler/index.html`, the portal path the OS catalogue uses).
* **To change the effect**: edit `AUDIO.Sampler/libControl/Effects/Compressor/` and run that repo's `./build.sh` (tests gate the build),
  then commit the sources and the rebuilt `dist/` together. Nothing in this repository is built.
* **To change where the tile points**: edit `route` in `display.json` (a `#/<slug>` the OS router knows). Removing `route`
  makes the tile open `index.html` again — the change is one key, either way.

## What is in this repository

| File | What it is | Read by |
|---|---|---|
| `index.html` | Static HTML: header, a pointer notice, a link to the Sampler. Loads `vendor/apk-contracts` and `vendor/apk-softapp`, then calls `APKSoftapp.describe()` for the `?` help. Palette: `<link href="/FrontEnd/shared/apk-palette.css">` (WEB.Frontend-Assets); the page keeps only layout CSS and reads tier-2 tokens | the browser |
| `display.json` | `id` `Compressor`, `name`, `icon`, `group` `Pipeline`, `subGroup` `01 · Event`, `route` `#/compressor`, `description`, `entry` `index.html`, `tech` `web` | `walk_project()` → `place_app()` in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py` |
| `vendor/apk-contracts/`, `vendor/apk-softapp/` | Generated copies of the shared web client | `index.html` |
| `Documentation/` | This wiki | — |

`place_app()` reads `name`, `icon`, `description`, `stage` (falling back to the leading digits of
`subGroup`, so `01 · Event` files it at stage 01), `role`, `feeds`, `group` and `route`, and writes the
result to `PODS/POD.THIN/OS/system/project-apps.json`. Nothing here publishes or subscribes on the bus.

## Where the code that runs is

`AUDIO.Sampler/libControl/Effects/Compressor/` — one home, compiled by `AUDIO.Sampler/build.mjs` into the bundles below
(from `sources.json`, `sources.gui.json`, `sources.fx.json`):

| File | Bundles |
|---|---|
| `CompressorEditor.jsx` | `dist/app.js`, `dist/gui.js` |
| `oaCompressor.js` | `dist/app.js`, `dist/fx.js` |
| `oaCompressorPresets.js` | `dist/app.js`, `dist/fx.js` |

The shell has no desktop entry for this engine: `build-app-database.js` lists Chorus, BussCompressor, Equalizer, Drive, Gate, VarcRemote and TapeDelay as `kind: 'dsp'`, not the channel compressor. It runs inside the Sampler's own page and in `dist/fx.js` wherever that bundle is loaded.

**The tile opens it.** `display.json` says `"route": "#/compressor"`; `OS.launchApp` resolves it through `OS.routeFindApp` and opens the desk window **Compressor & Limiter** (named by `OS/Compressor & Limiter/display.json`; `OS/Launch Pad/app-database/build-app-database.js` holds a fallback entry `{ id: 'Compressor', kind: 'dsp', plugin: 'comp' }` that the display replaces), which draws the Sampler's own faceplate on the Mixer's sound page (`OS/Mixer/index.html?fx=comp`, loading `AUDIO.Sampler/dist/fx.js` + `dist/gui.js`).

## History that explains the shape

The `src/` copies this repository once carried were removed (PLAN-3324.01, 2026-09-26, or the
earlier pod-root restructure): a copy nothing loads drifts, and a grep then reads it as live.
