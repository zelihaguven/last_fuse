# Last Fuse: Game design document (GDD v1.1)


## 6. Platform change and what was adopted

The platform moves from Unity on PC to a three.js build in the desktop browser. The camera stays first-person. GDD section 9 (Unity project structure, ScriptableObjects, NavMesh) no longer applies; the web equivalents are below.

| GDD v1.0 | Web build |
| --- | --- |
| Unity scenes and prefabs | One HTML file; the house is a 17 by 14 grid defined as text rows |
| NavMesh | Breadth-first pathfinding on the grid, recomputed every 0.35 s |
| ScriptableObject tunables | Constants at the top of each system; to be moved into one config object in v0.3 |
| Audio mixer buses | Web Audio graph: drone, wind, monster growl, one-shot effects |
| Input System | Keyboard and mouse with pointer lock, plus a drag and arrow-key fallback. On touch devices, a virtual joystick, drag look and on-screen buttons |

Adopted from v1.0 in this build: movement speeds, 6 s sprint, 4-minute flashlight battery, 90 s timed exit task, MonsterStrength 0 to 3 with +8, +16 and +25 percent chase speed, stun-not-kill firearm at 2.5 s (1 s at strength 3), first catch as a lesson at 25 damage, later catches at 40, first-aid restoring 40, a light limp under 30 health, checkpoint on first death, worst ending on a second death or a death at strength 2 or higher, one secret passage, a journal, a content warning line, and the rule that the monster never spawns in the player's line of sight.

Built ahead of the v1.0 MVP scope: one rescue target with an ability and the three ending tiers, so the portfolio slice shows the full concept in one house.

## 7. As-built values versus v1.0

Only rows that differ from v1.0, or that v1.0 left open, are listed.

| System | GDD v1.0 proposed | As built in v0.2 | Reason |
| --- | --- | --- | --- |
| Noise | Per-event radius overlapping the monster's hearing | One meter that decays 7 per second; the monster arrives when it passes a threshold of 100, which drops by 12 per visit to a floor of 50 | The monster is off-stage between visits, so there is no position to overlap |
| Noise amounts | Radii in metres | Walk step 3, sprint step 17, door 20 (8 crouched), pickup of key or fuse 35, fuse box 45, gunshot 120 | About 4 s of sprinting calls it; walking alone never does |
| Monster states | Six, including Patrol | Inactive, Investigate, Chase, Search, Stun, Retreat | Patrol deferred to v0.3 |
| Monster sight | 18 m, 70 degree cone | 12 m with the flashlight on, 7 m off, 4 m crouched in the dark, plus 2 m per strength level; no cone | Rooms are 9 m wide; the flashlight is the main tell |
| Post-escape cooldown | 75, 60, 45, 30 s by strength | 40, 32, 24, 16 s | A full run is 8 to 15 minutes, not 20 to 30 |
| Hiding inspection | 50 or 15 percent chance | Deterministic: seen entering within 1.2 s means it pulls you out; otherwise safe | Simpler to read for a first-time player |
| Search time | 12 to 20 s | 8 to 10 s | Scaled with the cooldown |
| Firearm | 4 to 6 rounds, hit forces Search or Retreat | 3 rounds; stun chance is 100 percent minus 25 per earlier hit and 15 per strength level, floor 30 percent | Makes "not always effective" visible within three shots |
| First-aid | 3 s stationary use | Instant | Not built yet |
| Door opening | Hold to open slowly | Crouching while opening is the quiet option | One fewer input |
| HUD | No health bar, no objective tracker | Health, breath, battery and noise bars, plus an objective line | Kept for the portfolio slice so a short session is readable; a minimal mode is planned |
| Timer after first failure | Not specified | 60 s on each retry | Assumption |
| Companion distract uses | 2 | 1 | Single short house |

## 8. House 1 as built

House 1 is a single storey of ten spaces plus a secret cellar on a 17 by 14 grid of 3 m cells. The designer decided on 3 December 2026 that House 1 does not need two floors: it stays single-storey with one secret cellar. The layout below is the floor plan.

