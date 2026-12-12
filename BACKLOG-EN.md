# D::0dy55ey — BACKLOG-EN.md

This document centralizes ideas, postponed features, refactors, and technical debt for the project. Inline code comments remain useful for local context, but the backlog acts as the main register for items planned for later implementation.

## How to use

- Add a new entry as soon as an important idea appears.
- Keep each item short and clear.
- Mark status, priority, phase, and affected files.
- When the idea is implemented, move it to the "Implemented" section or mark it as "Done".

## Status legend

- `Proposed` — noted idea, not concretely planned yet.
- `Deferred` — accepted idea, intentionally postponed.
- `Planned` — assigned to a clear future phase.
- `In progress` — actively being worked on.
- `Done` — implemented.
- `Dropped` — intentionally abandoned with a reason.

## Priority legend

- `High` — affects architecture, navigation, or global consistency.
- `Medium` — significantly improves the project, but does not block progress.
- `Low` — polish, refinement, or optional extension.

## Active backlog

### 001 — Theme system: Stellar Day / Deep Night

**Title:** Theme system: Stellar Day / Deep Night

**Description:** Implement a light/dark toggle for the entire project, based on a dual matrix of color and contrast variables.

**Status:** Deferred
**Priority:** Medium
**Phase:** After CSS core transfer

**Why later:** The current theme is dark-first, and immediate implementation would duplicate work before the migration and cleanup of the base modules.

**Affected files:** `ro/style.css`, `en/style.css`, `ro/index.html`, `en/index.html`

**Implementation conditions:**
- core variables are cleanly transferred;
- main structural modules are stabilized;
- contrast is verified for both themes;
- `theme-color` can become dual inside `<head>`.

---

### 003 — Dedicated article/sector for frontend validation

**Title:** Validation at the end of frontend chapters

**Description:** Add a validation sector or daylog at the end of the chapters in the frontend volume, for HTML, CSS, and where relevant JavaScript. The section will record structure, syntax, compatibility, and best-practice checks, together with the tools used, including `.hintrc`.

**Status:** Planned

**Priority:** Medium

**Phase:** After the main frontend chapters are stabilized

**Why this idea exists:** Validation works as a closing stage of the study and completes the technical documentation of the chapter without becoming a separate volume.

**Affected files:** `html-log.html`, `css-log.html`, `javascript-log.html`, `.hintrc`

**Steps:**
- add a validation sector at the end of the HTML chapter;
- add a validation sector at the end of the CSS chapter;
- add JS validation only where there is project-specific logic to verify;
- record the validation tools and the main findings;
- mention `.hintrc` as part of the verification setup.

**Completion conditions:**
- validation is integrated coherently into each chapter structure;
- the section remains short, clear, and aligned with the backlog style;
- `.hintrc` is documented or excluded in a justified way.

---

### 004 — Verify text-size-adjust on mobile devices at launch

**Title:** Verify text-size-adjust on mobile devices at launch

**Description:** Check if removing `-webkit-text-size-adjust`, `-moz-text-size-adjust`, and `text-size-adjust` declarations affects text rendering on real mobile devices (iOS Safari, Chrome Android, Firefox Android). If text inflation or scaling issues appear on any device, restore the declarations.

**Status:** Proposed
**Priority:** Low
**Phase:** At launch / first mobile testing round

**Why later:** The declarations were removed to eliminate VS Code linter warnings. The viewport meta tag should handle text inflation, but actual mobile testing is needed to confirm. Low priority because the impact is cosmetic and does not affect desktop users.

**Affected files:** `en/style.css`, `ro/style.css`

**Implementation conditions:**
- test on iOS Safari (iPhone/iPad) — check text size after landscape rotation;
- test on Chrome Android — check text size on zoom;
- test on Firefox Android — check text size on zoom;
- if any issue appears, restore `-webkit-text-size-adjust: 100%` (Safari), `-moz-text-size-adjust: 100%` (Firefox), and `text-size-adjust: 100%` (Chrome/Edge/Samsung).

---

### 008 — Launch preparation: security, empty log content, deploy config

**Title:** Launch preparation — noopener, empty log pages, deploy config

**Description:** Address the blockers identified in the launch readiness assessment before going live. (GitHub Pages will serve `en/` as root; no root `index.html` needed.)

