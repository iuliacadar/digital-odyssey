# D::0dy55ey

> Acest fișier este traducerea în română a [`README.md`](../README.md) din rădăcină, care este sursa. README-ul din rădăcină, copia lui din [`en/README.md`](../en/README.md) și această traducere se schimbă împreună, în același commit.

> Un jurnal-interfață bilingv care cartografiază codul, structura și învățarea recursivă printr-un sistem web cinematic.

Versiunea engleză: [`README.md`](../README.md) · copia ei: [`en/README.md`](../en/README.md)

EN: *D::0dy55ey* is a bilingual, experimental portfolio built at the intersection of technical documentation, learning journal and cinematic interface design.

## Prezentare generală

D::0dy55ey este un portofoliu bilingv de tip edutainment și o platformă de documentare, construit pe trei piloni: **tehnic** (cod curat, conform standardelor), **pedagogic** (explicații auto-documentate și trasee structurate de învățare) și **narativ** (o metaforă cinematică de navigație cosmică ce transformă interfața într-un spațiu de povestire).

Reunește studiul frontend-ului, sistemele vizuale, arhitectura semantică, fundamentele backend, bazele de date, principiile UX și gândirea recursivă într-un singur spațiu de proiect navigabil.

În loc să afișeze doar rezultate finisate, proiectul păstrează și procesul: jurnale, experimente structurale, studii de interfață și iterații tehnice.

## Concept

Proiectul este gândit ca mai mult decât un portofoliu standard.  
Funcționează ca o arhivă vie a explorării, în care codul, cercetarea, designul de interfață și reflecția tehnică sunt tratate ca părți ale aceluiași sistem.

Limbajul său vizual se inspiră din console de comandă, structuri HUD, blueprint-uri recursive și o logică de navigație cinematică, transformând documentația într-o parte a experienței. Designul este inspirat de filosofia explorării, astronomie, astrofizică, literatură, artă, fotografie, muzică, cinema și operele care conturează tonul contemplativ și tehnic al proiectului — cu `Solaris` ca referință atmosferică centrală.

## Trei piloni

- **Pilonul tehnic** — informatică, logică, arhitectură web, disciplina implementării. A scrie cod care funcționează, care este curat și care respectă standardele.
- **Pilonul didactic** — pedagogie, teoria învățării, transmiterea limpede a cunoașterii. A face codul explicabil din interior, astfel încât fișierele-sursă să predea în timp ce documentează.
- **Pilonul narativ** — cultură umanistă, atmosferă literară, imaginație artistică. A transforma o interfață tehnică într-un spațiu care spune povestea unei explorări și a unei descoperiri.

## Obiective principale

- Construirea unui spațiu de proiect bilingv în engleză și română.
- Documentarea învățării tehnice ca parcurs vizibil și structurat.
- Combinarea clarității educaționale cu o identitate vizuală puternică.
- Explorarea arhitecturii frontend, backend, baze de date, UX și deployment prin sisteme modulare și recursive de design.
- Păstrarea atât a execuției, cât și a reflecției în interiorul aceleiași platforme.

## Structura proiectului