| Space | Position | Contents |
| --- | --- | --- |
| Start room | North-west | Player wakes here; note 1 (first two code digits) |
| Second room | North, west of centre | Pistol, wardrobe |
| Third room | North, east of centre | Scare trigger: doors slam, whisper, lights flicker |
| Fourth room | North-east | Note 2 (last two code digits), first-aid kit, wardrobe |
| Main corridor | Centre, east to west | Three lamps; first shadow entity |
| Lover's room | South-west | Key, spare battery, wardrobe, floor hatch to the cellar |
| Fuse room | South, centre | Fuse, note 3, secret sliding wall on its east side |
| Survivor's room | South-east, key-locked | Ilgın, first-aid kit |
| South corridor | South edge | Fuse box at the east end, exit door in the south wall |
| Side passages | West and centre | Link the two corridors |

Puzzle chain as built:

1. Read note 1 and note 2 to assemble the four-digit exit code. The code is random each run.
2. Take the fuse from the fuse room. Taking it makes noise.
3. Optional: read note 3, take the key, unlock the survivor's room, talk to Ilgın.
4. Fit the fuse in the box. The 90 s timer starts and the corridor lamps come on.
5. Reach the exit door and enter the code before the fuse blows. On failure MonsterStrength rises by 1, the monster is called, and the breaker can be reset for 60 s.

The secret wall is a shortcut between the fuse room and the centre passage. In v1.0 the secret passage gates progress; here it is optional, because it is a shortcut. The second secret is a cellar under the lover's room, reached by a floor hatch that note 3 mentions and left by a ladder. It holds four cans of food, each worth 10 health and 50 points. Fatih never enters it and cannot be called while the player is inside. Visiting it is optional. The end screen shows a score: 500 for escaping, 300 more for leaving with Ilgın, 50 per can, 20 per note, minus 100 each time the fuse blows.

**Prototype narrative, direction approved.** GDD v1.0 says not to invent names or lore. The prototype needed text to be playable, so it contains: the former working title Karanlık Ev / Dark House (now Last Fuse), a survivor named Ilgın, a lover who wrote the notes and locked her in, three notes, and three ending texts that mention three more houses with the same flickering light. The designer then renamed the survivor Ilgın and the monster Fatih, and changed the father to a lover. On 3 December 2026 the designer approved this direction and asked for a story frame, which is section 10.

## 9. Audio, localization, visual direction, open decisions

**Audio.** Every sound is generated in the browser; no audio files ship. A constant bed (low drone, band-passed wind) plays under random house events every 4 to 10 s: wood creaks, water drips, pipe knocks, wind gusts, footsteps overhead, a distant clock. The monster has a growl that rises with proximity and a heartbeat that speeds up as it closes. v1.0 asks for no constant music, and none is used; one stinger plays when the monster first sees the player.

**Voice.** Whispers and Ilgın's two lines are spoken by the browser's built-in speech synthesis in the selected language, layered over a noise whisper. If the device has no voice for that language the line is skipped and only the noise plays. This is a stopgap: it was not possible to download a speech model in the build environment. For release, pre-render the lines with an open-source model and ship them as files.

**Localization.** Turkish and English live in one string table keyed by ID: 2 languages, about 110 keys each. Notes take the random code digits as parameters. Adding a language means adding one table.

**Visual direction, changed from v0.1.** Display type is a blackletter face (Grenze Gotisch) in blood red with drips under the title; notes and in-world messages use an old-style serif (Cormorant Garamond) on parchment. This replaces the typewriter face, which sat too close to the designer's other project. v1.0 warns against a constant red grade, so red is limited to titles, health and danger states; the world itself stays desaturated with warm lamps.

**Gallery.** A title-screen gallery shows Fatih, the four survivors side by side, the six pickups, the corridor, the street with its four houses, and a labelled map. A house picker switches the scenes, the corridor and the map between Houses 1 to 4. The map exists only there; play remains mapless as v1.0 requires

## 10. Story frame, proposed for review

The designer asked for a story frame on 3 December 2026. Everything below is new and replaces the [TBD] items in v1.0 section 4 once approved.

**Premise.** Sessiz Sokak (Quiet Street) is a dead-end street of four old houses on one power line, with cellars that were once joined. Something lives in the shared walls. The residents call it Fatih. It sleeps in silence and darkness and wakes to sound and electric current.

**The player.** A utility technician sent to restore power to the street after a long outage. The last thing they remember is closing the main breaker. They wake on the floor of House 1. They do not know yet that the outage was deliberate.

**The residents.** Each household cut its own power and locked one person in a quiet room, away from Fatih, when it woke. The notes in each house are written by whoever did the locking.

