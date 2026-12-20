# The gate

The checks remote CI cannot see, run on the real platform. Copy the items for the project's stack into the author brief. How to run and report them is in the author brief; the reviewer re-runs the key ones.

1. Unit tests of every module, warnings as errors.
2. A build for every other target platform that shares code.
3. Linter and formatter in strict mode.
4. One full UI or end-to-end run.
5. Budget tests, measured, whenever the change can touch a hot path.
6. Remote CI green on the head commit.
7. Branch up to date with main; after any rebase or merge of main, `git diff origin/main --stat` read and the documents checked for pasted or duplicated blocks.

By stack:

- **Native app:** all seven.
- **Web service:** 1 as the test suite (e.g. pytest), 3 as linter plus strict type checking (e.g. ruff, mypy --strict), 4 as an integration run, 5 as a latency test; 2 only if code is shared with another target.
