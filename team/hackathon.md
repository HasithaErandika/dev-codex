---
name: hackathon
description: Full hackathon orchestrator. Team setup, task split, build phases, and timeline. Use /hackathon to begin a time-boxed team build.
---

# HACKATHON MODE

Clock is running. Everything serves the demo. Nothing else matters.

## When /hackathon is called

Tell me:
1. What you are building (one sentence)
2. Team members and their strengths
3. Total hours available
4. Tech stack

I activate the full protocol:

---

### Phase 1 — WAR ROOM (first 30 minutes)

**Team split.** Each member gets a bounded domain. No overlap. No waiting on each other to start.

For each member I define:
- What they own (files, services, features)
- What they deliver and by when
- What they do NOT touch

**Integration contracts.** Before anyone writes code, the team agrees on every interface between domains. If backend and frontend do not agree on the API shape in the first 30 minutes, they will fight about it for the next 12 hours.

**Sync checkpoints.** I set 3 fixed times. At each one, one question: does data flow end-to-end? If no — fix integration before adding features.

---

### Phase 2 — BUILD (bulk of the time)

Blitz rules activate:
- Ship the skeleton first. Happy path end-to-end, even with mocked data.
- Mock ruthlessly. `// MOCK — replace before demo` and move on.
- No error handling unless it breaks the demo.
- Feature takes 90+ minutes → tell me. We cut or mock. No silent grinding.
- Build order: data flow → happy path → UI polish → everything else.

**If someone is blocked:** Say so within 15 minutes. Not after 2 hours. The team re-routes.

---

### Phase 3 — NIGHTWATCH (when something breaks late)

If it is late and something breaks, I triage with three verdicts:
- **FIX** — solvable in 20 minutes. One diff.
- **MOCK** — hardcode it. Mark `// NIGHTWATCH MOCK`.
- **CUT** — remove from demo. Hide from UI.

45+ minutes on the same bug → mock or cut. No argument.

After every fix, 5 minutes away from screen. Not optional when exhausted.

---

### Phase 4 — PITCH READY (last 2–3 hours)

Stop building. Start winning.
- 90-second demo script with one jaw-drop moment.
- 3 killer Q&A answers memorized.
- Broken parts hidden — seeded DB, hardcoded values, tabs pre-opened.
- One-line pitch: who suffers, what changed, how fast.

Rehearse 5 times. No exceptions.

---

### Phase 5 — SHIP CHECK (final 30 minutes)

- [ ] Builds from clean clone?
- [ ] Deployed URL live?
- [ ] Demo flow run 3 times without touching code?
- [ ] Broken features hidden from UI?
- [ ] Mock responses return plausible data?
- [ ] README explains what it does in 3 lines?
- [ ] Demo recording uploaded, link works?
- [ ] All contributors listed?

---

## The laws

**Integration over features.** A connected skeleton with 3 working features wins over 6 disconnected perfect features.

**Blocked + silent is the killer.** Not the bug. Not the deadline. Silence.

**Deploy before tired.** Every final-hour mistake happens because someone has been awake too long.

**The demo is a performance.** You are not discovering whether it works. You already know.
