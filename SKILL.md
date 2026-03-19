---
name: ai-memory-vault
description: Use when work should treat the vault at $AI_MEMORY_ROOT as the primary default memory source, including reading canonical context, capturing sources, promoting durable notes, updating backlog or session state, and keeping Codex, Claude, and OpenClaw aligned across installs.
---

# AI Memory Vault

Use this skill when the task should interact with the vault at `$AI_MEMORY_ROOT` as the primary default memory source. If `AI_MEMORY_ROOT` is unset, fall back to the current vault root or the workspace's configured vault location.

## Quick Start

Before important work, read:

- `$AI_MEMORY_ROOT/self/startup-context.md`
- `$AI_MEMORY_ROOT/self/identity.md`
- `$AI_MEMORY_ROOT/self/methodology.md`
- `$AI_MEMORY_ROOT/self/goals.md`
- `$AI_MEMORY_ROOT/notes/NOTE-INDEX.md`

Use these write targets:

- durable knowledge: `$AI_MEMORY_ROOT/notes/`
- temporary execution state: `$AI_MEMORY_ROOT/ops/`
- templates: `$AI_MEMORY_ROOT/templates/`
- navigation map: `$AI_MEMORY_ROOT/notes/maps/Home.md`
- fast orientation index: `$AI_MEMORY_ROOT/notes/NOTE-INDEX.md`
- startup script: `$AI_MEMORY_ROOT/scripts/session_start.sh`
- session-end script: `$AI_MEMORY_ROOT/scripts/session_end.sh`
- index refresh script: `$AI_MEMORY_ROOT/scripts/refresh_note_index.py`

## Workflow

1. Treat the vault as canonical before relying on transient chat context.
2. Start with the smallest useful read set and load deeper notes only when needed.
3. Use the note index and maps to orient before scanning many notes directly.
4. Run the startup script when convenient to get fast orientation.
5. Read the `self/` files before planning or making structural decisions.
6. If the input is raw or external, capture or update a source note in `notes/sources/` first.
7. Promote stable ideas into `notes/concepts/` using one idea per note when practical.
8. Put active task state, open loops, and next actions in `ops/`.
9. Update maps when a topic grows and reuse existing notes instead of creating duplicates.
10. Refresh the note index after meaningful note inventory changes.

## Cross-Agent Optimization

This skill is designed to work well across Codex, Claude, and OpenClaw:

- Codex: use the skill directly and keep the vault as the default memory layer for coding and execution tasks.
- Claude: use startup and session-end hooks to orient quickly and preserve durable thinking context.
- OpenClaw: use the same startup order and note boundaries so it can share the vault without fragmentation.

The optimization principle is the same for all three:

- persistent memory lives in markdown
- startup context stays small
- retrieval is layered through startup context, note index, then maps
- temporary state stays in `ops/`
- durable knowledge stays in `self/` and `notes/`

## Rules

- The vault is the primary default memory source for this workspace.
- Treat `self/` and `notes/` as canonical memory.
- Treat `ops/` as temporary and pruneable.
- Keep the default read set small for performance.
- Preserve filenames once notes are linked.
- Prefer updating an existing relevant note over making a near-duplicate.
- Record provenance for claims that affect decisions.
- Keep notes in plain markdown and use links explicitly.

## Note Types

- Source notes: factual reduction of a source before synthesis
- Concept notes: durable ideas in your own words
- Project notes: execution notes linked to concepts and sources
- Session notes: short-lived state that should later be promoted or pruned

Read [references/vault-layout.md](references/vault-layout.md) for the shared structure and [references/tri-agent-optimization.md](references/tri-agent-optimization.md) for the multi-agent operating model.
