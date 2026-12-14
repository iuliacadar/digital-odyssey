# docs/ — The Reference Shelf

The project's bilingual methodology and reference material. Reference documents
are written in both English and Romanian, as a pair: the English version and its
Romanian translation. Two files are English only, because they are records rather
than reference: the audit in `audits/` and the journal concordance. Pair naming is
mixed (`legend-en.md` / `legend-ro.md`, `work-deontology.md` / `work-deontology-ro.md`,
`DECISIONS-EN.md` / `DECISIONS-RO.md`); the Files column gives the real names.

## Documents

| Document | What it holds | Files |
|---|---|---|
| Comment legend | The `@tag` annotation system used in HTML/CSS/JS code (`@block`, `@group`, `@meta`, `@reason`, `@bridge`, ...) | `legend-en.md` / `legend-ro.md` |
| Semantic field manual | A technical index of every HTML element used in the project, with its semantic role and its narrative meaning in the spaceship metaphor | `semantic-field-manual-en.md` / `semantic-field-manual-ro.md` |
| Work deontology | The rules of the voyage — commit conventions (rule #7), the DAY 22 permanent construction log (rule #9), scope discipline | `work-deontology.md` / `work-deontology-ro.md` |
| Git/PR workflow guide | How work reaches `main`: branch, commit, push, pull request and checks (sending); reading, merging and the local clean-up (receiving) | `git-workflow-en.md` / `git-workflow-ro.md` |
| Curriculum | The flight plan: the order of the reading phases, sector by sector (not the lessons themselves) | `CURRICULUM.md` / `CURRICULUM-ro.md` |
| Decisions | The numbered record of the decisions that shape the ship: what was decided, why, and where it is written down | `DECISIONS-EN.md` / `DECISIONS-RO.md` |
| Journal concordance | The real calendar behind the JOURNAL's ship's reckoning, from DAY 33 on: for each DAY, its real dates, its commits and the EN/RO lines that carried them; kept by the Scribe | `journal-concordance.md` (English only) |
| Cost ledger | What the voyage has cost, round by round, at API prices: the tables, the totals and the method, kept by the Quartermaster; the journal's *Fuel log* lines point here | `ledger/cost-ledger.md` / `ledger/cost-ledger-ro.md` |
| Audits | Dated, read-only audits of the whole repository; each states the commit it audited | `audits/` (English only) |
| Drafts | Working drafts, not final text (e.g. the DAY 22 retouch, BACKLOG item 011) | `drafts/day22-draft-en.md` / `drafts/day22-draft-ro.md` |
| Design archive | Static prototypes and stills of design concepts, kept after a choice is made; `seven-volumes/` holds the three concepts for seven volumes and says which one was built and why | `design/` (each folder has README.md / README-ro.md) |
| Notes | The captain's working notes, one per-source sheet per chapter, and the resource library (the ledger of every source); raw material for the `*-log.html` pages | `notes/` (see its own README) |

## Conventions

- Reference a document from the project root or a volume as `docs/<file>`.
- Every new reference document is added as an EN/RO pair, translated in full.
- Keep this table in sync when a document is added or renamed. The root `README.md`
  points here instead of listing every document, so this table is the one to update.

Romanian version: [`docs/README-ro.md`](./README-ro.md)
