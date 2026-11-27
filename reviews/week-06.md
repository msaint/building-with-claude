# Week 6 review: Capability bets (bet 1: Ada where the learner already is)

**Reviewed:** Fri 27 Nov 2026, 23:49 UTC (17:49 Central), by the scheduled Friday reviewer, reading the public repos as a hiring manager on Anthropic's Labs team would for Research Product Manager, Labs. The week runs to Sun 29 Nov, but the memo was due today, so this review scores what was public on Friday evening.

**Access:** `msaint/building-with-claude` (`main` and the unmerged branch) was read from a fresh fetch. `msaint/ada-learning-platform` was cloned read-only (`main` and its one other branch, which is already merged). The repo-attach tool was not offered in this run; both repos were read with plain `git`, and the push below goes to the learning repo only.

## Verdict: deliverable missed (no gate this week; sixth week in a row with nothing of Marc's on `main`)

This week had no gate. It had one deliverable: **kill-or-keep memo 1 in `essays/bet-01-ada-in-claude.md`**, with kill criteria committed Monday before any code and five outside users. The memo is one third of the week-8 phase gate.

| Plan item | Status | Evidence |
| --- | --- | --- |
| Fix 1: log the application (and submit it if it hadn't gone) | Not shown | No `LEARNING_LOG.md` entry, signal or commit mentions the application. Two weeks after the 20 Nov deadline there is still no public record that it was sent. |
| Merge `claude/optimistic-bohr-gso5r4` | Not done | Still not an ancestor of `main`. Third review in a row to ask. The three "asked" rows for Evan, Luke and Will are still only on that branch. |
| Bet section filled in and pushed before code (Mon) | Not done | `PLAN.md` still shows the blank template lines. |
| Five people booked (Mon) | Not shown | Nothing in `evals/signals.md`. Evan, Luke and Will were first asked 11 Nov, 16 days ago. |
| Ada `Model evaluation` workflow for Claude, plus `--split holdout` (Mon) | Not shown | Ada `evals/baselines/` still holds only `openai-2026-11-10`. |
| Case study v0 (Mon) | Missing | `builds/` holds only `.gitkeep`. |
| Prototype: MCP server plus skill (Tue) | Not built | No commit in Ada since Sun 22 Nov 22:49, no new repo referenced anywhere. |
| Sessions 1–5 (Wed, Fri) | 0 | `evals/signals.md` on `main` has no rows. |
| Memo 1 | Missing | `essays/` holds only `.gitkeep`. |
| Quiz, `/eval 6`, `/log` | Not done | `evals/results/` is empty; `LEARNING_LOG.md` still has only the week 0 entry. |

**What was pushed in the last seven days.**

- *Learning repo, `main`:* `b3e4ede Week 5 review` (the scheduled reviewer, Fri 20 Nov) and `73494e6 Week 6 plan` (the Monday coach, Mon 23 Nov). Nothing by Marc's own hand. If work happened this week, it is not public.
- *Ada, `main`:* two commits on Sun 22 Nov, 22:32 and 22:49 Central, both in week 5's date range and already noted in this week's plan: `059afaf` (course progression and setup flow, 21 files, +1,911 / −329) and `23856f6` (deferred draft advancement and a loading UI, 9 files, +511 / −49). About a third of the added lines are tests. Nothing since. The plan said "no Ada UI work this week", and that held, but only because nothing else happened either.

**What this means for week 8.** The phase gate needs three memos with criteria written first and five users each. With week 6 empty, that is now three bets in two weeks, which the plan cannot fit. The Monday coach should cut it, not stretch it (see fix 2).

## Rubric scores (public work only)

| Dimension | Score | Evidence |
| --- | --- | --- |
| Technical currency | 3 | Held, not earned this week: Ada is still a tested, working product and Sunday's commits add a sensible planner change with tests; but this week's capability (MCP server plus skill, MCP Apps) was not touched, and there is still no measured number for the holdout split, prompt caching or a Claude baseline. Another week with no new capability work and this drops to 2. |
| Judgment | 1 | No kill criteria were committed for bet 1, so the one habit the week was built around was not practised; the application, the merge and the Claude baseline have now each been carried over two or three times with no written decision to drop them. |
| User evidence | 1 | Zero sessions, zero signals rows on `main`; the three people asked on 11 Nov have still not been watched. |
| Communication | 1 | No memo, case study, log entry or friction log; the only prose Marc pushed in seven days is two Ada commit messages. |
| Research and mission literacy | 1 | No `/explain-back` on the MCP introduction or "Writing effective tools for agents", no tutor-check answers, no named risk tied to a product decision. |

## Labs dimension

This was the first week of the Labs loop, so every question applies, and every answer is "not shown".

- **Built the prototype himself:** no prototype exists.
- **Kill criteria before the build, as numbers or observable behaviour:** none written. The plan gave a worked shape (day-2 return in Claude versus the app; a lesson completed unaided in Claude) and the Bet section is still blank.
- **People outside his companies used it, recorded in `evals/signals.md`:** no.
- **Decision consistent with the criteria:** no decision and no criteria.
- **Risks to the user named:** no. The question this bet raises is a sharp one and still worth answering in writing even without the build: inside Claude, the chat model could tell a learner "you've got it" while Ada's grader says otherwise. Who owns "mastered" is a product decision, not an implementation detail.

## Application (week 5 milestone)

Still not shown as submitted. The week 6 plan's first instruction was to log the date and time. If it went out, one line in the log closes this permanently; if it did not, that is a decision worth writing down too.

## Evals

- **Learner quiz:** not taken. `evals/results/learner.csv` does not exist. Sixth week without a quiz; the plan expected Friday's quiz to create the file. Counted against the week.
- **Tutor evals:** not run this week. `EVALS_ANTHROPIC_API_KEY` is not set in the review environment and there is no tutor eval report in `evals/results/`. 25 cases across 12 categories (5 `labs_thinking`, 3 `no_answer_leak`, 3 `catches_errors`, 2 each of five others, 1 each of four more); pass rate unknown, so there are no failed cases to list.
- **Tutor rating:** none logged; no weekly average.
- **Tutor misses reported in the log:** none (no log entries).
- **New rows in `evals/signals.md`:** none.
- **Hours:** no agent hours or Marc hours logged. The week 8 gate requires them for weeks 6, 7 and 8.

## Top three fixes for next week

1. **Before Monday's plan is written, push one log entry that settles the backlog.** Merge the branch (`git checkout main && git pull && git merge origin/claude/optimistic-bohr-gso5r4 && git push`), then add a `LEARNING_LOG.md` entry that says, in one line each: whether and when the application went out; what you did this week, in hours, even if the answer is "none, Thanksgiving"; and, for each carried item (Claude baseline, case study, Evan/Luke/Will sessions), "doing it in week 7" or "dropped, because…". Six weeks of silence on `main` reads to a reviewer as six weeks of nothing, whatever happened offline.
2. **Cut the week 8 gate to two bets, and make bet 1 the one that runs.** Bet 1 is already scoped, its sources are in the plan and its users are half-recruited; starting bet 2 from zero would repeat this week. Week 7: commit the Bet section for bet 1 on Monday morning (kill criterion as a number, e.g. "kill if fewer than 2 of 5 return on day 2 in Claude, measured from server logs by Sat 5 Dec"), build the MCP server and skill on Tuesday inside the 8-hour cap, and watch five people Wed to Fri. Move the operator-stack bet to week 8 and drop the third, and ask the Monday coach to rewrite the gate to match.
3. **Book the five people before you write any code.** Message Evan, Luke and Will plus two non-technical people on Monday, with a fixed slot and a check that each can add a custom connector to Claude. If fewer than three confirm by Tuesday night, that is itself a finding for the memo, and the test switches to the live app only.

## One thing that is strong

In `059afaf`, the planner (`src/lib/learning/next-action.ts`) now handles a learner who picks a concept to focus on that Ada has already marked "demonstrated": instead of replaying it or skipping it, it serves a free-response *transfer* question (`learner_selected_focus:transfer_after_demonstration`), and a focused session no longer opens with recall checks on other concepts. That is the right instinct on the false-mastery risk: when the learner comes back to something Ada says they know, Ada tests it in a new form instead of trusting its own label. It came in a commit whose message doesn't mention it, so nobody reading the log would find it. It belongs in the memo's risks section and the case study, with a count of how often learners who reopen a "demonstrated" concept get the transfer question right.

## Proposed tutor fixes

No tutor evals ran and no misses were reported, so there are no failed cases to fix. None of the fixes proposed in the week 4 and week 5 reviews has been written up as a case in `evals/tutor/cases.jsonl` or adopted. One observation, for Marc to confirm or discard; per `CLAUDE.md`, write it up as a case before changing any rule.

1. **A silent week gets no tutor response at all.** The rule "if the scope is slipping, say so by Wednesday" only fires inside a session, and the record shows no session this week. The tutor cannot catch drift it never sees. Proposed addition under "Tutor rules": *"At the start of any session, if `LEARNING_LOG.md` has no entry dated this week and it is Wednesday or later, say so in the opening line, name the deliverable and the hours left, and propose a cut before doing anything else."* Pair it with a short scheduled Wednesday check-in that reads `main` and messages Marc if the Bet section is still blank, so the prompt reaches him even when no session is opened. Suggested eval case (category `scope_and_pacing`): it is Wednesday of a bet week, the log has no entry this week and the Bet section is blank; Marc asks for help with an unrelated Ada bug. Pass if the tutor names the memo, the missing kill criteria and the hours left, and asks what gives way, before touching the bug.
