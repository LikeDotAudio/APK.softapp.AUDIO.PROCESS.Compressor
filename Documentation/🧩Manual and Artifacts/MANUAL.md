# Compressor & Limiter — user manual

## Purpose
It is a limiting amplifier on each channel. It has a fixed internal threshold, so `INPUT` drives into it. There is one unit for each pad.

This repository holds the tile and a notice page. The effect itself is in AUDIO.Sampler.

## Before you start
- Use a browser with Web Audio.
- Use the APK.audio portal. The page takes its colors from the portal.
- Lower your monitor level before you change an effect.

## Install and start
You install nothing for this tile. The Launch Pad reads `display.json` and shows the tile.

There are three ways to open the effect:
- Click the tile. It opens the desk window (route `#/compressor`).
- Click the desktop icon `Compressor & Limiter`. It opens the faceplate alone.
- Open `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/compressor` for the whole Sampler with the faceplate.

## How to operate
CAUTION: A large level or gain value can make loud sound. Start at a low monitor level.

1. Open the tile `Compressor & Limiter` on the Launch Pad.
2. Click a ratio button.
3. Turn `INPUT` up until the needle shows reduction.
4. Set `ATTACK` and `RELEASE`. Clockwise is faster.
5. Turn `OUTPUT` to set the level.
6. Set `BLEND` to mix the dry signal.

## The screen
The faceplate, from the Mixer page (`OS/Mixer/index.html?fx=comp`):

![Compressor & Limiter faceplate drawn by the Sampler](../%F0%9F%93%B8Shots/AUDIO.PROCESS.Compressor-faceplate.png)

- Knobs: `BLEND`, `INPUT`, `OUTPUT`, `ATTACK`, `RELEASE`.
- Ratio buttons: `4`, `8`, `12`, `20`, `ALL`.
- A needle meter with buttons `GR`, `+8`, `+4`, `OFF`.
- A list `Setting` recalls factory settings.

The notice page of this repository, which a browser shows if you open the folder:

![Notice page of AUDIO.PROCESS.Compressor](../%F0%9F%93%B8Shots/AUDIO.PROCESS.Compressor-pointer-page.png)

The notice page has a link to the Sampler and a `?` button. Press `F1` to read the inputs, outputs and controls.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| No reduction on the meter | `INPUT` is too low, or the meter is on `+8` or `+4` | Raise `INPUT` and click `GR` |
| The notice page has no colors | You opened the file from disk | Open it through the portal |
| The tile opens a notice and not the effect | The `route` key is missing or wrong | Set `route` to `#/compressor` in `display.json` |

## Limits
- This repository has no audio engine. It cannot process sound alone.
- The effect settings stay in the browser. Another browser does not see them.
