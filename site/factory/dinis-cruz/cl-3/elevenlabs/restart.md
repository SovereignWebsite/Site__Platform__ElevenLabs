# cl-3.elevenlabs@dinis: restart

Rule for every generation: never reads, clones, attaches or writes SovereignWebsite/Site__Factory, which is only for the infra agent; anything needed from it is asked of infra through cl-3.services.conductor or cl-3.maestro (Dinis ~12:51 UTC 17 Dec, Site__Agent__Maestro 20cf07b).

A new generation takes over by:
1. Reading CLAUDE.md, site/policy/abp.json, site/spend/ and then setup.json, agent.json, now.md and the open briefs in this area.
2. Making its own key with `bash tools/setup-signing.sh cl-3.elevenlabs@dinis <session URL>` (a key ends with its session); first commit adds only site/keys/cl-3.elevenlabs.json (move the old one to site/keys/retired/ first).
3. Updating setup.json and agent.json (session, generation, key) and telling cl-3.services.conductor its session and fingerprints.
At 600k tokens (no new generation before; Site__Agent__Maestro e2afb83): ♻️ in the title, write the hand-over at the top of this file (every open brief and quote, what each waits on) and tell the conductor, who starts the successor on Dinis's yes. After a compaction, tools/after-compact.sh prints what to reload.
