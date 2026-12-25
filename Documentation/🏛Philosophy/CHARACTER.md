# Character — AUDIO.PROCESS.Compressor

## What it cares about
It cares that the effect exists once. The page here tells the truth about where the effect runs.

## Its voice
The page speaks plainly:

> A launcher pointer. This entry has no interface or engine of its own.
> — `index.html:31`

The engine that it points at (in AUDIO.Sampler) speaks like this. Each line is one line of a longer comment.

> Both time knobs are swept exponentially and BACKWARDS — 0 is the slow end
> — `AUDIO.Sampler/libControl/Effects/Compressor/oaCompressor.js:93`

> the transformer this is standing in for. Dead linear below 0.7 so ordinary
> — `AUDIO.Sampler/libControl/Effects/Compressor/oaCompressor.js:263`

> THE GUARD — PLAN-3315.01. This runs on the context's render thread, and
> — `AUDIO.Sampler/libControl/Effects/Compressor/oaCompressor.js:284`

Each engine file also says that its looks are a homage to classic hardware, with no affiliation or endorsement.

## Odd choices
- Both time knobs run backwards: `0` is the slow end and `1` is the fast end.
- The page says the window is `Compressor & Limiter`. The desktop display is named `Compressor & Limiter`.
- A notice page still describes its inputs and outputs, so `F1` answers even here.

## Scars
- Copies of the engine once sat in `src/`. They were removed, because a copy that nothing loads drifts and reads as live to a search.
- The desktop tile once opened this stub page, which loads no audio code. The tile then showed no application (PLAN-3315.01, `PODS/POD.THIN/OS/Launch Pad/app-database/build-app-database.js`).
