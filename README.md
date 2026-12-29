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
- In-game menu (Esc): resume, restart chapter, main page, brightness, look speed, volume and mute
- Dying restarts the current chapter, not the whole game
- An antidote hidden in the first cellar: shoot Enes or heal him
- A finale that depends on your choices, with scenes that show what they left behind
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
| B | Put in a new battery |
| Mouse | Look |
| G | Fire |

**Phone:** Hold the phone sideways. Drag on the left half to walk (push past the ring to sprint), drag on the right half to look. When the name of a thing appears, tap the right side or press Use. The buttons are at the bottom right.

## Design documents

For anyone curious about how the game was designed:

- [PRD: product requirements](docs/PRD.md) — goals, platform, requirements table, risks, roadmap
- [GDD: game design document](docs/GDD.md) — monster and noise values, floor plans, story frame, the four-house campaign, touch controls

## Voice credits

All voices are AI-generated with Google Gemini text-to-speech, one voice per character in both languages. [`audio/VOICES.md`](audio/VOICES.md) lists the models, voices and style directions.

The opening narration loads from `audio/intro/`; character lines load from `audio/vo/`. If a clip fails to load, the game falls back to the browser's speech synthesis.

## Audio files

The recorded voices are in `audio/`. Every sound effect and ambience layer is synthesised live with Web Audio, so it has no file:

- `audio/vo/tr`, `audio/vo/en`: character lines (mp3), used by the game
- `audio/intro/tr`, `audio/intro/en`: the opening narration (mp3), used by the game

## Development

The whole game is one file, `index.html`, with no build step. three.js r180 is in `lib/` and the fonts load from Google Fonts. It needs a web server; opening the file directly does not work.

```bash
python3 -m http.server 8000
```

Design: Zeliha Ilgın Güven
