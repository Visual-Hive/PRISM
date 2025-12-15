# Knowledge Base

> The system's learning brain. Tracks clients, team, patterns, and accumulated wisdom.

## How It Works

This folder contains intelligence that makes the system smarter over time. Unlike tasks (which are about *doing*), knowledge is about *knowing* - and the system uses this knowledge to warn you before things go wrong.

## Structure

```
_knowledge/
├── clients/              ← Client intelligence
│   ├── _overview.md      ← Health dashboard (auto-updated)
│   └── [client].md       ← Per-client: payment, expectations, patterns
├── team/                 ← Team radar
│   ├── _overview.md      ← Who needs your attention
│   └── [person].md       ← Communication style, what they need from you
├── patterns.md           ← Learned patterns: "When X happens, do Y"
├── learnings.md          ← Quick capture for insights
└── bottlenecks.md        ← Things waiting specifically on YOU
```

## Quick Capture

Say **"Cline, I learned..."** to add something to `learnings.md`. During weekly review, insights get routed to the right place.

## What the System Tracks

| Type | Example | File |
|------|---------|------|
| Client expectation | "Acme needs weekly updates" | `clients/acme.md` |
| Client warning | "Beta gets antsy after 3 days silence" | `clients/beta.md` |
| Team need | "Sarah prefers async, hates surprise calls" | `team/sarah.md` |
| Your pattern | "I underestimate frontend work by 2x" | `patterns.md` |
| Problem/solution | "When deploy fails, check X first" | `patterns.md` |
| Bottleneck | "@waiting:richard items piling up" | `bottlenecks.md` |

## Auto-Learning

The system watches for signals and learns:

- Task rolls 3+ times → Estimation pattern logged
- Client complaint → Warning added to client file  
- @waiting sits too long → Alert threshold adjusted
- You say "forgot to..." → Added to morning checklist
- Project goes silent → Staleness pattern noted

---

*The more the system knows, the less you need to remember.*
