# Seven volumes as one shape: three concepts for the Command Deck menu and the Seldon Vault

**t_3ee54860 · uiux · read-only.** I didn't touch the repo or PR #34 (`seventh-volume` @ 55ba3db). Fonts, colours, link hrefs, capsule titles and days all come from that branch. `en/index.html`, `en/style.css` and `shared/data/vault-transmissions.json` were read with `git show`.

**The brief, as I understood it.** PR #34 shows 6 + 1: a 3×2 table with a leftover band. The owner wants seven to *be* the symmetry. She also wants the Exocortex to read as what she says it is: the thing that "connects all the other decks".

Each concept is one self-contained HTML file. It has inline CSS, Space Grotesk, the site tokens, the menu shown open and the vault mock, and **no JS**. Stills are in `stills/` at **1440 and 375**, plus 768 and a keyboard-focus crop for each concept. The Frontend capsule is shown opened, to demo the "open" state; the rest are real states.

All three share these rules:
- **Motion** runs only under `prefers-reduced-motion: no-preference`. Without it, everything is visible and nothing moves. The opacity-0 start state lives *inside* that media query.
- **Screen readers** get a plain `nav > ul > li (h3 + ul of links)` with exactly 7 items. Decorative SVG is `aria-hidden`.
- **Focus** is a 2px `--starlight-blue` ring (10.8:1). The hex capsules get a custom rim, because clip-path would cut off a normal outline.
- **Vault data order: one data-only change in all three.** Today `vault-transmissions.json` lists F, **Be, Db, DB**, UX, Del, SB, so the vault reads in a different order from the menu. The engine appends capsules in JSON order. Reorder the entries to DAY 08's order and the vault matches the menu with no JS change. *Check for the frontend: confirm that nothing keys off array position.*
- **Contrast** on `#0a0b1e`, from my own sRGB calculation:

| colour | ratio |
|---|---|
| stardust | 15.8 |
| mint | 15.2 |
| amber | 10.8 |
| starlight-blue | 10.8 |
| `#a2a2aa` (dim labels) | 7.7 |
| white 55% (lock line) | 6.2 |
| **nebula-pink** | **5.15** |

  All of these pass AA for text. The connector lines and orbits are decorative, so they don't need to meet the 3:1 non-text minimum.

---

## Concept 1 · Reactor Core (recommended)
`concept-1-reactor-core.html` · stills `concept-1-reactor-core-{1440,768,375}.png`

**Pitch.** Keep the 3×2 table she loves, exactly as it was. Then put the seventh volume where the table already has a centre. The Exocortex is a round reactor core in the gap between the two rows. Six mint conduits run from it to a port on each compartment, so the shape is point-symmetric: 3 above, the core, 3 below. It isn't a seventh box, it's what powers the six. That is her sentence about the Data Bridge, drawn. The vault uses the same language: six capsules in the table, and *The Navigator's Logbook* as the round core capsule, plugged into all six.

- **Order:** F, DB, Be, **Exocortex**, Db, UX, Del. The core is item 4 of 7, the median, so Tab goes top row → core → bottom row, the way the eye reads it. DAY 08's rows keep their meaning: the touchable row on top, the untouchable row below, and the core between them. (If she'd rather not change the DOM order, the core can stay last in the DOM. Tab would then jump back up to the centre at the end. That works, but it's less natural.)
- **768:** keeps 3 columns down to 720px. Cards are ~220px wide, and Backend's 10 links wrap.
- **375 (fallback):** the same 3 + core + 3, stacked on a vertical spine (the middle conduit, unrolled), with ports between the cards. Still symmetric, and the core is still in the middle.
- **Motion:** the core boots first and the six radiate out. Small pulses travel along the conduits, and the core's dashed ring turns slowly (48s). All of it is transform/opacity/dashoffset, so it's cheap.
- **Build cost: M.**
  - Menu: move one `<div>` to position 4 in the 4 copied HUD panels, and add ~60 lines of CSS.
  - The conduits can be pure CSS. A grid container's `::before` is a grid item, so `.hud-panel::before { grid-area: 2/1/3/4; background: url(conduits.svg) }` places them on the middle row. The prototype uses an `aria-hidden` 8th `<li>` instead, which is equivalent.
  - Rewrite the stagger rules.
  - Vault: CSS only, selecting `[data-capsule="vault-second-brain"]`, plus the JSON reorder.
- **Risks:**
  - The animated pulses need the inline SVG. As a CSS background image the conduits can be static only, unless the SVG carries its own animation, which ignores the page's reduced-motion setting. Fine either way: the static version already reads.
  - The middle row adds ~200px of height. At 1440×900 the menu still fits without scrolling (~560px of content).
  - The DOM order changes from PR #34, so the JOURNAL DAY 44 text that says "band under the six" needs a line updated.

## Concept 2 · Hive Cell
`concept-2-hive-cell.html` · stills `concept-2-hive-cell-{1440,768,375}.png`