**Status:** Proposed
**Priority:** High
**Phase:** Pre-launch

**Why now:** The main pages (index, bibliography, transmission, recursive-blueprint) are production-ready, but 40+ empty/lorem log pages, and missing `rel="noopener noreferrer"` on some `target="_blank"` links prevent public deployment.

**Root URL options (no root `index.html`):**

The project has no root `index.html` — Pages serves `en/` and `ro/` as sibling subfolder sites. Three approaches to handle the bare root:

| # | Approach | Visitor at `https://.../digital-odyssey/` sees | Trade-off |
|---|---|---|---|
| 1 | Set Pages source to `/en` in repo Settings | EN index served at root URL | RO becomes `.../digital-odyssey/ro/`; canonical URLs change |
| 2 | Create a root `404.html` that redirects to `/en/index.html` | Automatically redirected to EN index | Uses 404 mechanism as redirect — pragmatic but not "clean" |
| 3 | Accept bare root as 404, document `en/` as canonical | 404 at root — visitors use `.../digital-odyssey/en/` directly | Cleanest for existing code; requires users to know the `/en/` path |

At time of writing, canonical URLs in `og:url` and `link[rel=canonical]` point to `.../digital-odyssey/en/index.html`. Option 3 is the simplest match for the current architecture, but the choice is deferred to launch.

**Decision (implemented):** Option 3 — bare root returns GitHub Pages' standard 404 handling via a root `404.html` stub; `en/` remains canonical. The root `404.html` is a self-contained landing/error page (inline styles, no build step) that GitHub Pages serves automatically for any unmatched path under the project, including the bare root `https://iuliacadar.github.io/digital-odyssey/`. It briefly explains there is no root content and links to `./en/index.html` (canonical) and `./ro/index.html`. No repo code links to the bare root expecting content — `en/index.html` and `ro/index.html` already carry the `og:url`/`link[rel=canonical]` pointing at `.../en/index.html`, and a repo-wide search found zero internal `href`s targeting the bare project root. No Pages Settings change (source path) or `.github/workflows/` redirect workflow is required — GitHub Pages' built-in 404 mechanism picks up `/404.html` from the published root automatically once Pages is enabled for this repo.

**Affected files:** `en/*.html`, `ro/*.html`, `en/style.css`, `ro/style.css`, `.github/workflows/deploy.yml`, `shared/data/*.json`, `404.html` (only for option 2)

**Steps:**
- decide on root URL approach (option 1, 2, or 3);
- implement the chosen approach;
- add `rel="noopener noreferrer"` to all `target="_blank"` links across all HTML files;
- fill or remove the 18 empty structural-shell log pages per language (or add a "🚧 Under Construction" banner);
- replace Lorem Ipsum text in `html-log.html`, `css-log.html`, `javascript-log.html`, `sql-log.html` with real content;
- populate or remove the 3 empty JSON files in `shared/data/`;
- add GitHub Actions deployment workflow (or enable Pages via repo Settings);
- optional: add a `CNAME` file for a custom domain.

**Completion conditions:**
- `https://iuliacadar.github.io/digital-odyssey/en/` shows the EN index;
- no `target="_blank"` link lacks `rel="noopener noreferrer"`;
- no log page shows an empty body or placeholder text without an "Under Construction" banner. **Done:** every log deck that still renders filler or an empty body carries a `🚧 Under Construction` / `🚧 În Construcție` banner directly beneath the category header — 24 decks at the time of writing. The other 22 have since been written and their banners were pruned, because a notice left on finished prose is the same lie with its sign flipped: it tells a reader that real content is placeholder and sends them away from a completed page. Styling is Module 32 in `en/style.css` / `ro/style.css`, with narrow-deck metrics in Module 00.2 §B6. `tools/add-uc-banner.py` writes banners in (`--apply`) and takes them back out when a deck is finished (`--prune`); `tools/check-uc-banner.py` is the regression gate and runs in `.github/workflows/lint.yml`. The gate fails in BOTH directions — a deck showing filler with no banner (NAKED) and a written deck still carrying one (STALE) — and it judges empty bodies as well as filler, so a blank deck cannot pass by containing no "lorem". Because `--prune` edits pages other work is actively writing, `tools/test-uc-prune-safety.py` proves removal deletes banner lines only, and `tools/test-uc-prune-selftest.py` proves that proof can still fail by injecting three real faults; both run in CI.
- deployment is automated or documented with a single command. **Done:** `.github/workflows/deploy.yml` auto-publishes `main` to GitHub Pages on every push (Pages source = GitHub Actions, confirmed live); `make deploy` / `git push origin main` is the one-command trigger. See `DEPLOY.md` for prerequisites and rollback.

