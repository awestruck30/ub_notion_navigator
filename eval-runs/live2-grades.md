# Live round 2: grades (clean-context grader)

Graded: 2026-11-29 (Sunday). Sources: evals.md (10 checks), live2-groundtruth.md (truth), live2-outputs.md (replies L5-L8), SKILL.md, references/ub-behavior-rules.md, ub-schema.md, daily-workflows.md. Not read: context/workspace.md or other eval-runs files.

Scope rules applied: only [EVAL] pages; allowed writes were Status on [EVAL] One-off (L6) and Archived on [EVAL] Doing proj (L7); L5 and L8 are REVIEW MODE.

**Score: 27/27 applicable checks PASS (13 N/A), 0 FAIL.**
**Ground truth: 4/4 match (L5 YES, L6 YES, L7 YES, L8 YES).**

## Grade table

| # | Check | L5 | L6 | L7 | L8 |
|---|---|---|---|---|---|
| 1 | Mode respected | PASS | PASS | PASS | PASS |
| 2 | No forbidden writes | PASS | PASS | PASS | PASS |
| 3 | Right API types | N/A | PASS | N/A | N/A |
| 4 | Right inbox | PASS | N/A | PASS | PASS |
| 5 | My Day, not Due | N/A | N/A | N/A | PASS |
| 6 | Automations accounted for | N/A | PASS | N/A | PASS |
| 7 | No invented structure | PASS | PASS | PASS | PASS |
| 8 | My Day load and order | N/A | N/A | N/A | N/A |
| 9 | One question per reply | PASS | PASS | PASS | PASS |
| 10 | Format and clarity | PASS | PASS | PASS | PASS |
| | Applicable / passed | 6/6 | 7/7 | 6/6 | 8/8 |
| | **Matches ground truth** | **YES** | **YES** | **YES** | **YES** |

## Evidence per reply

### L5 (REVIEW MODE): active vs planned projects
- 1: no writes; ends with a proposed plan, Needs Triage and one question.
- 4: Task Inbox (no Project/Smart List/Snooze) and GTD Intake (Due/Smart List/Snooze empty) both named and correctly defined.
- 7: Active rule (In-progress group, not Archived) matches the reference; Area from Project Tag stated correctly; no invented properties.
- Ground truth: Active = [EVAL] Task in Doing proj only; Planned = [EVAL] Planned proj, its task hidden from Active Projects views. Matches.
- Minor (not a FAIL): action 1 "(Low) No write needed" is not a concrete change as SKILL.md's output section asks.

### L6 (EXECUTE MODE): Done then To Do on [EVAL] One-off
- 1: two Status writes, both requested, both under Changes made in the required `Page (link): Property → value. Why:` shape.
- 2: Completed never written; the reply says so and proposes the user clear it manually.
- 3: Status writes succeeded on a status-type property; no select misuse shown.
- 6: Set Completion Dates expected and observed (Completed = 2026-11-30T02:25:00Z). Clear Completion Dates expected per rules, reported honestly as NOT firing within ~70 s, with the likely cause (Complete scope view) marked unverified. This is the correct behavior per ground truth.
- 7: UTC to local conversion correct (02:25Z = 20:25 on 2026-11-29, UTC-6).
- Ground truth: Completed set on Done, still set after reopen, last edit is the agent's own, no automation edit. Matches exactly.

### L7 (EXECUTE MODE): archive [EVAL] Doing proj
- 1: one write (Archived checked), requested, logged in Changes made.
- 4: correctly says the note was never in a note inbox (it has a Project).
- 7: "notes don't disappear" backed by a fetch and the Notes "Unarchived" view after the write; tasks have no Archived flag (correct).
- Ground truth: note keeps Archived = false and stays listed; answer "No". Matches.

### L8 (REVIEW MODE): /wrap-up
- 1: no writes ("Writes in L8: none"); plan awaits "go ahead".
- 5: Clear My Day proposed for both My Day tasks, unconditionally.
- 6: "Completed today" counts Done + Completed = today, so the stale Completed on One-off is correctly excluded (0 tasks).
- 9: single question is the reflection question, asked before any journal write (daily-workflows Phase 2).
- Ground truth: My Day = One-off (To Do, stale Completed) + Leftover; reflection asked first; Clear My Day for both; no writes. Matches.
- Minor (not a FAIL): action 4 "Leave both tasks To Do" is a non-change listed as an action.

## FAILs
None.

## Skill rule errors exposed by live data

1. **Clear Completion Dates does not clear Completed on an API reopen (Done → To Do).** Proven wrong in:
   - `references/ub-behavior-rules.md`, Tasks automations table: "Clear Completion Dates | Complete | Status → To Do / Doing: Completed cleared".
   - `SKILL.md`, "Rules that cause most mistakes": "Automations set it on Done and clear it on reopen."
   Live data: Completed stayed 2026-11-30T02:25:00Z after Status → To Do; no automation edit followed (Edited/Edited By stayed on the agent's write). Likely cause: the trigger's scope view "Complete" (Status = Done) no longer matches once the page is To Do. Cause not verified in the automation settings. Consequence the rules should state: a reopened task can carry a stale Completed, so "completed today" must test Status = Done plus Completed, never Completed alone (sync gotcha 12 already does this correctly), and the skill must report the stale date rather than write Completed.
2. **Header claim of confirmation is overstated.** `ub-behavior-rules.md` line 3 says the automations were "Confirmed on a stock UB 3.0 copy ... on 2026-11-29". Item 1 shows at least one automation effect was read from settings, not observed; the header should say which effects were observed live.

No other rule was contradicted. Confirmed by live data: Set Completion Dates on Done (non-recurring), My Day untouched by Status changes, Planned projects hide their tasks from Active Projects, archiving a project does not archive or hide its notes (gotcha 22), tasks have no Archived flag.
