# Week 6: Capability bets (bet 1: Ada where the learner already is)

**Dates:** Mon 23 Nov to Sun 29 Nov 2026 · **8 hours** (US Thanksgiving; Thu off) · written Mon 23 Nov by the Monday coach

**Deliverable (ships Friday):** kill-or-keep memo 1 in `essays/bet-01-ada-in-claude.md`. Does a course need its own app, or can it live inside Claude as a skill plus an MCP server? Measured on five outside users.

**Gate:** no gate this week. The phase gate is at week 8: three memos public, each with criteria written before the build and five outside users; at least one decision went against what you expected on Monday; agent hours and your hours logged for all three weeks. This memo is one third of it.

## Carry-over from the week 5 review (milestone missed, fifth gate missed in a row)

As of Monday morning, `main` has no log entry, no signals and nothing in `builds/` or `essays/`. Ada got two more off-plan UI commits on Sunday night (`059afaf`, `23856f6`, +2,400 lines). Ada `evals/baselines/` still holds only `openai-2026-11-10`.

1. **The one fix: log the application.** If it hasn't gone out, submit it today with whatever is public. Then add a `LEARNING_LOG.md` entry with the date and time. Merge first: `git checkout main && git pull && git merge origin/claude/optimistic-bohr-gso5r4 && git push`.
2. **Kill criteria in a commit before any code.** Fill in the Bet section below and push it before you open Ada or a new repo.
3. **No Ada UI work this week.** The prototype is the only build. If you start something else, the tutor will name the memo and the hours left, and ask what gives way.

**Cut, to fit 8 hours:** the case study goes from full to v0 (one page, 45 min, Mon); essay 1 moves to week 7, where it competes with essay 2 and only one ships; the Claude baseline and holdout run are one 10-minute workflow trigger on Monday, with results read on Friday; the tool-description accuracy check moves to week 7.

## Capability and source

**Capability:** Claude clients load third-party **Agent Skills** (procedure that is loaded when relevant) and **MCP servers** (state and actions in your Postgres), and since Jan 2026 an MCP server can render **interactive UI inside the conversation** (MCP Apps). A course could now keep its mastery record and its review schedule without its own front end.
**Sources:** [MCP introduction](https://modelcontextprotocol.io/docs/getting-started/intro) · [MCP Apps announcement, 26 Jan 2026](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) · [Interactive connectors in Claude](https://claude.com/blog/interactive-tools-in-claude) · [Agent Skills](https://www.anthropic.com/news/skills) · [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)

## Bet (Marc fills this in Monday and commits it before any building)

- **User:** _who, and what they do today to learn a topic nobody made a course for_
- **Why now:** _what could not be done six months ago, with the source_
- **Cheapest test:** _the smallest skill + MCP server (which 3 to 4 tools?), and how 5 people get both it and the live app_
- **Kill criteria (numbers or observable behaviours, with sample and window):** _e.g. day-2 return in Claude vs app; a lesson completed unaided in Claude_
- **What I expect on Monday:** _the result you predict, so Friday can show if it went against you_

## Daily plan

| Day | Hours | Work |
| --- | --- | --- |
| Mon | 2 | Merge, log the application (fix 1). Fill in the Bet and push it. Message five people, starting with Evan, Luke and Will, for Wed or Fri; at least two non-technical. Trigger Ada's `Model evaluation` workflow for Claude (`--split holdout` too). Case study v0. `/log`. |
| Tue | 2.5 | Prototype, capped: an MCP server over Ada's existing services (start course, next activity, submit answer, mastery) plus a skill that teaches the loop. Run agents in parallel (server, skill, test script). Log agent hours vs yours. `/explain-back` on MCP. |
| Wed | 1.5 | Sessions 1 to 3, watched, not helped; half start in Claude, half in the app. Log each in `evals/signals.md` the same day. |
| Thu | 0 | Thanksgiving. |
| Fri | 2 | Sessions 4 and 5. Day-2 check for Wednesday's three (from server logs, not by asking). Write and push the memo: criteria, counts, decision, what went against expectation, risks. Quiz, `/eval 6`, push `evals/results/`. `/log` with hours and a tutor rating. |

## Tutor checks

- Read back your kill criteria before you open the editor. Is each one a number or an observable behaviour? Rewrite any that is a feeling.
- For this capability: what could it not do six months ago, and how do you know?
- Workflow or agent? Inside Claude, the model decides when to call your tools. Argue which one this is, and the cost of being wrong.
- What is the worst thing this prototype could do to a learner who trusts it? Inside Claude, who decides "mastered": your grader or the chat model? What did you do about it?
- Which agent stalled waiting on you most on Tuesday, and what standing instruction or skill would have prevented it?
- **User evidence (tied weakest at 1 with judgment, communication and research; judgment was targeted last week):** after session 2, write what the person did in their first three minutes as verbs only, with no adjectives. Which of your predicted stumbles happened?
- No quiz review question: `evals/results/learner.csv` does not exist yet. Friday's quiz creates it.

## Reading and writing

[MCP introduction](https://modelcontextprotocol.io/docs/getting-started/intro) and [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents). Run `/explain-back` on one claim from each. **Bet memo 1:** one page, decision against the criteria as written Monday.

## User touchpoint

Five people outside your companies: Evan, Luke and Will (asked 11 Nov, still waiting), plus two more. Book them Monday as the first task after the merge. Sessions Wed and Fri. Each needs a Claude account that can add a custom connector. Check that on Monday, or the test can't run.

## Next week

Week 7, bet 2: an agent running part of a real business, from your operator stack. Essay 1 or 2 (one ships).
