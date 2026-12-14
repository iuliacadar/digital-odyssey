# D::0dy55ey

> This file is a copy of the root [`README.md`](../README.md), which is the source. The root README, this copy and its Romanian translation, [`ro/README.md`](../ro/README.md), change together, in the same commit.

> A bilingual interface-journal mapping code, structure, and recursive learning through a cinematic web system.

Romanian version: [`ro/README.md`](../ro/README.md)

RO: *D::0dy55ey* este un portofoliu bilingv, experimental, construit la intersecția dintre documentație tehnică, jurnal de învățare și design de interfață cinematic.

## Overview

D::0dy55ey is a bilingual edutainment portfolio and documentation platform built on three pillars: **technical** (clean, standards-compliant code), **pedagogical** (self-documenting explanations and structured learning paths), and **narrative** (a cinematic cosmic-navigation metaphor that turns the interface into a storytelling space).  

It brings together frontend study, visual systems, semantic architecture, backend fundamentals, databases, UX principles, and recursive thinking inside a single navigable project space.

Rather than displaying only polished outcomes, the project also preserves process: logs, structural experiments, interface studies, and technical iterations.

## Concept

The project is designed as more than a standard portfolio.  
It functions as a living archive of exploration, where code, research, interface design, and technical reflection are treated as parts of the same system.

Its visual language draws from command consoles, HUD structures, recursive blueprints, and cinematic navigation logic, turning documentation into part of the experience itself. The design is inspired by the philosophy of exploration, astronomy, astrophysics, literature, art, photography, music, cinema, and the works that shape the contemplative and technical tone of the project — with `Solaris` as a central atmospheric reference.

## Three Pillars

- **Technical pillar** — computer science, logic, web architecture, implementation discipline. Writing code that works, that is clean, and that follows standards.
- **Didactic pillar** — pedagogy, learning theory, clear transfer of knowledge. Making code explainable from within so that the source files teach as they document.
- **Narrative pillar** — humanistic culture, literary atmosphere, artistic imagination. Turning a technical interface into a space that tells a story of exploration and discovery.

## Core Goals

- Build a bilingual project space in English and Romanian.
- Document technical learning as a visible and structured journey.
- Combine educational clarity with a strong visual identity.
- Explore frontend, backend, database, UX, and deployment through modular, recursive design systems.
- Preserve both execution and reflection inside the same platform.

## Project Structure

