# Notes Archive — D::0dy55ey

The captain's working notes. The raw material out of which the Sector pages
(the `*-log.html` journals) are eventually compiled.

---

## How this works — per-source note sheets

Each consulted resource gets **its own note sheet**, one Markdown file per
source, kept in the folder of its chapter:

```
docs/notes/
├── README.md          <- this file, the room's signpost
├── _template-source-notes.md
├── resource-library.md     <- the ledger of every source, consulted or queued
├── resource-library-ro.md  <- the same ledger, in Romanian
├── html/              <- HTML chapter
│   ├── khan-academy-intro-html-css.md
│   └── ... (one file per source, as they are consulted)
├── typescript/        <- TypeScript chapter
├── backend/           <- Backend chapter
└── database/          <- Database chapter (SQL and NoSQL)
```

A chapter folder is created with its first sheet, so only four exist so far.
The table below is the chapter index, including the chapters that have no folder
yet; the folders hold only note sheets.

Rules of the sheet:

1. A sheet follows **the source's own organization** (its chapters, its order),
   not any imposed curriculum.
2. Notes are written **in the captain's own words**, like class notes — what was
   *understood*, not just what was *seen*.
3. Code snippets copied while rehearsing, and open questions, are recorded as
   they appear. Questions marked `❓`.
4. New sheets are copies of `_template-source-notes.md` renamed to the source.

## When the synthesis happens

Only **after the reading/watching phase** of a chapter do we compile all the
source sheets into a *personal curriculum structure* — the ordering and topic
organization we consider best. The notes drive the structure; the Sector pages
(`html-log.html`, etc.) adapt to it, never the reverse.

The existing day-articles in those pages are **styling tests** (the `<pre><code>`
CRT blocks, the `.semantic-module` cards), not a fixed curriculum. They change
whenever a better arrangement emerges.

---

## Chapter folders

| Folder | Chapter | Source sheets | Status |
|---|---|---|---|
| `html/` | HTML | Khan Academy — Intro to HTML/CSS | in progress |
| — | CSS | — | not begun (no folder yet) |
| — | JavaScript | — | not begun (no folder yet) |
| `typescript/` | TypeScript | Handbook, Total TypeScript, Deep Dive, Type Challenges | queued |
| — | React | — | not begun (no folder yet) |
| — | Angular | — | not begun (no folder yet) |
| `backend/` | Backend | MDN — Introduction to the server side, web.dev — Rendering on the Web | not started |
| `database/` | Database (SQL and NoSQL) | Khan Academy — Intro to SQL (in progress); C. J. Date — *An Introduction to Database Systems*, Hernandez — *Database Design for Mere Mortals*, GeeksforGeeks — Introduction of ER Model (queued) | in progress |
| — | JSON / data bridge | — | not begun (no folder yet) |
| — | UX | — | not begun (no folder yet) |
| — | Delivery (Git, GitHub, pipeline) | — | not begun (no folder yet) |

---

*Take notes freely. Messy is fine — they will be refined. The only discipline is:
note what you understood, not just what you saw.*
