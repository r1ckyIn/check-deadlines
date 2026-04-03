---
description: "Check Deadlines - University deadline investigation and dashboard update. Use this skill whenever the user mentions deadlines, upcoming assessments, due dates, Canvas assignments, Ed discussions, dashboard updates, or wants to know what's coming up academically. Also trigger when the user asks about exam schedules, assignment status, submission state, or says things like 'what's due', 'check my deadlines', 'update dashboard', or 'any assessments coming up'."
---

# Check Deadlines

Multi-source investigation of university course deadlines via Canvas LMS and Ed Discussion platforms. Cross-validates data, compiles a verified report, and updates an Obsidian dashboard.

## Prerequisites

- [canvas-ed-mcp](https://github.com/r1ckyIn/canvas-ed-mcp) MCP server configured in Claude Code
- Canvas LMS API token
- Ed Discussion API token
- (Optional) Obsidian vault with a Deadline Dashboard file

## Configuration

Before first use, update the **Course Mapping** and **Paths** sections below with your own course data.

### Course Mapping

Replace with your enrolled courses:

| Course | Canvas ID | Ed ID | Notes |
|--------|-----------|-------|-------|
| COURSE_A | 12345 | 67890 | |
| COURSE_B | 12346 | 67891 | No Ed Lessons |

### Paths

- Dashboard file: `<your-obsidian-vault>/Deadline Dashboard.md`

### Semester Week Structure

Update with your university's semester calendar:

- W1: Feb 23 | W2: Mar 2 | W3: Mar 9 | ... | W13: May 25
- Break: Apr 6-12

## Workflow

### Phase 1: Data Collection (Parallel)

#### Step 1.1: Get Course List
- Call `ed_list_courses` (with `year` and `session` filters for current semester)
- If new parameters unavailable, fall back to course mapping table above
- Call `canvas_list_courses` (enrollment_state=active) for Canvas course IDs

#### Step 1.2: Canvas Calendar (must use context_codes)
```
canvas_list_calendar:
  context_codes: ["course_<ID1>", "course_<ID2>", ...]
  start_date: <today>
  end_date: <semester end date>
  event_type: "assignment"
  limit: 100
  response_format: json
```
**Critical**: Omitting `context_codes` returns empty `[]`. This is a known Canvas API behavior.

#### Step 1.3: Per-Course Data (parallel execution)
For each course, fetch:
1. `canvas_list_assignments` (include_submissions=true) — deadlines + submission status
2. `canvas_list_announcements` (limit=10) — recent deadline-related announcements
3. `ed_list_threads` (sort=new, limit=20) — assignment-related discussion posts
4. `ed_list_lessons` — for courses with Ed Lessons, check lesson due_at

#### Step 1.4: Unit Outline Verification
For each course, cross-verify with Unit Outline:
1. `canvas_get_unit_outline_url` to get the URL
2. `fetch_unit_outline` to parse assessment structure (names, weights, due dates)

#### Step 1.5: Automatic Cross-Verification
For each course, call `verify_assessment_coverage` (course_id):
- Automatically compares Unit Outline assessment count vs Canvas assignments count
- Flags warnings in the report if mismatched
- If tool unavailable, manually compare counts

### Phase 2: Deep Content Read (upcoming assignments only)

For any assignment due within 14 days and not yet submitted:
1. Read assignment spec via `canvas_get_file_content` or `ed_get_lesson`
2. Read top Ed Discussion threads via `ed_get_thread` (sorted by votes/favorites)
3. Extract key requirements, caveats, and instructor clarifications

### Phase 3: Cross-Validation

Compare data across all sources. Assign confidence to each deadline:
- **Confirmed**: Date matches in 2+ sources (Canvas + Unit Outline, or Canvas + Ed)
- **Likely**: From 1 source only, or calculated from week number
- **Uncertain**: Only week number available, no specific date

Flag any discrepancies between sources.

### Phase 4: Dashboard Update

Read the existing dashboard file, then update:
1. **last_updated** frontmatter → today's date
2. **Upcoming Deadlines** → refresh with latest data, move completed items
3. **Ongoing Tasks** → update status checkboxes
4. **Completed Assessments** → add newly graded items with scores
5. **Warnings & Reminders** → update or remove resolved warnings, add new ones

Preserve Obsidian format (callouts, checkboxes, tables, wiki-links, `📅` task dates).

### Phase 5: Verification

After updating the dashboard:
1. Re-read the updated file to confirm format is correct
2. Verify all dates match cross-validated data
3. Check no deadlines are missing

### Phase 6: Summary Output

Return a concise report to the user:
- Number of upcoming deadlines found
- New deadlines discovered since last update
- Any changed deadlines
- Warnings (missed submissions, deadlines within 3 days)
- Dashboard update confirmation

## Error Handling

- Ed API returns oversized results → Use Bash + python3 to parse saved temp files
- Canvas Calendar returns empty → Verify context_codes included; fall back to per-course list_assignments
- Unit Outline URL fails → Use cached assessment data from last run
- Ed course ID lookup fails → Use course mapping table above
- `verify_assessment_coverage` unavailable → Manually compare Unit Outline and Canvas assessment counts
- `ed_list_courses` new params unavailable → Fall back to course mapping table or Bash parse large files
