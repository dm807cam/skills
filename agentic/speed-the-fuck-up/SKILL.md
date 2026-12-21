---
name: speed-the-fuck-up
description: Strip an existing AI application down to what its goal needs, faster and leaner, with an eval baseline guarding quality.
disable-model-invocation: true
---

# Speed the fuck up

Requires a shell that can run the application and its tests in a test environment, the full source of every service involved, and git. If any is missing, say so and stop.

Modules, microservices and layers were built so humans could manage code. With AI writing the code, that structure mostly costs speed. The fixed frame is now the **eval baseline**: whatever keeps its quality is allowed, whatever drops it is reverted. Every change is a **ratchet** click: measured against the original baseline, kept only if quality holds and it brings a **real gain**, committed on its own.

A **real gain** is faster, cheaper or smaller (lines of code, dependencies, services), by more than the baseline's own measurement noise.

## The loop

1. **Map the application.** Read the code and run it. Write `speedup/map.md`: what goes in, what comes out, the goal in one sentence, every component and network hop, every model call (model, prompt size, calls per request or job), and the external interfaces other people or systems depend on.
   Done when: the user has confirmed the goal, the external interfaces (these stay unchanged) and a target (for example "p95 under 2 s" or "as fast as it gets"), has said whether real traffic or logs may be used for evals, and has set a budget for eval runs if they cost money.
2. **Build the baseline.** Create a branch `speedup/<date>` off main; all work happens there. Use existing evals if the project has them, and extend them where they leave inputs uncovered; otherwise build a wide eval set ([`EVALS.md`](EVALS.md)). Run every split, held-out included, on the unchanged application several times, and record per split and category the quality **noise band**, and the speed and cost numbers with their spread: latency p50/p95, throughput and peak memory under load, cold start, tokens and cost per request or job.
   Done when: one command runs a chosen split and prints scores per category plus performance numbers; `speedup/baseline.md` holds all of the above and the git sha it came from.
3. **Profile.** Measure where time and money go on the eval inputs: per component, per hop, per model call.
   Done when: `speedup/map.md` lists the top five hotspots with their share of total time and cost.
4. **Strip, one ratchet click at a time.** Take the change with the biggest expected gain from the profile, using [`STRIPPING.md`](STRIPPING.md). Make only that change, then run the split [`EVALS.md`](EVALS.md) prescribes for that kind of change and measure the gain.
   Done when: the click is committed with its numbers in the commit message and in `speedup/log.md`, or reverted with the reason logged. Log every click, kept or reverted, with the fields of the click table in [`templates/report.md`](templates/report.md), plus the eval spend so far.
5. **Repeat** from step 3, with a fresh profile after every five clicks, since hotspots move.
   Done when: the target is reached, the eval budget is used up, or five clicks in a row brought no real gain.
6. **Final check and report.** Run the full set and the held-out part on the final version, several times, and re-measure everything recorded in the baseline.
   Done when: every category of both is within the baseline's noise band, and the user has `speedup/report.md` filled from [`templates/report.md`](templates/report.md), with every section, every kept and reverted click, and every number measured.

## Rules

- The eval set and the external interfaces are the fixed frame. A failing eval is fixed in the application. If an eval case turns out to be wrong, show it to the user, and after their yes fix the case and re-run the baseline.
- Quality holds when every category of the split that ran is within that split's noise band from the original baseline. A gain in one category doesn't pay for a loss in another, and small losses don't add up click by click, because every comparison is against the original.
- Speed claims are measured: same machine, same inputs, several runs, baseline and change alternated.
- Internal structure is free to change: services can merge into one process, modules into one file, layers into direct calls. Data handling stays safe: every path keeps the user's data, or reports why it can't.
- Evals and measurements run in a test environment, against test or copied data, never against production systems or real users.
- Real traffic and logs are used only with the user's yes, anonymised, and stay out of git (`speedup/evals/private/` in `.gitignore`).
- Track eval spend in the log; at the budget, stop and report.
- The work stays on the `speedup/` branch. Merging and deploying are the user's decisions.
- Report to the user after the baseline, after each profile, and at the end.
