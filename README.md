# TEMPEKO CG – Moj zeleni dom

Studentski projekat iz predmeta Savremene tehnologije (UDG), oblast Zelena agenda.

## Svrha
Personalizovana njega sobnih i balkonskih biljaka i odgovorna potrošnja vode. Aplikacija povezuje mikroklimu, meteorološke podatke, VPD, profile biljaka, dnevnik zalivanja i EKO bilans.

## Pokretanje
Otvoriti `TEMPEKO-CG.html` u savremenom pregledaču ili pokrenuti lokalni statički server (`python -m http.server 8000`) i otvoriti `http://localhost:8000/`. Nema instalacije biblioteka ni obaveznog backend-a. Internet je potreban za meteorološke podatke i eksterne fotografije.

## Funkcionalnosti
- Biblioteka 12 vrsta, kartoni biljaka, prostorije i premještanje.
- VPD i procijenjeni interval provjere zemljišta, temperaturna upozorenja.
- Procjena opsega vode, dnevnik sa datumima i količinama, izmjena i brisanje unosa.
- EKO bilans, CSV izvoz i obračun po zadatoj cijeni 0,80 €/m³.
- Meteo laboratorija, automatska provjera na 10 minuta dok je stranica otvorena.
- Responzivan dizajn i ugrađeni logo.

## Tehnologije i izvori
HTML, CSS, JavaScript, SVG, Fetch API, JSON, LocalStorage. Open-Meteo (https://open-meteo.com/en/docs) daje modelovane podatke i prognozu. ZHMS (https://www.meteo.co.me/) je predviđeni izvor mjerenja; direktna integracija nije potvrđena. Fotografije se učitavaju sa Wikimedia Commons; podaci o licencama nalaze se na stranicama datoteka. Smjernice za njegu zasnivaju se na RHS i University of Minnesota Extension.

## Ograničenja
Procjene zalivanja su heurističke i ne zamjenjuju provjeru zemljišta. Nema serverske baze ni automatske sinhronizacije između uređaja. Lokalni podaci ostaju u pregledaču i ne prenose se sa prethodno otvorenog lokalnog fajla na javnu adresu. Automatska provjera ne garantuje novo meteorološko mjerenje. Cijena vode je zadati projektni parametar.

## Objavljivanje na GitHub Pages
1. Kreirati javni repozitorijum `TEMPEKO-CG`.
2. Otpremiti sadržaj ZIP paketa u korijen repozitorijuma (ne ZIP kao jedan fajl).
3. Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Nakon uspješne objave otvoriti URL iz Settings → Pages i provjeriti ga na telefonu i računaru.

Primjer URL-a: `https://KORISNICKO-IME.github.io/TEMPEKO-CG/` (zamijeniti stvarnim korisničkim imenom).
