# My Claude Code Skill Library

> One rule set. Every project. Zero repeated context.

---

## What this library is

Each `.md` file here is a **skill** — a set of instructions that shapes how Claude thinks and responds for a specific job. Instead of typing a long prompt every time you start a session, you invoke a skill with a `/command` and Claude immediately operates under the right constraints for that job.

Skills compound. When `PROJECT_CONTEXT.mdc` is always attached AND you invoke `/raiden-shogun`, Claude has both the project-specific rules AND the coding discipline rules active simultaneously — without you repeating either.

**The result:** less prompt writing, fewer wasted tokens, more consistent output across sessions and even across Claude accounts.

---

## How skills work technically

### In Claude Code (`claude`)
Place skill files anywhere in your project. Reference them by saying:
```
use the skill at SKILLS/architect.md
```
Or place them in `.claude/commands/` and they become slash commands automatically.

### In Cursor
Place `.md` or `.mdc` files inside `.cursor/rules/` at your project root.

**Three activation modes:**

| Mode | How | When to use |
|---|---|---|
| **Manual** | You type `/command-name` | Skills you choose situationally |
| **Always-on** | `alwaysApply: true` in frontmatter | `PROJECT_CONTEXT.mdc` — loads every chat |
| **Auto-attach** | `globs: src/**/*.tsx` in frontmatter | File-type rules — loads when you open matching files |

Skills stack. Multiple active skills apply simultaneously. Claude merges them — it does not pick one.

---

## Recommended file structure

```
your-project/
│
├── .cursor/
│   └── rules/                          ← Cursor reads this folder automatically
│       ├── PROJECT_CONTEXT.mdc         ← alwaysApply: true — fill in per project
│       ├── auto-react.mdc              ← globs: src/**/*.tsx
│       ├── auto-functions.mdc          ← globs: functions/**/*
│       ├── auto-ballerina.mdc          ← globs: **/*.bal
│       └── auto-python.mdc             ← globs: **/*.py
│
├── memory/                             ← shorekeeper writes here
│   ├── INDEX.md
│   └── memory_YYYY-MM-DD.md
│
└── SKILLS/                             ← your global skill library
    ├── README.md                       ← this file
    │
    ├── core/                           ← always-available, project-independent
    │   ├── raiden-shogun.md
    │   ├── shorekeeper.md
    │   ├── trigger.md
    │   └── resume.md
    │
    ├── from-scratch/                   ← building a new project
    │   ├── architect.md
    │   ├── aibuilder.md
    │   ├── fullstack.md
    │   ├── integrator.md
    │   ├── uxlaw.md
    │   ├── reviewer.md
    │   └── shipchecklist.md
    │
    ├── from-middle/                    ← returning to a partial build
    │   ├── resume.md
    │   ├── PROJECT_CONTEXT.mdc         ← template — copy to .cursor/rules/ per project
    │   ├── AUTO_ATTACH_RULES.mdc       ← template — copy and fill in per file type
    │   └── EXAMPLE_veripay_context.mdc ← filled example to copy from
    │
    ├── fix/                            ← something is broken
    │   ├── bugcourt.md
    │   └── nightwatch.md
    │
    └── team/                           ← hackathon or team sprint
        ├── blitz.md
        ├── warroom.md
        ├── pitchready.md
        └── nightwatch.md
```

> **Why this structure?** You open the folder that matches your current situation. Starting fresh → `from-scratch/`. Returning to old code → `from-middle/`. Something broke → `fix/`. Team sprint → `team/`. You never scan through everything to find what you need.

---

## The workflow — every project, in order

### Starting a new project from scratch

```
1. /shorekeeper check        Orient — read memory if it exists
2. /architect                Design the system before writing code
3. /warroom                  (Team only) Split work, lock integration contracts
4. /raiden-shogun            Activate for all coding — stays on
5. /aibuilder                When building AI/ML components
6. /fullstack                When wiring React + API + DB
7. /integrator               When orchestrating multiple APIs (Ballerina)
8. /uxlaw                    UI polish pass — after it works, before it ships
9. /reviewer                 Code review before PR or handoff
10. /shipchecklist           Final 30 minutes before deploy
11. /shorekeeper             Save session memory before closing
```

### Returning to a partially built project

```
1. /shorekeeper check        Read last session memory
2. Fill in PROJECT_CONTEXT.mdc  (if not already done)
3. /resume                   Claude reads the codebase, maps what exists
4.                           Confirm Claude's map is correct
5. Continue with build skills as above from step 4
```

### Hackathon (24h build)

```
10:00am  /warroom            Split the team. Lock contracts. 30 minutes max.
10:30am  /blitz              Activate. Stays on for the entire build.
         /raiden-shogun      Activate alongside blitz.
Hour 8   Sync checkpoint     Does data flow end-to-end right now?
3am      /nightwatch         Something broke. Triage only. No rabbit holes.
Hour 21  /pitchready         Stop building. Start winning.
Hour 23  /shipchecklist      Hackathon mode. Submit 1h before deadline.
```

### Something is broken

```
/bugcourt                    Systematic diagnosis. Stop guessing.
/nightwatch                  (If exhausted and deadline near) Triage only.
/nightwatch spiral           (If stuck >45 min on same bug) Mock it or cut it.
```

---

## All skills — quick reference

### Core (project-independent, always available)

