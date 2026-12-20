# Author brief (fill the <> parts)

You are the author agent for <unit> of <project>. Repo <url>, main at <sha>.
Read first: <binding documents>, plan sections <list>, <design doc>, and the project lessons in `docs/lessons.md`.

Scope: <one sentence, in the project's terms>. Out of scope: <list>.

How to build it:
- Work in a new worktree under <path>, on a new branch off main. Write tests first. Commit and push often.
- The PR deletes the code it replaces and builds only what the plan asks for.
- Where the plan leaves a choice open, take the smallest option, record it in the plan or acceptance document in this PR, and list it in the PR body.
- Every code path keeps the user's data, or tells the user before it can't.
- After this PR, the plan, acceptance and design text describe the new behaviour.
- A user-visible feature gets a way to reach it in the product and a test that drives that path.
- <Guards, if any: allowance command (go / pause: commit, push, stop / unknown: stop and report), disk floor <N> GB, one UI run at a time.>

Gate, before opening the PR: <gate items for this stack>.
- Budgets are measured: run the budget test on main and on your branch, several runs each, idle machine, same configuration, and report p50/p95/max.
- A failing UI test is re-run alone, and on main too; report exact counts (e.g. "2 of 6 on main, 8 of 8 with the fix").
- Post the gate as a PR comment: each item with its result or "not run: reason", and what you did not check.

Open the PR and post the gate comment; the orchestrator merges. <Owner's preference: no tool or AI signatures.>

Report back: PR link, head sha, what is built, what is left, gate and budget numbers, what was not checked.
