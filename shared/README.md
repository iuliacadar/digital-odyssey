# shared/ — Resources shared by both language volumes

Assets and structured data meant to be used by **both** volumes (`en/` and `ro/`).
Nothing here is language-specific; anything that differs per language lives in that
volume's own folder. Keeping the shared layer separate prevents duplication and
keeps each volume self-contained.

```
shared/
├── README.md                      # This file, in English
├── README-ro.md                   # This file, in Romanian
├── assets/                        # Binary and visual resources
│   └── images/                    # Raster images used in the journals
│       ├── brand/                 # Link-preview card (og-card.svg master + .png) and
│       │                          #   the apple-touch-icon.svg master (PNGs live in en/ and ro/)
│       └── prt-sc/                # Screenshots by chapter (prt-sc = print-screen)
│           ├── html/              #   HTML chapter captures (e.g. charset1024bytes_rule.png)
│           └── delivery/          #   Delivery chapter captures (e.g. git history)
└── data/                          # Machine-readable shared data, read by JS
    ├── bibliography-links.json    # The reference catalogue; read only by bibliography.js in en/ and ro/ (the Bibliography pages)
    ├── navigation-map.json        # Site map / nav structure shared across volumes (empty for now)
    ├── volume-status.json         # Completion / progress status per volume (empty for now)
    └── vault-transmissions.json   # The Seldon Vault: novel capsules + Nav-Gate quizzes
```

## Conventions

- Reference a shared resource from a volume as `../shared/<path>`.
- Add images for a journal page under `assets/images/prt-sc/<chapter>/` so captures
  stay grouped by topic.
- `bibliography-links.json` and `vault-transmissions.json` hold real data.
  `navigation-map.json` and `volume-status.json` are still empty files, placeholders
  that are filled when the pages they serve need them.

Romanian version: [`shared/README-ro.md`](./README-ro.md)
