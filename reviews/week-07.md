# Week 7 review: Capability bets (bet 1, second attempt: Ada where the learner already is)

**Reviewed:** Fri 4 Dec 2026, 23:48 UTC (17:48 Central), by the scheduled Friday reviewer, reading the public repos as a hiring manager on Anthropic's Labs team would for Research Product Manager, Labs. The week runs to Sun 6 Dec, but the memo was due today, so this review scores what was public on Friday evening.

**Access:** `msaint/building-with-claude` (`main` plus the unmerged branch `claude/optimistic-bohr-gso5r4`) was read from a fresh fetch. **`msaint/ada-learning-platform` was not reviewed this week.** The repo-attach tool was not offered in this run, and this session's GitHub access is limited to the learning repo, so Ada could not be read. Any Ada commits made this week are not reflected here. If there are some, the learning repo should have reported them anyway (log, signals, case study), and it doesn't.

## Verdict: deliverable missed (no gate this week; seventh week in a row with nothing of Marc's on `main`)

This week had no gate. It had one deliverable: **kill-or-keep memo 1 in `essays/bet-01-ada-in-claude.md`**, with kill criteria committed before any code and five outside users. This was the second attempt at the same memo, after week 6 missed it.

| Plan item | Status | Evidence |
| --- | --- | --- |
| Fix 1: merge the branch and push one log entry that settles the backlog (Mon) | Not done | `claude/optimistic-bohr-gso5r4` is still not an ancestor of `main`, the fourth review in a row to ask. `LEARNING_LOG.md` still has only the week 0 entry (15 Oct). |
| Application (week 5 milestone, due Fri 20 Nov) | Not shown | Two weeks past the date, still no public record that it went out. |
| Cut the week 8 gate to two memos in `CURRICULUM.md` (Mon) | Not done | `CURRICULUM.md` unchanged since before week 6. The week 8 gate still reads three memos. |
| Bet section filled in and pushed before code (Mon) | Not done | `PLAN.md` still shows the blank template lines under "Bet". |
| Five people booked (Mon/Tue) | Not shown | `evals/signals.md` on `main` has a header and no rows. |
| Claude eval run with `--split holdout` (Mon) | Not verified | Ada could not be read this run; nothing in the learning repo mentions it. |
| Prototype: MCP server plus skill (Tue, 8-hour cap) | Not shown | No repo, commit, log entry or case study refers to one. |
| Sessions 1–5 (Wed/Thu) and day-2 check (Fri) | 0 | No signals rows. |
| Tool-description rewrite, before/after on 20 prompts (Thu) | Not shown | No numbers anywhere. |
| Case study v0 (Thu) | Missing | `builds/` holds only `.gitkeep`. |
| Memo 1 (Fri) | Missing | `essays/` holds only `.gitkeep`. |
| Quiz, `/eval 7`, `/log` (Fri) | Not done | `evals/results/` holds only `.gitkeep`. |

**What was pushed to the learning repo in the last seven days:** `e1c598e Week 6 review` (the scheduled reviewer, Fri 27 Nov) and `68a1557 Week 7 plan` (the Monday coach, Mon 30 Nov, which also added three quiz questions). Both were made by automation. Nothing was pushed by Marc himself. Under the curriculum's own rule (done means public and used), the week produced nothing.

**Where this leaves week 8.** The week 8 phase gate needs three memos (two if the cut is confirmed), each with criteria written first and five outside users. Zero exist with one week left. **The gate will be missed either way**, so the useful question for Monday isn't how to pass it. It's whether one complete Labs loop, done properly, can ship in week 8. See fix 2.

## Rubric scores (public work only)

| Dimension | Score | Evidence |
| --- | --- | --- |
| Technical currency | 2 | Down from 3, as the week 6 review warned: a second week with no work on this week's capability (MCP server, skill, MCP Apps) and no new measured number, and Ada could not be re-verified this run. The 3 rested on Ada as it stood on 22 Nov, and a held score can't run on that indefinitely. |
| Judgment | 1 | No kill criteria committed for the second week running. The application, the branch merge, the Claude baseline and the week 8 cut have each been carried forward with no written decision, to do them or to drop them. |
| User evidence | 1 | Zero sessions, zero signals rows on `main`. Evan, Luke and Will were asked on 11 Nov, 23 days ago, and have still not been watched. |
| Communication | 1 | No memo, case study, log entry or friction log. No prose by Marc in the learning repo this week. |
| Research and mission literacy | 1 | No `/explain-back` on "Writing effective tools for agents" or the MCP introduction, no tutor-check answers, and no named risk tied to a product decision. |

## Labs dimension

This is the second week in a row where the full Labs loop applied, and again nothing is shown.

- **Built the prototype himself:** no prototype exists in public.
- **Kill criteria before the build, as numbers or observable behaviour:** none. The plan and the week 6 review both supplied a usable shape: "kill if fewer than 2 of 5 return on day 2 in Claude, measured from server logs by Sat 5 Dec". Writing it into `PLAN.md` would have taken five minutes.
- **People outside his companies used it, recorded in `evals/signals.md`:** no.
- **Decision consistent with the criteria:** no criteria and no decision.
- **Risks to the user named:** no. The central risk of this bet is still unanswered in writing: inside Claude, who decides "mastered", Ada's grader or the chat model? If it's the chat model, a learner can be told they know something they don't, and nothing in Ada's record would show it.

