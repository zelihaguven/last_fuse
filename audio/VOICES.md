# Voice clips

Generated with Google Gemini text-to-speech (`generateContent`, prebuilt voices), one voice per character in both languages.

Models used (free-tier daily quotas forced a mix):

- `gemini-3.1-flash-tts-preview`: iclal, enes
- `gemini-2.5-flash-preview-tts`: narrator, zehra, ilgin, fatih
- `gemini-3.8-flash-lite-tts`: irem, plus `en/should` and `en/wh1`-`en/wh4`

| Character | Gemini voice | Style direction |
|---|---|---|
| narrator | Enceladus | Male technician who just woke up on the floor of a dark, unfamiliar house with a head injury. Groggy, quiet, uneasy inner monologue, muttered low to himself; unhurried but natural pace. |
| ilgin | Leda | Hurt, terrified young woman hiding in a dark house. Urgent, hushed whispering with shaky breath, close to tears. `should`: her ghost, a faint, slow, regretful whisper. |
| iclal | Kore | Tough, sarcastic, angry woman in her thirties. Low voice, bitter, sharp, dry contempt, brisk; pleased and gruff when she gets her ring back. `iclalRage`: loud, raw, furious shout. |
| zehra | Gacrux | Gentle, motherly older woman, frightened, soft trembling hushed voice; tender and loving when she talks to or about her teddy bear Ege. |
| irem | Zephyr | Quick, brave teenage girl whispering fast and eagerly, slightly out of breath. `elifRun`: short, loud, urgent, panicked shout. |
| enes | Iapetus | Young man overwhelmed with relief at finding his girlfriend alive, then immediately urgent and hurried; hushed, breathless, quick. |
| fatih | Algenib | The monster: very deep, cold, menacing male voice, deliberate and threatening. `wh*`: creepy, breathy, slightly drawn-out whispers. |

English prompts also carried the pronunciation note: Enes = "EH-ness", Eray = "eh-RYE", Ege = "EH-geh" (hard g, two syllables), Ilgın = "uhl-GUHN" (hard g).

Post-processing (ffmpeg): silence trimmed, mono 24 kHz 48 kbps mp3, `loudnorm=I=-17:TP=-1.5`, light room echo `aecho=0.8:0.5:40:0.18`.
fatih: `asetrate=24000*0.85,aresample=24000,atempo=1.1,aecho=0.8:0.8:70|140:0.4|0.25`.
ilgin `should`: `aecho=0.8:0.75:90|180|300:0.35|0.22|0.12`.
