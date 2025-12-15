# Task Update Workflows

> For real-time task management throughout the day

---

## "Done [task]" Workflow

When Richard says something like:
- "done with the investor deck"
- "finished reviewing PRs"  
- "mark the Sarah call complete"

### Steps:

1. **Search for the task** across all files:
   ```bash
   grep -ri "investor deck" projects/ areas/ TODAY.md
   ```

2. **Find the matching incomplete task** (`- [ ]`)

3. **Mark it complete:**
   - Change `- [ ]` to `- [x]`
   - Add completion date: `done:2024-12-15`
   - If it had `@today` or `@next`, remove those markers

4. **Update TODAY.md:**
   - If the task was listed in TODAY.md, mark it done there too
   - Add a brief note to the Notes & Log section:
     ```markdown
     ### 14:30 - Completed
     - ✅ Investor deck finished
     ```

5. **Confirm to Richard:**
   - "Got it! Marked 'Finish investor deck' as complete in [[projects/funding/tasks]]"

---

## "Add task [description]" Workflow

When Richard says:
- "add task: review the new designs"
- "new task for project alpha: fix the bug"
- "I need to remember to call the lawyer"

### Steps:

1. **Parse the request:**
   - What's the task?
   - Which project/area? (may need to ask)
   - Any urgency indicators? (today, urgent, asap, by Friday)

2. **Determine destination:**
   - If project mentioned → `projects/[name]/tasks.md`
   - If area mentioned → `areas/[name].md`
   - If unclear → Ask: "Which project should this go in, or should I add it to today's tasks?"
   - If standalone → Add to TODAY.md

3. **Apply smart defaults:**
   - "urgent" / "asap" / "today" → `@today !p1`
   - "this week" / "soon" → `@next`
   - "by [date]" → `due:YYYY-MM-DD`
   - "when you get a chance" → `@later`

4. **Add the task** to appropriate file under "Active Tasks" or "Tasks" section

5. **Confirm:**
   - "Added '- [ ] Review new designs @today' to [[projects/product/tasks]]"

---

## "Add note [content]" Workflow

When Richard says:
- "note: Sarah mentioned they're behind schedule"
- "quick note: investor wants metrics by Friday"
- "log this: decided to postpone the launch"

### Steps:

1. **Add to TODAY.md** in the Notes & Log section:
   ```markdown
   ### HH:MM - Note
   [content]
   ```

2. **If project-specific**, also add to that project's notes.md

3. **Extract any hidden tasks:**
   - "investor wants metrics by Friday" → Suggest adding a task with deadline
   - "Ask: Should I also add a task 'Send metrics to investor' due:2024-12-20?"

---

## "Waiting on [person/thing]" Workflow

When Richard says:
- "I'm waiting on legal for the contract"
- "blocked on John's review"

### Steps:

1. **If a task exists**, update it:
   - Change `- [ ]` to `- [?]`
   - Add `@waiting:person`

2. **If no task exists**, create one:
   - `- [?] Waiting for contract @waiting:legal`

3. **Add to TODAY.md** Waiting On section if not already there

---

## "Delegate [task] to [person]" Workflow

When Richard says:
- "delegate the docs update to Sarah"
- "give the bug fix to the team"

### Steps:

1. **Find the task**

2. **Update the marker:**
   - Change `- [ ]` to `- [>]`
   - Add `@delegated:person`
   - Add delegation date

3. **Create a waiting item** to follow up:
   - `- [?] Follow up on docs update @waiting:sarah`

4. **Log in TODAY.md:**
   ```markdown
   ### HH:MM - Delegated
   - Docs update → Sarah
   ```

---

## Quick Reference: Task State Changes

| From | To | Command Example |
|------|----|-----------------|
| `- [ ]` | `- [x]` | "done with X" |
| `- [ ]` | `- [?]` | "waiting on X for Y" |
| `- [ ]` | `- [>]` | "delegate X to Y" |
| `- [ ]` | `- [-]` | "cancel X" / "nevermind X" |
| `- [?]` | `- [ ]` | "unblocked on X" |
| Any | Move to @today | "pull X to today" |
| Any | Move to @later | "push X to backlog" |

---

## End of Day: "Wrap up" Workflow

When Richard says "wrap up my day":

1. **Review TODAY.md:**
   - Count completed vs incomplete tasks
   - Identify items that will roll to tomorrow

2. **Flag chronic rollers:**
   - Any task that's been rolled 3+ times
   - Suggest: reschedule with a real date, break down into smaller tasks, or delegate

3. **Generate summary:**
   ```markdown
   ## End of Day Summary
   
   **Completed:** 5 tasks
   - ✅ Investor deck
   - ✅ Team standup
   - ✅ Review PRs
   - ✅ Call with Sarah
   - ✅ Update roadmap
   
   **Rolling to tomorrow:** 2 tasks
   - 📌 Write blog post (rolling for 2nd day)
   - 📌 Review contracts
   
   **Wins:**
   - Shipped the investor deck!
   
   **Tomorrow's Priority:**
   - [Ask Richard or infer from what rolled]
   ```

4. **Prompt for quick reflection:**
   - "Any wins you want to capture?"
   - "Anything you want to make sure gets done tomorrow?"
