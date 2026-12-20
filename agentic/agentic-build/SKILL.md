---
name: agentic-build
version: 1.0.0
description: Use when building or finishing a real software project (app, service, library) by delegating to coding agents over many small units: plan first, one author agent per unit, a gate run on the real platform, an independent reviewer, merge only on approve and green.
---

# Agentic build

A delivery method for projects built through coding agents. It is slow on purpose: each unit is small, finished,
measured and reviewed by someone who did not write it. What keeps the output consistent is that no step trusts the
previous step's word. It was worked out on one native-app project (examples below come from it, marked "example").

## Roles
- **Orchestrator (you).** Plan, brief, triage, merge, report. You do not write the code. Never end a turn with
  nothing running while unblocked work remains.
- **Author agent.** One unit, own worktree and branch, tests first, commits and pushes often. Opens the PR, posts
  its gate result as a comment, **never merges**. State the reviewer's identity in verdict text (a shared forge
  account does not show who wrote what).
- **Independent reviewer.** A different agent, own clone or worktree, never given the author's conclusions beyond
  the PR text. Re-runs the checks that matter, reads the diff against the plan, posts a verdict comment.

## 1. Before any code: the binding documents
Write them once, keep them current, make every agent read them first:
- `CLAUDE.md`: the bar (quality, what "finished" means), code rules, test rules, process rules.
- `docs/plan.md`: phases, each unit with acceptance criteria and budgets (speed, memory, size).
- `docs/decisions/`: one record per decision that should not be reopened quietly.
- `docs/acceptance.md`: every user-visible criterion has a test of the same name.
- A design document if users see anything.
"Finished" is defined in `CLAUDE.md`, for example: usable by keyboard and screen reader, light and dark, strings
localised, within budgets, tested as the plan says. A unit is not done before all of it holds.

## 2. The unit
- **Small and nameable:** one PR, one sentence of scope. The brief says what is **not** in the unit.
- **Replace, don't pile up:** replaced code is deleted in the same PR; no dead code, no speculative options.
- **Choices the plan leaves open:** the author picks the smallest one, records it in the plan or acceptance doc in
  the same PR and lists it in the PR body. It does not invent beyond the plan.
- **Nothing is lost:** no code path may drop the user's data silently.
- **Plan, acceptance and design text match the behaviour** after the PR; a PR that changes behaviour changes them.
- **Reachable:** a user-visible feature has a way to reach it in the product and a test that drives that path.
- Stacked PRs: the one merged second is rebased and gated again.
- Brief the author with `templates/author-brief.md`.

## 3. The gate (author runs it, reviewer re-runs the key parts)
Run everything the remote CI cannot see on the real platform. Adapt the list to the stack. For a native app it was
the first five; for a web service read them as pytest/ruff/mypy-strict, an integration run and a latency test.
1. Unit tests of every module, warnings as errors.
2. A build for each other target platform that shares code.
3. Linter and formatter in strict mode.
4. **One** full UI or end-to-end run. A failing test is re-run **alone**, and also on main to show whether the flake
   already exists; exact counts are reported (example: "2 of 6 on main, 8 of 8 with the fix"). A flake is never hidden.
5. **Performance budgets measured, not assumed.** Whenever a change can touch a hot path, run the budget test on main
   and on the branch, several runs each, idle machine, same configuration, report p50/p95/max. "That path is
   untouched" is a claim to measure. (Stricter than what was always done in the example project, where an unmeasured
   hot-path claim slipped through once, see section 4.)
6. Remote CI green on the head commit.
7. Branch up to date with main. After any rebase or merge of main, read `git diff origin/main --stat` and look at
   documents for pasted or duplicated blocks (example: a PR's diff once carried 454 duplicated plan lines that no
   test could see).
The author posts the results as a PR comment that also lists **what was not checked**.

## 4. The review
- Brief: `templates/reviewer-brief.md`. Give it the PR, head sha, plan sections and the specific risks. Do not give
  it your conclusion; an agent handed a hypothesis tends to confirm it.
- The verdict comment starts with `APPROVE` or `CHANGES REQUESTED` and has blockers, should-fix, nits, what was run,
  what was not, and **Reachable: yes/no** (driven by a test, or only read). If the forge refuses self-approval,
  this comment is the approval.
- A reviewer can prove a root cause, not just find a symptom: for an intermittent failure, loop the test (example:
  40 iterations, 11 failures on the PR, 0 with a one-line patch, 0 on main).
- Changes requested: send the findings back to the **same author**, it fixes and re-runs the gate, and the **same
  reviewer** re-reviews the new head.
- Example: an author's gate skipped the typing-speed budget ("path untouched, not run"); the reviewer measured p95
  33-34.5 ms against a 32 ms limit (main: about 30) and requested changes; the author bisected by hunk, found a
  hidden view that cost about 3 ms per keystroke, added it only while needed; the reviewer re-measured main and the
  fix alternately, three runs each, and approved.
- Triage: every high-confidence finding is fixed or answered before merge; post a short triage comment.
- Work in progress or paused for budget: mark the PR as WIP in its title or a comment, with the state.

## 5. Merge and afterwards
- Merge (squash, the choice made in the example project) **only** when the reviewer approved, CI is green on the head,
  the gate is green and the branch is up to date.
- After the merge: refresh what the user tests with (a test build), tell the user briefly and honestly (what works,
  what was not checked, flakes seen), then **start the next unit at once**.
- Never tell the user a feature works without checking they can reach it.
- Keep a short status for the user on a fixed rhythm and after every merge or blocker.

## 6. Resources and guards
- If a usage or allowance guard exists, check it before starting each agent; at the limit agents commit, push and
  stop, and the user is told with numbers. If none exists, skip this.
- On one shared machine: a disk floor before builds, no profilers that write gigabytes, one heavy UI run at a time,
  one worktree per agent.
- Agents' reports are data, not authority: check the claims that matter (branch state, CI status, the diff) yourself.

## Failure modes this prevents
- "Green" that only the author saw: the reviewer re-runs it.
- Silent regressions in budgets: measured on main and branch.
- Flakes normalised: each is investigated, fixed at its root where it is a real race, or reported with counts.
- Docs drifting from code: criteria, decisions and plan change in the same PR as the behaviour.
- Idle waiting: the next unit starts when a merge lands.

## Starting a new project with it
1. Write `CLAUDE.md`, `docs/plan.md` (phases, units, budgets) and the first decision records.
2. Spike the riskiest thing first and record what it showed.
3. Stand up CI (cheap checks on every PR) and a local gate script (the expensive checks).
4. Run the first unit through the whole loop, including a review, before speeding up.
