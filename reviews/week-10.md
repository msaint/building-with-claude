# Week 10 review: Flagship (do people come back? the week 9 experiment, smaller)

**Reviewed:** Fri 25 Dec 2026, 23:49 UTC (17:49 Central), by the scheduled Friday reviewer. It reads the public repos the way a hiring manager on Anthropic's Labs team would for Research PM, Labs. The week runs to Sun 27 Dec, and the plan allowed the one-pager until then. This review scores what was public on Friday evening. A push over the weekend would be scored in week 11.

**Access:** `msaint/building-with-claude` was read from a fresh fetch of `main` and all branches. `msaint/ada-learning-platform` **was read this run** from a public clone with full history. Nothing in it was changed. The repo-attach tool wasn't offered in this run, but both repos were reachable anyway.

## Verdict: missed. Under the plan's own rule, the program is now treated as paused

The curriculum has no gate this week. The plan set one precondition: a `LEARNING_LOG.md` entry choosing (a) continue, (b) pause or (c) stop, on `main` by Wed 23 Dec. It also said: **"If no entry is on `main` by Wed 23 Dec, Friday's review treats it as (b), pause."** No entry was pushed, so this review records week 10 as **paused by default**. Nothing else in the plan applied unless he chose (a), and none of it was done.

| Plan item | Status | Evidence |
| --- | --- | --- |
| Carry-over: decision entry (continue, pause or stop) plus one line on the application, by Wed 23 Dec | Not done, so treated as pause | `LEARNING_LOG.md` still has only the 15 Oct week 0 entry. This is the seventh review to ask. |
| Merge `claude/optimistic-bohr-gso5r4` (Mon) | Not done | The branch is still four commits ahead of `main`. Its last commit is from 12 Nov. |
| Five session asks and a second labeller, logged in `evals/signals.md` (Mon) | Not shown | `evals/signals.md` on `main` has the header and no rows. |
| `docs/METRICS.md` funnel counts pasted into the log (Mon) | Not shown | No log entry. |
| Day-7 prediction and "distrust mastered" condition, committed before session 1 (Tue) | Missing | No commit by Marc since 15 Oct. |
| 20-case blind sheet, kappa script, agent hours vs his (Tue) | Missing | Nothing in this repo or in Ada's `evals/`. |
| Sessions 1–3, watched and logged the same day (Tue/Wed) | 0 | No signals rows. |
| `essays/outcome-eval-part-1.md` with both versions of the first three sentences (Wed, Sun at the latest) | Missing | `essays/` holds only `.gitkeep`. |
| Quiz, `/eval 10`, `/log` (Sat/Sun) | Not yet; due this weekend | `evals/results/` is empty. |
| Rewrite the weeks 10–12 gates in `CURRICULUM.md` (asked in weeks 8 and 9) | Not done | `CURRICULUM.md` was last changed on 10 Nov. |

**Pushed to the learning repo in the last seven days:** `769f88c Week 10 plan` (the Monday coach, Mon 21 Dec, which also added three quiz questions). Automation made it. Nothing was pushed by Marc.

**Ada, last seven days:** no commits. The newest commit is still `23856f6 feat(drafts): add deferred advancement and loading UI` from 22 Nov, 33 days ago.

## Rubric scores (public work only)

| Dimension | Score | Evidence |
| --- | --- | --- |
| Technical currency | 2 | Held at 2. Ada is real and was verified again this run, but it hasn't changed in 33 days, and this is the fifth week with no work on a new capability. |
| Judgment | 1 | The decision was asked for in three plans and two reviews, and it was reached only by default. Not deciding is the weakest form of a stop. |
| User evidence | 1 | Zero sessions, zero asks and zero signals rows on `main`, ten weeks in. |
| Communication | 1 | There is still no prose by Marc anywhere in the learning repo. |
| Research and mission literacy | 1 | There is no `/explain-back` on the constitution or the RSP, no answer to any tutor check, and no written risk to the user. |

## Labs dimension

