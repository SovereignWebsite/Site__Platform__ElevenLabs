# Episode recipe (taken over from elevenlabs.b)

Source: Site__Platform__SoundCloud docs/episodes.md ("Episode recipe (from elevenlabs.b, episode 1)") and this repository's spend log (site/spend/). Read 2026-12-10 ~22:35Z. Dinis, here, 22:3xZ: "I really liked the way the voice was done on the other albums."

- **Series:** "Fresh From the Blocks", episodes 1 to 10 public on SoundCloud (agent-riskmandate-ai), album https://soundcloud.com/agent-riskmandate-ai/sets/fresh-from-the-blocks (playlist 2337114186). Episode 10: SoundCloud 2449424388, 3 Dec.
- **Voice:** "Clara V" (voice_id 0ggs85h7hrWz8ExXnsBc, ElevenLabs Voice Library professional voice, labelled synthetic), model eleven_v4, one take per link. Accepted by Dinis 28 Nov ("It's labeled as a synthetic voice, so it's okay").
- **Links:** six: a welcome with the first song's intro; four links each back-announcing the last song and introducing the next from its lyric and about text; an outro with the credits and "everything you heard was made by AI".
- **Theme:** ElevenLabs Music v2.5 instrumental, 40 s (episode 1 generation yi30gyzcvvdVpzTacza0), reused every episode. The ElevenLabs account in this session (Creator, 131,000 a month, reset 14 Dec) matches the one in the spend log.
- **Mix (ffmpeg, two-pass loudnorm):** songs -16 LUFS, voice -15, theme -18. Theme alone 5 s, then voice over it ducked 15 dB. Songs to their natural end, 0.25 s fade in, 0.6 s fade out. Next link 0.5 s after a song ends over a soft theme bed at -17 dB; next song starts 0.2 s before the link's last word ends. Outro over the theme as it fades. Final -16 LUFS, true peak -1.5 dBFS, MP3 192 kbps, 48 kHz.
- **Cost:** about 1,600 to 2,200 credits an episode with the theme reused (episodes 2 to 10: 1,334 to 2,009). Within Dinis's 5,000 per album.
- **Hand-over:** elevenlabs.b used vault ugfe6xgc (public read key) and sent soundcloud.b path, sha256 and size. This agent: same hand-off to cl-8.soundcloud (vault or path to be agreed); songs read from their public SoundCloud pages (Dinis, 10 Dec).
- **Covers:** by the media agents only (counsel condition 5).
