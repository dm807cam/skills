# skills

My personal collection of Claude skills. Each skill lives in its own folder with a `SKILL.md`.

## General

| Skill | What it does |
| --- | --- |
| [grilling](grilling/SKILL.md) | Stress-tests a plan or decision with click-to-select questions, plain-language context on why each decision matters, and cross-checks from different angles until answers are consistent. |
| [seeding](seeding/SKILL.md) | Captures dictated thoughts as source-referenced markdown cards (one per thought) in a git repo, with full references and a source check. |

## Agentic

Skills that expect tools to be available (browser, subagents). They stop if a tool is missing.

| Skill | What it does |
| --- | --- |
| [opportunity](agentic/opportunity/SKILL.md) | Searches the web in a browser for opportunities or answers within a frame, stress-tests them against a second agent using the grilling skill until both converge, and returns a sourced list plus a decision tree. |
