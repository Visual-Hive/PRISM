# Client Update Workflow

> Run with: "Cline, client update [client-name]" or "update client [name]"

## Purpose

Quick way to log client contact, update status, or capture client-related learnings.

---

## Triggers

| Say This | What Happens |
|----------|--------------|
| "client update Acme" | Opens Acme's file, prompts for update |
| "talked to Acme" | Logs contact date, asks for notes |
| "Acme is unhappy" | Updates relationship temp, prompts for details |
| "Acme paid" | Updates payment status |
| "add client [name]" | Creates new client file from template |

---

## The Process

### 1. Find or Create Client File

- Look for `_knowledge/clients/[client-name].md`
- If not found, offer to create from template
- If ambiguous name, list possible matches

### 2. Prompt for Update Type

Ask: "What kind of update?"

1. **Contact logged** - Just had a call/email/meeting
2. **Status change** - Payment or relationship status changed
3. **Learning** - Discovered something about this client
4. **Issue** - Something went wrong, needs to be remembered
5. **Quick note** - Just add to their notes section

### 3. Process the Update

#### Contact Logged
```markdown
## Updates

### [DATE]
**Contact type:** Call / Email / Meeting
**Summary:** [brief notes]
**Follow-up needed:** Yes/No
```

Also update:
- `Last Contact` field in Status table
- Reset silence counter

#### Status Change
Update the relevant field in Status table:
- Payment: Active → Overdue, etc.
- Relationship: Good → At risk, etc.

If relationship is degrading, prompt: "What happened? (This will be logged to help prevent it next time)"

#### Learning
Add to "Learned Patterns" table:
```markdown
| [DATE] | [What happened] | [What I learned] |
```

Also consider if this should go to `_knowledge/patterns.md` if it's a general pattern.

#### Issue
Add to "History Log" and consider:
- Does this change relationship status?
- Should this go in "Red Flags & Warnings"?
- Is there a pattern here?

---

## Quick Updates

For speed, support one-liners:

| Say This | Action |
|----------|--------|
| "Acme: called, all good" | Log contact, update date |
| "Acme: payment received" | Update payment to Active |
| "Acme: overdue" | Update payment to Overdue, flag |
| "Acme: needs weekly updates" | Add to Communication Preferences |

---

## Auto-Learning

When updating clients, the system should:

1. **Track contact frequency** - If you're updating often, note the pattern
2. **Detect relationship warnings** - Multiple issues = flag for attention
3. **Cross-reference projects** - If client has stalled projects, surface them
4. **Update overview** - Refresh `_knowledge/clients/_overview.md`

---

## Creating a New Client

When "add client [name]" is triggered:

1. Copy `_cline/templates/client.md` to `_knowledge/clients/[name].md`
2. Replace [CLIENT_NAME] with the name
3. Replace [DATE] with today's date
4. Ask for initial info:
   - Payment status
   - Primary contact
   - Contact threshold (how often they expect to hear from you)
   - Any projects to link

---

## Output Example

```
✅ Updated Acme Corp:
- Logged call on 2024-12-15
- Notes added: "Discussed Q1 roadmap, they want mobile app prioritized"
- Next contact due: 2024-12-22 (7-day threshold)

⚠️ Reminder: Acme has 2 projects, one is stalled (acme-mobile, 21 days inactive)
```

---

## Notes

- Keep updates brief - this should take < 30 seconds
- The gold is in the "Learned Patterns" - always ask "what should we remember?"
- Client files are the source of truth; overview is auto-generated
