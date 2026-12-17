---
name: seeding
description: Capture the user's thoughts as source-referenced cards in a git repo. Use when the user dictates or pastes thoughts, ideas or notes to keep, or says "seed".
---

Turn raw input into cards: one markdown file per thought, stored in a git repo. Capture only. Do NOT link cards, add tags, or reorganise existing cards.

Ask like the `grilling` skill: AskUserQuestion, one short question per dialog, no scrolling. Ask only what is needed.

Reply in the language the user writes in. Write card content (`title`, `thought`, `reasoning`) in that same language, never translated. Template keys and values stay English.

## Rules

- Save nothing the user has not seen and confirmed.
- Add no content that did not come from the user. Smooth only: clearer wording, coherent order. If unclear or contradictory, ask. Do NOT guess.
- Save only the confirmed version, not the original dictation.
- A card is finished only when it is committed and pushed to a repo.
- Look sources up. Never cite from memory.

## Process

1. **Split.** Identify the distinct thoughts. Show the split in one dialog; the user can merge, separate or drop. A single thought skips this step.
2. **Smooth.** Per thought, draft `title` (a short statement) and `thought` (1-3 sentences). Ask only about unclear or incoherent parts.
3. **Origin.** If the input names a source, do NOT ask; look it up. Otherwise ask: own thought, external source, or unclear. Own or unclear: skip to step 6.
4. **Reference.** Find the real source and fill every `reference` field. Several or uncertain matches: show them as choices. Not found: ask. Never guess.
5. **Check.** Read the full text. Find the passage and set `location`, `form` and `status`. Paywall, abstract only or unreachable is `not checkable`, never a guess.
6. **Confirm and store.** Show the complete card; the user confirms it. Repo: use the one the chat clearly names, otherwise ask which. Write `cards/<title-lowercase-hyphenated>.md`, commit, push. Name collision: ask.

## Template

```yaml
title: ""
captured: ""            # date
thought: ""             # confirmed wording; quotes verbatim in quotation marks
source:
  origin: own           # own | external | unclear
  reference:            # external only
    authors: ""
    year: ""
    title: ""
    published_in: ""    # journal or publisher
    doi: ""             # full link; books: isbn instead
    isbn: ""
    link: ""            # persistent link
  form: ""              # external only: quote | paraphrase | inference
  location: ""          # external only: page, section, figure or timestamp; inference: the passage it follows from
  reasoning: ""         # inference only: one sentence, how it follows
check:                  # external only
  status: ""            # verified | not verified | not checkable
  checked_on: ""        # date
```

Render: frontmatter holds `captured`, `source`, `check`; the body is `# <title>` followed by `thought`. Omit empty fields.

## Fields

`form` says how the thought relates to the source text: `quote` is verbatim, `paraphrase` restates what the text says, `inference` is not stated but follows from it.

`status` says whether the fully read text supports the thought in that form:

- `verified`: yes. `location` is mandatory.
- `not verified`: the text does not support it or contradicts it.
- `not checkable`: full text not accessible. Keep a `location` only if the user gave one. Never guess.

The user confirms `form`, `location` and `reasoning` with the card.
