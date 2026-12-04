# Last Fuse

A first-person horror survival game that runs in the browser. A **dumpzgo** game.

**Play:** https://lastfuse.dumpzgo.com

Four houses on one power line. Someone is locked inside each, and Fatih walks all of them. He does not come at random: he follows sound. Fit the fuse, find the code, get out before it blows.

## Features

- Four houses and four people to rescue (Ilgın, İclal, Zehra, İrem Eda), each with their own ability
- A monster that reacts to noise; hide, run or stun it
- A timed fuse task; failing it makes Fatih stronger
- Endings that change with who you saved, who you left and what you chose
- Item locations are shuffled on every run
- A three-storey house with rotten floorboards you can fall through
- In-game menu (Esc): resume, restart chapter, main page, volume and mute
- Dying restarts the current chapter, not the whole game
- An antidote hidden in the first cellar: shoot Enes or heal him
- A finale: Fatih's offer (sacrifice someone or play his game), a hard fifth house with a code you must memorise, and scenes that show what your choices left behind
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
| M | Map (3 times per house) |
| Mouse | Look; left click or Space to fire |

**Phone:** Hold the phone sideways. Drag on the left half to walk (push past the ring to sprint), drag on the right half to look. The buttons are at the bottom right.

## Design documents

For anyone curious about how the game was designed:

- [PRD: product requirements](docs/PRD.md) — goals, platform, requirements table, risks, roadmap
- [GDD: game design document](docs/GDD.md) — monster and noise values, floor plans, story frame, the four-house campaign, touch controls

## Voice credits

All voices were generated with [Chatterbox Multilingual](https://github.com/resemble-ai/chatterbox) (MIT), a free text-to-speech model. Each voice is steered by a short synthetic reference clip made with a [Piper](https://github.com/OHF-Voice/piper1-gpl) English voice: the narrator, Enes and Fatih `ryan`, Ilgın `kristin`, İclal `ljspeech`, Zehra `amy`, İrem Eda `hfc_female`. Chatterbox output carries an inaudible watermark that marks it as AI-generated.

The opening narration is embedded in `index.html`; character lines load from `audio/vo/`. If a clip fails to load, the game falls back to the browser's speech synthesis.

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
