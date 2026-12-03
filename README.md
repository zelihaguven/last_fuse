# Last Fuse

A first-person horror survival game that runs in the browser. A **dumpzgo** game.

**Play:** https://lastfuse.dumpzgo.com

Four houses on one power line. Someone is locked inside each, and Fatih walks all of them. He does not come at random: he follows sound. Fit the fuse, find the code, get out before it blows.

## Features

- Four houses and four people to rescue (Ilgın, İclal, Zehra, İrem Eda), each with their own ability
- A monster that reacts to noise; hide, run or stun it
- A timed fuse task; failing it makes Fatih stronger
- Good, middle and worst endings
- Watch mode and gallery: see the key moments without playing
- Turkish and English
- Keyboard and mouse, or touch controls
- Voiced opening narration in both languages
- Every other sound is generated in the browser

## Controls

| Key | Action |
|---|---|
| W A S D | Move |
| Shift | Sprint (noisy) |
| C | Crouch |
| E | Interact |
| F | Flashlight |
| Q | Distract |
| H | Use first aid |
| J / Tab | Journal |
| Mouse | Look; left click or Space to fire |

**Phone:** Hold the phone sideways. Drag on the left half to walk (push past the ring to sprint), drag on the right half to look. The buttons are at the bottom right.

## Design documents

For anyone curious about how the game was designed:

- [PRD: product requirements](docs/PRD.md) — goals, platform, requirements table, risks, roadmap
- [GDD: game design document](docs/GDD.md) — monster and noise values, floor plans, story frame, the four-house campaign, touch controls

## Voice credits

The opening narration was generated with [Piper](https://github.com/OHF-Voice/piper1-gpl), a free text-to-speech engine, and is embedded in `index.html`.

- Turkish: `tr_TR-dfki-medium`, trained on the [DFKI OT dataset](https://github.com/marytts/dfki-ot-data/) (CC BY-NC-SA 4.0, non-commercial)
- English: `en_US-kristin-medium`, trained on public-domain LibriVox recordings

Character lines (`audio/vo/`) were generated with [Chatterbox Multilingual](https://github.com/resemble-ai/chatterbox) (MIT). Each character has its own voice, steered by a short synthetic reference clip made with a Piper English voice: Ilgın `kristin`, İclal `ljspeech`, Zehra `amy`, İrem Eda `hfc_female`, Enes and Fatih `ryan`. Chatterbox output carries an inaudible watermark that marks it as AI-generated. If a clip fails to load, the game falls back to the browser's speech synthesis.

## Audio files

Everything you hear is in `audio/`:

- `audio/vo/tr`, `audio/vo/en`: character lines (mp3), used by the game
- `audio/intro/tr`, `audio/intro/en`: the opening narration (mp3); the game uses the copies embedded in `index.html`
- `audio/sfx`: every sound effect and ambience layer rendered to WAV. In the game these are synthesised live with Web Audio, so the files are a reference export

## Development

The whole game is one file, `index.html`, with no build step. three.js r128 loads from cdnjs and the fonts from Google Fonts.

```bash
python3 -m http.server 8000
```

Design: Zeliha Ilgın Güven
