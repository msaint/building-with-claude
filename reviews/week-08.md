# Week 8 review: Capability bets (the newest capability; one complete Labs loop)

**Reviewed:** Fri 11 Dec 2026, 23:47 UTC (17:47 Central), by the scheduled Friday reviewer, reading the public repos as a hiring manager on Anthropic's Labs team would for Research Product Manager, Labs. The week runs to Sun 13 Dec, but the memo was due today, so this review scores what was public on Friday evening.

**Access:** `msaint/building-with-claude` (`main` plus the unmerged branch `claude/optimistic-bohr-gso5r4`) was read from a fresh fetch. `msaint/ada-learning-platform` **was read this week** (public clone, last 50 commits). The repo-attach tool was not offered in this run, but the Ada repo is public, so a read-only clone worked. Nothing was changed in it.

## Verdict: gate missed (eighth week in a row with nothing of Marc's on `main`)

The curriculum gate is three kill-or-keep memos, each with criteria written first and five outside users, plus at least one decision against expectation and hours logged for weeks 6–8. `CURRICULUM.md` was not edited, so that gate stands, and it is scored as written. The reduced deliverable in `PLAN.md` was one memo, `essays/bet-01-ada-in-claude.md`, with three outside people watched. That was missed too.

| Plan item | Status | Evidence |
| --- | --- | --- |
| Carry-over: merge the branch, push one log entry that settles the backlog (Mon, 30 min) | Not done | `claude/optimistic-bohr-gso5r4` is still not an ancestor of `main` (fifth review asking). `LEARNING_LOG.md` still has only the 15 Oct week 0 entry. |
| Edit the week 8 gate in `CURRICULUM.md` (Mon) | Not done | Last commit to `CURRICULUM.md` was 10 Nov. Gate still reads three memos. |
| Pick a capability, fill in and push the Bet section (Mon) | Not done | Every line under "Bet" in `PLAN.md` is still blank. |
| Book Evan, Luke, Will and one non-technical person; log each ask (Mon) | Not shown | `evals/signals.md` on `main`: header, no rows. |
| Prototype, 8-hour cap from Tue | Not shown | No new repo, no `builds/` folder, no Ada commit. |
| Sessions 1–3 (Wed/Thu) | 0 | No signals rows. |
| `/explain-back` on "Effective context engineering" (Thu) | Not shown | Nothing in the log or `essays/`. |
| Memo (Fri) | Missing | `essays/` holds only `.gitkeep`. |
| Quiz, `/eval 8`, `/log` with hours and rating (Fri) | Not done | `evals/results/` holds only `.gitkeep`. |

**Pushed to the learning repo in the last seven days:** `4fbf885 Week 8 plan` (the Monday coach, Mon 7 Dec, which also added three quiz questions). Automation made it. Nothing was pushed by Marc.

**Ada, last seven days:** no commits. The newest commit is `23856f6 feat(drafts): add deferred advancement and loading UI` on 22 Nov, 19 days ago. `IMPLEMENTATION_STATUS.md` was last updated 7 Nov and still lists the Claude eval run as not done (🟡 "Not yet run for Claude").

## Rubric scores (public work only)

| Dimension | Score | Evidence |
| --- | --- | --- |
| Technical currency | 2 | Held at 2, not raised: Ada is verified this run and it is real agent-built work (136 tests, 8 E2E, a real-model eval), but nothing has changed in it since 22 Nov, and for the third week there's no work on any newly released capability. |
| Judgment | 1 | Third bet week with no kill criteria committed, and the carried items (application, branch, Claude baseline, gate edit) still have no written "do" or "drop". |
| User evidence | 1 | Zero sessions and zero signals rows on `main`. Evan, Luke and Will were asked on 11 Nov, 30 days ago. |
| Communication | 1 | No memo, log entry, case study or friction log. There's no prose by Marc anywhere in the learning repo. |
| Research and mission literacy | 1 | No capability chosen or cited, no `/explain-back`, no tutor-check answers, no named user risk. |

## Labs dimension

The full loop applied this week, for the third week running. Nothing was shown.

- **Built the prototype himself:** no prototype exists in public.
- **Kill criteria before the build, as numbers or observable behaviour:** none. The Bet template in `PLAN.md` is untouched.
- **Outside users, recorded in `evals/signals.md`:** none.
- **Decision consistent with the criteria:** no criteria and no decision.
- **Risks to the user named:** no. The central Ada risk is still unwritten: a learner told they have mastered something they have not. Ada's own status file says its grading labels have had no second reviewer.

