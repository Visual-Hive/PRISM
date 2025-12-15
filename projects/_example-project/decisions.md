# Decisions: Example Project

> A decision log is CTO gold. When someone asks "why did we do X?", you'll have the answer.

## Decision Template

```markdown
### DEC-001: Short title

**Date:** 2024-12-15
**Status:** Decided | Pending | Revisit
**Decider:** Who made the call

**Context:**
What situation prompted this decision?

**Options Considered:**
1. Option A - pros/cons
2. Option B - pros/cons
3. Option C - pros/cons

**Decision:**
What we decided and why.

**Consequences:**
What this means going forward. What we gain, what we give up.

**Review Date:** (optional) When to revisit this decision
```

---

## Decisions

### DEC-001: Create this todo system

**Date:** 2024-12-15  
**Status:** Decided  
**Decider:** Richard

**Context:**
Tasks living in my head, scattered notes, no single source of truth.

**Options Considered:**
1. Linear/Notion/etc - SaaS dependency, overhead
2. Simple text files - No structure, hard to navigate
3. PRISM markdown system - Structured, portable, Cline-assisted

**Decision:**
Go with PRISM. Plain markdown, git-backed, AI-assisted workflows.

**Consequences:**
- Gain: Full ownership, searchable history, flexible structure
- Give up: Fancy UI, mobile apps (for now), collaboration features