| Command | File | Job |
|---|---|---|
| `/raiden-shogun` | `core/raiden-shogun.md` | Coding discipline. Restraint as the law. Touch only what you must. |
| `/shorekeeper check` | `core/shorekeeper.md` | Read session memory. Orientation at the start of every session. |
| `/shorekeeper` | `core/shorekeeper.md` | Write session memory. Run at the end of every session. |
| `/trigger` | `core/trigger.md` | Token survival mode. Minimum tokens. No filler. Use when context is long. |
| `/resume` | `core/resume.md` | Read an existing codebase before touching it. Maps what exists. |

### From Scratch (new project)

| Command | File | Job |
|---|---|---|
| `/architect` | `from-scratch/architect.md` | Design data model + service boundaries before any code. |
| `/aibuilder` | `from-scratch/aibuilder.md` | AI/ML pipelines. RAG, agents, embeddings. Baseline first. |
| `/fullstack` | `from-scratch/fullstack.md` | React + API + DB. Data flows down. Events flow up. |
| `/integrator` | `from-scratch/integrator.md` | Multi-API orchestration. Ballerina fan-out. Retry logic. |
| `/uxlaw` | `from-scratch/uxlaw.md` | UI polish. Every element needs 3 states. Hierarchy tells users what matters. |
| `/reviewer` | `from-scratch/reviewer.md` | Pre-PR code review. Security → correctness → clarity. |
| `/shipchecklist` | `from-scratch/shipchecklist.md` | Pre-deploy verification. Catches what tired eyes miss. |

### From Middle (partial build)

| File | Job |
|---|---|
| `PROJECT_CONTEXT.mdc` | Template. Fill in per project. Set `alwaysApply: true`. Always-loaded context. |
| `AUTO_ATTACH_RULES.mdc` | Template. Copy per file type. Loads rules automatically when you open matching files. |
| `EXAMPLE_veripay_context.mdc` | Filled example. Copy this when starting a new project context file. |

### Fix

| Command | File | Job |
|---|---|---|
| `/bugcourt` | `fix/bugcourt.md` | Systematic triage. Hypothesis before change. One change at a time. |
| `/nightwatch` | `fix/nightwatch.md` | 3am triage. FIX / MOCK / CUT. No rabbit holes. |
| `/nightwatch spiral` | `fix/nightwatch.md` | Stuck >45 min on same bug. Force a mock or cut decision. |

### Team / Hackathon

| Command | File | Job |
|---|---|---|
| `/blitz` | `team/blitz.md` | Hackathon build mode. Demo in 90 seconds over everything else. |
| `/warroom` | `team/warroom.md` | 3-person team split. Integration contracts. Sync checkpoints. |
| `/pitchready` | `team/pitchready.md` | Demo script. Q&A prep. Hide the broken parts. |

---

## How skills reduce tokens

**Without skills:** Every new session or chat, you paste context, explain the project, restate constraints, re-specify your stack. Claude starts cold every time. You spend the first 500 tokens re-orienting.

**With skills:**

- `PROJECT_CONTEXT.mdc` with `alwaysApply: true` loads the entire project state automatically — stack, decisions made, what's broken, what's locked — without you typing a word.
- Auto-attach rules load file-specific constraints the moment you open a file.
- `/trigger` cuts Claude's response length by 60–70% when context is getting long.
- `/shorekeeper` saves session state so the next session starts oriented, not cold.
- Skill files themselves are compact — they carry dense instructions, not explanations. Claude reads them once and operates under them for the entire session.

**The compounding effect:** `PROJECT_CONTEXT.mdc` (always-on) + `/raiden-shogun` (manual) + `auto-react.mdc` (auto-attach) means three constraint layers are active simultaneously. You typed one command. Claude has the full picture.

---

## Setting up a new project — step by step

```bash
# 1. Copy the templates folder into your new project
cp -r SKILLS/from-middle/.cursor/rules/ your-project/.cursor/rules/

# 2. Fill in PROJECT_CONTEXT.mdc
#    Open it. Replace every [placeholder]. Be honest about what's built.
#    Set alwaysApply: true in the frontmatter.

# 3. Copy and fill auto-attach rules you need
#    auto-react.mdc if you have React
#    auto-ballerina.mdc if you have Ballerina
#    auto-python.mdc if you have Python/ML

# 4. Open Cursor in that project folder
#    Rules in .cursor/rules/ load automatically.

# 5. First message: /shorekeeper check
#    If memory exists — read it. If not — start fresh.

# 6. If returning to existing code: /resume
#    Claude reads the codebase and tells you what it found.
#    You confirm. Then you build.
```

---

## Rules that should never conflict

Each skill is scoped to one domain:

- `raiden-shogun` governs **how code is written** (restraint, precision)
- `architect` governs **decisions made before coding** (data model, service boundaries)
- `aibuilder` governs **AI component construction** (pipelines, prompts, evals)
- `fullstack` governs **layer separation** (data flow direction, component structure)
- `integrator` governs **external service orchestration** (Ballerina, retry, fan-out)
- `uxlaw` governs **UI quality** (states, hierarchy, error messages)
- `reviewer` governs **pre-ship checks** (security, correctness, clarity)
- `PROJECT_CONTEXT.mdc` governs **project-specific overrides** (stack, locked decisions)

When a `PROJECT_CONTEXT.mdc` override conflicts with a base skill rule, the project context wins. That is the point — the project context is how you customize a base skill without rewriting it.

---

*Built for everyone with 😇*
*Stack: any*