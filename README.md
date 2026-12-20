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
| [foraging](agentic/foraging/SKILL.md) | Searches the web in a browser for opportunities or answers within a frame, stress-tests them against a second agent using the grilling skill until both converge, and returns a sourced list plus a decision tree. |
| [painting](agentic/painting/SKILL.md) | Paints like a real artist by operating a painting app through computer use: stroke by stroke, layer upon layer, never deleting anything, until the painting passes its critique. Styles live in separate files under `styles/` (expressive acrylic realism, old-master indirect method). |
| [agentic-build](agentic/agentic-build/SKILL.md) | A delivery method for projects built through coding agents: binding plan documents, one small unit per author agent, a gate run on the real platform with measured budgets, an independent reviewer, and merge only on approve and green. Includes brief templates for author and reviewer. |
