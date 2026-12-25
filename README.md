# Berging / wasplaats ontwerp 2027

Dit document bevat de specificaties, wensen en richtlijnen voor het ontwerp van onze berging (wasplaats) met ingebouwde kasten.

## Informatie

- [Afmetingen](Afmetingen.md)
- [Plattegrond basis (Berging 2D.drawio)](Berging%202D.drawio)
- [Oude schetsen, afmetingen & foto's (Berging-Onenoet-v2.pdf)](Berging-Onenoet-v2.pdf)

## Beschrijving huidige berging / wasplaats

**Oriëntatie zoals op de plattegrond in `Berging 2D.drawio`** (Blinde muur bovenaan, Buitenmuur links, Garagemuur rechts, Keukenmuur onderaan — totale binnenmaat `210 × 328 cm`, `6,89 m²`, plafondhoogte `248 cm`):

- **Boven op plan (Blinde muur — `210 cm`):** Volledig gesloten muur. Momenteel staat hier een grote witte schuifdeurkast.
- **Onder op plan (Keukenmuur — `210 cm`):** Bevat de **keukendeur** (`83 cm` opening / `97 cm` incl. stijl), op `60 cm` van de Garagemuur en `53 cm` van de Buitenmuur. Draait naar binnen, scharnier aan de kant van de Garagemuur.
- **Links op plan (Buitenmuur — `328 cm`):** Bevat de **buitendeur** (`104 cm` breed, glazen deur met houten kader), op `63 cm` van de Blinde muur en `161 cm` van de Keukenmuur. Draait naar buiten, scharnier aan de kant van de Blinde muur.
- **Rechts op plan (Garagemuur — `328 cm`):** Bevat de **garagedeur** (`83 cm` opening / `97 cm` incl. stijl), op `6 cm` van de Keukenmuur en `225 cm` van de Blinde muur. Draait naar binnen, scharnier aan de kant van de Keukenmuur. Langs deze wand bevinden zich de wateraansluiting/afvoer en elektra. Momenteel staan hier de droogkast (links) en wasmachine (rechts) op de vloer, met een klein hangkastje erboven.
- **Vloer & muren:** Betegelde vloer, geschilderde muren. Daglicht komt binnen via de glazen buitendeur.

> *Let op om verwarring te voorkomen:* in de oude PDF-tabel werden de muren genummerd (Muur 1 = keuken, Muur 2 = garage, Muur 3 = buiten, Muur 4 = blind). Om vergissingen te vermijden gebruiken we in dit project bij voorkeur de **muurnamen** (*Blinde muur, Keukenmuur, Buitenmuur, Garagemuur*) en de vaste richtingen **boven/onder/links/rechts op het plan**.

## Wensen voor het ontwerp (ingebouwde kasten & wasplaats)

- **Ingebouwde kasten op maat (L-opstelling of combinatie langs Blinde muur & Garagemuur):**
  - **Waszone (wasmachine & droogkast):** naast elkaar op ergonomische hoogte (op een onderkast van ca. `35–45 cm`), eventueel met verlaagde bovenkast (`30–45 cm`), langs de Garagemuur (totale lengte max. ca. `205 cm` vanaf de Blinde muur zodat er nog ca. `20 cm` ruimte blijft tot de garagedeur).
  - **Hoekkast met werkblad/tablet:** in de hoek Blinde muur / Garagemuur op werkhoogte (`90–95 cm`, diepte `60–65 cm`), eventueel te verlengen met een tweede lage kast.
  - **Ruime bezem- & opbergkast:** plafondhoge kast (`~240–248 cm`, of `190–220 cm`) tegen de Blinde muur voor stofzuiger, bezem, dweil, strijkplank en voorraad.
  - **Optionele extra zone tegen Buitenmuur (Muur 3, wanddeel van `161 cm`):** mogelijkheid om een koelkast / ijskast te plaatsen (losstaand zoals nu, of netjes ingewerkt in een kast), eventueel gecombineerd met een voorraad- en afsluitbare medicijnkast.
  - **Niet nodig:** geen uitgietbak/spoelbak en geen ingebouwde wasmanden vereist.
- **Ventilatie & leidingen:**
  - Rekening houden met leidingen die langs de muur naar buiten en de garage lopen (geen aparte zekeringkast, waterteller of collectoren in deze ruimte).
  - **Droogkast (condensatiedroogkast):** we schakelen over op een condensatiedroogkast, dus er is geen luchtafvoer (`Ø 10 cm` darm of muurdoorvoer) nodig. Condenswater gaat via het interne reservoir of optioneel via een Y-stuk op de wasmachine-afvoer in de technische schacht.
- **Stijl & kleuren:**
  - **Modern, maar niet te wit:** voorkeur voor **beige** of een **lichte pastelkleur**, gecombineerd met **warmere accentkleuren** (bijv. warm hout, zandtinten of warme grepen/werkblad).

## Ontwerpopdracht / Alternatieven

- **Vaste punten:** Rechthoekige ruimte (`210 × 328 cm`, hoogte `248 cm`) en de 3 deuren (keuken, garage, buitendeur) behouden hun positie en draairichting.
- **Voorkeur & vrijheid:** Voorkeur gaat uit naar een **L-opstelling** (Blinde muur + Garagemuur), maar **alternatieve indelingen** (zoals benutting van de Buitenmuur rond de ijskast) mogen altijd worden voorgesteld binnen de beschikbare wandruimte en looplijnen.
- **Gewenste stijlen:** Modern warm (beige / lichte pastelkleuren met warmere accenten).

## Publicatie op GitHub Pages

De resultaten van de ontwerpvoorstellen (HTML-overzichtspagina en foto-impressies) worden voorbereid om te publiceren via **GitHub Pages**.

- **Repository:** `https://github.com/IvanBelis/berging2027`
- **Doel-URL (na publicatie):** `https://ivanbelis.github.io/berging2027/`
- **Publicatiemap:** `docs/` (met `docs/index.html` als startpagina en eventuele afbeeldingen/subpagina's in `docs/`).

> **Belangrijk:** Er wordt **niet** automatisch gepusht of gepubliceerd. Publicatie gebeurt **enkel** op expliciete opdracht van de gebruiker.

### Stappen om te publiceren (wanneer opdracht wordt gegeven)

1. Zorg dat de gegenereerde HTML-pagina (`docs/index.html`) en bijbehorende afbeeldingen/bestanden klaarstaan in de map `docs/`.
2. Commit en push de wijzigingen naar branch `main`:
   ```powershell
   git add .
   git commit -m "Update ontwerpvoorstellen berging"
   git push -u origin main
   ```
3. Activeer GitHub Pages eenmalig op branch `main` met map `/docs`:
   - Via GitHub webinterface: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/docs` → Save**.
   - Of via GitHub CLI:
     ```powershell
     gh api repos/IvanBelis/berging2027/pages -X POST -f source[branch]=main -f source[path]=/docs
     ```
4. Na enkele ogenblikken is de pagina beschikbaar op `https://ivanbelis.github.io/berging2027/`.



## Ontwerp opdracht 1

Werk 2 ontwerpen uit voor de vernieuwing van de wasplaats.
- voor elk ontwerp maak minstens 2 foto impressies vanuit verschillende hoeken
- wees creatief zoals een designer
- maak een mooie impressie zoals een foto, gebruik lichtinval vanuit de buitendeur van vanaf het lichtpunt op het plafond
- wees creatief zet er wat accecoires bij alsof het een foto is van een echte wasplaats.
- denk in meedenkende/innovatieve oplossingen
- lees informatie van de Afmetingen.MD bestand voor de afmetingen
- lees informatie van de README.MD bestand voor enkele richtlijnen, maar voel je vrij om creatief te zijn en af te wijken van de richtlijnen indien het een verbetering zou zijn.
- voor elk alternatief start een agent die het design maakt en een image-generator subagent om de foto te maken

- **Werkwijze & oplevering:**  Per alternatief een design-agent en een `image-generator` subagent. Opslag in `alternatieven/` (fiche + afbeelding per alternatief) met een HTML-galerij om alle voorstellen te vergelijken.


## Ontwerp opdracht 2

Maak een nieuw ontwerp (alternatief 4), op basis van de andere alternatieven.

- Alternatief 1:
   - dezelfde vaatwasser/droogkast kast maar plaats deze naast de garagedeur
   - maak van de het eiken werkblad (met ladekolom) een hoekkast zoals uit alternatief 2 (maar kleiner)
   - verwijder het licht in de open kast boven de droogkast
   - plaats een extra kast links van de deur in dezelfde stijl
   
- Alternatief 2
  - gebruik uit dit ontwerp de hoekkast maar kleiner 
  - gebruik ingefreese handgrepen waar dit kan, evalueer zelf voor de bovenkasten of dit handig is of niet
  - voorzie een handdoek droogrek,  een enkele stang, zoals op de tweede foto van alternatief 2 

- **Werkwijze & oplevering:**  
   - Eerste stap, maak een wandaanzicht en plattegrond ter validatie
   - Tweede stap (na bevestiging) maak 2 foto impressies en update de html-gallerij