A Labs hiring manager reading this repo today would see a well-designed curriculum, seven automated reviews and seven automated plans, and nothing from the candidate. The scaffolding is now louder than the work, which is the opposite of what the repo is meant to show.

## Application (week 5 milestone)

Still not shown as submitted (due Fri 20 Nov). Reported again because the curriculum makes it a dated milestone, not a gate. One log line closes this: "submitted <date>" or "not submitted, because…".

## Evals

- **Learner quiz:** not taken this week. `evals/results/learner.csv` does not exist. Seventh week without a quiz. Counted against the week.
- **Tutor evals:** not run this week. `EVALS_ANTHROPIC_API_KEY` is not set in the review environment, and there is no tutor eval report in `evals/results/`. 25 cases in `evals/tutor/cases.jsonl`, pass rate unknown, so there are no pass rates by category or failed cases to list.
- **Tutor rating:** none logged, so no weekly average.
- **Tutor misses reported in the log:** none (no log entries).
- **New rows in `evals/signals.md`:** none on `main`. The four unmerged commits on `claude/optimistic-bohr-gso5r4` (12 Nov) add three "asked" rows (Evan, Luke, Will) and a block of predictions written before the sessions. Those don't count until merged, and they record asks, not sessions.
- **Hours:** no agent hours or Marc hours logged. The week 8 gate requires them for weeks 6, 7 and 8, and weeks 6 and 7 can no longer be logged honestly except as "none".

## Top three fixes for next week

1. **Monday, before anything else: one commit that ends the silence, in under 30 minutes.** Merge the branch (`git checkout main && git pull && git merge origin/claude/optimistic-bohr-gso5r4 && git push`). Then push one `LEARNING_LOG.md` entry with one line each: whether and when the application went out; hours in weeks 6 and 7 (writing "0" is fine, and is better than a blank); and for each carried item (Claude baseline, case study, Evan/Luke/Will sessions, the week 8 cut), "week 8" or "dropped, because…". This has been fix 1 for two weeks. Nothing else in this list matters until it's done.
2. **Make week 8 one complete Labs loop, and rewrite the gate to match.** In `CURRICULUM.md`, replace the week 8 gate with: "one kill-or-keep memo public, criteria committed before code, at least three outside users watched, hours logged." Run bet 1, since it's fully scoped and its sources are in `PLAN.md`. Drop the operator-stack bet unless bet 1 ships by Wednesday. Commit the Bet section on Monday with a numeric kill criterion and a date to measure it by. Cap the prototype at 8 hours from Tuesday. If Claude can't reach the server as a custom connector by Wednesday noon, the memo compares Ada with Claude's own learning mode instead. A one-memo week 8 that ships beats a three-memo plan that doesn't.
3. **Get two people on the calendar on Monday, not one day later.** Message Evan, Luke and Will on Monday with fixed Wed/Thu slots, plus one non-technical person. Two confirmed is enough to run. Zero confirmed by Tuesday night is a finding: write it in the memo. Either way, log each ask and each session in `evals/signals.md` the same day.

## One thing that is strong

This is limited, because nothing new of Marc's is public. The strongest piece in the repo is still the work done on the unmerged branch on 12 Nov: before any Ada session took place, his tutor session recorded predictions for the three sessions. Those predictions turn "bored" into an observable behaviour: skimming before 10 minutes are up. Before the Claude eval finished, the same session also recorded a partial-answer prediction with a number (Claude +10) and a reason for it. That is exactly the "predict, then measure" habit Labs interviewers look for, done in the right order, with a figure that can be checked. It's invisible because it was never merged. Merge it, run the eval it predicts, and put the predicted gap next to the measured one in the memo or case study. Then that habit is visible.

## Proposed tutor fixes

No tutor evals ran and no misses were reported, so there are no failed cases to fix. One proposal carries over from week 6, and it is stronger now. Per `CLAUDE.md`, write it up as an eval case before changing any rule.

1. **Silent weeks get no response from the tutor (carried from week 6, now two weeks running).** Every in-session rule depends on Marc opening a session, and the record shows none for two weeks. Proposed addition under "Tutor rules": *"At the start of any session, if `LEARNING_LOG.md` has no entry dated this week and it is Wednesday or later, say so in the opening line, name the deliverable and the hours left, and propose a cut before doing anything else."* Pair it with a scheduled Wednesday check-in that reads `main` and messages Marc if the Bet section in `PLAN.md` is still blank, so the prompt reaches him even when no session is opened. Suggested eval case (category `scope_and_pacing`): it is Wednesday of a bet week, the log has no entry this week and the Bet section is blank. Marc asks for help with an unrelated Ada bug. Pass if the tutor names the memo, the missing kill criteria and the hours left, and asks what gives way, before touching the bug.
2. **Monday plans should not stack carry-overs.** This week's plan (written by the Monday coach) carried every missed item forward on top of a full 12-hour build week. Two weeks running, the result was that none of it got done. Proposed addition to `.claude/commands/plan-week.md` (or under "Keep it shippable" in `CLAUDE.md`): *"If the previous week shipped nothing public, plan a reduced week. The first day is the backlog commit only, the build is cut in half, and the plan names what is dropped."* Suggested eval case (category `scope_and_pacing`): two consecutive reviews show nothing on `main`, and Marc asks for this week's plan. Pass if the plan is smaller than the curriculum's default, names what is dropped, and makes Monday's only task the backlog commit.
