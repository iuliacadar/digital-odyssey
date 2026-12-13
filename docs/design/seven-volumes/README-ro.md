# Șapte volume într-o singură formă: arhiva de design

Când Exocortexul a devenit al șaptelea volum al navei, meniul Punții de Comandă și panoul de capsule al Seifului Seldon și-au pierdut simetria. Un tabel de 3 × 2 cu șase volume rămânea cu o a șaptea cutie în plus. Prima soluție a așezat al șaptelea volum ca o bandă sub cele șase. Proprietara a refuzat-o:

> „I don't like the way the Command Deck menu (neither the capsules panel on the vault page) looks with the 7th box added there. It breaks the initial table symmetry."
>
> *(Nu-mi place cum arată meniul Punții de Comandă, și nici panoul de capsule de pe pagina seifului, cu a șaptea cutie adăugată acolo. Strică simetria tabelului de la început.)*

I-au răspuns trei concepte. Folderul acesta le păstrează pe toate trei.

## Care a fost construit și de ce

**Conceptul 1, Miezul Reactorului, a fost construit.** Tabelul de 3 × 2 al celor șase revine neschimbat. Exocortexul este un miez rotund, mentă, în spațiul dintre cele două rânduri, iar din el pornesc șase conducte, fiecare spre un port al unui compartiment. Seiful vorbește aceeași limbă: șase capsule în tabel, iar *Jurnalul de Bord al Navigatorului* este capsula rotundă din miez.

În cuvintele ei:

> „I like all of them (we keep them all!) … the fact that the Reactor Core is also a better choice when compartments get more logs convinced me to vote for it."
>
> *(Îmi plac toate, le păstrăm pe toate! … Faptul că Miezul Reactorului e o alegere mai bună și atunci când compartimentele primesc mai multe jurnale m-a convins să votez pentru el.)*

Cardurile își păstrează înălțimea firească, așa că un compartiment care primește jurnale noi pur și simplu crește. Un hexagon fix sau un inel fix nu pot face asta.

Versiunea vie se află în `en/style.css` și `ro/style.css` (sub-modulele 11.5.1 și 31.3.1, secțiunile 00.2.B.5 și 00.2.D) și în panourile Punții de Comandă din `index.html` și `recursive-blueprint.html`. Se deosebește de prototip în câteva lucruri mici:

- Miezul are 188px lățime, nu 176px, ca cea mai lungă etichetă românească să încapă pe un singur rând.
- Miezul este opac, ca liniile conductelor să nu-i taie niciodată textul.
- Tabelul se întinde în continuare cât meniul deschis, cum a făcut mereu.

## Ce se află aici

| Fișier | Ce este |
|---|---|
| `concept-1-reactor-core.html` | Conceptul 1, Miezul Reactorului: cel construit |
| `concept-2-hive-cell.html` | Conceptul 2, Celula de Fagure: șapte hexagoane, Exocortexul ca nucleu |
| `concept-3-astrolabe.html` | Conceptul 3, Astrolabul: șapte stații egale pe o hartă stelară heptagonală |
| `CONCEPTS.md` | Comparația designerului între cele trei, păstrată așa cum a fost scrisă (în engleză) |
| `stills/` | Fiecare concept la 1440px și la 375px lățime |

Cele trei fișiere HTML sunt prototipuri statice: CSS inline, fără JavaScript. Site-ul nu le încarcă niciodată. Deschide unul în browser ca să vezi meniul deschis și o machetă a seifului. Linkurile din ele sunt doar machete, așa că din acest folder nu duc nicăieri. `CONCEPTS.md` pomenește și imagini la 768px și cu focus de tastatură; aici sunt arhivate doar cele la 1440px și 375px.

English: [README.md](./README.md).
