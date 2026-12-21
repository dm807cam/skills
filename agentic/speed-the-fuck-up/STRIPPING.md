# Stripping catalogue

Pick by the profile, biggest expected gain first. Each entry is one ratchet click, or a few if it is large.

## Structure

- **Merge services into one process.** Replace an HTTP, gRPC or queue hop between your own services with a direct function call. Removes serialisation, network latency and a failure point.
- **Inline single-implementation abstractions.** An interface, factory, plugin system or adapter with one implementation becomes that implementation.
- **Collapse layers.** Controller → service → repository → client chains that only pass data along become one function.
- **Delete what the goal doesn't need.** Unused endpoints, feature flags that are always on or off, dead config, unused dependencies, compatibility code for versions nobody runs.
- **Replace frameworks doing little.** A heavy framework used for one feature becomes the standard library or a small direct call.
- **Remove internal queues and workers** where the work could run inline or as a simple concurrent task.

## Model calls (usually the biggest share of time and cost)

- **Fewer calls.** Merge chained prompts that could be one call; drop calls whose output barely changes the result (check with the full eval).
- **Parallel calls.** Independent calls run at the same time instead of in sequence.
- **Smaller or faster model** for steps the eval shows it can handle; keep the strong model where quality needs it.
- **Shorter prompts.** Cut repeated instructions, unused context and oversized few-shot examples; trim retrieved context to what is used.
- **Caching.** Prompt caching for stable prefixes; result caching for repeated inputs; embeddings computed once.
- **Streaming** where the user waits for the first output.
- **Structured outputs** instead of free text parsed by regex and retried.

## Runtime

- **Load once.** Models, clients, indexes and config loaded at start, not per request.
- **Batch** embedding, database and model calls.
- **Vectorise** Python loops over arrays; move remaining hot loops to compiled code only if the profile still shows them.
- **Async I/O** for code that waits on network or disk.
- **Faster cold start**: lazy imports of heavy, rarely used modules; a smaller container image.

## After each click

Run the fast eval subset (full set for model, prompt and caching changes), compare with the noise band per category, measure the gain, then commit or revert and log it.
