# shared/ — Resurse partajate de ambele volume lingvistice

Resurse și date structurate destinate **ambelor** volume (`en/` și `ro/`).
Nimic de aici nu este specific unei limbi; orice lucru care diferă de la o limbă la alta
stă în propriul folder al volumului respectiv. Păstrarea stratului partajat separat
previne duplicarea și menține fiecare volum autosuficient.

```
shared/
├── README.md                      # Acest fișier, în engleză
├── README-ro.md                   # Acest fișier, în română
├── assets/                        # Resurse binare și vizuale
│   └── images/                    # Imagini raster folosite în jurnale
│       ├── brand/                 # Cardul de previzualizare a linkului (masterul og-card.svg + .png)
│       │                          #   și masterul apple-touch-icon.svg (PNG-urile stau în en/ și ro/)
│       └── prt-sc/                # Capturi de ecran pe capitol (prt-sc = print-screen)
│           ├── html/              #   Capturi din capitolul HTML (ex. charset1024bytes_rule.png)
│           └── delivery/          #   Capturi din capitolul Delivery (ex. istoric git)
└── data/                          # Date structurate partajate, citite de JS
    ├── bibliography-links.json    # Catalogul de referințe; citit doar de bibliography.js din en/ și ro/ (paginile Bibliografie)
    ├── navigation-map.json        # Harta site-ului / structura de navigație partajată (deocamdată goală)
    ├── volume-status.json         # Stadiul de completare / progresul fiecărui volum (deocamdată gol)
    └── vault-transmissions.json   # Seiful lui Seldon: capsulele romanului + testele Nav-Gate
```

## Convenții

- Dintr-un volum, trimiteți la o resursă partajată prin `../shared/<cale>`.
- Adăugați imagini pentru o pagină de jurnal în `assets/images/prt-sc/<capitol>/`
  pentru ca capturile să rămână grupate pe temă.
- `bibliography-links.json` și `vault-transmissions.json` conțin date reale.
  `navigation-map.json` și `volume-status.json` sunt încă fișiere goale, locțiitori
  care se completează atunci când paginile pe care le servesc vor avea nevoie de ele.

Versiunea engleză: [`shared/README.md`](./README.md)
