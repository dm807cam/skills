# Building the baseline eval

The eval set is a **snapshot** of what the application does today: its inputs, and how good its outputs are. Its job is to catch any quality change caused by stripping, so it has to be wide rather than deep.

## Cover the input space

Collect inputs from, in this order: real logs or recorded traffic (anonymised), existing tests and fixtures, the documentation and examples, then inputs you write yourself to fill gaps. Spread them across categories, and tag each case with its category:

- typical requests, in the proportions real use has
- edge cases: empty, very short, very long, maximum sizes, unusual formats
- every language, file type or mode the application supports
- inputs that should fail or be refused, and how
- each branch the code takes (look at the map: every component should be exercised by some case)
- known past bugs, if the issue tracker or git history shows them

Aim for enough cases that each category has at least a handful; more for the categories real traffic hits most.

## Grade each output type the right way

| Output | Grading |
|---|---|
| Deterministic (numbers, IDs, classifications) | exact match, or numeric tolerance |
| Structured (JSON, tables, function calls) | schema valid, required fields present, values compared field by field |
| Retrieved items (search, RAG) | overlap with the baseline's items (recall@k), plus whether the right source was used |
| Free text | an LLM judge with a fixed rubric, fixed model and fixed prompt, comparing the new output against the baseline output for the same input; plus cheap checks (length range, language, required facts present) |
| Side effects (files, database rows, messages) | inspect the effect, not the log line |

Calibrate an LLM judge before trusting it: judge baseline outputs against other baseline runs of the same input. That disagreement rate is part of the noise band.

## Noise band

Run the full set on the unchanged application at least three times (more if outputs vary a lot). For each category, record the spread of scores. A later change "holds quality" when its scores fall inside that spread. Fix seeds and temperature where the application allows it, and record where it doesn't.

## Split

- **Fast subset:** about a fifth of the cases, at least one per category, run on every click.
- **Full set:** run every fifth click, after any model or prompt change, and at the end.
- **Held-out part:** about a fifth of the cases, never looked at while stripping, run only at the end. It catches changes that were tuned to the visible cases.

## Store it

Put the eval in the repo (`speedup/evals/`): cases, baseline outputs, grader, and one command that runs a chosen split and prints scores per category plus performance numbers.
