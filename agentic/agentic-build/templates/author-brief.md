# Author brief (fill the <> parts)

You are the author agent for <unit name> of <project>. Repo <url>, main is <sha>.
Read first: CLAUDE.md, docs/plan.md <sections>, docs/decisions, docs/acceptance.md, <design doc>.

Scope: <what is built, in the project's terms>. Not in this unit: <list>.
If the plan leaves something undecided, pick the smallest choice and record it in plan/acceptance in this PR.

Process:
- New worktree under <path> on a new branch off main. Tests first. Commit and push often.
- Resource guard first, if one exists: <allowance command> (go / pause: commit, push, stop / unknown: stop and report).
- Disk floor <N> GB, no profilers, never two UI runs at once.
- Lessons so far: measure budgets on main and branch before the PR (never claim "untouched" without a measurement);
  after a rebase check the diff stat and docs for duplicated blocks; nothing idle on hot paths (example from one project: a hidden view left in the view tree slowed every keystroke).
- Gate before the PR: <unit tests, other-platform build, lint strict, one full UI run, budget runs>.
  Rerun a failing UI test alone and report exact counts.
- Open a PR, list any choices you made in the PR body, post the gate comment. Do NOT merge. <Owner's preference: no tool or AI signatures anywhere.>

Report: PR link, head sha, what is built, what is left, gate and budget numbers, what was not checked.
