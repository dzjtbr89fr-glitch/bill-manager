BILL MANAGER — iPhone PWA pirmā versija

SATURS
- index.html: lietotne
- manifest.webmanifest: instalējamās tīmekļa lietotnes metadati
- sw.js: bezsaistes kešatmiņa
- ikonas: lietotnes ikonas

KĀ PALAIST
PWA instalēšanai nepieciešama HTTPS adrese (vai localhost). Augšupielādē VISUS šīs mapes failus statiskā hostinga servisā, piemēram, GitHub Pages, Netlify vai Cloudflare Pages. Pēc publicēšanas iPhone Safari atver HTTPS adresi -> Share/Kopīgot -> Add to Home Screen/Pievienot sākuma ekrānam.

DATI UN PRIVĀTUMS
Rēķini tiek glabāti šīs pārlūkprogrammas localStorage. Tie automātiski nesinhronizējas starp ierīcēm. Izmanto “Datu rezerves kopija”, lai saglabātu JSON failu. Neizdzēs Safari vietnes datus, pirms nav izveidota rezerves kopija.

ATGĀDINĀJUMI — SVARĪGI IEROBEŽOJUMI
Šī ir lokāla pirmā versija. Pārlūka paziņojumu atļauja ir jāpiešķir. Pārbaude notiek, kad lietotne tiek atvērta/lietota; tā negarantē paziņojumu precīzā laikā, ja lietotne ir aizvērta. Lai nodrošinātu uzticamus paziņojumus fonā, nepieciešams servera push paziņojumu serviss un lietotāja abonēšana. Kalendāra eksportēšana izveido .ics failu, kuru var importēt Apple Calendar.

SĀKUMA DATI
Iekļauti tikai piemēri: īre 220 €, Neste 150 €, LMT 30 €, OCTA 26 €. Datumi (5., 10., 15., 20.) ir pagaidu piemēri — izlabo tos pirms paļaujies uz termiņiem.
