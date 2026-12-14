# D::0dy55ey — BACKLOG-RO.md

Acest document centralizează ideile, funcționalitățile amânate, refactorizările și datoria tehnică a proiectului. Comentariile inline din cod rămân utile pentru context local, dar backlog-ul funcționează ca registru principal al lucrurilor planificate pentru implementare ulterioară.

## Cum se folosește

- Adaugă o intrare nouă imediat ce apare o idee importantă.
- Păstrează fiecare item clar și scurt.
- Marchează statusul, prioritatea, faza și fișierele afectate.
- Când ideea este implementată, mut-o în secțiunea "Implementat" sau marcheaz-o ca "Done".

## Legendă status

- `Propus` — idee notată, încă neplanificată concret.
- `Amânat` — idee acceptată, dar amânată intenționat.
- `Planificat` — intră într-o etapă viitoare clară.
- `În lucru` — se lucrează activ la ea.
- `Done` — implementată.
- `Abandonat` — abandonată justificat.

## Legendă prioritate

- `High` — afectează arhitectura, navigația sau consistența globală.
- `Medium` — îmbunătățește semnificativ proiectul, dar nu blochează progresul.
- `Low` — rafinament, polish sau extensie opțională.

## Backlog activ

### 001 — Sistem tematic: Zi Stelară / Noapte Profundă

**Titlu:** Sistem de temă: Zi Stelară / Noapte Profundă

**Descriere:** Implementarea unui toggle light/dark pentru întregul proiect, pe baza unei matrici duale de variabile cromatice și de contrast.

**Status:** Amânat
**Prioritate:** Medium
**Fază:** După transferul nucleului CSS

**De ce mai târziu:** Tema actuală este dark-first, iar implementarea imediată ar dubla munca înainte de migrarea și curățarea modulelor de bază.

**Fișiere afectate:** `ro/style.css`, `en/style.css`, `ro/index.html`, `en/index.html`

**Condiții de implementare:**
- variabilele de bază sunt transferate curat;
- modulele structurale principale sunt stabilizate;
- contrastul este verificat pentru ambele teme;
- `theme-color` poate deveni dual în `<head>`.

---

### 003 — Articol/sector dedicat validării în frontend

**Titlu:** Validare la finalul capitolelor frontend

**Descriere:** Adăugarea unui sector sau daylog de validare la finalul capitolelor din volumul frontend, pentru HTML, CSS și, unde este relevant, JavaScript. Secțiunea va consemna verificările de structură, sintaxă, compatibilitate și bune practici, împreună cu instrumentele folosite, inclusiv `.hintrc`.

**Status:** Planificat

**Prioritate:** Medium

**Fază:** După stabilizarea capitolelor principale din volumul frontend

**De ce există această idee:** Validarea funcționează ca etapă de închidere a studiului și completează documentarea tehnică a capitolului, fără să devină volum separat.

**Fișiere afectate:** `html-log.html`, `css-log.html`, `javascript-log.html`, `.hintrc`

**Pași:**
- adăugarea unui sector de validare la finalul capitolului HTML;
- adăugarea unui sector de validare la finalul capitolului CSS;
- adăugarea validării JS doar unde există logică proprie de verificat;
- consemnarea instrumentelor de validare și a observațiilor principale;
- menționarea fișierului `.hintrc` ca parte a setării de verificare.

**Condiții de finalizare:**
- validarea este integrată coerent în structura fiecărui capitol;
- secțiunea rămâne scurtă, clară și aliniată cu stilul backlog-ului;
- `.hintrc` este documentat sau exclus în mod justificat.

---

### 004 — Verificare text-size-adjust pe dispozitive mobile la lansare

**Titlu:** Verificare text-size-adjust pe dispozitive mobile la lansare

**Descriere:** Testare pe dispozitive reale (iOS Safari, Chrome Android, Firefox Android) pentru a confirma că eliminarea declarațiilor `-webkit-text-size-adjust`, `-moz-text-size-adjust` și `text-size-adjust` nu afectează redarea textului. Dacă apar probleme de scalare sau inflație a textului, se restaurează declarațiile.

