# Examples

Incidents from the native-app project this method was worked out on. They are evidence for the rules, not part of the method.

- **An unmeasured "untouched" claim.** An author's gate skipped the typing-speed budget as "path untouched". The reviewer measured p95 at 33 to 34.5 ms against a 32 ms limit (main: about 30) and requested changes. The author bisected by hunk and found a hidden view costing about 3 ms per keystroke, then added it only while needed. The reviewer re-measured main and the fix alternately, three runs each, and approved. Rule: budgets are measured on main and branch.
- **A flaky test reported with counts.** A failing UI test, re-run alone, failed 2 of 6 times on main and passed 8 of 8 with the fix.
- **A root cause proved.** For an intermittent failure, the reviewer looped the test: 40 iterations, 11 failures on the PR, 0 with a one-line patch, 0 on main.
- **Duplicated documents after a rebase.** A PR's diff carried 454 duplicated plan lines that no test could see. Rule: read the diff stat and check the documents after every rebase.
