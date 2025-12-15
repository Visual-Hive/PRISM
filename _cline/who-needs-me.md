# Who Needs Me Workflow

> Run anytime: "Cline, who needs me?" or "what's waiting on me?"

## Purpose

Quick check of everything and everyone waiting on your input. This is your guilt radar.

---

## The Process

### 1. Scan Bottlenecks

Read `_knowledge/bottlenecks.md` for the current queue of items waiting on you.

### 2. Search for @waiting:richard Tags

```bash
# Find all items tagged as waiting on Richard
grep -r "@waiting:richard" projects/ areas/
grep -r "@needs-review:richard" projects/ areas/
grep -r "@approval:richard" projects/ areas/
grep -r "@decision:richard" projects/ areas/
```

### 3. Check Team Pending Items

For each file in `_knowledge/team/`:
- Read the "Pending From You" section
- Note any items with dates > 2 days old

### 4. Check Client Files

For each file in `_knowledge/clients/`:
- Look for any mentions of waiting for response
- Check if any projects are blocked on your input

### 5. Calculate Aging

For each waiting item found:
- Determine when it was first tagged/requested
- Calculate days waiting
- Categorize:
  - 🟢 Fresh (0-2 days)
  - 🟡 Getting stale (3-5 days)
  - 🚨 Critical (> 5 days)

---

## Output Format

```markdown
## Who Needs You Right Now

### 🚨 Critical (> 5 days)
| What | Who's Waiting | Days | Action |
|------|---------------|------|--------|
| Budget approval | Sarah | 6 | Approve or discuss |
| API decision | Dev team | 8 | Make the call |

### ⚠️ Getting Stale (3-5 days)  
| What | Who's Waiting | Days | Action |
|------|---------------|------|--------|
| Contract review | Acme Corp | 4 | Review by EOD |

### 🟢 Fresh (< 3 days)
| What | Who's Waiting | Days |
|------|---------------|------|
| PR review | Mike | 1 |
| Design feedback | Sarah | 2 |

---

**Summary:** 
- 2 items critical (> 5 days)
- 1 item getting stale
- 2 items fresh

**Suggested action:** Clear the critical items first. Sarah's budget approval is the oldest.
```

---

## Quick Actions

After showing the list, offer:

1. **"Clear [item]"** - Mark something as done and log resolution
2. **"Delegate [item] to [person]"** - Reassign if you're not the right person
3. **"Defer [item] to [date]"** - Explicitly push out with reason logged
4. **"What's the context on [item]?"** - Get more details before acting

---

## Auto-Learning

When items get cleared:
1. Log how long they waited → feeds estimation patterns
2. If same type of item keeps getting stuck → add to `_knowledge/patterns.md`
3. Update `_knowledge/bottlenecks.md` with resolution

---

## Notes

- Run this whenever you have 15 minutes and want to unblock people
- Critical items should trigger proactive outreach ("Hey, I know you're waiting...")
- If something's been waiting > 7 days, consider if it's actually important