**Status:** Propus
**Prioritate:** Low
**Fază:** La lansare / prima sesiune de testare mobilă

**De ce mai târziu:** Declarațiile au fost eliminate pentru a suprima avertismentele linter-ului VS Code. Meta tag-ul viewport ar trebui să gestioneze inflația textului, dar testarea reală pe mobil este necesară pentru confirmare. Prioritate scăzută deoarece impactul este cosmetic și nu afectează utilizatorii de desktop.

**Fișiere afectate:** `en/style.css`, `ro/style.css`

**Condiții de implementare:**
- testare pe iOS Safari (iPhone/iPad) — verificare dimensiune text după rotația ecranului;
- testare pe Chrome Android — verificare dimensiune text la zoom;
- testare pe Firefox Android — verificare dimensiune text la zoom;
- dacă apar probleme, se restaurează `-webkit-text-size-adjust: 100%` (Safari), `-moz-text-size-adjust: 100%` (Firefox) și `text-size-adjust: 100%` (Chrome/Edge/Samsung).

---

### 008 — Pregătire lansare: securitate, conținut gol al jurnalelor, configurare deploy

**Titlu:** Pregătire lansare — noopener, pagini de jurnal goale, configurare deploy

**Descriere:** Rezolvarea blocajelor identificate în evaluarea stării de lansare înainte de publicare. (GitHub Pages va servi `en/` ca rădăcină; nu e nevoie de un `index.html` rădăcină.)

**Status:** Propus
**Prioritate:** High
**Fază:** Pre-lansare

**De ce acum:** Paginile principale (index, bibliografie, transmisiune, blueprinte recursiv) sunt gata de producție, dar peste 40 de pagini de jurnal goale/cu Lorem Ipsum și lipsa `rel="noopener noreferrer"` pe unele linkuri `target="_blank"` împiedică lansarea publică.

**Opțiuni pentru rădăcina URL (fără `index.html` rădăcină):**

Proiectul nu are un `index.html` rădăcină — Pages servește `en/` și `ro/` ca subdirectoare surori. Trei abordări pentru rădăcina dezbrăcată:

| # | Abordare | Vizitatorul la `https://.../digital-odyssey/` vede | Compromis |
|---|---|---|---|
| 1 | Sursa Pages setată la `/en` în Settings repo | Indexul EN servit la URL-ul rădăcină | RO devine `.../digital-odyssey/ro/`; URL-urile canonice se schimbă |
| 2 | Un `404.html` rădăcină care redirecționează către `/en/index.html` | Redirecționat automat la indexul EN | Folosește mecanismul 404 ca redirect — pragmatic, dar nu „curat" |
| 3 | Acceptarea rădăcinii goale ca 404, documentarea `en/` ca adresă canonică | 404 la rădăcină — vizitatorii folosesc `.../digital-odyssey/en/` direct | Cel mai curat pentru codul existent; utilizatorii trebuie să știe calea `/en/` |

La momentul redactării, URL-urile canonice din `og:url` și `link[rel=canonical]` indică `.../digital-odyssey/en/index.html`. Opțiunea 3 este cea mai simplă și potrivită pentru arhitectura actuală, dar alegerea este amânată până la lansare.

**Fișiere afectate:** `en/*.html`, `ro/*.html`, `en/style.css`, `ro/style.css`, `.github/workflows/deploy.yml`, `shared/data/*.json`, `404.html` (doar pentru opțiunea 2)

