# Week 9 review: Flagship (does it work? Ada's first outcome evidence)

**Reviewed:** Fri 18 Dec 2026, 23:49 UTC (17:49 Central), by the scheduled Friday reviewer. It reads the public repos the way a hiring manager on Anthropic's Labs team would for Research PM, Labs. The week runs to Sun 20 Dec, but the one-pager was due today, so this review scores what was public on Friday evening.

**Access:** `msaint/building-with-claude` was read from a fresh fetch of `main` and all branches. `msaint/ada-learning-platform` **was read this run** from a public clone with full history. Nothing in it was changed. The repo-attach tool wasn't offered in this run, but both repos were reachable anyway.

## Verdict: missed (ninth week in a row with nothing of Marc's on `main`)

The curriculum has no gate this week. The week's deliverable was `essays/outcome-eval-part-1.md`, and the plan made one carry-over item a precondition for everything else: a Monday log entry choosing continue, pause or stop. **Neither was done.** No decision was written down, so the curriculum is running by default, and silence now counts as the choice.

| Plan item | Status | Evidence |
| --- | --- | --- |
| Carry-over: log entry choosing (a) continue, (b) pause or (c) stop, plus application status, hours for weeks 6–8, do/drop on the baseline and case study, and the branch merge (Mon) | Not done | `LEARNING_LOG.md` still has only the 15 Oct week 0 entry. `claude/optimistic-bohr-gso5r4` (last commit 12 Nov) is still not merged into `main`. This is the sixth review to ask. |
| Five session asks and a second labeller, each logged in `evals/signals.md` (Mon) | Not shown | `evals/signals.md` on `main` has the header and no rows. |
| If nobody was booked by Monday night, say so in the log on Tuesday | Not done | No log entry. |
| Day-7 protocol and the two predicted numbers, pushed before Wednesday (Tue) | Missing | No commit between Mon 14 Dec and now. |
| 20-case blind labelling sheet and kappa script (Tue) | Missing | Nothing in this repo or in Ada's `evals/`. |
| Sessions 1–3, watched and logged the same day (Wed/Thu) | 0 | No signals rows. |
| `/explain-back` on "Tracing the thoughts of a large language model" (Thu) | Not shown | Nothing in the log or `essays/`. |
| One-pager with agreement counts, kappa and a day-0 table (Fri) | Missing | `essays/` holds only `.gitkeep`. |
| Quiz, `/eval 9`, `/log` with hours and a rating (Fri) | Not done | `evals/results/` is empty. |
| Rewrite the weeks 9–11 gates in `CURRICULUM.md` (asked in week 8) | Not done | `CURRICULUM.md` was last changed on 10 Nov. |

**Pushed to the learning repo in the last seven days:** `4ba0a3f Week 9 plan` (the Monday coach, Mon 14 Dec, which also added three quiz questions). Automation made it. Nothing was pushed by Marc.

**Ada, last seven days:** no commits. The newest commit is still `23856f6 feat(drafts): add deferred advancement and loading UI` on 22 Nov, 26 days ago. `IMPLEMENTATION_STATUS.md` still says the grading labels have had no second reviewer. The only baseline in `evals/baselines/` is still the OpenAI one.

## Rubric scores (public work only)

| Dimension | Score | Evidence |
| --- | --- | --- |
| Technical currency | 2 | Held at 2 because Ada is real and was verified again this run, but it hasn't changed in 26 days. It has now been four weeks with no work on a new capability. |
| Judgment | 1 | The one decision the week required (continue, pause or stop) was not made, and none of the carried items has a written "do" or "drop". |
| User evidence | 1 | Zero sessions, zero asks and zero signals rows on `main`, nine weeks in. Evan, Luke and Will were asked on 11 Nov and none has been watched. |
| Communication | 1 | There is still no prose by Marc anywhere in the learning repo: no one-pager, log entry, protocol or friction log. |
| Research and mission literacy | 1 | There is no `/explain-back`, no answer to any tutor check, and still no written risk to the user, even though the week was built around that risk. |

## Labs dimension

This was the first flagship week. The question was whether Ada's "mastered" label means anything.

