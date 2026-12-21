# Building the baseline eval

The eval set is a **snapshot** of what the application does today: its inputs, and how good its outputs are. Its job is to catch any quality loss caused by stripping, so it has to be wide rather than deep.

## Cover the input space

Collect inputs from, in this order: real logs or recorded traffic (only with the user's yes, anonymised, kept out of git), existing tests and fixtures, the documentation and examples, then inputs you write yourself to fill gaps. Spread them across categories, and tag each case with its category:

- typical requests, in the proportions real use has
- edge cases: empty, very short, very long, maximum sizes, unusual formats
- every language, file type or mode the application supports
- inputs that should fail or be refused, and how
- each branch the code takes (look at the map: every component should be exercised by some case)
- known past bugs, if the issue tracker or git history shows them

Give each category at least ten cases; more for the categories real traffic hits most.

## Grade each output type the right way

| Output | Grading |
|---|---|
| Deterministic (numbers, IDs, classifications) | exact match, or numeric tolerance |
| Structured (JSON, tables, function calls) | schema valid, required fields present, values compared field by field |
| Retrieved items (search, RAG) | recall@k against a list of relevant items made at baseline, plus whether the answer used the right source |
| Free text | an LLM judge with a fixed rubric, fixed model and fixed prompt, asking whether the new output is **at least as good** as the baseline output for the same input on each rubric point (correct, complete, follows the instructions, right format); plus cheap checks (length range, language, required facts present) |
| Side effects (files, database rows, messages) | inspect the effect in the test environment, not the log line |

The judge grades quality, not similarity: a different wording that is just as good passes, and a better answer is a win, not a drift. Calibrate it before trusting it: judge baseline outputs against other baseline runs of the same input. That disagreement rate is part of the noise band.

## Noise band

Run every split on the unchanged application at least three times (more if outputs vary a lot). For each split and category, record the spread of scores. A later version holds quality when each category's score lies inside that split's spread. Measure performance the same way: several runs, and record the spread, so a gain can be told apart from noise. Fix seeds and temperature where the application allows it, and record where it doesn't.

## Splits, and which one runs when

- **Fast subset:** about a fifth of the cases, at least three per category. Runs after every structural or runtime click.
- **Full set:** all cases except the held-out part. Runs after every fifth click, after any model swap, prompt change or caching change (these shift quality in ways a small subset misses), and at the end.
- **Held-out part:** about a fifth of the cases. Runs at baseline and at the end only. It catches changes tuned to the cases that ran during stripping.

## Store it

Put the eval in the repo under `speedup/evals/`: cases, baseline outputs, grader, and one command that runs a chosen split and prints scores per category plus performance numbers. Anything taken from real traffic goes in `speedup/evals/private/`, which is in `.gitignore`.
