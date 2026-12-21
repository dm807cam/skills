---
name: speed-the-fuck-up
description: Strip an existing AI application down to what its goal needs, faster and leaner, with an eval baseline guarding quality.
disable-model-invocation: true
---

# Speed the fuck up

Requires a shell that can run the application and its tests, the full source of every service involved, and git. If any is missing, say so and stop.

Modules, microservices and layers were built so humans could manage code. With AI writing the code, that structure mostly costs speed. The fixed frame is now the **eval baseline**: whatever keeps its quality is allowed, whatever drops it is reverted. Every change is a **ratchet** click: measured, kept only if quality holds and something got faster or smaller, committed on its own.

## The loop

1. **Map the application.** Read the code and run it. Write `speedup/map.md`: what goes in, what comes out, the goal in one sentence, every component and network hop, every model call (model, prompt size, calls per request), and the external interfaces other people or systems depend on.
   Done when: the user has confirmed the goal and the external interfaces (these stay unchanged), and has set a budget for eval runs if they cost money (model API calls).
2. **Build the baseline.** Use existing evals if the project has them, and extend them where they leave inputs uncovered. Otherwise build a wide eval set ([`EVALS.md`](EVALS.md)). Run it on the unchanged application several times to get the **noise band**, and record speed and cost numbers: latency p50/p95, throughput, cold start, memory, tokens and cost per request.
   Done when: one command runs the eval and prints scores and performance numbers; `speedup/baseline.md` holds the scores, the noise band, the performance numbers and the git sha they came from; a held-out part of the set is set aside.
3. **Profile.** Measure where time and money go on the eval inputs: per component, per hop, per model call.
   Done when: `speedup/map.md` lists the top hotspots with their share of total time and cost.
4. **Strip, one ratchet click at a time.** Take the change with the biggest expected gain from the profile, using [`STRIPPING.md`](STRIPPING.md). Make only that change. Run the fast eval subset; every fifth click and after any model or prompt change, run the full set.
   Done when: the click is committed with its numbers in `speedup/log.md` (quality within the noise band and a measured gain), or reverted with the reason logged. Log every click with the fields of the report's click table ([`templates/report.md`](templates/report.md)), so the report is built from the log.
5. **Repeat** from step 3, with a fresh profile after every few clicks, since hotspots move.
   Done when: the user's target is reached, or three clicks in a row brought less than a 5 % gain each.
6. **Final check and report.** Run the full eval set and the held-out part on the final version, several times.
   Done when: both are within the baseline's noise band, and the user has `speedup/report.md` filled from [`templates/report.md`](templates/report.md), with every section and every kept and reverted click in it, and every number measured.

## Rules

- The eval set and the external interfaces are the fixed frame. A failing eval is fixed in the application. If an eval case turns out to be wrong, show it to the user, and after their yes fix the case and re-run the baseline.
- Quality "holds" means within the noise band on every eval category, not just on average: a gain in one category does not pay for a loss in another.
- Speed claims are measured: same machine, same inputs, several runs, baseline and change alternated.
- Internal structure is free to change: services can merge into one process, modules into one file, layers into direct calls. Data handling stays safe: every path keeps the user's data, or reports why it can't.
- Model swaps, prompt cuts and caching change quality in ways a small subset can miss, so they always get the full eval set.
- Each click is one commit with its numbers in the message, so any click can be reverted alone.
- Report to the user after the baseline, after each profile, and at the end.
