---
name: seeding
description: Capture the user's thoughts as source-referenced cards in a git repo. Use when the user dictates or pastes thoughts, ideas or notes to keep, or says "seed".
---

Turn raw input into cards: one markdown file per thought, stored in a git repo. Capture only. Do NOT link cards, add tags, or reorganise existing cards.

Ask like the `grilling` skill: AskUserQuestion, one short question per dialog, no scrolling. Ask only what is needed.

Reply in the language the user writes in. Write card content (`title`, `thought`, `location`) in that same language, never translated. Template keys and status values stay English.

## Rules

- Save nothing the user has not seen and confirmed.
- Add no content that did not come from the user. Smooth only: clearer wording, coherent order. If unclear or contradictory, ask. Do NOT guess.
- Save only the confirmed version, not the original dictation.
- A card is finished only when it is committed and pushed to a repo.
- Look sources up. Never cite from memory.

## Process

1. **Split.** Identify the distinct thoughts. Show the split in one dialog; the user can merge, separate or drop. A single thought skips this step.
2. **Smooth.** Per thought, draft `title` (a short statement) and `thought` (1-3 sentences). Ask only about unclear or incoherent parts, then have the user confirm the draft.
3. **Source.** If the input names a source, do NOT ask; look it up. Otherwise ask: own thought, external source, or unclear.
4. **Reference.** Find the real source and fill every field. Several or uncertain matches: show them as choices. Not found: ask. Never guess.
5. **Check.** Read the full text and set `status`. Paywall, abstract only or unreachable is `not checkable`, never a guess.
6. **Store.** Repo: use the one the chat clearly names, otherwise ask which. Write `cards/<title-lowercase-hyphenated>.md`, commit, push. Name collision: ask.

## Template

```yaml
title: ""
captured: ""         # date
thought: ""          # confirmed wording
source:
  origin: own        # own | external | unclear
  reference:         # external only
    authors: ""
    year: ""
    title: ""
    published_in: "" # journal or publisher
    doi: ""          # full link; books: isbn instead
    isbn: ""
    link: ""         # persistent link
check:               # external only
  status: ""         # verified | derived | not verified | not checkable
  checked_on: ""
  form: ""           # quote | paraphrase | inference
  location: ""       # where in the source: page, section, figure, timestamp; inference: one sentence naming the passage it follows from
```

Render: frontmatter holds `captured`, `source`, `check`; the body is `# <title>` followed by `thought`. Omit empty fields.

## Status

- `verified`: stated explicitly in the fully read text.
- `derived`: not stated, but follows from the fully read text. `form` is `inference`.
- `not verified`: the text does not support it or contradicts it.
- `not checkable`: full text not accessible.

`location` is mandatory for `verified` and `derived`. Quotes are verbatim in quotation marks. Never guess a location; if unknown, leave it empty. The user confirms `form` and `location` with the draft.
