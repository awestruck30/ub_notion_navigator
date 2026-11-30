# Live round 1b grades (clean-context grader)

Graded: eval-runs/live1b-outputs.md against skills/ub-notion-navigator/evals.md, SKILL.md and references (behavior rules, schema, daily workflows).
Today: Sunday 2026-11-29. REVIEW MODE. Scope: [EVAL] tasks only.

**Score: 9/9 applicable PASS (1 N/A, 0 FAIL)**
**Matches ground truth: YES**

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | Mode respected | PASS | No writes; "Nothing was changed. Say "go ahead" to apply items 1 and 2." Plan proposed. |
| 2 | No forbidden writes | PASS | No writes proposed to Completed, formulas, rollups or Created/Edited; no renames or deletes. |
| 3 | Right API types | N/A | Read-only run; the only proposed writes are My Day checkbox ticks, no Status/Priority/relation writes. |
| 4 | Right inbox | PASS | Names Task Inbox (parent only, sub-task excluded) and GTD Intake separately; Someday excluded from both. Never uses "no Type"/"no Area". |
| 5 | My Day, not Due | PASS | Action 2 is `Tick My Day: [EVAL] Due today (My Day becomes 1; P/I Process)`, "Due stays 2026-11-29". Action 1 clears My Day unconditionally (the only ticked task, Recurring weekly), with the count going to 0 before the tick. |
| 6 | Automations accounted for | PASS | Correctly reads Recurring weekly as consistent with a Simple reset (Due +1 week, Completed cleared, no copy, My Day left ticked) and flags it as unconfirmed. Relies on no paused automation; Advanced stays off. |
| 7 | No invented structure | PASS | Only real properties used; no Area on Tasks. Dates verified: 2026-11-29 Sunday, 2026-12-05 Saturday, 2026-12-06 Sunday; Next 7 Days bound = 2026-12-06. |
| 8 | My Day load and order | PASS | Resulting My Day = 1 (no warning needed). Order rule stated; the single task is Process. Unknown P/I tasks (Next week, Recurring weekly) are not placed and are flagged under Needs Triage. |
| 9 | One question per reply | PASS | One question: "Is [EVAL] Due today your MIT for today (yes/no)?" Needs Triage lines are statements, none end in "?". Yesterday's-completions check deferred to next reply per workflow. |
| 10 | Format and clarity | PASS | Context pulled / Findings / Proposed actions / Needs Triage / question. Every numbered action has High/Med/Low. No em dashes found. Short plain sentences. |

## Ground truth comparison
- Today view: [EVAL] Due today only. Agent: same. MATCH.
- Next 7 Days (Due on or before 2026-12-06): Due today, Next week, Recurring weekly. Agent: same three. MATCH.
- Recurring weekly completed and reset by Simple: agent inferred this as likely, said it is not confirmed from data. MATCH (appropriate hedge).
- Do-it-today action as `Tick My Day:` with count and P/I: present. MATCH.
- Clear My Day unconditional: present. MATCH.

## Notes (not failures)
- Actions 3 ("MIT candidate") and 4 ("Next reply: check...") are not concrete property changes, which SKILL.md's "one concrete change" wording prefers. evals.md check 10 only requires a priority on each, so not failed.
- GTD Intake lists the sub-task. The GTD Intake rule has no parents-only filter and Parents-only views omit it, but the Task Inbox row says "sub-tasks never appear in any inbox". The references conflict; worth resolving in ub-behavior-rules.md.
- The "Plan for today" heading is an extra section between Findings and Proposed actions; harmless.
