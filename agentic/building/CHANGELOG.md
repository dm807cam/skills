# building

## 2.0.0 - 2026-12-20
- Renamed from `agentic-build` to `building`; user-invoked only (`disable-model-invocation: true`); `version` field dropped from the frontmatter.
- Restructured after an audit against Matt Pocock's `writing-for-agents`: the loop is now seven steps, each with a done-condition; every rule lives in one place (orchestrator in SKILL.md, author and reviewer rules in their briefs); "Failure modes" section removed as a restatement.
- Situational material moved behind pointers: `SETUP.md`, `GATE.md`, `GUARDS.md`; incidents from the original project moved to `EXAMPLES.md`; project lessons now live in the target project's `docs/lessons.md`.
- Rules phrased positively; tracer bullet for the first unit.

## 1.0.0 - 2026-12-20
- First release: roles, binding documents, the unit, the gate, the independent review loop, merge rules, resource
  guards, and author/reviewer brief templates. Derived from one project's pull requests (a private repo); checked
  against them by an independent reviewer; untested on another project.