**Pași:**
- deciderea abordării pentru rădăcina URL (opțiunea 1, 2 sau 3);
- implementarea abordării alese;
- adăugarea `rel="noopener noreferrer"` la toate linkurile `target="_blank"` din toate fișierele HTML;
- completarea sau eliminarea celor 18 pagini de jurnal goale per limbă (sau adăugarea unui banner „🚧 În construcție");
- înlocuirea textului Lorem Ipsum din `html-log.html`, `css-log.html`, `javascript-log.html`, `sql-log.html` cu conținut real;
- popularea sau eliminarea celor 3 fișiere JSON goale din `shared/data/`;
- adăugarea unui workflow GitHub Actions de deploy (sau activarea Pages prin Settings);
- opțional: adăugarea unui fișier `CNAME` pentru un domeniu personalizat.

**Condiții de finalizare:**
- `https://iuliacadar.github.io/digital-odyssey/en/` afișează indexul EN;
- niciun link `target="_blank"` nu este fără `rel="noopener noreferrer"`;
- nicio pagină de jurnal nu arată un corp gol sau text placeholder fără un banner „În construcție". **Realizat:** fiecare punte de jurnal care încă afișează text de umplutură sau un corp gol poartă un banner `🚧 Under Construction` / `🚧 În Construcție` direct sub antetul de categorie — 24 de punți în momentul redactării. Celelalte 22 au fost între timp scrise, iar bannerele lor au fost înlăturate: o notificare lăsată peste proză terminată este aceeași minciună cu semnul schimbat — îi spune cititorului că un conținut real este text de umplutură și îl alungă de la o pagină finalizată. Stilizarea este Modulul 32 din `en/style.css` / `ro/style.css`, cu metricile pentru punți înguste în Modulul 00.2 §B6. `tools/add-uc-banner.py` scrie bannerele (`--apply`) și le retrage atunci când o punte este terminată (`--prune`); `tools/check-uc-banner.py` este poarta de regresie și rulează în `.github/workflows/lint.yml`. Poarta cade în AMBELE direcții — o punte cu text de umplutură fără banner (NAKED) și o punte scrisă care încă poartă unul (STALE) — și verifică și corpurile goale, nu doar textul de umplutură, astfel încât o punte goală nu poate trece pentru că nu conține „lorem". Deoarece `--prune` editează pagini la care se lucrează în paralel, `tools/test-uc-prune-safety.py` demonstrează că înlăturarea șterge doar liniile bannerului, iar `tools/test-uc-prune-selftest.py` demonstrează că acea probă poate încă să eșueze, injectând trei defecte reale; ambele rulează în CI.
- deploy-ul este automatizat sau documentat cu o singură comandă.

---



### 010 — Personalizare meta-description și meta-keywords per pagină de jurnal

**Titlu:** Personalizare meta-description și meta-keywords per pagină de jurnal

**Descriere:** Toate paginile de jurnal generate au în prezent `meta description` și `meta keywords` cu tematică CSS, copiate din șablonul css-log (de exemplu, "A structured log documenting the exploration of CSS..."). Acestea trebuie rescrise pentru a reflecta cu acuratețe conținutul educațional real al fiecărei pagini. Se vor corecta în timpul scrierii conținutului — când ZIUA 01 a unei pagini de jurnal este completată, se actualizează simultan descrierea și cuvintele cheie.

**Status:** Planificat
**Prioritate:** Medium
**Fază:** Crearea conținutului (concomitent cu primul pasaj de conținut al fiecărei pagini de jurnal)

**De ce nu acum:** Descrierile și cuvintele cheie trebuie să se potrivească cu conținutul real al paginii. Scrierea unor descrieri corecte înainte ca conținutul să existe ar însemna rescrierea lor mai târziu. Eficient este să le facem pe amândouă împreună.

**Fișiere afectate:** Toate cele 23 de pagini de jurnal în ambele limbi (46 de fișiere) — paginile generate + cele 3 pagini manuale (css-log, html-log, sql-log) care au deja descrieri adecvate subiectului și sunt excluse.

**Pași:**
- La scrierea conținutului ZIUA 01 pentru o pagină de jurnal, actualizează `<meta name="description">` pentru a reflecta subiectul real al paginii
- Actualizează `<meta name="keywords">` cu termeni relevanți subiectului
- Asigură-te că `og:description` rămâne aliniat cu `meta description`
- Sincronizează modificările în pagina oglindă RO

**Condiții de finalizare:**
- Fiecare pagină de jurnal are o meta descriere și un set de cuvinte cheie unice și corecte
- Nicio pagină nu păstrează textul placeholder cu tematică CSS

---

### 011 — Retușarea ZILEI 22 ca plan al planului

**Titlu:** Retușarea ZILEI 22 ca plan al planului

**Descriere:** Rescrie intrarea ZIUA 22 (Cea Mai Lungă Miercuri) ca stratul meta al navei: povestea construcției spusă din perspectiva codului/mașinii — un registru al uneltelor, comenzilor, mecanismelor și stocării care au construit `D::0dy55ey`, nu o re-narrare a ceea ce a făcut fiecare zi. Cititorul ar trebui să poată „atinge" metodele reale: conductele de generare și traducere PowerShell, `git mv` și operația asupra istoriei, cele nouă mecanisme cu evenimentele și gardurile lor, `localStorage` ca backend fără server, puntea de date Fetch API, jurnalele citite ca date vii și taxonomia de comentarii/etichete. O ciornă păstrată a registrului și scheletului propus există la `docs/drafts/day22-draft-en.md`, cu oglinda românească la `docs/drafts/day22-draft-ro.md`.

**Status:** Amânat
**Prioritate:** Medie
**Fază:** După ce paginile de jurnal sunt umplute cu conținut, chiar înainte de lansare

**De ce nu acum:** Textul actual al ZILEI 22 este considerat superior oricărei ciorne, iar intenția editorială nu e încă pe deplin clară. Lăsând paginile de jurnal să câștige conținut, înțelegerea a ce ar trebui să fie ZIUA 22 se va maturiza. Între timp, anexa „Jurnal de Construcție" a ZILEI 22 continuă să înregistreze metoda tehnică pe măsură ce lucrarea avansează.

**Fișiere afectate:** `JOURNAL-EN.md`, `JOURNAL-RO.md`, `docs/drafts/day22-draft-en.md`, `docs/drafts/day22-draft-ro.md`

**Pași:**
- revizuiește ciorna păstrată și stabilește vocea finală;
- re-așază încărcătura factuală a ZILEI 22 sub titluri centrate pe unelte, comprimând în referințe încrucișate ceea ce celelalte zile narează deja;
- verifică fiecare afirmație tehnică în sursă (tabelul mecanismelor, conductele, cheile de stocare, numerele);
- scrie oglinda românească în paralel, aceeași structură și voce;
- decide dacă itemii anexei „Jurnal de Construcție" se îndoaie în noile părți sau rămân ca jurnal de construcție continuu.

**Condiții de finalizare:**
- ZIUA 22 se citește ca registrul de construcție al mașinii, nu ca o repetare a jurnalului;
- fiecare fapt păstrat rămâne corect;
- RO oglindește EN în structură și voce.

---

### 012 — Șlefuirea personală a jurnalului românesc

**Titlu:** Passaj de șlefuire a jurnalului RO (al căpitanului)

**Descriere:** O re-citire completă a `JOURNAL-RO.md`, de la ZIUA 00 până la ziua curentă, pentru a șlefui gramatica, acordul de gen/număr, vocea și formularea, manual. Căpitanul o face singur; AI-ul poate asista la cerere. Include și ZIUA 30, abia redactată, care va fi re-citită în același passaj.

**Status:** În lucru
**Prioritate:** Medie
**Fază:** Continuă, în paralel cu scrierea jurnalului

**De ce există acest item:** Jurnalul românesc este vocea didactică nativă a navei. O a doua trecere, umană, prinde ceea ce o trecere de mașină nu poate prinde — cadenta, idiomul, acordul și locurile unde formularea căpitanului întrece pe cea a AI-ului.

**Fișiere afectate:** `JOURNAL-RO.md`

**Condiții de finalizare:**
- ZIUA 00 → ziua curentă re-citită și șlefuită;
- fără erori rămase de acord de gen/număr;
- formularea finală a căpitanului stă în fiecare intrare.

---

### 013 — Generarea dinamică a indexului barei laterale

**Titlu:** Generarea dinamică a indexului barei laterale

**Descriere:** În loc să scriem manual mii de linkuri în sidebar, un script va extrage textul din fiecare `<h3>` și va genera automat elementele `<li>` corespunzătoare. Esențial pentru paginile extinse din jurnalul HTML-Log.

**Status:** Realizat (MECANISMUL 11 în `en/script.js` și `ro/script.js`)
**Prioritate:** Medie
**Fază:** La construirea paginilor extinse din jurnalul HTML-Log

**De ce mai târziu:** Paginile de azi au încă sidebaruri scrise de mână; generarea devine avantajoasă când paginile extinse înmulțesc numărul de linkuri.

**Fișiere afectate:** `en/script.js`, `ro/script.js`, `en/frontend/html-log.html`, `ro/frontend/html-log.html` (și viitoarele pagini HTML-Log extinse)

**Corectură la premisa inițială.** Formularea de mai sus („va extrage textul din fiecare `<h3>`") s-a dovedit greșită în două privințe, descoperite în timpul auditului:

1. **Sursele sunt blocuri de conținut, nu elemente `<h3>`.** Intrările din sidebar provin din `article.log-entry` *și* din `div.sector-announcement`, intercalate în ordinea din document. Anunțurile de sector conțin un `<h2>`, niciodată un `<h3>`, așa că o scanare doar după `<h3>` pierde tăcut toate cele 182 de separatoare de săptămână. `*-sector-00` este exclus — există în conținut, dar nu a avut niciodată o intrare în sidebar.
2. **Ancorele se citesc din `id`-ul existent, nu se generează niciodată din textul titlului.** `href = "#" + element.id`. ID-urile sunt scrise de mână și identice în `en/` și `ro/`, pe când textul titlurilor este tradus — un slug din titlu ar produce ancore diferite pe fiecare limbă și ar strica interogarea `.sidebar-nav a[href="#id"]` din MECANISMUL 02.

**Pași:**
- a scrie un generator care scanează fiecare pagină după `article.log-entry` și `div.sector-announcement`;
- a produce elementele `<li>` potrivite în sidebar;
- a păstra ieșirea generată identică byte cu byte între `en/` și `ro/`.

**Condiții de finalizare:**
- sidebarurile sunt derivate din conținutul real al paginii;
- nicio listă de linkuri nu mai cere întreținere manuală.

---

### 014 — Arhiva de căutare și filtrare

**Titlu:** Arhiva de căutare și filtrare

**Descriere:** O bară de căutare în sidebar care filtrează intrările din jurnal după cuvinte-cheie (ex. „Flexbox", „Joins", „Loops") în timp real, folosind filtrul încorporat al browserului sau un algoritm simplu de potrivire a textului.

**Status:** Propus
**Prioritate:** Medie
**Fază:** După ce paginile de jurnal sunt populate cu conținut

**De ce mai târziu:** Filtrarea e utilă numai când intrările există deja și sunt numeroase.

**Fișiere afectate:** `en/script.js`, `ro/script.js` și markup-ul sidebarului de pe fiecare pagină de jurnal

**Condiții de finalizare:**
- scrierea unui cuvânt-cheie filtrează în timp real intrările vizibile;
- funcția se comporta identic în ambele limbi.

---

### 015 — Calcularea dinamică a offsetului barei de navigare

**Titlu:** Calcularea dinamică a offsetului barei de navigare

**Descriere:** În loc de codarea fixă a celor 100px din MECANISM 05, JavaScript va măsura înălțimea reală a navbarului la runtime și va ajusta `scroll-margin-top` dinamic pentru fiecare dispozitiv.

**Status:** Propus
**Prioritate:** Low
**Fază:** O viitoare trecere de calibrare peste punctele de întrerupere

**De ce mai târziu:** Valoarea codată funcționează pe layout-ul curent; măsurarea la runtime e rafinare, nu un blocaj.

**Fișiere afectate:** `en/script.js`, `ro/script.js`, `en/style.css`, `ro/style.css`

**Condiții de finalizare:**
- ancorarea derulării rămâne precisă pe fiecare înălțime de viewport;
- offsetul codat din MECANISM 05 este eliminat.

---

### 016 — Sistemul de export al notelor

**Titlu:** Sistemul de export al notelor

**Descriere:** Extinde MECANISM 04 cu un buton „descarcă" care compilează toate notele salvate într-un singur fișier markdown sau text, pentru referință offline.

**Status:** Propus
**Prioritate:** Medie
**Fază:** După ce sistemul de persistență a notelor este stabil

**De ce mai târziu:** Exportul este o consecință naturală odată ce notele sunt salvate fiabil între pagini.

**Fișiere afectate:** `en/script.js`, `ro/script.js`

**Condiții de finalizare:**
- toate notele salvate sunt compilate într-un fișier descărcabil;
- exportul funcționează în ambele limbi.

---

### 017 — Jurnalul Liniei de Comandă: al patrulea jurnal al Livrării

**Titlu:** Jurnalul Liniei de Comandă: al patrulea jurnal al Livrării

**Descriere:** O pagină de jurnal pentru linia de comandă Linux, `delivery/command-line-log.html`, aprobată de căpitan pe 2026-11-18 ca structură goală, la fel ca celelalte punți provizorii, urmând să fie umplută mai târziu din notițele ei din turul Linux. Structura este construită: pagina este o copie a lui `git-log.html`, cu cinci sectoare (Terminalul, Navigare și Fișiere, Pipe-uri și Redirecționare, Permisiuni și Procese, Scripturi Shell), câte o carcasă de zi cu Lorem ipsum pe sector (`cli-day00` … `cli-day04`) și bannerul „În Construcție". Are link-uri de pe Puntea de Livrare din `index.html` (a patra fișă și al patrulea link din HUD), din HUD-ul și consola de taburi cu cod sursă din `recursive-blueprint.html` și din arborii de fișiere din README-uri; `tools/inject_log_content.py` o cunoaște sub cheia de temă `commandline`.

**Status:** În lucru
**Prioritate:** Medie
**Fază:** Crearea conținutului, când sunt gata notițele ei din turul Linux

**De ce așteaptă conținutul:** Sectoarele urmează ordinea surselor ei (*The Linux Command Line* de Shotts, verificată cu *Missing Semester* de la MIT), dar zilele din ele trebuie să fie propriul ei studiu, nu inventate dinainte. Fiecare sector poartă un comentariu `@todo` care numește ce plănuiește să noteze acolo.

**Fișiere afectate:** `en/delivery/command-line-log.html`, `ro/delivery/command-line-log.html`, `en/index.html`, `ro/index.html`, `en/recursive-blueprint.html`, `ro/recursive-blueprint.html`, `README.md`, `en/README.md`, `ro/README.md`, `tools/inject_log_content.py`

**Pași:**
- scrie zilele fiecărui sector, în ambele limbi, ca noi carcase `article.log-entry` cu următorul id `cli-dayNN` liber, sau umple cele cinci carcase prin `tools/inject_log_content.py` cu un fișier de conținut `commandline`;
- actualizează meta descrierea și cuvintele-cheie după conținutul scris (vezi 010);
- scoate bannerul „În Construcție" cu `tools/add-uc-banner.py --prune` când nu mai rămâne umplutură.

**Condiții de finalizare:**
- fiecare zi de pe pagină poartă proza ei reală, în EN și RO;
- `tools/check-uc-banner.py` raportează ambele pagini drept CONTENT, fără niciun banner rămas.

---

### 018 — Jurnal Second Brain: primul conținut, după lecția de Obsidian

**Titlu:** Jurnal Second Brain: primul conținut, după lecția de Obsidian

**Descriere:** Al șaptelea volum, Exocortexul (metode de studiu: Obsidian, the second brain, luatul notițelor), intră ca structură goală, la fel ca Jurnalul Liniei de Comandă: `second-brain/second-brain-log.html` în EN și RO, cu bannerul „În Construcție". Primele lui zile se scriu din notițele ei, după lecția de Obsidian cu Prof. Ada și după cele ~6 h încărcate în față din `docs/CURRICULUM-ro.md` §3 „Continuu — Exocortexul”.

**Status:** Planificat
**Prioritate:** Medie
**Fază:** Crearea conținutului, după lecția de Obsidian

**Fișiere afectate:** `en/second-brain/second-brain-log.html`, `ro/second-brain/second-brain-log.html`

**Condiții de finalizare:**
- fiecare zi de pe pagină poartă proza ei reală, în EN și RO;
- `tools/check-uc-banner.py` raportează ambele pagini drept CONTENT, fără niciun banner rămas.

---

### 019 — Testul Nav-Gate al celei de-a șaptea capsule, *Jurnalul de Bord al Navigatorului*

**Titlu:** Testul Nav-Gate al celei de-a șaptea capsule

**Descriere:** A șaptea capsulă din seif (`vault-second-brain` în `shared/data/vault-transmissions.json`) intră ca o simplă carcasă: `DAY ??`, `pending`, 7 ore-navă și fără cheia `quiz`. Testul ei Nav-Gate rămâne datorat: cinci întrebări, EN + RO, după forma testelor celorlalte capsule, scrise din notițele ei abia după ce 018 are conținut, nu înainte.

**Status:** Planificat
**Prioritate:** Medie
**Fază:** După 018

**Fișiere afectate:** `shared/data/vault-transmissions.json`

**Condiții de finalizare:**
- capsula poartă un `quiz` cu `title`, `passThreshold` și întrebările lui, în EN și RO;
- întrebările verifică ce spun notițele ei.

---

## Implementat

Mută aici itemii finalizați, păstrând data și o scurtă notă despre ce s-a schimbat.

### Exemplu

**ID:** 000
**Titlu:** Exemplu item finalizat
**Data:** YYYY-MM-DD
**Notă:** Scurt rezumat al implementării.

---

### 002 — Pagini recursive cu metadate complete

**Data:** 2026-07-27
**Notă:** Toate paginile HTML (principale + toate cele 23 de pagini de jurnal per limbă; număr corectat 2026-11-10) au acum `<head>` complet — charset, viewport, titlu, meta descriere, theme-color, favicon — cu comentarii pedagogice adecvate limbii. Anotația `@meta:` documentează fiecare tag. RO oglindește EN structural. Cele două copii originale din backlog (una „În lucru", una „Planificat") au fost consolidate și mutate aici.

---

### 009 — Șablon pagini de jurnal: clonează structura digital-odyssey-v1 în toate paginile de jurnal

**Data:** 2026-07-30 (ZIUA 22)
**Notă:** Toate cele 54 de fișiere HTML (27 EN + 27 RO) au acum scheletul structural complet de 29 de zile (sidebar, secțiuni-zi, mission-status, footer) prin scripturi de generare a șabloanelor. Clonarea structurală este completă. Cele 3 pagini scrise manual (html-log, css-log, sql-log) au încă număr incomplet de zile și linkuri fantomă în sidebar — acestea vor fi completate în timpul creării conținutului începând cu ZIUA 24. Cele 18 shell-uri goale originale per limbă nu mai există; fiecare pagină are un cadru vizibil și navigabil.

---

### 005 — Consolă de navigație HUD Holografică pentru index + portal icosaedru

**Data:** 2026-07-27
**Notă:** Implementat complet în ambele limbi. Overlay HUD cu toate cele 6 volume și linkuri către sub-jurnale, CSS glassmorphism cu animații eșalonate de pornire, JS toggle cu închidere la click în afară și tasta Escape. Portalul icosaedru leagă index → recursive-blueprint.html; mini-reactorul leagă înapoi la index. Footerul include linkul transmission și comutatorul EN/RO. „Înapoi la puntea de comandă" a fost păstrat alături de HUD ca ajutor explicit de navigare (decizie de design, nu incompletitudine).

---

### 006 — Reparații CSS și Calibrări UI

**Data:** 2026-07-23

**Domeniu:** Rafinări vizuale la nivelul întregii flote.

**Modificări:**
- Reduse marginile `.armillary-reactor-core` de la 140px la 60px (sus/jos) pentru a menține fețele inferioare ale icosaedrului în viewport la încărcare.
- Redus margin-top `.blueprint-container` de la 100px la 40px și strânse spațierile `.terminal-split`, `.blueprint-demo-text` și `.recursive-reactor-wrapper` pentru mini-reactor.
- Eliminat `overflow: hidden` de pe `.hero` pentru a opri tăierea fețelor 3D.
- Adăugat `class="return-btn"` la toate cele 50 de linkuri „← Înapoi la puntea de comandă" pentru ca paginile din subdirectoare să primească același stil de bordură verde întreruptă.
- Restilizat `.footer-links a` să se potrivească cu `.archive-link` (bordură verde, strălucire verde la hover).
- Restilizat `.hud-toggle` să se potrivească cu stilul return-btn (bordură verde întreruptă, hover verde).
- Făcut `.hud-overlay` complet opac (`rgb(10, 11, 30)`) și pe tot ecranul (`calc(100vh - 60px)`).
- Adăugat `aria-label` la ambele portaluri reactor pentru accesibilitate.
- Actualizat și restilizat `.lang-toggle-active` cu fundal verde plin.
- Adăugată secțiunea Ziua 10 — Jurnal de Reparații în JOURNAL-RO.md și JOURNAL-EN.md.
- Sincronizate toate modificările CSS în `ro/style.css`.

**Fișiere afectate:** `en/style.css`, `ro/style.css`, `en/index.html`, `en/recursive-blueprint.html`, `ro/index.html`, `JOURNAL-EN.md`, `JOURNAL-RO.md`, `BACKLOG-EN.md`, `BACKLOG-RO.md`.

---

### 007 — Restructurare index, anexă Data Bridge, comentarii pedagogice și finalizare branding

**Data:** 2026-07-24

**Domeniu:** Restructurarea finală a paginilor index EN/RO, Data Bridge ca volum anexă, branding nou, redenumire jurnal.

**Modificări:**
- Extinse `en/index.html` și `ro/index.html` de la 2 la 6 volume în ordinea de construcție.
- Adăugată secțiune `bridge-volume` cu clasă CSS `.bridge-volume` (bordură întreruptă chihlimbarie, strălucire, animație bridge-shake).
- Adăugate comentarii pedagogice complete (`@block`, `@meta`, `@reason`, `@path`, `@warning`, `@bridge`, `@theme`) la fiecare bloc din ambele fișiere index.
- Actualizat branding: EN `"Signals from the Digital Deep" / "From the Digital Deep"`, RO `"Semnale din Adâncul Digital" / "Din Adâncul Digital"`.
- Rafinări UI mobil: subtitlu 9px, `.armillary-band-container` 100%, `.hud-toggle`, `.footer-links a`, `.return-btn`, `.footer p` mai strânse.
- Tradusă și clonată structura EN → RO cu comentarii în română.
- Redenumite `JURNAL-EN.md` → `JOURNAL-EN.md` și `JURNAL-RO.md` → `JOURNAL-RO.md`.
- Actualizate toate referințele din README și BACKLOG la noile nume de fișiere.
- Adăugate intrări DAY 11 în ambele jurnale și ambele backloaguri.

**Fișiere afectate:** `en/index.html`, `ro/index.html`, `en/style.css`, `ro/style.css`, `JOURNAL-EN.md`, `JOURNAL-RO.md`, `BACKLOG-EN.md`, `BACKLOG-RO.md`, `README.md`, `en/README.md`, `ro/README.md`.
