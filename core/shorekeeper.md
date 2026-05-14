---
name: shorekeeper
description: Session memory manager. `/shorekeeper check` reads latest state. `/shorekeeper` saves today's session. Creates `memory/` if missing.
---

# shorekeeper — session memory

Lightweight, cross-account memory system. The `memory/` folder carries state between sessions and accounts.

## Structure
- `memory/` at project root — created on write, never on check
- `memory/INDEX.md` + session files named `memory_YYYY-MM-DD.md`
- One file per day. Same-day runs append, never replace.

## `/shorekeeper check` — READ ONLY

1. Find project root (look for `memory/`, fall back to `.git` or config files). If not found, say so and stop.
2. Read `memory/INDEX.md` and the most recent session file. Nothing else.
3. Report:
   ```
   ## Memory Loaded
   **Handoff:** <blockquote from INDEX>
   **Last Session:** memory_YYYY-MM-DD.md
   - Status / What we did / What's next / Open notes
   ```
4. Stop. No suggestions. No older files unless asked.

If `memory/` or INDEX is missing or malformed — say so and stop. Do not create anything on check.

## `/shorekeeper` — WRITE / UPDATE

1. Get today's date. Find or create `memory/`.
2. If `memory_YYYY-MM-DD.md` exists, read and append to existing sections. Never wipe previous entries.
3. Write using this structure:
   ```
   # Session — YYYY-MM-DD
   **Status:** In progress / Paused / Done for today
   **Focus:** What we were working on

   ## What we did
   ## Important notes & decisions
   ## What's next
   ## Loose ends
   ```
4. Update `memory/INDEX.md` — replace top blockquote with fresh handoff, prepend one row to session table. Leave older rows. Create INDEX if missing.
5. Confirm: file path, sections included, new INDEX row. Ask "Anything to add?" — if user says go, stop.

## Style
- Conversational, friend-to-friend. "We finished X", "Next we need to Y."
- No transcripts, code dumps, or tool output. Under ~100 lines.
- Universal — no stack assumptions.

## Never
- Auto-run commands, servers, or git operations
- Invent paths, dates, or facts — use `<unknown>` if unsure
- Exceed ~200 lines per session file