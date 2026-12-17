---
name: opportunity
description: Search the web in a browser for opportunities or answers within the user's frame, stress-test them against a second agent until both converge, and return a sourced list plus a decision tree. Use when the user wants options, opportunities or researched answers.
---

Requires a browser tool and the ability to start a second agent with a fresh context. If either is missing, say so and stop.

Reply in the language the user writes in.

## Frame

State the frame in one line: what is sought, for whom, constraints, time window. If it is unclear, ask in `grilling` style; otherwise do NOT interview.

## Process

1. **Search (agent A).** Use the browser to search, open and read pages. Do NOT use the CLI (curl, wget, scripts) to fetch content. For each finding record: what it is, why it fits the frame, URL, date read, and the passage that supports it.
2. **Challenge (agent B).** Start a second agent with a fresh context. Give it only the frame and A's findings, not A's reasoning. B applies the `grilling` skill to A: it probes fit, eligibility, deadlines, evidence and missed alternatives, and may verify in the browser. Questions go to A, not the user; do NOT use AskUserQuestion here.
3. **Answer.** A replies with evidence from the browser and revises the list. A does NOT concede without evidence; B does NOT accept without evidence.
4. **Loop** steps 2-3 until converged: B has no open challenge and both agree on the final list and each item's standing. Maximum 5 rounds. If still apart, report the disagreement instead of forcing consensus.

## Output

- **List.** Per item: name, one line on why it fits, the key fact (deadline, cost, requirement), source link with date read, and `agreed` or `disputed`. Plain language, no jargon. Include no item without a source read in this run.
- **Decision tree.** Markdown file as nested list. Root is the frame; each branch is a yes/no condition about the user's situation; leaves are opportunities. Note excluded options at their branch with the reason. Send the file to the user.
