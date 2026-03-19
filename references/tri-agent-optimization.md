# Tri-Agent Optimization

This skill is optimized for Codex, Claude, and OpenClaw sharing one vault without stepping on each other.

## Shared Contract

All three agents should:

- treat `$AI_MEMORY_ROOT` as canonical memory
- start with a small read set
- orient through `notes/NOTE-INDEX.md` and maps before broad note scans
- keep durable knowledge in `self/` and `notes/`
- keep temporary execution state in `ops/`
- promote durable insights and prune operational noise

## Codex

Best at:

- implementation work
- repository maintenance
- updating durable notes while changing code

Recommended pattern:

- use the skill directly
- read startup context and note index first
- update backlog and session notes during active execution

## Claude

Best at:

- synthesis
- longform reasoning
- philosophical and structural guidance

Recommended pattern:

- use startup and session-end hooks
- preserve breadcrumbs in maps when navigation itself teaches something useful
- convert long reasoning into durable concept notes

## OpenClaw

Best at:

- shared workspace assistance
- consistent adherence to explicit instructions
- operating the same vault contract in other environments

Recommended pattern:

- point it at the same `AI_MEMORY_ROOT`
- keep folder semantics stable
- use the same startup order and note boundaries as the other agents

## Performance Pattern

Performance comes from layered retrieval, not from shrinking memory:

1. startup context
2. note index
3. maps
4. specific notes

That keeps all three agents fast while preserving a persistent memory graph.