```text
DIGITAL-ODYSSEY/
├── README.md                          # Main entry (RO/EN bridge)
├── JOURNAL-EN.md                      # Bilingual learning journal (English)
├── JOURNAL-RO.md                      # Bilingual learning journal (Romanian)
├── BACKLOG-EN.md                      # Ideas, postponed features, technical debt (English)
├── BACKLOG-RO.md                      # The same register (Romanian)
├── CULTURE-EN.md                      # The cultural references that shape the ship (English)
├── CULTURE-RO.md                      # The same catalogue (Romanian)
├── DEPLOY.md                          # How a change reaches the live site, and rollback
├── Makefile                           # deploy, deploy-status, rollback
├── CLAUDE.md                          # Notes for AI assistants working on the repository
├── 404.html                           # The GitHub Pages 404 (no root index.html, by design)
├── .nojekyll                          # Serve the files as they are (no Jekyll build)
├── .github/
│   └── workflows/                     # deploy.yml (publish to Pages), lint.yml (the four guards)
├── docs/                              # The reference shelf, indexed in docs/README.md
├── tools/                             # Checkers and tests, see tools/README.md
├── en/                                # English volume
│   ├── README.md                      # A copy of this README
│   ├── index.html                     # Volume entry / home
│   ├── bibliography.html              # References and resources
│   ├── bibliography.js                # Renders the bibliography from shared/data
│   ├── recursive-blueprint.html       # Self-documenting code explorer
│   ├── transmission.html              # The Astrogation Charter — the message in the bottle
│   ├── vault.html                     # The Seldon Vault — the novel's sealed chamber
│   ├── style.css                      # Local stylesheet
│   ├── script.js                      # Interactive logic
│   ├── favicon.svg                    # Brand icon
│   ├── apple-touch-icon.png           # Home-screen icon
│   ├── site.webmanifest               # Web app manifest
│   ├── frontend/                      # Frontend chapter
│   │   ├── html-log.html
│   │   ├── css-log.html
│   │   ├── javascript-log.html
│   │   ├── react-log.html
│   │   └── angular-log.html
│   ├── backend/                       # Backend chapter
│   │   ├── backend-core-log.html
│   │   ├── backend-architecture-log.html
│   │   ├── backend-language-log.html
│   │   ├── api-log.html
│   │   ├── auth-security-log.html
│   │   ├── testing-log.html
│   │   ├── performance-log.html
│   │   ├── middlware-log.html
│   │   ├── documentation-log.html
│   │   └── deployment-log.html
│   ├── database/                      # Database chapter
│   │   ├── sql-log.html
│   │   └── nosql-log.html
│   ├── data-bridge/                   # Data bridge chapter
│   │   └── json-log.html
│   ├── ux/                            # UX chapter
│   │   ├── ux-foundations-log.html
│   │   └── accessibility-log.html
│   ├── delivery/                      # Delivery chapter
│   │   ├── command-line-log.html      # The Linux shell; placeholder deck (Under Construction) until her notes fill it
│   │   ├── deployment-pipeline-log.html
│   │   ├── git-log.html
│   │   └── github-log.html
│   └── second-brain/                  # Exocortex chapter
│       └── second-brain-log.html      # Study methods; placeholder deck (Under Construction) until her notes fill it
├── ro/                                # Romanian volume (mirrors en/)
│   ├── README.md                      # The Romanian translation of this README
│   ├── index.html
│   ├── bibliography.html
│   ├── bibliography.js
│   ├── recursive-blueprint.html
│   ├── transmission.html
│   ├── vault.html
│   ├── style.css
│   ├── script.js
│   ├── favicon.svg
│   ├── apple-touch-icon.png
│   ├── site.webmanifest
│   ├── frontend/
│   ├── backend/
│   ├── database/
│   ├── data-bridge/
│   ├── ux/
│   ├── delivery/
│   └── second-brain/
└── shared/                            # Shared across both volumes
    ├── README.md                      # What lives here and why (English)
    ├── README-ro.md                   # The same, in Romanian
    ├── assets/images/                 # Images: brand (link-preview card, icon master), screenshots
    └── data/                          # bibliography-links, navigation-map, volume-status, vault-transmissions
```

## Current Scope

The project currently explores:

- semantic HTML and structured content architecture with rigorous head templates;
- cinematic CSS systems, responsive layout logic, CRT aesthetics, and glassmorphism HUD design;
- interactive JavaScript behavior, scroll-driven navigation, Intersection Observer tracking, and terminal typing animations;
- backend fundamentals: core architecture, APIs, authentication, middleware, testing, performance, and deployment;
- relational (SQL) and non-relational (NoSQL) database paradigms;
- JSON as a data-interchange bridge between frontend and data systems;
- UX foundations and web accessibility (WCAG, ARIA);
- version control workflows (Git, GitHub) and CI/CD pipeline concepts;
- recursive interface concepts and self-documenting design;
- bilingual content organization across parallel project layers.

## Local Setup

Clone the repository:

```bash
git clone https://github.com/iuliacadar/digital-odyssey.git
cd digital-odyssey
```

Then open the English or Romanian entry point locally with a development server such as Live Server in VS Code.

## Deploy

A change reaches the live site when its pull request is merged into `main`: the
deploy workflow then publishes to GitHub Pages by itself. `make deploy-status` watches
that run, and `make rollback` undoes the newest commit on `main` in an emergency.
`make deploy` (a direct push) still exists, but it is not the normal path.
See [`DEPLOY.md`](../DEPLOY.md) for prerequisites and rollback steps.

## Status

D::0dy55ey is currently in an active building and refactoring phase.  
The repository is being shaped as a long-form bilingual system that merges portfolio logic, technical documentation, and experimental interface design.

The Captain behind this console began charting the digital cosmos a few orbits ago and intends to keep exploring for many more. This project is both the vessel and the voyage — a living star chart of a learning journey that has no fixed destination, only horizons.

## Author

**Iulia Cadar** — Captain of this vessel, wanderer of cosmic planes.

By formation: a philosopher who studied the strange architectures of narrative space in American literature (weird tales, MA). By current expedition: a programmer charting the logical landscapes of frontend, backend, database, and deployment — one commit at a time.

This ship is her logbook, her laboratory, and her love letter to the art of learning out loud.

## License

This project is currently unlicensed. A license will be added in a future update.