**Pitch.** Seven is the number of a perfect honeycomb flower: one hexagon with exactly six around it, nothing left over. Each volume is a hex cell, and the Exocortex is the mint **nucleus** that shares an edge with every compartment. The six run clockwise from top-left in DAY 08 order (I Frontend → VI Delivery), so Delivery sits next to Frontend and the ring closes on itself. The vault is the most striking still of the three: seven hex capsules, the Logbook glowing at the centre.

- **Order:** unchanged from PR #34: the six in DAY 08 order, then the nucleus. Tab goes clockwise around the ring and then into the centre.
- **Hit area:** clip-path also clips hit-testing, so the corners of neighbouring hexes never steal a click.
- **Focus:** the whole hex rim turns starlight-blue and thickens (see the `-focus.png` stills).
- **768:** the vault honeycomb holds. The menu doesn't, so the menu uses the fallback.
- **375 + menu ≤1000px (fallback):** each cell becomes a stretched hexagon (the cell seen side-on), in one column, in DAY 08 order, with the nucleus last and in mint.
- **Motion:** cells pop in from 85% scale, and the nucleus brightens slowly.
- **Build cost: M-L.** Hex clip-paths, per-volume grid placement, a custom focus treatment, and **two different fallbacks** (menu ≤1000, vault ≤767).
- **Risks:**
  - **Content fit is fragile.** Backend's 10 links only just fit in a 290px hex. An 11th log, or the longer RO labels, will overflow the cell. Anything that grows needs a re-check, or a smaller font, which is already small (0.7rem).
  - Desktop and mobile look like two different designs.
  - Text centred in hexes is slower to scan than left-aligned lists, for a menu used often.

## Concept 3 · Astrolabe
`concept-3-astrolabe.html` · stills `concept-3-astrolabe-{1440,768,375}.png`

**Pitch.** Seven equal stations on a navigator's star chart, numbered I to VII around a heptagonal orbit, with a {7/3} heptagram through them. It is the one concept where seven is the native symmetry: 360°/7, with no centre and no leftover. The Exocortex is **VII**, the station that closes the ring back to I, and the mint chords fan from VII to all six. "VII decks · one ship" sits in the hub. The vault is the same chart, with the capsules as stations and "1/7 capsules earned" in the hub.

- **Order:** unchanged from PR #34, read clockwise from the top: I Frontend … VI Delivery, VII Exocortex. It's the most natural keyboard path of the three, because it follows the numerals.
- **Positions:** set by CSS `sin()`/`cos()` with `--a: n·360/7`. There is no JS, and the CSS barely changes per station.
- **768 + 375 (fallback, ≤959px):** the ring unrolls into a rail, with numerals I to VII on a dashed line. A bracket returns from VII to I, so the loop survives.
- **Motion:** stations light up clockwise, the star and chords fade in, and the orbit's dashes drift slowly (30s).
- **Build cost: M.** No HTML reorder in the menu: just CSS, the chart (an inline SVG or a CSS background), and the numerals via CSS `content` on `[data-vol]` / `[data-capsule]`. Vault: CSS plus the JSON reorder.
- **Risks:**
  - The ring has a **fixed height** (~780px menu, ~640px vault). On a 1366×768 laptop the menu overlay scrolls, and if a card grows (Backend +2 logs) it can touch its neighbour.
  - The Roman numerals collide with the bibliography's existing "VII. The Hiring Gate" (flagged in my earlier opinion). Either renumber the bibliography or drop the numerals from the chart.
  - CSS trig needs Chrome 111 / Firefox 108 / Safari 15.4 or later (baseline since 2023). Older browsers would see a pile of cards in the centre, so a `@supports` guard that falls back to the rail is needed.

---

## Recommendation (opinion, not tested with users)
**Concept 1, Reactor Core.** These are my reasons:
1. It answers her actual objection literally. The 3×2 table she called the beauty comes back *untouched*, and seven becomes symmetric about a point instead of a leftover row.
2. It's the only one that *shows* her own definition of the Exocortex (it connects all six), rather than putting it beside them.
3. It is the most robust to content growth. Cards grow freely; nothing is a fixed-size hex or a fixed-height ring.
4. Its mobile version is the same idea, 3 + core + 3, not a different design.

If she wants the bolder, more "star-chart" ship, **Concept 3** is the one I'd build second. Its numerals and fixed ring need the two guards listed under its risks. **Concept 2** gives the most dramatic single vault still, but I would not ship hex cells for a menu: the text-fit and the two-designs problem are real costs for a screen she'll open many times.

Nothing here was tested with people. The quickest check would be to show her the three 1440 stills side by side, then the 375 stills, and ask which one she would open every day. The answer to that question matters more than which one is prettiest.

**Out of scope here; the PM decides:** superseding DECISIONS #36 ("six fixed capsules"), the RO copy for the new microcopy ("links all six" / "the nucleus" / "closes the ring"), and the JOURNAL DAY 44 line about the band.
