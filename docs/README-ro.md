# docs/ — Raftul de Referință

Materialul metodologic și de referință bilingv al proiectului. Documentele de
referință sunt scrise în engleză și în română, ca pereche: versiunea engleză și
traducerea ei în română. Două fișiere sunt doar în engleză, pentru că sunt registre,
nu referințe: auditul din `audits/` și concordanța jurnalului. Numele perechilor
nu urmează o singură regulă (`legend-en.md` / `legend-ro.md`,
`work-deontology.md` / `work-deontology-ro.md`, `DECISIONS-EN.md` / `DECISIONS-RO.md`);
coloana Fișiere dă numele reale.

## Documente

| Document | Ce conține | Fișiere |
|---|---|---|
| Legenda comentariilor | Sistemul de adnotare `@tag` folosit în codul HTML/CSS/JS (`@block`, `@group`, `@meta`, `@reason`, `@bridge`, ...) | `legend-en.md` / `legend-ro.md` |
| Manualul câmpului semantic | Un index tehnic al fiecărui element HTML folosit în proiect, cu rolul lui semantic și cu înțelesul lui narativ în metafora navei | `semantic-field-manual-en.md` / `semantic-field-manual-ro.md` |
| Deontologia muncii | Regulile călătoriei — convențiile de commit (regula #7), jurnalul permanent de construcție ZIUA 22 (regula #9), disciplina domeniului de lucru | `work-deontology.md` / `work-deontology-ro.md` |
| Ghidul Git/PR | Cum ajunge munca în `main`: ramură, commit, push, pull request și verificări (trimiterea); citirea, unirea și curățenia locală (primirea) | `git-workflow-en.md` / `git-workflow-ro.md` |
| Curriculum | Planul de zbor: ordinea fazelor de lectură, sector cu sector (nu lecțiile însele) | `CURRICULUM.md` / `CURRICULUM-ro.md` |
| Decizii | Registrul numerotat al deciziilor care dau forma navei: ce s-a hotărât, de ce și unde este scris | `DECISIONS-EN.md` / `DECISIONS-RO.md` |
| Concordanța jurnalului | Calendarul real din spatele socotelii navei din JURNAL, de la ZIUA 33 încolo: pentru fiecare ZI, datele ei reale, commiturile ei și rândurile EN/RO care le purtau; ținută de Scrib | `journal-concordance.md` (doar în engleză) |
| Registrul costurilor | Cât a costat călătoria, rundă cu rundă, la prețurile API-ului: tabelele, totalurile și metoda, ținute de Intendent; rândurile *Jurnalul combustibilului* din jurnal trimit aici | `ledger/cost-ledger.md` / `ledger/cost-ledger-ro.md` |
| Audituri | Audituri datate, doar în citire, ale întregului repository; fiecare spune ce commit a auditat | `audits/` (doar în engleză) |
| Ciorne | Ciorne de lucru, nu text final (de exemplu retușul ZILEI 22, punctul 011 din BACKLOG) | `drafts/day22-draft-en.md` / `drafts/day22-draft-ro.md` |
| Arhiva de design | Prototipuri statice și imagini ale conceptelor de design, păstrate după ce s-a făcut alegerea; `seven-volumes/` ține cele trei concepte pentru șapte volume și spune care a fost construit și de ce | `design/` (fiecare folder are README.md / README-ro.md) |
| Note | Notele de lucru ale căpitanului, câte o foaie pentru fiecare sursă și fiecare capitol, și biblioteca de resurse (registrul tuturor surselor); materia brută pentru paginile `*-log.html` | `notes/` (vezi propriul README) |

## Convenții

- Din rădăcina proiectului sau dintr-un volum, trimiteți la un document prin `docs/<fișier>`.
- Fiecare document nou de referință se adaugă ca pereche EN/RO, tradus integral.
- Țineți acest tabel la zi când un document este adăugat sau redenumit.
  `README.md`-ul din rădăcină trimite aici în loc să enumere fiecare document, așa că
  acesta este tabelul de actualizat.

Versiunea engleză: [`docs/README.md`](./README.md)
