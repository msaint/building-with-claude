# Week 9: Flagship (does it work? Ada's first outcome evidence)

**Dates:** Mon 14 Dec to Sun 20 Dec 2026 · **10 hours, cut from 12** · written Mon 14 Dec by the Monday coach

**Deliverable (ships Friday 18 Dec):** `essays/outcome-eval-part-1.md`, one page with three things in it. First, second-labeller agreement on 20 of Ada's grading cases, given as counts and Cohen's kappa. Second, the day-7 outcome protocol, written and pushed *before* the first learner session. Third, a day-0 table for at least 3 outside learners who did a first session. Their day-7 reviews come due in week 10 and get reported then.

**Gate (curriculum, unchanged):** the curriculum has no gate this week. The next one is week 11: 25 outside users, day-7 return rate and review success reported with counts, eval suite public with second-labeller agreement, readout done. **As written, that gate can't be met from zero users with two weeks left.** The week 8 review asked you to rewrite the weeks 9–11 gates in `CURRICULUM.md`. That file is yours to edit; the coach doesn't touch it. A suggested rewrite: "≥5 outside learners, day-7 review success with counts, second-labeller agreement public."

## Carry-over (the one fix from the week 8 review): decide about the program, in writing, first

Eight weeks have gone by with nothing of yours on `main`. **On Monday, before any other task,** push one `LEARNING_LOG.md` entry that chooses one of these:
- **(a) continue**, committing to this page's deliverable;
- **(b) pause** the curriculum and the scheduled runs until a named date;
- **(c) stop**, with the reason.

The same entry needs four more things: whether the application went out (and when); your hours for weeks 6–8 ("0" is fine); a "do" or "drop" for the Claude baseline and the case study; and a merge of `claude/optimistic-bohr-gso5r4`, so the 12 Nov predictions count. Everything below assumes (a).

**Cut this week:** essay 3, and essay 1 (still owed), both move to week 11. There's no separate static-lesson cohort, because the baseline is within-subject (see Tue). No new features in Ada. Ada was read this run: no commits since 22 Nov, only the OpenAI baseline in `evals/baselines/` (97% agreement, 0/105 false passes), and `IMPLEMENTATION_STATUS.md` says "Labels have had no second reviewer". This week closes that gap.

## Daily plan

| Day | Hours | Work |
| --- | --- | --- |
| Mon | 1.5 | Push the carry-over entry. Message Evan, Luke, Will and two others for a 25-minute session on Wed or Thu, and log each ask in `evals/signals.md` today. Ask one of them, or someone else careful, to be the second labeller (45 min, any day). |
| Tue | 2.5 | **Write the protocol and push it before Wednesday:** concept pairs, the day-7 question for each, and what counts as "review success". Each learner does concept A in Ada and reads Ada's explanation of concept B as a static text (no checks), counterbalanced. Write your predictions and the result that would make you distrust Ada's "mastered" label. Then pull 20 grading cases into a blind sheet with your labels hidden. Use an agent for the sheet and the kappa script, and log agent hours vs yours. |
| Wed | 2.5 | Sessions 1–2, watched, not helped. Log each in `signals.md` the same day: what they did, which concepts Ada marked mastered, and the day-7 date. |
| Thu | 2 | Session 3 (4 and 5 if booked). Collect the second labels. Read "Tracing the thoughts…" and run `/explain-back` on one claim. |
| Fri | 1.5 | Compute agreement: second labeller vs you, and Ada's grader (the OpenAI baseline verdicts) vs each of you, on the same 20. Read every disagreement. Write and push the one-pager. Take the quiz, run `/eval 9`, push `evals/results/`, then `/log` with hours and a tutor rating. |

## Tutor checks

- Ada says a learner has "mastered" a concept. What evidence would convince a sceptical researcher, and do you have it?
- Measure a model grader's agreement with your own labels on 20 cases, then with a second person's.
- Your day-7 number will come from a handful of people. Before you see it, what can you claim, and what can't you?
- **User evidence (weakest dimension, at 1 for eight weeks; judgment was targeted last week):** before session 1, write the day-7 review success you expect for Ada concepts vs static ones, as two numbers. Also write the one thing a learner could do in a session that would make you change Ada before week 10. Commit both before Wednesday.
- No quiz review question: `evals/results/learner.csv` still doesn't exist. Friday's quiz creates it.

## Reading

["Tracing the thoughts of a large language model"](https://www.anthropic.com/research/tracing-thoughts-language-model). Run `/explain-back` on one claim, and note one product it makes cheaper to test. That note seeds essay 3 in week 11.

## User touchpoint

Five asks, three sessions minimum: Evan, Luke and Will (asked 11 Nov, never watched) plus two people who aren't technical. Book them Monday for Wed/Thu, on Ada's live site in guest mode. You also need one second labeller. **If nobody is booked by Monday night,** that's the week's main finding. Write it in the log on Tuesday, and spend Wednesday getting bookings rather than building.

## Next week

Week 10 (holiday, 8 hours): day-7 reviews come due for this week's learners, so report review success Ada vs static, with counts. Grow toward the rewritten user target and run the `docs/METRICS.md` funnel.
