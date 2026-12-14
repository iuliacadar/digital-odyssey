# Seven volumes as one shape: the design archive

When the Exocortex became the ship's seventh volume, the Command Deck menu and the Seldon Vault's capsule panel lost their symmetry. A 3 × 2 table of six had a seventh box left over. The first fix laid the seventh volume as a band under the six. The owner turned it down:

> "I don't like the way the Command Deck menu (neither the capsules panel on the vault page) looks with the 7th box added there. It breaks the initial table symmetry."

Three concepts answered her. This folder keeps all three.

## Which one was built, and why

**Concept 1, the Reactor Core, was built.** The 3 × 2 table of the six comes back unchanged. The Exocortex is a round mint core in the gap between the two rows, with six conduits running to a port on each compartment. The vault speaks the same language: six capsules in the table, and *The Navigator's Logbook* as the round core capsule.

In her words:

> "I like all of them (we keep them all!) … the fact that the Reactor Core is also a better choice when compartments get more logs convinced me to vote for it."

The cards keep their natural height, so a compartment that gains logs simply grows. A fixed hexagon or a fixed ring cannot do that.

The live version is in `en/style.css` and `ro/style.css` (sub-modules 11.5.1 and 31.3.1, sections 00.2.B.5 and 00.2.D) and in the Command Deck panels of `index.html` and `recursive-blueprint.html`. It differs from the prototype in a few small ways:

- The core is 188px wide, not 176px, so the longest Romanian label fits on one line.
- The core is opaque, so the conduits never cross its text.
- The table still stretches to fill the open menu, as it always did.

## What is here

| File | What it is |
|---|---|
| `concept-1-reactor-core.html` | Concept 1, the Reactor Core: the built one |
| `concept-2-hive-cell.html` | Concept 2, the Hive Cell: seven hexagons, the Exocortex as the nucleus |
| `concept-3-astrolabe.html` | Concept 3, the Astrolabe: seven equal stations on a heptagonal star chart |
| `CONCEPTS.md` | The designer's comparison of the three, kept as written |
| `stills/` | Each concept at 1440px and at 375px wide |

The three HTML files are static prototypes: inline CSS, no JavaScript. The site never loads them. Open one in a browser to see the menu open and a mock of the vault. Their links are mock-ups, so from this folder they lead nowhere. `CONCEPTS.md` also mentions 768px and keyboard-focus stills; only the 1440px and 375px ones are archived here.

Romanian: [README-ro.md](./README-ro.md).