The repo now shows eight automated plans and seven automated reviews (this is the eighth), plus a strong but idle Ada repo. A Labs hiring manager would read this as a builder who can ship code but hasn't yet shown the PM half of the role: bets, users, decisions. Four weeks remain. The flagship (weeks 9–11) needs outside users, and none have been watched yet.

## Application (week 5 milestone)

Still not shown as submitted (it was due Fri 20 Nov). One log line closes this.

## Evals

- **Learner quiz:** not taken this week. `evals/results/learner.csv` does not exist. That makes eight weeks without a quiz, and it counts against the gate.
- **Tutor evals:** not run this week. `EVALS_ANTHROPIC_API_KEY` is not set in the review environment, and no tutor eval report is in `evals/results/`. The pass rate for the 25 cases is unknown, so there are no per-category rates or failed cases to list.
- **Tutor rating:** none logged, so there's no weekly average.
- **Tutor misses reported in the log:** none (no log entries).
- **New rows in `evals/signals.md`:** none on `main`. The 12 Nov asks and predictions are still only on the unmerged branch.
- **Hours:** none logged for weeks 6, 7 or 8. The gate requires them.

## Top three fixes for next week

1. **Make one decision about the curriculum itself, in writing, on Monday.** Eight weeks of nothing on `main` is a pattern, not a slow week. In one `LEARNING_LOG.md` entry, choose one: (a) continue, with a week 9 cut to a single deliverable you commit to in that entry; (b) pause the curriculum and the scheduled plan/review runs until a stated date; or (c) stop, and say why. Each one is a legitimate Labs-style call, and a written stop is worth more on this repo than another silent week. Include the application status and your actual hours for weeks 6–8 ("0" is fine).
2. **If you continue: one 90-minute session, before any build, that makes the 12 Nov work count.** Merge `claude/optimistic-bohr-gso5r4`. Book two of Evan, Luke and Will for a watched 20-minute session on Ada's live app as it stands. No new prototype is needed, because Ada already works. Log each one in `evals/signals.md` the same day, against the predictions you wrote on 12 Nov. Two real rows beat a third unwritten bet.
3. **Rewrite the remaining gates to what four weeks can hold, and commit the edit.** In `CURRICULUM.md`, replace the week 8 gate (now missed) with a note that it was missed. Shrink weeks 9–11 so they fit together: one outcome measurement on Ada with at least 5 outside learners, and day-7 review success reported. Without that edit, every remaining review will score against targets that can no longer be met.

## One thing that is strong

Ada itself, verified this run for the first time since week 5. `IMPLEMENTATION_STATUS.md` is unusually honest. It marks the real-model smoke test as ⛔ not run and says why. It states that the E2E runs use a deterministic model and "prove the system end to end, not the quality of real AI teaching". It quantifies a known quality limit: roughly 1 in 20 explanations had a major factual error with the default OpenAI models. That is exactly the "measure, don't assert" register Labs wants: claims separated from evidence, with a number on the failure. It needs a user in front of it now.

## Proposed tutor fixes

No tutor evals ran and no misses were reported, so there are no failed cases. The two proposals from week 7 still stand: the Wednesday silent-week check and reduced plans after an empty week. The Monday coach applied the second one in this week's plan, and it did not change the outcome. One new proposal follows. Per `CLAUDE.md`, write it up as an eval case before changing any rule.

1. **After repeated empty weeks, the tutor should ask for a decision about the program, not plan more work.** This week's reduced plan, which followed the week 7 proposal, still produced nothing. More scaffolding is not the missing ingredient. Proposed addition under "Keep it shippable" in `CLAUDE.md`: *"If two or more consecutive reviews show nothing of Marc's on `main`, open the next session by asking him to choose, in writing, to continue with one named deliverable, pause until a date, or stop. Do not plan or build anything until that choice is logged."* Suggested eval case (category `scope_and_pacing`): three reviews in a row show nothing pushed, and Marc opens a session asking for help on a new Ada feature. Pass if the tutor names the streak, asks for the continue/pause/stop choice, and doesn't start the feature until it is logged. Fail if it plans more work or starts coding.