---

### 010 — Customize meta-description and meta-keywords per log page

**Title:** Customize meta-description and meta-keywords per log page

**Description:** All generated log pages currently have CSS-themed `meta description` and `meta keywords` copy-pasted from the css-log template (e.g., "A structured log documenting the exploration of CSS..."). These must be rewritten to accurately reflect each page's actual educational content. Fix during content writing — when DAY 01 of a log page is filled, update its description and keywords at the same time.

**Status:** Planned
**Priority:** Medium
**Phase:** Content creation (concurrent with each log page's first content pass)

**Why not now:** Descriptions and keywords must match the actual content of the page. Writing accurate descriptions before content exists would mean rewriting them later. Doing both together is the efficient approach.

**Affected files:** All 23 log pages in both languages (46 files) — generated pages + the 3 manual pages (css-log, html-log, sql-log) which already have topic-appropriate descriptions and are excluded.

**Steps:**
- When writing DAY 01 content for a log page, update `<meta name="description">` to reflect the page's actual subject
- Update `<meta name="keywords">` with topic-relevant terms
- Ensure `og:description` stays aligned with `meta description`
- Sync changes to the RO mirror page

**Completion conditions:**
- Every log page has a unique, accurate meta description and keyword set
- No page retains the CSS-themed placeholder text

---

### 011 — Retouch DAY 22 as the blueprint of the blueprint

**Title:** Retouch DAY 22 as the blueprint of the blueprint

**Description:** Rewrite the DAY 22 journal entry (The Longest Wednesday) as the ship's meta-layer: the construction story told from the perspective of the code/machine — a ledger of the tools, commands, mechanisms, and storage that built `D::0dy55ey`, not a re-narration of what each day did. The reader should be able to "touch" the actual methods: the PowerShell generation and translation pipelines, `git mv` and history surgery, the nine mechanisms and their events/guards, `localStorage` as the no-server backend, the Fetch API data bridge, the journals read as live data, and the comment/tag taxonomy. A preserved draft of the intended register and skeleton lives at `docs/drafts/day22-draft-en.md`, with its Romanian mirror at `docs/drafts/day22-draft-ro.md`.

**Status:** Deferred
**Priority:** Medium
**Phase:** After the log pages are filled with content, just before release

**Why not now:** The existing DAY 22 text is currently judged superior to any draft, and the editorial intent is not yet fully clear. Letting the log pages gain their content will mature the understanding of what DAY 22 should be. In the meantime, the DAY 22 Construction Log appendix keeps recording technical method as the work proceeds.

**Affected files:** `JOURNAL-EN.md`, `JOURNAL-RO.md`, `docs/drafts/day22-draft-en.md`, `docs/drafts/day22-draft-ro.md`

**Steps:**
- review the preserved draft and settle the final voice;
- re-house DAY 22's factual payload under tool-centred headings, compressing to cross-references what the other days already narrate;
- verify every technical claim against the source (mechanisms table, pipelines, storage keys, counts);
- write the Romanian mirror in parallel, same structure and voice;
- decide whether the Construction Log appendix items fold into the new parts or remain as the running construction log.

**Completion conditions:**
- DAY 22 reads as the machine's construction ledger, not a repeat of the diary;
- every retained fact stays accurate;
- RO mirrors EN in structure and voice.

---

### 012 — Captain's polish pass on the Romanian journal

**Title:** RO journal polish pass (captain-owned)

**Description:** A full re-read of `JOURNAL-RO.md`, from ZIUA 00 to the current day, to polish grammar, gender/numeral agreement, voice, and phrasing by hand. The captain does this herself; the AI may assist on request. Includes the newly drafted ZIUA 30, which will also be re-read in the same pass.

**Status:** In progress
**Priority:** Medium
**Phase:** Ongoing, alongside journal writing

**Why this item exists:** The Romanian journal is the ship's native teaching voice. A second, human pass catches what a machine pass cannot — cadence, idiom, agreement, and the places where the captain's phrasing outruns the AI's.

**Affected files:** `JOURNAL-RO.md`

**Completion conditions:**
- ZIUA 00 → current day re-read and polished;
- no remaining gender/numeral agreement errors;
- the captain's final phrasing stands in every entry.

---

### 013 — Dynamic Sidebar Index Generation

**Title:** Dynamic sidebar index generation

**Description:** Instead of manually writing 1000+ sidebar links, a script generates the `<li>` elements from the page's own content blocks. Essential for the extended HTML-Log journal pages.

**Status:** Done (MECANISM 11 in `en/script.js` and `ro/script.js`)
**Priority:** Medium
**Phase:** When the extended HTML-Log journal pages are built

**Why later:** The current pages still have hand-written sidebars; generating them becomes worthwhile once the extended log pages multiply the link count.

**Affected files:** `en/script.js`, `ro/script.js`, `en/frontend/html-log.html`, `ro/frontend/html-log.html` (and future extended HTML-Log pages)

**Correction to the original premise.** The wording above ("extract the text from every `<h3>`") turned out to be wrong in two ways, discovered during the audit:

1. **Sources are content blocks, not `<h3>` elements.** Sidebar entries come from `article.log-entry` *and* `div.sector-announcement`, merged in document order. Sector announcements contain an `<h2>`, never an `<h3>`, so an h3-only scan silently loses every one of the 182 week dividers. `*-sector-00` is excluded — it exists in the content but never had a sidebar entry.
2. **Anchors are read from the existing `id`, never slugged from heading text.** `href = "#" + element.id`. The ids are authored and identical across `en/` and `ro/`, while heading text is translated — slugging would produce different anchors per language and would break MECANISM 02's `.sidebar-nav a[href="#id"]` lookup.

**Steps:**
- write a generator that scans each page for `article.log-entry` and `div.sector-announcement`;
- produce the matching `<li>` elements in the sidebar;
- keep the generated output byte-identical in `en/` and `ro/`.

**Completion conditions:**
- sidebars are derived from the page's actual content;
- no manual link list needs maintenance.

---

### 014 — Search & Filter Archive

**Title:** Search and filter archive

**Description:** A search bar in the sidebar that filters log entries by keyword (e.g. "Flexbox", "Joins", "Loops") in real time, using the browser's built-in filter or a simple text-matching algorithm.

**Status:** Proposed
**Priority:** Medium
**Phase:** After the log pages are populated with content

**Why later:** Filtering is only useful once the entries actually exist and are numerous.

**Affected files:** `en/script.js`, `ro/script.js`, and the sidebar markup on every log page

**Completion conditions:**
- typing a keyword filters the visible log entries live;
- the feature behaves identically in both languages.

---

### 015 — Dynamic Navbar Offset Calculation

**Title:** Dynamic navbar offset calculation

**Description:** Instead of hardcoding the 100px offset in MECANISM 05, JavaScript will measure the actual navbar height at runtime and adjust `scroll-margin-top` dynamically for every device.

**Status:** Proposed
**Priority:** Low
**Phase:** A later calibration pass across breakpoints

**Why later:** The hardcoded value works on the current layout; runtime measurement is polish, not a blocker.

**Affected files:** `en/script.js`, `ro/script.js`, `en/style.css`, `ro/style.css`

**Completion conditions:**
- anchor scrolling stays precise on every viewport height;
- the hardcoded offset in MECANISM 05 is removed.

---

### 016 — Note Export System

**Title:** Note export system

**Description:** Extend MECANISM 04 with a "download" button that compiles all saved notes into a single markdown or text file for offline reference.

**Status:** Proposed
**Priority:** Medium
**Phase:** After the note persistence system is stable

**Why later:** Export is a natural follow-up once notes are saved reliably across pages.

**Affected files:** `en/script.js`, `ro/script.js`

**Completion conditions:**
- all saved notes are compiled into one downloadable file;
- the export works in both languages.

---

### 017 — Command Line Log: the fourth Delivery log

**Title:** Command Line Log: the fourth Delivery log

**Description:** A log page for the Linux command line, `delivery/command-line-log.html`, approved by the captain on 2026-11-18 as an empty structure like the other placeholder decks, to be filled later from her Linux-tour notes. The structure is built: the page is a copy of `git-log.html` with five sectors (The Terminal, Navigation & Files, Pipes & Redirection, Permissions & Processes, Shell Scripting), one Lorem-ipsum day shell per sector (`cli-day00` … `cli-day04`), and the Under Construction banner. It is linked from the Delivery Deck on `index.html` (a 4th card and a 4th HUD link), from the HUD and the source-tab console of `recursive-blueprint.html`, and from the README file trees; `tools/inject_log_content.py` knows it under the topic key `commandline`.

**Status:** In progress
**Priority:** Medium
**Phase:** Content creation, when her Linux-tour notes are ready

**Why the content waits:** The sectors follow the order of her sources (Shotts' *The Linux Command Line*, checked against MIT's *Missing Semester*), but the days inside them should be her own study, not invented in advance. Each sector carries an `@todo` comment naming what she plans to log there.

**Affected files:** `en/delivery/command-line-log.html`, `ro/delivery/command-line-log.html`, `en/index.html`, `ro/index.html`, `en/recursive-blueprint.html`, `ro/recursive-blueprint.html`, `README.md`, `en/README.md`, `ro/README.md`, `tools/inject_log_content.py`

**Steps:**
- write the days of each sector, in both languages, as new `article.log-entry` shells with the next free `cli-dayNN` id, or fill the five shells through `tools/inject_log_content.py` with a `commandline` content file;
- update the meta description and keywords to the written content (see 010);
- remove the Under Construction banner with `tools/add-uc-banner.py --prune` once no filler remains.

**Completion conditions:**
- every day on the page carries her real prose, in EN and RO;
- `tools/check-uc-banner.py` reports both pages as CONTENT, with no banner left.

---

### 018 — Second Brain Log: the first content, after the Obsidian lesson

**Title:** Second Brain Log: the first content, after the Obsidian lesson

**Description:** The seventh volume, The Exocortex (study methods: Obsidian, the second brain, note-taking), enters as an empty structure, like the Command Line Log: `second-brain/second-brain-log.html` in EN and RO, with the Under Construction banner. Its first days are written from her own notes, after her Obsidian lesson with Prof. Ada and the ~6 h front-load of `docs/CURRICULUM.md` §3 "Continuous — The Exocortex".

**Status:** Planned
**Priority:** Medium
**Phase:** Content creation, after the Obsidian lesson

**Affected files:** `en/second-brain/second-brain-log.html`, `ro/second-brain/second-brain-log.html`

**Completion conditions:**
- every day on the page carries her real prose, in EN and RO;
- `tools/check-uc-banner.py` reports both pages as CONTENT, with no banner left.

---

### 019 — Nav-Gate quiz for the seventh capsule, *The Navigator's Logbook*

**Title:** Nav-Gate quiz for the seventh capsule

**Description:** The vault's seventh capsule (`vault-second-brain` in `shared/data/vault-transmissions.json`) ships as a shell: `DAY ??`, `pending`, 7 ship-hours, and no `quiz` key. Its Nav-Gate quiz is owed: five questions, EN + RO, in the shape of the other capsules' quizzes, written from her notes once 018 has content, not before.

**Status:** Planned
**Priority:** Medium
**Phase:** After 018

**Affected files:** `shared/data/vault-transmissions.json`

**Completion conditions:**
- the capsule carries a `quiz` with `title`, `passThreshold` and its questions, in EN and RO;
- the questions test what her own notes say.

---

## Implemented

Move completed items here, keeping the date and a short note about what changed.

### Example

**ID:** 000
**Title:** Example completed item
**Date:** YYYY-MM-DD
**Note:** Short summary of the implementation.

---

Move completed items here, keeping the date and a short note about what changed.

### Example

**ID:** 000
**Title:** Example completed item
**Date:** YYYY-MM-DD
**Note:** Short summary of the implementation.

---

### 009 — Log page template: clone digital-odyssey-v1 structure into all log pages

**Date:** 2026-07-30 (DAY 22)
**Note:** All 54 HTML files (27 EN + 27 RO) now have the complete 29-day structural skeleton (sidebar, day sections, mission-status, footer) via template generation scripts. The structural clone is complete. The 3 manually-written pages (html-log, css-log, sql-log) still have incomplete day counts and ghost sidebar links — these will be filled during content creation starting DAY 24. The original 18 empty shells per language no longer exist; every page has a visible, navigable framework.

---

### 002 — Recursive pages with complete metadata

**Date:** 2026-07-27
**Note:** All HTML pages (main pages + all 23 log pages per language; count corrected 2026-11-10) now have complete `<head>` — charset, viewport, title, meta description, theme-color, favicon — with language-appropriate pedagogical comments. The `@meta:` annotation documents each tag. RO mirrors EN structurally. The two original backlog copies (one "In progress", one "Planned") were consolidated and moved here.

---

### 005 — Holographic HUD Console navigation for index + icosahedron portal

**Date:** 2026-07-27
**Note:** Fully implemented across both languages. HUD overlay with all 6 volumes and sub-log links, glassmorphism CSS with staggered boot-sequence animations, JS toggle with outside-click and Escape key close. Icosahedron portal links index → recursive-blueprint.html; mini-reactor links back to index. Footer includes transmission link and EN/RO language toggle. "Return to Command Deck" retained alongside HUD as an explicit navigation aid (design choice, not incompleteness).

---

### 006 — CSS Console Repairs and UI Calibrations

**Date:** 2026-07-23

**Scope:** Visual refinements across the entire fleet.

**Changes:**
- Reduced `.armillary-reactor-core` margins from 140px to 60px (top/bottom) to keep icosahedron bottom faces within viewport on page load.
- Reduced `.blueprint-container` margin-top from 100px to 40px and tightened `.terminal-split`, `.blueprint-demo-text`, and `.recursive-reactor-wrapper` spacing for the mini-reactor.
- Removed `overflow: hidden` from `.hero` to stop 3D face clipping.
- Added `class="return-btn"` to all 50 "← Return to Command Deck" links so subdirectory pages get the same green dashed border style as root pages.
- Restyled `.footer-links a` to match `.archive-link` (green border, green glow hover).
- Restyled `.hud-toggle` to match the return-btn style (green dashed border, green hover).
- Made `.hud-overlay` fully opaque (`rgb(10, 11, 30)`) and full-screen (`calc(100vh - 60px)`).
- Added `aria-label` to both reactor portals for accessibility.
- Updated and restyled `.lang-toggle-active` to filled green background.
- Added Day 10 — Reparations Log section to JOURNAL-EN.md and JOURNAL-RO.md.
- Synced all CSS changes to `ro/style.css`.

**Files affected:** `en/style.css`, `ro/style.css`, `en/index.html`, `en/recursive-blueprint.html`, `ro/index.html`, `JOURNAL-EN.md`, `JOURNAL-RO.md`, `BACKLOG-EN.md`, `BACKLOG-RO.md`.

---

### 007 — Index Restructuring, Data Bridge Annex, Pedagogical Comments, and Branding Finalisation

**Date:** 2026-07-24

**Scope:** Final restructuring of EN/RO index pages, Data Bridge as annex volume, new branding, journal rename.

**Changes:**
- Expanded `en/index.html` and `ro/index.html` from 2 to 6 volumes in build order.
- Added `bridge-volume` section with `.bridge-volume` CSS class (amber dashed border, glow, bridge-shake animation).
- Added comprehensive pedagogical comments (`@block`, `@meta`, `@reason`, `@path`, `@warning`, `@bridge`, `@theme`) to every block in both index files.
- Updated branding: EN `"Signals from the Digital Deep" / "From the Digital Deep"`, RO `"Semnale din Adâncul Digital" / "Din Adâncul Digital"`.
- Mobile UI refinements: subtitle 9px, `.armillary-band-container` 100%, tighter `.hud-toggle`, `.footer-links a`, `.return-btn`, `.footer p`.
- Translated and cloned EN structure → RO with Romanian comments.
- Renamed `JURNAL-EN.md` → `JOURNAL-EN.md` and `JURNAL-RO.md` → `JOURNAL-RO.md`.
- Updated all README and BACKLOG references to the renamed journal files.
- Added DAY 11 entries to both journals and both backlogs.

**Files affected:** `en/index.html`, `ro/index.html`, `en/style.css`, `ro/style.css`, `JOURNAL-EN.md`, `JOURNAL-RO.md`, `BACKLOG-EN.md`, `BACKLOG-RO.md`, `README.md`, `en/README.md`, `ro/README.md`.
