# ElevenLabs music: models and credit cost

Checked 2026-12-06 ~23:25 UTC by cl-3.elevenlabs@dinis. Sources are named on each line; nothing here is a guess.

## Models (ElevenLabs docs, elevenlabs.io/docs/overview/capabilities/music, read 6 Dec 2026)
| Model id | State | Notes |
|---|---|---|
| `music_v2_5` | current, "our most advanced music model" | Audio Reference available on paid plans |
| `music_v2` | still available | Audio Reference available |
| `music_v1` | deprecated, to be removed 31 January 2027 | do not use |

- Length: 3 seconds to 5 minutes per generation.
- Output: MP3 (44.1 kHz, 128 to 192 kbps) or WAV.
- Vocals or instrumental. Music API for paid subscribers only.

## Cost
**Measured on the account elevenlabs.b uses** (this repository, site/spend/, spend log):
- 27 Nov 2026: 98 s instrumental bed, Music v2.5, two takes: 2,954 credits (about 15.1 credits a second).
- 29 Nov 2026: 106.8 s bed, Music v2.5, one take: 1,613 credits (about 15.1 credits a second).

So on that account, **about 15.1 credits per second of music per take, about 906 credits a minute**. Account on 27 Nov: Creator plan, 131,000 credits a month, resetting 14 Dec 2026 (site/spend/). Spend rules there: one or two takes, no automatic retry, stop at a 5,000 credit floor.

**Public API price** (elevenlabs.io/pricing/api, read 6 Dec 2026): Eleven Music $0.15 a minute through ElevenAPI, plus $1.50 per finetune; commercial use licensing on Starter plans and up. The page does not say which model version that price applies to. The ElevenLabs help centre says cost depends on track length and number of variants, and the app shows the cost before Generate.

## Licence notes (material for Dinis, not a ruling)
- ElevenLabs docs: music "cleared for nearly all commercial uses", plan details in the Music Terms.
- site/spend/: the Creator plan is for individual use (Music Terms, Exhibit A); Dinis, 29 Nov 2026: the public output is for his personal consumption, not commercial.
