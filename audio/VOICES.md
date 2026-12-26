# Voice clips

Generated with Google Gemini text-to-speech (`generateContent`, prebuilt voices), one voice per character in both languages.

Models used (free-tier daily quotas forced a mix):

- `gemini-3.1-flash-tts-preview`: iclal, enes
- `gemini-2.5-flash-preview-tts`: narrator, zehra, fatih (incl. `tr/deal*`, `tr/fatihPain`)
- `gemini-3.8-flash-tts`: ilgin, `iremNo`, `iremAbla`, `say_irem`, `iclalYes`, `say_zehra`, `deal1`, `deadF`, plus `zehraAsk`, `en/fatihPain` and `en/deal*`
- `gemini-3.8-flash-lite-tts`: irem, plus `en/wh1`-`en/wh4`
- story narration and `trWh*`: `gemini-3.8-flash-tts` for `memo_*` (both languages) and the English `sacKeep_*`/`sacClose`/`trIntro`/`trLock`; `gemini-2.5-flash-preview-tts` for the Turkish ones and for `trWh*`

| Character | Gemini voice | Style direction |
|---|---|---|
| narrator | Enceladus | Male technician who just woke up on the floor of a dark, unfamiliar house with a head injury. Groggy, quiet, uneasy inner monologue, muttered low to himself; unhurried but natural pace. |
| narrator (story clips) | Enceladus | `memo_*`, `sacKeep_*`, `sacClose`, `trIntro`, `trLock`: third-person narration, quiet, slow, haunted storytelling, like reading a faded memory aloud. `memo_*` are four sentences recorded separately and joined with 1.2 s of silence between them. |
| ilgin | Leda | Hurt, scared young woman hiding in a dark house, searching for her lover Enes. `ilginAsk`/`ilginGo`: hushed, scared but hopeful. `ilginZombie`: horrified gasp, then a desperate cry. `ilginGrief`: breaking down, sobbing whisper. `ilginAfter`: numb, quiet. `ilginCome`: resolved but shaky. `ilginStay`: quiet, final, tender. |
| iclal | Kore | Tough, sarcastic, angry woman in her thirties. Low voice, bitter, sharp, dry contempt, brisk; pleased and gruff when she gets her ring back. `iclalRage`: loud, raw, furious shout. |
| zehra | Gacrux | Gentle, motherly older woman, frightened, soft trembling hushed voice; tender and loving when she talks to or about her teddy bear Ege. |
| irem | Zephyr | Quick, brave teenage girl whispering fast and eagerly, slightly out of breath. `elifRun`: short, loud, urgent, panicked shout. |
| fatih | Algenib | The monster: very deep, cold, menacing male voice, deliberate and threatening. `wh*`: creepy, breathy, slightly drawn-out whispers. `fatihPain`: a clear, pained, raspy cry. `deal*`: slow, low, menacing, clearly articulated. `trWh*`: creepy, breathy, drawn-out whispers. |

English prompts also carried the pronunciation note: Enes = "EH-ness", Eray = "eh-RYE", Ege = "EH-geh" (hard g, two syllables), Ilgın = "uhl-GUHN" (hard g), İclal = "eech-LAHL".

Post-processing (ffmpeg): silence trimmed, mono 24 kHz 48 kbps mp3, `loudnorm=I=-17:TP=-1.5`, light room echo `aecho=0.8:0.5:40:0.18`.
fatih: `asetrate=24000*0.85,aresample=24000,atempo=1.1,aecho=0.8:0.8:70|140:0.4|0.25`.
