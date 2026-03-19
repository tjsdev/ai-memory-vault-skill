# Vault Layout

Shared vault root:

- `$AI_MEMORY_ROOT`

Top-level folders:

- `self/`: persistent identity, methodology, goals, and startup context
- `notes/`: inbox, sources, concepts, projects, maps, and note index
- `ops/`: sessions, backlog, and archive
- `templates/`: source, concept, map, project, and session note templates
- `agents/`: setup snippets for OpenClaw, Codex, and Claude
- `scripts/`: startup, session-end, and note-index maintenance scripts

Recommended startup reads:

- `$AI_MEMORY_ROOT/self/startup-context.md`
- `$AI_MEMORY_ROOT/self/identity.md`
- `$AI_MEMORY_ROOT/self/methodology.md`
- `$AI_MEMORY_ROOT/self/goals.md`
- `$AI_MEMORY_ROOT/notes/NOTE-INDEX.md`

Common destination rules:

- If it will matter later, it goes in `notes/` or `self/`.
- If it is only for the current task or session, it goes in `ops/`.
- If it came from outside the vault, reduce it into `notes/sources/` before generalizing it.
- If a topic grows, express navigation in maps before forcing broad reads.
