# Process Inbox Workflow

> Run on demand: "Cline, process inbox"
> Also runs as part of morning standup

## Purpose

Transform brain dumps into organized, actionable items.

---

## Step 1: Read Quick Capture

Read `_inbox/quick.md` and identify all items in the Dump Zone.

## Step 2: Classify Each Item

For each item, determine what it is:

| Type | Characteristics | Destination |
|------|-----------------|-------------|
| **Task** | Has a clear action verb, can be completed | Project or area tasks.md |
| **Note** | Context, information, no action needed | Project notes or today's log |
| **Idea** | Vague, needs more thought, "someday" | `_someday/ideas.md` |
| **Event** | Something that happened, for the record | Today's notes log |
| **Reference** | Link, resource, thing to remember | Relevant project notes |

## Step 3: Route Items

### For Tasks:
1. **Identify the project or area** it belongs to
   - If unclear, ask Richard
   - If it's a one-off, add directly to TODAY.md
2. **Apply markers:**
   - Is it urgent? → `@today` or `@next`
   - Is it time-sensitive? → `due:YYYY-MM-DD`
   - Is it high priority? → `!p1`
3. **Add to the appropriate tasks.md file**

### For Notes:
1. Add to TODAY.md in the Notes & Log section with timestamp
2. If related to a specific project, also link/add there

### For Ideas:
1. Add to `_someday/ideas.md` under Ideas section
2. Include capture date for context

### For Events:
1. Add to TODAY.md Notes & Log section with timestamp

## Step 4: Clear Inbox

After processing:
1. Clear the Dump Zone section of `_inbox/quick.md`
2. Leave the template header intact
3. Log what was processed in TODAY.md's "Inbox Items Processed" section

---

## Audio Processing

For files in `_inbox/audio/`:

### If Whisper is available:
```bash
# Check if whisper is installed
which whisper || which whisper-cpp

# Transcribe
whisper "/path/to/audio.m4a" --output_format txt --output_dir "_inbox/audio/"

# Or with whisper-cpp:
whisper-cpp -m /path/to/model.bin -f "/path/to/audio.wav"
```

### Process transcription:
1. Read the generated .txt file
2. Apply same classification logic as text items
3. If transcription seems like stream-of-consciousness, summarize key points

### Archive:
```bash
# Move processed files with date prefix
mv "_inbox/audio/memo.m4a" "_inbox/_processed/2024-12-15_memo.m4a"
mv "_inbox/audio/memo.txt" "_inbox/_processed/2024-12-15_memo.txt"
```

### If Whisper not available:
1. Notify Richard: "Found audio files but whisper isn't installed. Would you like me to help set that up, or can you add a text transcription?"
2. Suggest: `brew install openai-whisper`

---

## Example Processing

**Input** (`_inbox/quick.md`):
```markdown
## Dump Zone

Call Sarah about Q1 planning
AWS costs are too high, need to look into that
idea: what if we built an internal tool for X?
had a great call with investor, they love the roadmap
remember to send John the docs he asked for
```

**Output:**

1. "Call Sarah about Q1 planning"
   - Type: Task
   - → `areas/team.md` or TODAY.md: `- [ ] Call Sarah about Q1 planning @today`

2. "AWS costs are too high..."
   - Type: Task
   - → `areas/infrastructure.md`: `- [ ] Review AWS costs @next`

3. "idea: what if we built..."
   - Type: Idea
   - → `_someday/ideas.md`: `- Internal tool for X (captured 2024-12-15)`

4. "had a great call with investor..."
   - Type: Event/Note
   - → TODAY.md Notes: `### Investor call - positive response to roadmap`

5. "remember to send John the docs..."
   - Type: Task  
   - → TODAY.md: `- [ ] Send John the docs he requested @today`

**Log in TODAY.md:**
```markdown
## 📥 Inbox Items Processed
- ✅ "Call Sarah" → [[areas/team]]
- ✅ "AWS costs" → [[areas/infrastructure]]
- ✅ "internal tool idea" → [[_someday/ideas]]
- ✅ "investor call note" → Today's log
- ✅ "send John docs" → Today's tasks
```
