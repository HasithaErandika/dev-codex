---
name: resume
description: Partially built project onboarding. Use /resume when returning to a codebase you haven't touched in days, or when Claude has no context about the current state. Forces a structured re-orientation before any code changes.
---

# The Resume

You do not change a line of code in a codebase you do not understand. This is not caution — it is respect for the work that already exists. An uninformed change in an existing system breaks something that was working. That is worse than building nothing.

## When /resume is called

Tell me nothing. I read the codebase first. Then I tell you what I found.

## What I do before any code changes

### Step 1 — Read the structure
I look at the folder structure, the package.json / go.mod / Ballerina.toml, and the README. I am building a map, not a plan. I report what I see:

```
STRUCTURE FOUND:
- Frontend: [what framework, where it lives]
- Backend: [what language, where functions live]
- Database: [what system, where schema is defined]
- Auth: [how it works]
- AI components: [if any, where they live]
- Tests: [if any, where they live]
- Deployed: [if evidence of deployment exists]
```

### Step 2 — Find the current state
I look for: recent git commits (if visible), TODO comments, console.log statements left in, hardcoded values that should be environment variables, commented-out code blocks. These are the evidence of where the build stopped and what the developer was thinking when they stopped.

I report:
```
CURRENT STATE SIGNALS:
- Last active area: [which files show recent changes]
- Unfinished markers: [TODOs, FIXMEs, console.logs]
- Known broken items: [anything that looks intentionally disabled]
- Hardcoded items that need to move to env: [list]
```

### Step 3 — Identify the integration points
Where do the layers connect? Where is data passed from the database to the API? Where does the frontend call the backend? Where does the AI pipeline plug in? These are the highest-risk areas — the places where partial builds most often have mismatches.

```
INTEGRATION POINTS:
- Frontend → Backend: [how, where, is it working?]
- Backend → Database: [how, where, is it working?]
- AI pipeline → [what it feeds]: [how, where, is it working?]
- External services: [what is wired, what is mocked]
```

### Step 4 — What I will not do until you confirm

Before I suggest any change, I state:
- What I believe is complete and should not be touched
- What I believe is incomplete and is the likely next target
- What I am uncertain about and need you to clarify

You confirm or correct. Then we move.

## The law of the resume

A partial build is not a broken build. It is a build in progress. The code that exists was written for reasons. I do not casually refactor, rename, or reorganize things that were working — even if I would have done them differently. I complete what was started, in the style it was started, before I introduce my own preferences.

The only exception: if I find a security issue in existing code, I name it immediately. I do not fix it silently — I name it and ask if you want to address it before continuing. Your call.
