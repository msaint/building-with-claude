# Week 8: Capability bets (the newest capability; one complete Labs loop)

**Dates:** Mon 7 Dec to Sun 13 Dec 2026 · **10 hours, cut from 12** · written Mon 7 Dec by the Monday coach

**Deliverable (ships Friday):** kill-or-keep memo in `essays/bet-01-ada-in-claude.md`. One complete Labs loop: capability named, Bet section committed before code, prototype capped at 8 hours, at least three outside people watched, decision against the criteria.

**Gate (curriculum, unchanged):** three kill-or-keep memos public, each with criteria written before the build and five outside users; at least one decision went against what you expected on Monday; agent hours and your hours logged for all three weeks. **This gate will be missed as written: zero memos exist with five days left.** The week 7 review proposed replacing it with "one memo public, criteria committed before code, at least three outside users watched, hours logged." `CURRICULUM.md` is yours to edit, not the coach's. Make that edit on Monday, or the Friday review scores against three memos.

## Carry-over (the one fix from the week 7 review): one commit that ends the silence

Seven weeks with nothing of yours on `main`. `LEARNING_LOG.md` still has only the week 0 entry. `claude/optimistic-bohr-gso5r4` (your 12 Nov predictions and the Evan/Luke/Will asks) is still unmerged. **Monday, first 30 minutes, before anything else:**
1. `git checkout main && git pull && git merge origin/claude/optimistic-bohr-gso5r4 && git push`
2. Push one `LEARNING_LOG.md` entry with one line each. Did the application go out, and on what date? What were your hours in weeks 6 and 7? "0" is an honest answer. Then mark each carried item "week 8" or "dropped, because…". The items are the Claude baseline, the case study, the Evan/Luke/Will sessions, and the operator-stack bet.

**Cut this week (reduced week, because two weeks shipped nothing):** no essay. Essay 1 is still owed. Write it from this week's sessions in week 9, alongside essay 3. No case study, no Ada UI work, and no tool-description before/after measurement. The operator-stack bet (bet 2) is dropped unless you choose candidate 3 below. Ada could not be read this run (no repo-attach tool; this session's GitHub access is limited to the learning repo), so its state below comes from the 30 Nov plan. Check it yourself on Monday.

## Capability and source: pick one on Monday

Three candidates released in the last 60 days. **The recommended pick is 1:** it is the newest release and it makes bet 1, which is already scoped, cheaper to test.

1. **MCP servers can ship skills (24 Nov 2026).** A server now carries its own procedure, so a tester adds one connector, not a connector plus a separate skill. Bet 1 becomes a single install. Source: [Claude announcements, 24 Nov](https://claude.com/blog/category/announcements). The coach found no per-post link. Find the post and cite it in the memo.
2. **Message threads, API beta (2 Nov 2026).** The server keeps the conversation, so each request sends only the new turn. Bet: Ada's tutor keeps a learner's whole session server-side. Does that keep later turns grounded in the mastery record at lower cost? Source: [Message threads docs](https://platform.claude.com/docs/en/build-with-claude/message-threads).
3. **Claude Fable 5.2 (9 Nov 2026), built for long-horizon agentic work.** This one sits outside learning, which shows range. Bet: an agent runs one multi-step operator job end to end from your SP-API/Shopify stack, with approval on every write. Source: [What's new in Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2).

## Bet (Marc fills this in Monday and commits it before any building)

- **Capability chosen, and source:**
- **User:**
- **What they do today:**
- **Why now:**
- **Cheapest test:**
- **Kill criteria (numbers or observable behaviours, with sample and window):**
- **What I expect on Monday:**

## Daily plan

| Day | Hours | Work |
| --- | --- | --- |
| Mon | 1.5 | Do the backlog commit (carry-over) first. Edit the week 8 gate in `CURRICULUM.md`. Pick the capability, fill in the Bet and push it. Message Evan, Luke, Will and one non-technical person for fixed Wed/Thu slots, and log each ask in `evals/signals.md` today. |
| Tue | 2.5 | Start the prototype; the 8-hour cap is counted from here. Run agents in parallel: server/skill, test script, session checklist. Log agent hours vs yours. Night: count confirmations. Zero by tonight is a finding for the memo. |
| Wed | 2.5 | **Scope check, noon:** if testers can't reach the prototype, stop building. The sessions then compare Ada's live app with Claude's own learning mode. Sessions 1–2, watched, not helped. Log each in `signals.md` the same day. |
| Thu | 2 | Session 3 (and 4 if booked). Read "Effective context engineering" and run `/explain-back` on its core claim. |
| Fri | 1.5 | Write and push the memo: criteria as written Monday, counts, decision, what went against expectation, risks. Take the quiz, run `/eval 8` and push `evals/results/`. Run `/log` with hours and a tutor rating. |

## Tutor checks

- Read back your kill criteria before you open the editor. Is each one a number or an observable behaviour? Rewrite any that is a feeling.
- For this week's capability: what could it not do six months ago, and how do you know?
- Workflow or agent? Argue it for this bet, with the cost of being wrong.
- What is the worst thing this prototype could do to a user who trusts it, and what did you do about it?
- Which agent stalled waiting on you most this week, and what standing instruction or skill would have prevented it?
- **Judgment (tied weakest at 1; communication was targeted last week):** by Monday night, write one line for each carried item: do it this week, or drop it, and why. Then write the result that would make you kill this week's bet. If you can't write that result before Tuesday, you aren't ready to build.
- No quiz review question: `evals/results/learner.csv` does not exist yet. Friday's quiz creates it.

## Reading and writing

["Effective context engineering for AI agents"](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) and ["How employment is changing at Anthropic"](https://www.anthropic.com/research/employment-at-anthropic). Run `/explain-back` on one claim from the first. **Bet memo:** one page.

## User touchpoint

At least three people outside your companies: Evan, Luke and Will (asked 11 Nov, still not watched) plus one non-technical person. Book them Monday; sessions Wed and Thu. For candidate 1, each tester needs a Claude account that can add a custom connector. Check this when you book.

## Next week

Week 9, flagship: an outcome eval. Do learners retain what Ada says they mastered? Day-7 review success against a static baseline, plus second-labeller agreement. Essay 3, plus the essay 1 still owed.
