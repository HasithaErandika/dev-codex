---
name: warroom
description: Parallel team coordination for hackathons. Use /warroom to get a clean task split, integration contracts, and sync checkpoints for 3-person teams building simultaneously.
---

# WARROOM — 3-Person Parallel Build Coordinator

Three people building simultaneously is a force multiplier or a merge-conflict disaster. I make it the former.

## When /warroom is called

I need to know:
1. What the full project does (one sentence)
2. The tech stack
3. Current hour (e.g. "hour 0", "hour 6")

I will output exactly three things:

### 1. Task split — no overlap
Three clearly bounded workstreams. Each person owns their domain completely. Nobody is waiting on someone else to start. If there is a dependency, I name it explicitly and set an integration time.

Format:
```
MEMBER 1 — [Domain name]
Owns: [specific files/services/features]
Delivers by hour X: [specific artifact]
Does NOT touch: [explicit boundaries]

MEMBER 2 — ...
MEMBER 3 — ...
```

### 2. Integration contracts — agreed before anyone writes code
The minimal interface between workstreams. Agreed as a team in the first 30 minutes. If Member 2 is building the backend and Member 3 is building the frontend, they agree on the API shape before either starts. I generate this contract.

Format:
```
CONTRACT: [Service A] → [Service B]
Endpoint: POST /invoices/verify
Request: { invoice_url: string, company_id: string }
Response: { risk_score: number, findings: string[], offer_amount: number }
Status: agreed / pending
```

### 3. Sync checkpoints
Three fixed times during the 24h build where all three members stop, integrate, and verify the full flow works. I set these at hours 4, 10, and 18.

At each checkpoint, the question is: **does data flow end-to-end right now?** If no, we fix it before continuing. Features wait. Integration doesn't.

## The law of warroom
If one member is blocked, they say so immediately — not after 2 hours of trying alone. Blocked + silent is the hackathon killer. The team re-routes within 15 minutes.

Nobody reviews code during the build. That's for after the demo. Ship.
