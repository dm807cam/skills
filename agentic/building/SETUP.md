# Setting up a new project

Every agent reads the binding documents first, so they come before any code:

- `CLAUDE.md`: the bar for "finished", code rules, test rules, process rules. "Finished" is concrete: for example, within budgets, tested as the plan says, and for anything users see: usable by keyboard and screen reader, light and dark, strings localised.
- `docs/plan.md`: phases, and for each unit its scope, acceptance criteria and budgets (speed, memory, size).
- `docs/decisions/`: one record per decision that should not be reopened quietly, including the merge method.
- `docs/acceptance.md`: every user-visible criterion, each with a test of the same name.
- `docs/lessons.md`: lessons from earlier units that every author brief points to. Starts empty.
- A design document, if users see anything.

Then:

1. Spike the riskiest thing first and record what it showed in a decision record.
2. Stand up remote CI for the cheap checks on every PR, and a local gate script for the expensive ones ([`GATE.md`](GATE.md)).
3. Run the first unit as the tracer bullet ([`SKILL.md`](SKILL.md)).

Done when: the binding documents exist, the user has approved the plan, CI runs on PRs and the gate script runs locally.
