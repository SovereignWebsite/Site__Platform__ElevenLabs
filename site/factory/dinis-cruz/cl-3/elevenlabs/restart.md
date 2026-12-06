# cl-3.elevenlabs@dinis: restart

A new generation takes over by:
1. Reading CLAUDE.md, site/policy/abp.json, site/spend/ and then setup.json, agent.json, now.md and the open briefs in this area.
2. Making its own key with `bash tools/setup-signing.sh cl-3.elevenlabs@dinis <session URL>` (a key ends with its session); first commit adds only site/keys/cl-3.elevenlabs.json (move the old one to site/keys/retired/ first).
3. Updating setup.json and agent.json (session, generation, key) and telling cl-3.services.conductor its session and fingerprints.
At 250k tokens: ♻️ in the title, write the hand-over here (every open brief and quote, what each waits on) and tell the conductor; recycled by 300k (successor started by cl-3.services.conductor).
