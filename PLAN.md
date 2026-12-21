# Week 10: Flagship (do people come back? Run the week 9 experiment, smaller)

**Dates:** Mon 21 Dec to Sun 27 Dec 2026 · **holiday week: 7 hours, cut from the curriculum's 8** · written Mon 21 Dec by the Monday coach

**Deliverable (ships Wed 23 Dec, before the holiday; Sun 27 Dec at the latest):** `essays/outcome-eval-part-1.md`, one page with three things in it. First, a day-0 table for at least 3 watched outside sessions on Ada's live site. Second, second-labeller agreement on 20 grading cases, as counts and Cohen's kappa. Third, Ada's current funnel from the `docs/METRICS.md` queries, as raw counts. The day-7 reviews for these learners fall due on 28–30 Dec and get reported in week 11.

**Gate (curriculum, unchanged):** the curriculum has no gate this week. The next one is week 11: "25 outside users, day-7 return rate and review success reported with counts, eval suite public with second-labeller agreement, readout done." That can't be met from zero sessions. The last two reviews asked you to rewrite it in `CURRICULUM.md`, which is your file to edit. The week 9 review suggests a rewrite: week 10 is ≥3 watched sessions plus 20 cases labelled by a second person with kappa; week 11 is day-7 review success with counts plus one readout; week 12 is the Labs memo.

## Carry-over (the one fix from the week 9 review): continue, pause or stop, as your first commit

Ten weeks have passed with nothing of yours on `main`. **The first push this week is a `LEARNING_LOG.md` entry that picks one option:** (a) continue, committing to this page's deliverable; (b) pause until a named date; (c) stop, with the reason. Add one line on whether the application went out. **If no entry is on `main` by Wed 23 Dec, Friday's review treats it as (b), pause.** In that case, pause the Monday plan and Friday review scheduled tasks yourself, or ask Claude to do it in a live session. Nothing below applies unless you choose (a).

**Cut:** the 25-user target, the "one change shipped from the data" (you need data first), essays 1 and 3, the Claude baseline, the case study, and any work on Ada's code. Ada was read this run. There have been no commits since 22 Nov. `evals/baselines/` holds only `openai-2026-11-10`, and `IMPLEMENTATION_STATUS.md` still says "Labels have had no second reviewer". Branch `claude/optimistic-bohr-gso5r4` holds your 12 Nov session predictions (9 lines of log and 13 of `signals.md`). Merge it on Monday so they count.

## Daily plan

| Day | Hours | Work |
| --- | --- | --- |
| Mon | 1.5 | Push the decision entry and merge the branch. Ask Evan, Luke, Will and two people who aren't technical for a 25-minute session on Tue or Wed, and log each ask in `evals/signals.md` today. Ask one careful person to be the second labeller (45 min). Then run the `docs/METRICS.md` funnel and return queries and paste the raw counts into the log. Zero is a result. |
| Tue | 2.5 | Before session 1, commit to `signals.md` the day-7 review success you expect (one number) and the one thing a learner could do that would make you distrust "mastered". Keep the week 9 within-subject design: concept A in Ada, concept B as static text, counterbalanced. Have an agent build the 20-case blind sheet and the kappa script, and log agent hours versus yours. Run sessions 1–2, watched and not helped, and log each the same day. |
| Wed | 2 | Session 3. Collect the second labels and compute kappa: second labeller vs you, and the OpenAI grader vs each of you. Read every disagreement. Write and push the one-pager. |
| Thu–Fri | 0 | Off (24–25 Dec). |
| Sat/Sun | 1 | Take the quiz, run `/eval 10`, push `evals/results/`, then `/log` with hours and a tutor rating. |

## Tutor checks

- Your day-7 number will come from 3 to 5 people. Before you see it, write what you can claim and what you can't.
- A change raises lesson completion but lowers day-7 review success. Do you ship it? Defend the decision with numbers.
- At step 20 of a long Ada tutoring session, what stays in context, and what gets summarised or dropped?
- **Communication (at 1 for nine weeks, with no prose of yours in the repo; user evidence and judgment were targeted in weeks 8 and 9):** write the one-pager's first three sentences before Tuesday's first session, as the claim you expect to make. On Wednesday, rewrite them so that a researcher could act on them after one read. Keep both versions in the commit.
- No quiz review question: `evals/results/learner.csv` still doesn't exist. This week's quiz creates it.

## Reading

[Claude's constitution](https://www.anthropic.com/constitution) and the [Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy). Run `/explain-back` on one constitution claim that bears on a tutor, such as honesty or not encouraging unhealthy reliance. Add a sentence on what it implies for a learner Ada wrongly marks as mastered. Writing: the outcome-eval one-pager above.

## User touchpoint

Five asks, three watched sessions minimum: Evan, Luke and Will (asked 11 Nov and never watched), plus two people who aren't technical. Use Ada's live site in guest mode, on Tue 22 or Wed 23 Dec. You also need one second labeller. **If nobody is booked by Monday night,** write that in the log on Tuesday as the week's finding, and spend Tuesday getting bookings.

## Next week

Week 11, 28 Dec to 3 Jan: day-7 reviews fall due for this week's learners, so report review success for Ada vs static, with counts. Do one 20-minute readout to an AI research or product person, and log it in `signals.md`.
