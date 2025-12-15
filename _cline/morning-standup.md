# Morning Standup Workflow

> Run this each morning: "Cline, run morning standup"

## The Routine

### Step 0: Intelligence Check (NEW)

**Before anything else, check the knowledge base for warnings:**

1. **Read `_knowledge/bottlenecks.md`** - What's waiting on Richard?
   - Flag anything > 3 days as ⚠️
   - Flag anything > 5 days as 🚨
   
2. **Scan `_knowledge/clients/`** for each client file:
   - Check `Last Contact` date vs `Contact Threshold`
   - Flag clients approaching or exceeding their threshold
   - Note payment status issues (overdue, paused but working)
   
3. **Scan `_knowledge/team/`** for each team member:
   - Check `Last 1:1` vs `Check-in frequency`
   - Check for any `Pending From You` items
   
4. **Check project staleness:**
   - For each `projects/*/tasks.md`, check last modified date
   - Flag projects with no activity > 14 days
   - Cross-reference with client contact thresholds

5. **Build the Intelligence Report** (present this FIRST in standup)

### Step 1: Archive Yesterday

1. Check if `TODAY.md` exists and contains a past date in the header
2. If yes, rename it to `_daily/YYYY-MM-DD.md` using the date from its header
3. If no previous TODAY.md, skip to step 2

```bash
# Example: If TODAY.md header says "Friday, 13 December 2024"
mv TODAY.md _daily/2024-12-13.md
```

### Step 2: Identify Rolled Items

1. Read the archived file from yesterday
2. Find all incomplete tasks: `- [ ]` items
3. Note which ones were already rolled (look for "rolled:" count)
4. These will be added to today's "Rolled Forward" section with incremented count

### Step 3: Process Inbox

1. Read `_inbox/quick.md`
2. For each item in the Dump Zone:
   - Determine: Is it a task, a note, or an idea?
   - Tasks → Ask Richard which project/area OR add to today's tasks
   - Notes → Add to appropriate project notes or today's log
   - Ideas → Move to `_someday/ideas.md`
3. Clear the processed items from quick.md (leave the template header)

### Step 4: Process Audio Inbox

1. Check `_inbox/audio/` for any files
2. For each audio file:
   - If `whisper` CLI is available, run transcription:
     ```bash
     whisper audio-file.m4a --output_format txt --output_dir _inbox/audio/
     ```
   - Read the transcription
   - Extract tasks and notes (same logic as Step 3)
   - Move original audio + transcription to `_inbox/_processed/YYYY-MM-DD_filename.ext`
3. If whisper not available, notify Richard and suggest manual transcription

### Step 5: Gather Today's Tasks

Scan all task files for items due today:

1. **Search for `@today`** in:
   - All `projects/*/tasks.md` files
   - All `areas/*.md` files
   
2. **Search for `due:YYYY-MM-DD`** matching today's date

3. **Search for `@waiting`** items to surface blocked tasks

4. **Check for overdue items**: `due:` dates before today

### Step 6: Generate TODAY.md

Create fresh `TODAY.md` using the template:

```markdown
# TODAY: [Weekday], [Day] [Month] [Year]

## 🎯 Top 3 (What MUST happen today)
1. [ ] 
2. [ ] 
3. [ ] 

---

## 📋 Tasks
<!-- Populated from @today and due:today scans -->
- [ ] Task from [[project/tasks#id]] @today
- [ ] Task with deadline due:YYYY-MM-DD

---

## 🔄 Rolled Forward
<!-- Items from yesterday that weren't completed -->
- [ ] Incomplete task (rolled: 2) [[source]]
<!-- Flag items rolled 3+ times! -->

---

## ⏳ Waiting On
<!-- @waiting items -->
- [?] Blocked item @waiting:person [[source]]

---

## 📝 Notes & Log
<!-- Add throughout the day -->

---

## 📥 Inbox Items Processed
<!-- Log what was processed from inbox -->
- ✅ [summary of item] → [[destination]]

---

## End of Day Summary
<!-- Fill during wrap-up -->
```

### Step 7: Present Summary

Tell Richard:
1. How many tasks for today
2. How many items rolled forward (flag any rolled 3+ times)
3. What was processed from inbox
4. Any overdue items needing attention
5. Any blocked items to follow up on

---

## Grep Patterns Used

```bash
# Find all @today tasks
grep -r "@today" projects/ areas/

# Find tasks due today
grep -r "due:2024-12-15" projects/ areas/

# Find all incomplete tasks
grep -r "\- \[ \]" projects/ areas/

# Find all waiting items
grep -r "@waiting" projects/ areas/

# Find high priority items
grep -r "!p1" projects/ areas/
```

---

## Example Output

"Good morning! Here's your standup:

---

## 🚨 INTELLIGENCE ALERT (Check First!)

**Things waiting on YOU:**
- 🚨 Budget approval for Sarah (6 days) - she's blocked
- ⚠️ Contract review for Acme (4 days) - client waiting

**Clients needing attention:**
- 🔴 Beta Inc: No contact in 12 days (threshold: 7 days) + payment overdue
- 🟡 Gamma Corp: Approaching silence threshold (5/7 days)

**Team check-ins due:**
- Mike: Last 1:1 was 3 weeks ago (frequency: bi-weekly)

**Stagnating projects:**
- [[projects/acme-mobile]]: No activity in 21 days

---

**Today's Load:** 7 tasks
- 3 from active projects  
- 2 rolled from yesterday
- 2 with hard deadlines

**🚨 Rolled 3+ times:**
- 'Write investor update' has rolled 4 days - needs attention or rescheduling

**📥 Processed from inbox:**
- 'Call back Sarah' → Added to today's tasks
- Audio memo about feature idea → Added to _someday/ideas.md

**⏳ Waiting on:**
- Contract from legal (5 days)

Your TODAY.md is ready. What's your Top 3 for today?"

---

## Auto-Learning During Standup

After presenting the standup, the system should:

1. **Update `_knowledge/bottlenecks.md`** with current @waiting:richard items
2. **Log patterns detected:**
   - If same task rolled 3+ times → add to `_knowledge/patterns.md` under "Chronic Rollers"
   - If client silence detected → update that client's file with the event
3. **Update `_knowledge/clients/_overview.md`** with current status of all clients
4. **Update `_knowledge/team/_overview.md`** with who needs attention
