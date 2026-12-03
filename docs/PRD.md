# Last Fuse: Product requirements (PRD)

> Bu belge oyunla birlikte güncellenen tasarım dokümanının dışa aktarımıdır (3 Aralık 2026). Belge İngilizce yazılmıştır.
> Oyun tasarım dokümanı için: [GDD.md](GDD.md)

## 1. Summary

Last Fuse (final title, the same in Turkish and English; decided 3 December 2026) is a first-person horror survival game that runs in a desktop or phone browser from a single link. The player wakes in a dark house, attracts a monster through noise, hides or flees, solves one puzzle chain per house, and works through four houses on one street, leaving each alone or with a rescued survivor.

The product is built for the web with three.js instead of Unity. A link opens the game in seconds, which suits a portfolio piece: a reviewer plays without a download. The current build is one HTML file with no build step, procedural audio and no external assets.

Goals:

- Prove the House 1 loop from GDD v1.0: explore without a map, feel tension before the monster shows, attract it by noise, hide or flee, pass or fail one timed task, escape or die.
- Ship in Turkish and English from the same build.
- Stay a faithful reading of Zeliha Ilgın Güven's concept. Story content the designer has not supplied stays marked as placeholder.

## 2. Audience, platform and release

| Item | Decision |
| --- | --- |
| Players | Ages 16 and up, comfortable with tension, jump scares and occasional violence (GDD v1.0) |
| Portfolio audience | Recruiters and peers who give a link two to five minutes |
| Platform | Desktop browser with WebGL, keyboard and mouse. Phones and tablets in landscape with touch controls (v0.7) |
| Session length | 8 to 15 minutes for the current House 1 slice (GDD target for a dressed MVP: 20 to 30) |
| Languages | Turkish and English, switchable on the title screen, choice remembered per browser |
| Release target | Published under the dumpzgo label with the game's title, and linked from the portfolio (decided 3 December 2026) |
| Hosting | GitHub Pages from the repository zelihaguven/last_fuse, served at lastfuse.dumpzgo.com. The game is one HTML file plus the three.js CDN script |

## 3. Functional requirements

Status is for web build v0.2 (3 December 2026). "Built" means it runs in the published build; "Partial" means a simpler form than GDD v1.0 describes.

| ID | Requirement | Status | Note |
| --- | --- | --- | --- |
| R1 | First-person movement: walk, sprint with stamina, crouch | Built | 3.2, 5.4 and 1.4 m/s as in GDD 5.1. No jump |
| R2 | Noise drives the monster; nothing spawns at random | Built | One global noise meter with a source position, not per-event radii |
| R3 | Monster states: Inactive, Investigate, Chase, Search, Retreat | Partial | Patrol state is not built; the monster leaves the house between visits |
| R4 | Hiding in wardrobes, with a penalty when seen entering | Built | Seen entering means it pulls you out. No random inspection yet |
| R5 | Notes, journal, keys, locked doors, one secret passage | Built | Three notes, key door, a sliding wall and a hidden cellar, both hinted in note 3 |
| R6 | One timed exit task that strengthens the monster on failure | Built | 90 s fuse timer, MonsterStrength 0 to 3 |
| R7 | Health, first-aid kits, one scarce firearm that stuns | Built | 2 kits placed plus 1 from the survivor; 3 rounds; stun weakens per hit |
| R8 | Flashlight with a battery | Built | 4 minutes of light, one spare battery |
| R9 | Scares tied to player movement | Partial | Self-closing doors, whispers, one shadow entity, light flicker. No tension meter |
| R10 | One rescue with an ability | Built | Distract once, grants a kit. Goes beyond the GDD MVP on purpose |
| R11 | Three endings | Built | Good, middle, worst, for House 1 only |
| R12 | Checkpoint on first death | Built | Respawn in the start room at 40 health; second death is the worst ending |
| R13 | Turkish and English | Built | All UI, notes, endings, gallery |
| R14 | Five watchable scenes (encounter, chase, hiding, the survivor, exit) and a gallery of Fatih, the four survivors, items, corridor, exterior, map, with a picker for Houses 1 to 4 | Built | Reached from the title screen |
| R15 | Pause menu with sensitivity, brightness, volume | Not built | Pause only |
| R16 | Touch controls | Built | Added in v0.7; see GDD section 12. Checked in an emulated phone only |

## 4. Non-goals, gaps and risks

Non-goals for this build: companion Wait/Follow, melee, multiplayer, final art, recorded voice acting.

| Risk or gap | Effect | Proposed handling |
| --- | --- | --- |
| Models are built from primitives in code | Reads as a prototype in screenshots | Replace Fatih and Ilgın with authored glTF models before a public release |
| Voices use the browser's built-in speech synthesis | Quality and availability differ per device; no Turkish voice means silent whispers | Pre-render lines with an open-source TTS model (for example Piper or Kokoro) and ship audio files |
| Pointer lock can be refused inside embedded viewers | Mouse look falls back to drag or arrow keys | Host on its own page for release |
| Balance is untested with real players | Chase speed, noise threshold and the 90 s timer are first guesses | Five-person playtest, then one tuning pass |
| Story text was written for the prototype | Direction approved on 3 December 2026; the frame in GDD section 10 awaits review | See GDD section 8 |

## 5. Milestones and success measures

1. **v0.2, done.** House 1 slice with gallery, two languages, gothic type, ambient audio.
2. **v0.3, feel.** Playtest with five people, tune values, add Patrol state, pause options, hiding-spot inspection.
3. **v0.4, look and sound.** Authored models, pre-rendered voice lines, a second pass on lighting.
4. **Public link, done on 3 December 2026: the game is in a repository and live at lastfuse.dumpzgo.com. Still open:** a content warning screen and credits.
5. **Campaign, first pass done on 3 December 2026 (build v0.5). Houses 2 to 4 are playable with their own floor plans, notes and survivors, and the good and middle endings now depend on all four rescues. The layouts are first-pass and have not been playtested by a person. Still open for v1.0: tuning per house, and the full ending table from GDD v1.0**.

Success test, taken from GDD v1.0: a new player wakes, explores without a map, becomes tense before the monster is seen, attracts it by noise, hides or flees, feels a real cooldown, passes or fails the timed task, and escapes or dies. For the portfolio the added test is that a reviewer reaches the first monster encounter within three minutes of opening the link.
