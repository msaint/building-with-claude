# Week 7: Capability bets (bet 1, second attempt: Ada where the learner already is)

**Dates:** Mon 30 Nov to Sun 6 Dec 2026 · **12 hours** · written Mon 30 Nov by the Monday coach

**Deliverable (ships Friday):** kill-or-keep memo 1 in `essays/bet-01-ada-in-claude.md`. Does a course need its own app, or can it live inside Claude as a skill plus an MCP server? Criteria committed before code, five outside users, decision against the criteria.

**Gate:** no gate this week. Phase gate at week 8 (curriculum): three memos public, each with criteria written before the build and five outside users; at least one decision went against what you expected on Monday; agent hours and your hours logged for all three weeks. **Proposed cut (the week 6 review's fix 2):** two memos, not three. This week runs bet 1, week 8 runs the operator-stack bet, the third bet is dropped. The curriculum is yours to edit, not the coach's: confirm the cut in `CURRICULUM.md` on Monday, or the week 8 gate stays at three.

## Carry-over from the week 6 review (memo 1 missed; nothing of yours on `main` in six weeks)

As of Monday morning: `LEARNING_LOG.md` has only the week 0 entry; `evals/signals.md` on `main` has no rows; `builds/` and `essays/` are empty; `claude/optimistic-bohr-gso5r4` is still unmerged. Ada has no commits since Sun 22 Nov and `evals/baselines/` still holds only `openai-2026-11-10`.

1. **The one fix: one log entry that settles the backlog, before anything else.** Merge first: `git checkout main && git pull && git merge origin/claude/optimistic-bohr-gso5r4 && git push`. Then one line each: whether and when the application went out; what you did in week 6, in hours (even "none, Thanksgiving"); and for the Claude baseline, the case study and the Evan/Luke/Will sessions, either "this week" or "dropped, because…".
2. **Kill criteria in a commit before any code.** Fill in the Bet section below and push it before you open Ada or a new repo.
3. **Book five people before writing code.** If fewer than three confirm by Tuesday night, that is a finding for the memo and the test runs on the live app only.

**Cut, to fit 12 hours:** no essay this week (essay 1 is written from this week's sessions in week 8; Project Vend and essay 2 move with bet 2, and one essay ships there). Case study stays at v0. No Ada UI work.

## Capability and source

**Capability:** Claude clients load third-party **Agent Skills** (procedure loaded when relevant) and **MCP servers** (state and actions in your Postgres), and since Jan 2026 an MCP server can render **interactive UI inside the conversation** (MCP Apps). A course could keep its mastery record and review schedule without its own front end.
**Sources:** [MCP introduction](https://modelcontextprotocol.io/docs/getting-started/intro) · [MCP Apps announcement, 26 Jan 2026](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) · [Interactive connectors in Claude](https://claude.com/blog/interactive-tools-in-claude) · [Agent Skills](https://www.anthropic.com/news/skills) · [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)

## Bet (Marc fills this in Monday and commits it before any building)

- **User:**
- **What they do today:**
- **Why now:**
- **Cheapest test:**
- **Kill criteria (numbers or observable behaviours, with sample and window):**
- **What I expect on Monday:**

## Daily plan

| Day | Hours | Work |
| --- | --- | --- |
| Mon | 2.5 | Merge and push the backlog entry (fix 1). Fill in the Bet and push it. Message Evan, Luke, Will and two non-technical people for fixed Wed/Thu slots; check each can add a custom connector in Claude. Trigger Ada's `Model evaluation` workflow for Claude, with `--split holdout`; read results Friday. `/log`. |
| Tue | 3 | Prototype, 8-hour cap counted from here: a remote MCP server over Ada's services (start course, next activity, submit answer, mastery) plus a skill that teaches the loop. Agents in parallel: server, skill, test script. Log agent hours vs yours. Night: count confirmations (fix 3). |
| Wed | 2.5 | **Scope check, noon:** if Claude can't reach the server as a custom connector, stop building; sessions compare the app with Claude's own learning mode and the memo says the prototype missed its cap. Sessions 1–3, watched, not helped; counterbalance which version comes first. Log each in `evals/signals.md` the same day. |
| Thu | 2 | Sessions 4–5. Rewrite one tool description and measure tool-selection accuracy before and after on 20 prompts. Case study v0 in `builds/ada/README.md` (45 min). |
| Fri | 2 | Day-2 check for Wednesday's three, from server logs, not by asking (Thursday's two by Sat 5 Dec; add them to the memo). Write and push the memo: criteria as written Monday, counts, decision, what went against expectation, risks. Quiz, `/eval 7`, push `evals/results/`. `/log` with hours and a tutor rating. |

## Tutor checks

- Read back your kill criteria before you open the editor. Is each one a number or an observable behaviour? Rewrite any that is a feeling.
- For this capability: what could it not do six months ago, and how do you know?
- Workflow or agent? Inside Claude, the model decides when to call your tools. Argue which this is, and the cost of being wrong.
- Rewrite one bad MCP tool description; measure tool-selection accuracy before and after.
- What is the worst thing this prototype could do to a learner who trusts it? Inside Claude, who decides "mastered": your grader or the chat model? What did you do about it?
- Which agent stalled waiting on you most on Tuesday, and what standing instruction or skill would have prevented it?
- **Communication (tied weakest at 1; user evidence was targeted last week):** before pushing the memo, have one person outside your companies read it once and tell you the decision and the number behind it in one sentence. If they can't, rewrite the first paragraph until they can.
- No quiz review question: `evals/results/learner.csv` does not exist yet. Friday's quiz creates it.

## Reading and writing

[Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) (Thursday's tool-description check comes from it) and the [MCP introduction](https://modelcontextprotocol.io/docs/getting-started/intro). `/explain-back` on one claim from each. **Bet memo 1:** one page.

## User touchpoint

Five people outside your companies: Evan, Luke and Will (asked 11 Nov, still not watched) plus two non-technical people. Booked Monday, sessions Wed and Thu. Each needs a Claude account that can add a custom connector.

## Next week

Week 8, bet 2: an agent running part of a real business, from your operator stack, with Project Vend as the reading. Kill-or-keep memo 2 and one essay. The week 8 coach will also name three recent Anthropic capabilities, in case you keep the third bet.
