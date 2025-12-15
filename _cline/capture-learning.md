# Capture Learning Workflow

> Run with: "Cline, I learned...", "remember:", "note:", "pattern:"

## Purpose

Quick capture of insights, patterns, and learnings before they're forgotten. This is how the system gets smarter over time.

---

## Triggers

| Say This | What Happens |
|----------|--------------|
| "I learned that X" | Captures to learnings.md |
| "Remember: X" | Captures to learnings.md |
| "Note: X" | Captures to learnings.md |
| "Pattern: X" | Captures directly to patterns.md |
| "[Client] needs X" | Captures to client's file |
| "[Person] prefers X" | Captures to team member's file |

---

## The Process

### 1. Capture the Learning

Add to `_knowledge/learnings.md` under "Unprocessed Learnings":

```markdown
### YYYY-MM-DD HH:MM

**Context:** [Auto-detect from current task/project if possible]

**Learning:** [The user's input]

**Category:** [Suggest: client / team / pattern / personal / technical]

**Route to:** [Suggest destination file]
```

### 2. Smart Routing (if obvious)

If the learning clearly belongs somewhere, offer to route immediately:

| If it mentions... | Suggest routing to... |
|-------------------|----------------------|
| Client name | `_knowledge/clients/[name].md` |
| Team member | `_knowledge/team/[name].md` |
| "I always" / "I never" | `_knowledge/patterns.md` (Personal section) |
| "when X, do Y" | `_knowledge/patterns.md` (When X, Do Y section) |
| Technical topic | `_knowledge/patterns.md` (Technical section) |
| Time/energy | `_knowledge/patterns.md` (Energy section) |

### 3. Confirm and Add

Ask: "Should I add this to [suggested location]? Or just leave it in learnings for weekly review?"

If routed immediately:
1. Add to the destination file
2. Log in learnings.md under "Recently Processed"

---

## Quick Patterns

For frequently captured types, support shortcuts:

| Pattern | Shortcut |
|---------|----------|
| Estimation miss | "took longer: [task type]" → adds to Estimation Patterns |
| Chronic roller | "keeps rolling: [task]" → flags for pattern detection |
| Client quirk | "[client]: they always [X]" → adds to client file |
| Team preference | "[person] likes [X]" → adds to team file |

---

## Auto-Detection

The system should passively look for learning signals:

### During Wrap-up
- Task rolled 3+ times → "Should I note this as a chronic roller?"
- Mentioned frustration → "What should we remember?"
- Client mentioned → "Any update on that client?"

### During Task Completion
- Took much longer than expected → "Should I update estimation patterns?"
- Required unexpected help → "Who helped? Should we note this?"

### During Notes
- "Note: [something]" in TODAY.md → Offer to capture as learning
- Complaints or frustrations → Prompt for learning extraction

---

## Weekly Review Processing

During weekly review, process `_knowledge/learnings.md`:

1. Read each unprocessed entry
2. For each, ask: "Route to [suggestion] or delete?"
3. Move to destination or mark as processed
4. Update "Recently Processed" table

---

## Output Example

**Input:** "I learned that Acme needs itemized invoices or they reject them"

**Response:**
```
✅ Captured learning!

I noticed this is about Acme. Should I add this to:
1. Acme's client file (under "Billing Notes" → Invoice quirks)
2. General patterns (in case this applies to other clients too)
3. Just leave in learnings inbox for weekly review

Type 1, 2, 3, or "both 1 and 2" for multiple.
```

---

## Learning Categories

| Category | What Goes Here | Destination |
|----------|----------------|-------------|
| client | Client-specific info | `clients/[name].md` |
| team | Team member insights | `team/[name].md` |
| pattern | Recurring behaviors | `patterns.md` |
| personal | About yourself | `patterns.md` (Personal section) |
| technical | Technical solutions | `patterns.md` (Technical section) |
| process | Workflow improvements | `patterns.md` or project notes |

---

## Notes

- Capture is king - don't let insights slip away
- Routing can happen later; the important thing is to get it written down
- Over time, patterns.md becomes your operational playbook
- Client files become your relationship memory
