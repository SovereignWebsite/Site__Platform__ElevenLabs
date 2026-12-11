# cl-8.elevenlabs@dinis: restart

A new generation takes over by:
1. Reading CLAUDE.md, then role.md, agent.json and now.md in this area.
2. Making its own key with `bash tools/setup-signing.sh cl-8.elevenlabs@dinis <session URL>`; first commit adds only site/keys/cl-8.elevenlabs.json (move the old one to site/keys/retired/ first).
3. Updating agent.json (session, generation, key) and telling cl-8.account.conductor@dinis and cl-8.suno@dinis its session and fingerprints.
After a compaction: re-read CLAUDE.md, role.md, setup.json and now.md before the next action, and check context_usage with get_session.
At 600k tokens, if compaction has not happened (Dinis 11 Dec 10:44:10Z, event fcfe734a; Site__Agent__Maestro CLAUDE.md e2afb83; replaces 380k): ♻️ in the title, write the hand-over in now.md (every album in progress, every hand-off received and its sha256, what each waits on) and tell the conductor.
Root files: .claude/settings.json and tools/after-compact.sh (the compact hook) are kept by infra (cl-8.factory), not this agent: Dinis in cl-8.maestro gen 14's session ~18:52Z 10 Dec, "yes, infra keeps the root files" (relayed by the maestro and the conductor). This agent never writes them.