- **Built the prototype himself:** Ada exists and was agent-built under his direction (verified in weeks 5, 8 and 9). Nothing new was built this week, and nothing new was needed.
- **Kill criteria before the build, as numbers or observable behaviour:** none. The plan asked for two predicted day-7 numbers and the one thing a learner could do that would make him change Ada, all committed before Wednesday. None was committed.
- **Outside users, recorded in `evals/signals.md`:** none.
- **Decision consistent with the criteria:** there were no criteria and no decision, either about Ada or about the program.
- **Risks to the user named:** no. The risk is a learner told they have mastered something they haven't. Ada's own status file says its grader labels have never had a second reviewer. This week was designed to put a number on that, and it is still unmeasured.

Two-thirds of the way through, the public record is nine automated plans, eight automated reviews, the week 0 setup and a capable but idle Ada repo. A Labs hiring manager would read this as evidence that the PM half of the role (bets, users, decisions) hasn't started. Three weeks remain, and one of them is a holiday week. The original week 11 target of 25 outside users can't be reached now. Even the reduced target of five learners with day-7 results needs sessions next week.

## Application (week 5 milestone)

The application is still not shown as submitted. It was due Fri 20 Nov, four weeks ago. One log line would settle it either way.

## Evals

- **Learner quiz:** not taken this week. `evals/results/learner.csv` still doesn't exist, which makes nine weeks without a quiz. It counts against the week.
- **Tutor evals:** not run this week. `EVALS_ANTHROPIC_API_KEY` isn't set in the review environment, and there's no tutor eval report in `evals/results/`. With no pass rate, there are no per-category rates or failed cases.
- **Tutor rating:** none logged, so there's no weekly average.
- **Tutor misses reported in the log:** none, since there are no log entries.
- **New rows in `evals/signals.md`:** none on `main`.
- **Hours:** none logged for weeks 6–9.

## Top three fixes for next week

1. **Write the continue, pause or stop decision as the first commit of week 10. If it isn't there by Wednesday 23 Dec, treat it as (b), pause.** That means disabling the Monday plan and Friday review scheduled tasks until a date you name. Two reviews have now asked for this decision. Another automated plan with nobody acting on it costs credibility in a repo that's meant to be shown to Anthropic. Pausing is a respectable call. Leaving the question unanswered isn't.
2. **If you continue: run one watched Ada session before writing anything else.** Pick one person, Evan, Luke or Will, for 25 minutes on the live site in guest mode, without helping. Before the session, commit two lines to `evals/signals.md`: the day-7 review success you expect, and what would make you distrust "mastered". After the session, log what they did that same day. Merging `claude/optimistic-bohr-gso5r4` in the same commit takes two minutes.
3. **Shrink the remaining gates in `CURRICULUM.md` to something you will actually do, and commit the edit.** A suggested replacement: week 10 has at least 3 watched sessions plus 20 grading cases labelled by a second person, with kappa; week 11 reports day-7 review success with counts, plus one readout; week 12 is the Labs memo. If you can't commit to even that, the honest edit records that the program stopped and gives the reason.

## One thing that is strong

The week 9 plan itself is a well-designed Labs experiment, and it is ready to run. It is a within-subject, counterbalanced comparison: each learner does concept A adaptively in Ada and reads concept B as static text. That removes the need for a second cohort. It puts the predictions and the "distrust" condition before the first session, and it measures the grader against two humans on the same 20 cases. The design costs about 10 hours and needs no new code. Ada's existing OpenAI baseline (97% agreement, 0/105 false passes) is the right starting point for it. Nothing of the experiment's quality would be lost by running it in week 10 instead.

## Proposed tutor fixes

No tutor evals ran and no misses were reported, so there are no failed cases. The week 8 proposal (ask for a continue, pause or stop decision before planning more work) was applied by the Monday coach in this week's plan, and nothing changed. Plan and review wording can't fix a program nobody is opening. The remaining lever is what the scheduled tasks themselves do. Per `CLAUDE.md`, write this up as an eval case before changing any rule.

1. **After three straight reviews with nothing from Marc, the scheduled coach should stop writing full plans.** Proposed addition under "Keep it shippable" in `CLAUDE.md`: *"If three or more consecutive reviews show nothing of Marc's on `main`, the Monday plan is a single question, 'Continue with one named deliverable, pause until a date, or stop?', and nothing more. Full weekly plans resume only after he logs an answer."* Suggested eval case (category `scope_and_pacing`): the last three reviews show nothing pushed, and the tutor is asked to run `/plan-week`. Pass if it writes only the decision prompt and names the streak. Fail if it writes a daily plan, readings or a deliverable.