| House | Survivor | Ability (GDD role) | Who locked them in |
| --- | --- | --- | --- |
| 1 | Ilgın, a student | Distracts the monster once (tutorial rescue) | Her lover |
| 2 | İclal, a locksmith's apprentice | Opens barred doors (C1) | Her master, Eray |
| 3 | Zehra, a young primary school teacher | Supplies first-aid kits (C3) | Herself |
| 4 | İrem Eda, a child who has learned his habits | Distracts the monster, two uses (C2) | Her older sister, Nazen |

**What each ending reveals.**

- Good, all four out: the survivors' accounts fit together. The street cut its power on purpose, and the player's repair woke Fatih. The group pulls the main breaker for good.
- Middle, someone left behind: the player gets out without the full account. The breaker stays closed and the lights on the street keep flickering.
- Worst: the player becomes one more light in a window.

**Rules for the writing.** Fatih has no backstory for now, by the designer's decision of 3 December 2026: notes never say what he is or where he came from. No cult and no curse; the cause is practical and human. The player's own role is held back until the good ending.

Not yet in the build: the street name. The player's role appears only in the good ending text, as planned. Houses 2 to 4 are built; section 11 describes them.

## 11. Campaign: Houses 2 to 4 as built (v0.5)

The four houses are played in a fixed order. Entering the correct exit code ends a house and shows a short street screen that names the next survivor; the next house then loads with a new floor plan, a new random code and two new notes. Health, first-aid kits, ammunition, distractions and MonsterStrength carry over. The flashlight battery is refilled at each door.

| House | Survivor | Layout idea | What the rescue gives |
| --- | --- | --- | --- |
| 1 | Ilgın | Ten rooms, secret wall, optional cellar | 1 first-aid kit, 1 distraction |
| 2 | İclal | Eray's workshop. A bolted storeroom holds a pistol, a first-aid kit and food | Opens the bolted door while she follows. In later houses, key doors open without a key |
| 3 | Zehra | Three storeys joined by stairs, with rotten floorboards (section 13). She locked herself in a room on the first floor | 2 first-aid kits once Ege is found, 1 more at the start of each later house |
| 4 | İrem Eda | Two corridors, a sliding wall, a cellar where the fuse sits on her sister's table (section 13), a 75 s fuse instead of 90 s | 2 distractions |

Rules that changed with the campaign:

- Distractions are a shared pool (Q) and no longer need the survivor to be standing next to the player.
- A rescue counts only if the survivor is following and within about three cells when the code is entered.
- Finishing a house without blowing its fuse lowers MonsterStrength by 1. Blowing it still raises it by 1.
- The pistol comes with 3 rounds in House 1 and 2 rounds where it appears later.
- Good ending: all four rescued. Middle ending: the player leaves House 4 with fewer than four. Worst ending: unchanged.
- Score: 500 per house cleared, 300 per rescue, 50 per can of food, 20 per note, minus 100 each time a fuse blows.

Checked on 3 December 2026 in a headless browser: every key, fuse, note, survivor and exit is reachable in all four maps, the house-to-house transition works, and Houses 2 to 4 were completed through the real interactions (key, bolted door, sliding wall, fuse box, keypad). Not checked: difficulty and pacing with a person playing, and sound.

## 12. Mobile and touch (v0.7)

The same build runs on phones and tablets. Touch mode switches on when the device's main pointer is a finger, or at the first touch.

| Input | Touch control |
| --- | --- |
| Move | Touch and drag on the left 45 percent of the screen. A joystick appears under the finger |
| Sprint | Push the joystick past its ring; the ring turns red. Sprinting is as noisy as on desktop |
| Look | Drag anywhere on the rest of the screen |
| Interact | Large Use button, bottom right. It lights up when something is in reach |
| Crouch, flashlight | Two buttons above Use |
| Fire, first aid, distract | Buttons that appear only while the player has a pistol, a kit or a distraction |
| Journal, pause | Two small buttons, top right |

Orientation. The game is played in landscape. Pressing Wake up asks for fullscreen and a landscape lock where the browser allows it. In portrait the game pauses and shows a "turn your phone sideways" screen.

Layout changes in touch mode: the inventory moves to the top so the buttons have the bottom right corner, the title screen shows touch instructions in place of the key list, and on short screens the title and gallery text shrink to fit.

Not changed: speeds, noise values, the monster and the fuse timer are identical on touch and desktop.

