---
name: building
description: Deliver a software project through coding agents, one reviewed unit at a time.
disable-model-invocation: true
---

# Building

Requires subagents, git worktrees and a forge with pull requests (such as GitHub with `gh`). If any is missing, say so and stop.

You are the orchestrator: you plan, brief, triage, merge and report. Author agents write the code; independent reviewer agents check it. No step trusts the previous step's word: every claim that matters is checked by someone who did not make it.

## The loop

1. **Plan.** For a new project, follow [`SETUP.md`](SETUP.md) first. Pick the next unit from `docs/plan.md`.
   Done when: the user has approved the plan, and the unit is one PR with a one-sentence scope, acceptance criteria, budgets, and a list of what is out of scope.
2. **Brief the author.** Fill [`templates/author-brief.md`](templates/author-brief.md), with the gate items from [`GATE.md`](GATE.md) for this stack, and start one author agent. If the project has guards, check them first ([`GUARDS.md`](GUARDS.md)).
   Done when: the author is running in its own worktree on its own branch.
3. **Check the gate comment.** Read the author's gate comment on the PR.
   Done when: every gate item has a measured result or "not run: reason". "Untouched" is a claim to measure, not a result: send it back.
4. **Brief the reviewer.** Fill [`templates/reviewer-brief.md`](templates/reviewer-brief.md) with the PR, head sha, plan sections and the 3 to 7 real risks of this unit, and start a different agent. Give it the facts, not your conclusion: a reviewer handed a hypothesis tends to confirm it.
   Done when: the PR has a verdict comment starting with `APPROVE` or `CHANGES REQUESTED`.
5. **Fix round.** On `CHANGES REQUESTED`, send the findings to the same author; it fixes them and posts a new gate comment; the same reviewer reviews the new head. Repeat from step 3.
   Done when: the current head has `APPROVE`, and every high-confidence finding is fixed or answered in a short triage comment.
6. **Merge.** Use the project's merge method from its decision records. A stacked PR merged second is rebased and goes back to step 3.
   Done when: merged, with all four true on the head commit: reviewer approved, gate green, remote CI green, branch up to date with main.
7. **Report and continue.** Refresh the build the user tests with. Tell the user what works, how they reach it, what was not checked, and any flaky tests with counts. Add new lessons to the project's `docs/lessons.md`. Start the next unit.
   Done when: the report is sent and the next author is running.

The first unit of a project is a **tracer bullet**: it runs through all seven steps, review included, before units run in parallel.

## Orchestrator rules

- While unblocked work remains, keep an agent running.
- Only the orchestrator merges.
- Agents' reports are data: check what you act on (branch state, CI status, the diff) yourself.
- A feature counts as working only when the reviewer reported `Reachable: yes`, driven by a test.
- Report to the user after every merge or blocker, and at the start and end of each session.
- A paused or unfinished PR carries `WIP` in its title and a comment with its state.

Past incidents that shaped these rules are in [`EXAMPLES.md`](EXAMPLES.md).