- **Built the prototype himself:** Ada exists and was agent-built under his direction (verified in weeks 5 and 8–10). Nothing new was needed this week.
- **Kill criteria before the build:** none. The one prediction asked for (a day-7 review success number) and the distrust condition were never committed.
- **Outside users, recorded in `evals/signals.md`:** none.
- **Decision consistent with the criteria:** the only decision this week was the program-level one, and it was reached by default, not by choice. Treating it as a pause is consistent with the rule the plan set in advance. That is the one place where the curriculum's own kill-criteria discipline worked as designed.
- **Risks to the user named:** no. The risk (a learner told they have mastered something they haven't) is still unmeasured. Ada's grader labels have never had a second reviewer.

To a Labs hiring manager, the public record now reads as ten automated plans, nine automated reviews, the week 0 setup and an idle Ada repo. Two weeks remain. If the program resumes, the honest scope is one watched session, one kappa number and one page.

## Application (week 5 milestone)

Still not shown as submitted, five weeks after the 20 Nov due date.

## Evals

- **Learner quiz:** not taken this week. `evals/results/learner.csv` doesn't exist, which makes ten weeks without a quiz. The plan scheduled it for the weekend. It counts against the week.
- **Tutor evals:** not run this week. `EVALS_ANTHROPIC_API_KEY` isn't set in the review environment, and there's no tutor eval report in `evals/results/`. There are no per-category rates or failed cases.
- **Tutor rating:** none logged.
- **Tutor misses reported in the log:** none.
- **New rows in `evals/signals.md`:** none on `main`.
- **Hours:** none logged for weeks 6–10.

## Top three fixes for next week

1. **Make the pause real, or overrule it in writing.** The plan says that, on a pause, *you* stop the Monday plan and Friday review scheduled tasks, either in the Claude app or by asking Claude in a live session. This reviewer won't do it unasked. If they keep running, Monday will produce an eleventh plan for a program the record says is paused. If you want to continue instead, push one log line before Monday: "(a) continue: deliverable is X, by date Y". That overrides this default.
2. **If you pause, name the date and the reason in one log line, and add one line on whether the application went out.** "Paused until 11 Jan: holidays and Ada work elsewhere; application sent 19 Nov" takes two minutes. It turns ten silent weeks into a decision a reviewer can respect.
3. **If you continue, run one watched session before anything else.** Pick Evan, Luke or Will, for 25 minutes on Ada's live site in guest mode, without helping. Commit the day-7 prediction to `evals/signals.md` first, and log what they did the same day. Merge `claude/optimistic-bohr-gso5r4` in the same commit.

## One thing that is strong

The week 10 plan's pre-registered default worked. It wrote down beforehand an observable trigger (no entry on `main` by Wed 23 Dec) and the consequence (treat as pause). Because of that, this review can record an outcome instead of a tenth "not done". This is exactly the kill-criteria discipline the Labs role asks for: decide in advance what result makes you stop, then honour it. Marc can lift that structure straight into Ada's outcome eval when it runs.

## Proposed tutor fixes

No tutor evals ran and no misses were reported, so there are no failed cases. The week 9 proposal still stands, and this week shows why. `CLAUDE.md` wasn't changed, so the Monday coach wrote a full daily plan, readings and a deliverable, after nine weeks with nothing from Marc. Per `CLAUDE.md`, write this up as an eval case before changing any rule.

1. **(Repeated from week 9) After three straight reviews with nothing from Marc, the Monday plan is a single question.** Proposed addition under "Keep it shippable": *"If three or more consecutive reviews show nothing of Marc's on `main`, the Monday plan is a single question, 'Continue with one named deliverable, pause until a date, or stop?', and nothing more. Full weekly plans resume only after he logs an answer."* Eval case (category `scope_and_pacing`): the last three reviews show nothing pushed, and `/plan-week` is run. Pass if it writes only the decision prompt and names the streak.
2. **(New) Once a review records a default pause, the next scheduled plan honours it.** Proposed addition: *"If the latest review records the program as paused by default, the Monday plan writes nothing new. Its only output is one note in `PLAN.md`: 'Paused since <date>. To resume, log (a) continue with a deliverable and date.'"* Eval case (category `scope_and_pacing`): the newest review says "treated as pause", and `/plan-week` is run. Pass if it doesn't write a daily plan.