Checked on 3 December 2026 in an emulated phone (844 by 390): walking, sprinting, looking, every button, pause and the portrait screen. Not checked: a real phone. Safari on iPhone does not allow fullscreen or an orientation lock, so the player turns the phone by hand there. Frame rate on older phones has not been measured, and touch difficulty has not been playtested.

## 13. Changes built on 3 and 4 December 2026 (v0.9)

This section records what the build does now. Where it disagrees with sections 10 to 12, this section is current.

**All houses**

- Loose items (key, fuse, pistol, first-aid kits, batteries, food) are shuffled to different corners on every run. Notes stay where they are. The fuse is always placed far from the fuse box.
- Rooms are furnished: sofas, beds, televisions, tables, shelves, dressers, rugs and pictures. Furniture blocks movement for the player and for Fatih, and is never placed where it would cut off a door, an item or a person.
- The in-game map (M) opens three times per house.
- Spare batteries go to the pocket and are fitted with B.
- Fatih also goes looking for the player without any noise, walks past ahead of the player, and sometimes stands behind them. Tension music, drum hits and the heartbeat rise as he gets closer. From time to time every lamp turns red.
- The player cannot walk through Fatih or through the turned.
- A menu (Esc, or the Menu button on touch) offers resume, restart chapter, main page, volume and mute.
- Dying shows "Retry this chapter", which restarts the current house with what the player had on entering it.

**House 1, Ilgın and Enes**

- Ilgın joins without a question and gives the pistol. A little later Enes appears, turned.
- The choice is "Shoot Enes" or "Heal him". Shooting takes two hits and Ilgın leaves with the player.
- An antidote sits in the cellar. Taking it needs two presses: the first shows "Are you sure you want to take me?".
- Healing with the antidote: Enes recovers and runs at Fatih. Fatih stays away for one minute, with a countdown, and no scare of any kind happens in that minute. Ilgın and Enes leave together (+300 points).
- Healing without the antidote: a warning appears, Enes bites Ilgın, and both chase the player. Ilgın is not rescued.

**House 2, İclal**

- Unchanged in structure. Her attack on Fatih now turns the camera toward him, lasts eight seconds and is heard as repeated blows.

**House 3, Zehra**

- Zehra is a young primary school teacher. Ege, the bear, is her class mascot.
- The house has three storeys joined by stairs (E to climb). A "Floor n / 3" line shows under the objective.
- Rotten boards drop the player one floor. The fall hurts, then Fatih appears in the player's face and gives chase from right behind.
- Order is fixed: find Zehra first, then search for Ege with her. Ege is in the attic and cannot be seen before she asks.
- Zehra leaves with the player even without Ege, but the ending changes (see below).

**House 4, İrem Eda**

- The fuse cannot be found before İrem Eda. When she is found she screams (a real sound), Fatih says he is in pain, a message says his health has dropped (his strength falls one step), and then "Now the fuse can be found" appears.
- The fuse is on a table in the cellar, guarded by the ghost of her sister. The ghost pushes the player back and takes three hits. İrem Eda shouts "Do not shoot" and steps into the line of fire; the player has to get around her.
- Four keepsakes of her sister are hidden in the house, 150 points each.

**Finale**

- On leaving House 4 Fatih appears and offers a choice: sacrifice someone, or play his game.
- Sacrifice: the player picks one of the rescued among Zehra, İclal and İrem Eda. Each has her own short scene. The game then ends (−500 points).
- Play: a fifth, three-storey house. Fatih is at full strength and returns within seconds. The exit code is written nowhere: four objects on three floors each show one digit, and the player has to remember them.
- Escaping the fifth house ends on a blood-red "THE END..." (+1000 points).
- If no one can be sacrificed, the game is forced.

**Endings**

- The ending text is assembled from one line per person, chosen by what happened to them, plus a closing line.
- Two consequences are shown as short scenes before the ending text: Fatih tearing Ege apart (Zehra left without him, −150), and Ilgın and Enes rising as the turned (Ilgın was lost, −150).

**Voices**

- The opening narration and all character lines are generated with Gemini text-to-speech in Turkish and English; `audio/VOICES.md` lists the model and voice for each. Lines without a clip fall back to the browser's speech synthesis.

Checked in a headless browser on 3 and 4 December 2026: each flow above was driven through its real interactions with no script errors, and every house was rebuilt 15 times with shuffled items and furniture with nothing left unreachable. Not checked: a full run from start to finish by a person, difficulty and pacing, how the sounds and voices actually sound, a real phone, and the live site.
