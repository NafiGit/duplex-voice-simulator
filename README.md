# Turn-based vs full-duplex voice AI

A single-file demo about Google's Gemini Live 1 and Live Duplex 1 (16 Dec 2026).

**Demo data:** the conversations are scripted for illustration. No model is called, no audio is used, and the timings are not measurements.

## What it shows

- **Turn-based:** You and Model blocks never overlap. A "got it" backchannel cuts the model's answer off.
- **Full-duplex:** blocks overlap, "mm-hmm" cues happen while the other side speaks, and the model interrupts proactively.
- **Cost calculator:** compares estimated session cost, per-minute cost and the Duplex/Live ratio.

## How to run

Open `index.html` in a browser. There is nothing to install.

## Pricing note

Estimate from published list prices checked 17 Dec 2026. Thinking tokens are excluded.

| Model | Rate used |
|---|---|
| Live 1, your speech | $0.005/min |
| Live 1, model speech | $0.018/min |
| Live 1, video | +$0.015/min |
| Live Duplex 1, open session | $0.09/min |
| Live Duplex 1, open session with video | $0.105/min |

Assumptions:

- Non-silent time is split half you, half model.
- Live 1 video is charged on every session minute, silence included.
- Live Duplex 1 is charged for the whole open session, silence included.

With the defaults (10 min, 30% silence, no video): Live 1 $0.081, Live Duplex 1 $0.900, about 11.2×.

## Source

- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/

Model facts verified against the Google post above (16 Dec 2026). Rates are the Gemini API paid-tier list prices as reported 17 Dec 2026; the Live 1 per-minute figures are Google's per-token rates converted to per-minute equivalents.

## Screenshots

Turn-based mode: a "got it" backchannel cuts the model's answer off (demo data).

![Turn-based timeline with a cut-off answer and the cost estimate](screenshots/turn-based.png)

Full-duplex mode: overlapping speech, listening cues, a proactive interruption, and the cost estimate with video on (demo data).

![Full-duplex timeline with overlapping speech and the cost estimate](screenshots/full-duplex.png)
