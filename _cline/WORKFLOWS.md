# Cline Workflows

> Instructions for AI-assisted task management. 
> Say "Cline, run [workflow name]" to trigger these.

## Quick Reference

| Command | What It Does |
|---------|--------------|
| "morning standup" | Archive yesterday, process inbox, generate fresh TODAY.md |
| "process inbox" | Parse quick.md and audio/, route items to projects/areas |
| "done [task]" | Mark a task complete, add to today's log |
| "add task [description]" | Add a new task to appropriate project |
| "add note [content]" | Add to today's notes section |
| "wrap up" | End of day summary, flag rolled items |
| "weekly review" | Bigger picture review, check all projects |

### Intelligence & Learning Commands (NEW)

| Command | What It Does |
|---------|--------------|
| "who needs me?" | Show everything waiting on you - guilt radar |
| "client update [name]" | Update client status, log contact, capture learnings |
| "add client [name]" | Create new client file from template |
| "talked to [client]" | Quick log of client contact |
| "I learned..." | Capture insight to learnings inbox |
| "remember:" / "note:" | Same as above - quick capture |
| "[client] needs X" | Add to specific client's file |
| "[person] prefers X" | Add to team member's file |
| "add team member [name]" | Create new team member file |
| "had 1:1 with [name]" | Log check-in with team member |

---

## Workflow Files

### Core Workflows
- [[morning-standup]] - The daily kickoff routine (now includes intelligence checks!)
- [[process-inbox]] - How to handle the inbox dump
- [[update-task]] - How to mark things done and add tasks
- [[weekly-review]] - Weekly review process

### Intelligence Workflows (NEW)
- [[who-needs-me]] - Your accountability radar
- [[client-update]] - Client relationship management
- [[capture-learning]] - How the system learns

---

## Task Syntax Reference

```markdown
- [ ] Task description @today !p1 due:2024-12-20
- [ ] Task @next                    # Ready when today clears
- [ ] Task @later                   # Backlog
- [x] Done task done:2024-12-15     # Completed
- [>] Delegated task @delegated:name
- [-] Cancelled task                # Kept for context
- [?] Blocked task @waiting:person  # Waiting on someone
```

**Markers:**
- `@today` - Do it today
- `@next` - Ready to pull
- `@later` - Backlog
- `@waiting:name` - Blocked on someone
- `@weekly` / `@monthly` / `@quarterly` - Recurring cadence
- `!p1` / `!p2` / `!p3` - Priority (1 = highest)
- `due:YYYY-MM-DD` - Hard deadline
- `done:YYYY-MM-DD` - Completion date

---

## File Locations

| What | Where |
|------|-------|
| Today's working file | `TODAY.md` |
| Past days | `_daily/YYYY-MM-DD.md` |
| Quick capture | `_inbox/quick.md` |
| Audio inbox | `_inbox/audio/` |
| Project tasks | `projects/[name]/tasks.md` |
| Area tasks | `areas/[name].md` |
| Parking lot | `_someday/ideas.md` |
| Completed projects | `_archive/` |

### Knowledge Base (NEW)

| What | Where |
|------|-------|
| Knowledge overview | `_knowledge/README.md` |
| Client intelligence | `_knowledge/clients/[name].md` |
| Client dashboard | `_knowledge/clients/_overview.md` |
| Team radar | `_knowledge/team/[name].md` |
| Team dashboard | `_knowledge/team/_overview.md` |
| Patterns & wisdom | `_knowledge/patterns.md` |
| Learnings inbox | `_knowledge/learnings.md` |
| Your bottlenecks | `_knowledge/bottlenecks.md` |

---

## Auto-Learning Signals

The system watches for these patterns and learns:

| Signal | What Happens |
|--------|--------------|
| Task rolls 3+ times | Flagged as chronic roller, added to patterns |
| @waiting:richard > 3 days | Highlighted in morning standup |
| Client not contacted > threshold | Alert in intelligence report |
| Team member check-in overdue | Alert in intelligence report |
| Project inactive > 14 days | Flagged as stagnating |
| You say "forgot to..." | Prompts for adding to checklist |
| Client complaint mentioned | Prompts for learning capture |
| "took longer than expected" | Prompts for estimation update |

---

## Tags for Bottleneck Tracking

Use these tags to help the system track what's waiting on you:

- `@waiting:richard` - Someone is blocked on you
- `@needs-review:richard` - Needs your sign-off
- `@approval:richard` - Needs your approval  
- `@decision:richard` - Needs your decision
