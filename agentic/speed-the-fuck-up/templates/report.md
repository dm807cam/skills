# Speed-up report: <application>

Baseline: <sha> · Final: <sha> · Date: <date> · Eval: <n> cases in <n> categories, held-out <n>

## Summary

| | Before | After | Change |
|---|---|---|---|
| Latency p50 | <ms> | <ms> | <−ms> (<−%>) |
| Latency p95 | <ms> | <ms> | <−ms> (<−%>) |
| Throughput | <req/s> | <req/s> | <×factor> |
| Cold start | <s> | <s> | <−s> (<−%>) |
| Memory (peak) | <MB> | <MB> | <−%> |
| Cost per request | <$> | <$> | <−%> |
| Model calls per request | <n> | <n> | <−n> |
| Services / processes | <n> | <n> | <−n> |
| Lines of code | <n> | <n> | <−n> (<−%>) |
| Dependencies | <n> | <n> | <−n> |
| Quality, per category | <scores> | <scores> | within noise band: <yes/no each> |

## What was reduced, and what it saved

One row per kept click, sorted by time saved (largest first). Time saved is p50 latency per request, measured against the version just before that click.

| # | What was reduced | Kind | Removed | Time saved (p50) | Time saved (p95) | Cost saved | Quality | Commit |
|---|---|---|---|---|---|---|---|---|
| 1 | <e.g. merged retrieval service into the API process> | <structure / model calls / runtime> | <e.g. 1 service, 1 HTTP hop, 420 lines> | <−ms> (<−%>) | <−ms> | <−$/req or —> | <held / per-category note> | <sha> |
| … | | | | | | | | |
| | **Total** | | <sum of removed> | <−ms> (<−%>) | <−ms> | <−$> | held | |

The per-click savings are measured one at a time and don't add up exactly to the before/after difference; the summary table is the measured total.

## By kind

| Kind | Clicks | Time saved (p50) | Share of total saving |
|---|---|---|---|
| Structure | <n> | <−ms> | <%> |
| Model calls | <n> | <−ms> | <%> |
| Runtime | <n> | <−ms> | <%> |

## Tried and reverted

| What was tried | Why it was reverted (numbers) |
|---|---|
| <e.g. smaller model for summarisation> | <category "long documents" dropped below noise band: 0.81 vs 0.86–0.88> |

## Trade-offs and open points

- <anything that changed besides speed: behaviour at limits, removed features the goal didn't need, new constraints>
- <hotspots that remain and what a next step could be>