```text
DIGITAL-ODYSSEY/
├── README.md                          # Punct de intrare principal (punte EN/RO)
├── JOURNAL-EN.md                      # Jurnal de învățare bilingv (engleză)
├── JOURNAL-RO.md                      # Jurnal de învățare bilingv (română)
├── BACKLOG-EN.md                      # Idei, funcționalități amânate, datorie tehnică (engleză)
├── BACKLOG-RO.md                      # Același registru (română)
├── CULTURE-EN.md                      # Referințele culturale care modelează nava (engleză)
├── CULTURE-RO.md                      # Același catalog (română)
├── DEPLOY.md                          # Cum ajunge o schimbare pe site-ul public, și rollback-ul
├── Makefile                           # deploy, deploy-status, rollback
├── CLAUDE.md                          # Note pentru asistenții AI care lucrează în repository
├── 404.html                           # Pagina 404 a GitHub Pages (fără index.html în rădăcină, intenționat)
├── .nojekyll                          # Fișierele se servesc așa cum sunt (fără build Jekyll)
├── .github/
│   └── workflows/                     # deploy.yml (publicarea pe Pages), lint.yml (cei patru paznici)
├── docs/                              # Raftul de referință, cu indexul în docs/README-ro.md
├── tools/                             # Verificatoare și teste, vezi tools/README.md
├── en/                                # Volumul englez
│   ├── README.md                      # O copie a README-ului din rădăcină
│   ├── index.html                     # Intrarea în volum / pagina principală
│   ├── bibliography.html              # Referințe și resurse
│   ├── bibliography.js                # Construiește bibliografia din shared/data
│   ├── recursive-blueprint.html       # Explorer de cod auto-documentat
│   ├── transmission.html              # Carta de Astronavigație — mesajul din sticlă
│   ├── vault.html                     # Seiful lui Seldon — camera sigilată a romanului
│   ├── style.css                      # Foaie de stil locală
│   ├── script.js                      # Logică interactivă
│   ├── favicon.svg                    # Iconiță de brand
│   ├── apple-touch-icon.png           # Iconița pentru ecranul principal
│   ├── site.webmanifest               # Manifestul aplicației web
│   ├── frontend/                      # Capitolul frontend
│   │   ├── html-log.html
│   │   ├── css-log.html
│   │   ├── javascript-log.html
│   │   ├── react-log.html
│   │   └── angular-log.html
│   ├── backend/                       # Capitolul backend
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
│   ├── database/                      # Capitolul baze de date
│   │   ├── sql-log.html
│   │   └── nosql-log.html
│   ├── data-bridge/                   # Capitolul punte de date
│   │   └── json-log.html
│   ├── ux/                            # Capitolul UX
│   │   ├── ux-foundations-log.html
│   │   └── accessibility-log.html
│   ├── delivery/                      # Capitolul livrare
│   │   ├── command-line-log.html      # Shell-ul Linux; punte provizorie („În Construcție”) până o umplu notițele ei
│   │   ├── deployment-pipeline-log.html
│   │   ├── git-log.html
│   │   └── github-log.html
│   └── second-brain/                  # Capitolul exocortex
│       └── second-brain-log.html      # Metodele de studiu; punte provizorie („În Construcție”) până o umplu notițele ei
├── ro/                                # Volumul român (oglindă pentru en/)
│   ├── README.md                      # Acest fișier: traducerea în română a README-ului din rădăcină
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
└── shared/                            # Partajat între ambele volume
    ├── README.md                      # Ce se află aici și de ce (engleză)
    ├── README-ro.md                   # Același lucru, în română
    ├── assets/images/                 # Imagini: brand (cardul de previzualizare, masterul iconiței), capturi de ecran
    └── data/                          # bibliography-links, navigation-map, volume-status, vault-transmissions
```

## Aria actuală

În prezent, proiectul explorează:

- HTML semantic și arhitectură structurată a conținutului cu template-uri riguroase pentru head;
- sisteme CSS cinematice, logică de layout responsiv, estetică CRT și design HUD cu glassmorphism;
- comportament JavaScript interactiv, navigare bazată pe scroll, urmărire prin Intersection Observer și animații de mașină de scris;
- fundamente backend: arhitectură de bază, API-uri, autentificare, middleware, testare, performanță și deployment;
- paradigme de baze de date relaționale (SQL) și non-relaționale (NoSQL);
- JSON ca punte de schimb de date între frontend și sistemele de date;
- fundamente UX și accesibilitate web (WCAG, ARIA);
- fluxuri de lucru pentru controlul versiunilor (Git, GitHub) și concepte de pipeline CI/CD;
- concepte de interfață recursive și design auto-documentant;
- organizarea conținutului bilingv pe straturi paralele ale proiectului.

## Configurare locală

Clonează repository-ul:

```bash
git clone https://github.com/iuliacadar/digital-odyssey.git
cd digital-odyssey
```

Apoi deschide local punctul de intrare, în engleză sau în română, cu un server de dezvoltare precum Live Server din VS Code.

## Publicare (deploy)

O schimbare ajunge pe site-ul public atunci când pull request-ul ei este unit (merge) în `main`:
workflow-ul de deploy publică apoi singur pe GitHub Pages. `make deploy-status` urmărește
acea rulare, iar `make rollback` anulează, în caz de urgență, cel mai nou commit de pe `main`.
`make deploy` (un push direct) există încă, dar nu mai este calea obișnuită.
Vezi [`DEPLOY.md`](../DEPLOY.md) pentru cerințe și pașii de rollback.

## Status

D::0dy55ey se află în prezent într-o etapă activă de construcție și refactorizare.  
Repository-ul este modelat ca un sistem bilingv de lungă durată, care îmbină logica de portofoliu, documentația tehnică și designul experimental de interfață.

Căpitanul din spatele acestei console a început să cartografieze cosmosul digital acum câteva orbite și intenționează să continue explorarea pentru multe altele. Acest proiect este atât nava, cât și călătoria — o hartă stelară vie a unui drum de învățare care nu are o destinație fixă, ci doar orizonturi.

## Autor

**Iulia Cadar** — Căpitan al acestei nave, rătăcitoare a planurilor cosmice.

Prin formație: o filosoafă care a studiat arhitecturile stranii ale spațiului narativ în literatura americană (weird tales, masterat). Prin expediția actuală: o programatoare care cartografiază peisajele logice ale frontend-ului, backend-ului, bazelor de date și deployment-ului — commit cu commit.

Această navă este jurnalul ei de bord, laboratorul ei și scrisoarea ei de dragoste către arta de a învăța cu voce tare.

## Licență

În prezent, acest proiect nu are o licență adăugată. O licență va fi inclusă într-o actualizare viitoare.
