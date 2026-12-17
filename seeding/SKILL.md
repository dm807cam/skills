---
name: seeding
description: Capture the user's thoughts as source-referenced cards in a git repo. Use when the user dictates or pastes thoughts, ideas or notes to keep, or says "seed".
---

Turn raw input into cards: one markdown file per thought, stored in a git repo. Capture only. Do NOT link cards, add tags, or reorganise existing cards.

Ask like the `grilling` skill: AskUserQuestion, one short question per dialog, no scrolling. Ask only what is needed.

## Rules

- Save nothing the user has not seen and confirmed.
- Add no content that did not come from the user. Smooth only: clearer wording, coherent order. If unclear or contradictory, ask. Do NOT guess.
- Save only the confirmed version, not the original dictation.
- A card is finished only when it is committed and pushed to a repo.
- Look sources up. Never cite from memory.

## Process

1. **Split.** Identify the distinct thoughts. Show the split in one dialog; the user can merge, separate or drop. A single thought skips this step.
2. **Smooth.** Per thought, draft `titel` (a short statement) and `gedanke` (1-3 sentences). Ask only about unclear or incoherent parts, then have the user confirm the draft.
3. **Source.** If the input names a source, do NOT ask; look it up. Otherwise ask: own thought, external source, or unclear.
4. **Reference.** Find the real source and fill every field. Several or uncertain matches: show them as choices. Not found: ask. Never guess.
5. **Check.** Read the full text and set `status`. Paywall, abstract only or unreachable is `nicht prüfbar`, never a guess.
6. **Store.** Repo: use the one the chat clearly names, otherwise ask which. Write `cards/<titel-lowercase-hyphenated>.md`, commit, push. Name collision: ask.

## Template

```yaml
titel: ""
erfasst: ""          # date
gedanke: ""          # confirmed wording
quelle:
  herkunft: eigen    # eigen | fremd | unklar
  referenz:          # fremd only
    autoren: ""
    jahr: ""
    titel: ""
    erschienen_in: ""  # journal or publisher
    doi: ""            # full link; books: isbn instead
    isbn: ""
    link: ""           # persistent link
prüfung:             # fremd only
  status: ""         # verifiziert | abgeleitet | nicht verifiziert | nicht prüfbar
  geprüft_am: ""
  herleitung: ""     # abgeleitet only: one sentence, which passage it follows from
```

Render: frontmatter holds `erfasst`, `quelle`, `prüfung`; the body is `# <titel>` followed by `gedanke`. Omit empty fields.

## Status

- `verifiziert`: stated explicitly in the fully read text.
- `abgeleitet`: not stated, but follows from the fully read text. The user confirms the `herleitung`.
- `nicht verifiziert`: the text does not support it or contradicts it.
- `nicht prüfbar`: full text not accessible.
