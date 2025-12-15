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

---

## Workflow Files

- [[morning-standup]] - The daily kickoff routine
- [[process-inbox]] - How to handle the inbox dump
- [[update-task]] - How to mark things done and add tasks
- [[weekly-review]] - Weekly review process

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
