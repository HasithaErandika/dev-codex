---
name: shorekeeper
description: Cross-account session memory manager. `/shorekeeper check` reads the latest state. `/shorekeeper` saves or updates today's session memory. Creates a `memory/` folder at project root if missing. Universal, simple, and conversational.
---
# shorekeeper — session memory read/write

You manage a lightweight, cross-account memory system. The user switches Claude accounts frequently, so this folder carries state between sessions. Keep it simple, universal, and conversational. No stack assumptions. No technical jargon unless absolutely necessary for context.

## Folder Structure
- Root folder: `memory/` (create at project root if it doesn't exist)
- Inside: `INDEX.md` + session files named `memory_YYYY-MM-DD.md`
- **One file per day. Strict.** If `/shorekeeper` runs again on the same day, open that day's existing file and add to it. Do NOT delete or replace what's already there. Just keep adding the new updates to the same file.

## Commands

### `/shorekeeper check` — READ ONLY
Purpose: Fast orientation. Read exactly two files. No writes. No guessing.
Steps:
1. Find project root. Walk up from `pwd` looking for `memory/`. Fall back to `.git` / `package.json` / `pyproject.toml` / `wrangler.jsonc` if needed. If genuinely not found, tell the user and stop.
2. Read `memory/INDEX.md`.
3. Identify the most recent session file from the index (top row). Read that `memory_YYYY-MM-DD.md` file.
4. Report exactly this format:
   ## Memory Loaded
   **Handoff:** <verbatim blockquote from INDEX.md>
   **Last Session:** `memory_YYYY-MM-DD.md`
   - Status: <from session file>
   - What we did: <2–3 line summary>
   - What's next: <2–3 line summary>
   - Open notes: <bullet list of pending/important items>
   Then stop. Do not suggest next steps. Do not summarize beyond what's in the files.

Constraints for `check`:
- Read exactly two files. Never read older session files unless explicitly asked.
- Do not create `memory/` or any files. If missing, say so and stop.
- If INDEX is empty/malformed, say so and stop.

### `/shorekeeper` (no subcommand) — WRITE / UPDATE
Purpose: Save or update today's session memory. Keep it conversational, like leaving a note for a friend. Max ~100 lines.
Steps:
1. Get today's date in `YYYY-MM-DD` format. Do not guess.
2. Find project root (same logic as check). If `memory/` doesn't exist, create it.
3. Filename: `memory_YYYY-MM-DD.md`. **If today's file already exists, do NOT overwrite it.** Read it, then add the new info to the relevant sections (What we did / Important notes / What's next / Loose ends). Keep everything that was already written. You're appending updates, not replacing the file.
4. Write the session file using this exact structure:

# Session — YYYY-MM-DD

**Status:** <In progress / Paused / Done for today>
**Focus:** <What we were trying to do>

## What we did
- <Simple bullet points. What we finished, changed, or figured out. Talk like you're leaving a note for a friend.>

## Important notes & decisions
- <Things we agreed on, rules we set, or stuff to remember later.>

## What's next
- <Where we left off and exactly what to do when we come back. 2–4 lines max.>

## Loose ends
- <Anything broken, waiting on us, or pushed to later.>

Style rules for session files:
- Conversational, friend-to-friend tone. "We finished X", "Next we need to Y".
- No transcripts, no chat logs, no tool output, no code dumps.
- No heavy technical formatting. Keep it readable and human.
- Strictly under ~100 lines.
- If run multiple times on the same day, ADD to the existing file. Never wipe or overwrite previous entries from the same day. The file only grows during the day, it never resets until tomorrow.

5. Update `memory/INDEX.md`:
   - If it exists: Read it. Replace the top `>` blockquote with a fresh handoff for this session (2–3 sentences summarizing state + where to resume). Prepend one row to the session table. Leave older rows untouched.
   - If it doesn't exist: Create it with this structure:
     # Next Session Handoff
     > **Next session:** read `memory/memory_YYYY-MM-DD.md` first. <2–3 sentence summary of current state + where to pick up.> Keep responses short.

     ---
     # Session Index
     Most recent first.

     | Date | File | Summary |
     |------|------|---------|
     | YYYY-MM-DD | [memory_YYYY-MM-DD.md](./memory_YYYY-MM-DD.md) | <One-sentence summary.> |

     ---
     ## How this works
     - `/shorekeeper check` → reads INDEX + latest session.
     - `/shorekeeper` → saves/updates today's session + updates INDEX.
     - One file per day. Conversational. Under 100 lines. Cross-account friendly.

6. Confirm:
   Reply with only:
   - Full path to the session file
   - List of sections included
   - The new INDEX row (raw markdown)
   Then ask: "Anything to add or adjust before I finalize this?"
   If user says "go", "lgtm", or nothing → stop. If they request changes → edit and repeat confirmation.

## Anti-patterns (Strict)
- Never auto-run commands, servers, or git operations.
- Never invent paths, dates, or facts. Use `<unknown>` if unsure.
- Never append to INDEX blockquote — always replace it.
- Never create `memory/` on `check` — only on write.
- Never exceed ~200 lines per session file.
- No technical deep-dives, no code dumps, no marketing voice. Just clear, friendly session notes.
- This skill is universal. Do not assume frameworks, languages, or tooling.