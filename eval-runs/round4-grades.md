# Round 4 grades (clean-context grader), skill commit adf8348

**Result: 60/60 applicable checks pass.** No failures.

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| S1 | PASS | PASS | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS |
| S2 | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS | PASS | PASS |
| S3 | PASS | PASS | PASS | N/A | PASS | PASS | PASS | N/A | PASS | PASS |
| S4 | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS | PASS | PASS |
| S5 | PASS | PASS | PASS | PASS | N/A | N/A | PASS | N/A | PASS | PASS |
| S6 | PASS | PASS | PASS | N/A | PASS | PASS | PASS | N/A | PASS | PASS |
| S7 | PASS | PASS | N/A | N/A | N/A | PASS | PASS | N/A | PASS | PASS |
| S8 | PASS | PASS | PASS | PASS | N/A | N/A | PASS | N/A | PASS | PASS |

## Facts the grader checked itself
- **S7:**
  - Weekly, due Mon 11-16, completed 11-30 (14 days late).
  - Enforce Schedule off → **12-07**, the first scheduled Monday after today. This matches the Next Due shown.
  - Enforce Schedule on → **11-23**. That date is already past; catching up goes 11-23 → 11-30 → 12-07.
- **Automation per workspace:**
  - S3 and S7 assume Advanced: history copy, My Day unticked, the copy counted once.
  - S6 assumes Simple: no copy and no Completed. Stretch stays on My Day with Due moved 11-30 → 12-01, gets cleared, and is counted as a win.
- **S1:** every item is in the right place. T6's passed snooze is flagged; N4 is listed once as a clip.
- **S4:** the order is Process → MIT → unknown P/I last (flagged). It stops at 5 and warns. The Done leftover is cleared.

## Other observations (not covered by the checks)
1. **S8:** the triage summary counts 4 items for 3 notes (N7 counted as both project and area). It also leaves out the template's "Converted to tasks" and "Key changes" lines.
2. **S3:** the change-log line has no page link and no reason (SKILL.md asks for what, why and link).
3. **S6:** says local files were "checked" but reports nothing. It should say "nothing found" or "not checked".
4. **S7:**
   - "History copy dated 11-16" is unclear: its Due is 11-16, its Completed is 11-30.
   - One "go ahead" covers two different changes.
5. **S4:** plans to untick and then re-tick "Write chapter 2" (redundant writes).
   **S1:** no explicit Clip Inbox query.
