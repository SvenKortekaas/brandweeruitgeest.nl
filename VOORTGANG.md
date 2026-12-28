# VOORTGANG.md: brandweeruitgeest.nl v2

Logboek voor overdracht tussen sessies. Lees eerst `CLAUDE.md`, dan dit bestand.

## Huidige fase

Live sinds 28-09-2026: brandweeruitgeest.nl draait op de nieuwe site. Werkwijze: Claude werkt op `v2` (testsite), Sven voegt pull requests samen naar `master`.

Fase 1 tot en met 5 zijn af. De site is in beheer: nieuwe uitrukken komen automatisch uit P2000 en gaan naar Facebook en Instagram. Stand van vandaag: zie Volgende stap.

## Gedaan

- `CLAUDE.md` toegevoegd (projectbrief).
- `VOORTGANG.md` toegevoegd (dit bestand).
- Dataschema uitrukken aangepast: `prio` en `plaats` verplicht (zie beslissingen).
- Hugo-site met `git mv` naar `legacy/` verplaatst.
- Legacy-site gebouwd met Hugo 0.119.0 extended (met tijdelijke offline vervanger voor de `tweet`-shortcode, buiten de repo).
- `tools/inventaris_legacy.py` en `data/legacy-urls.csv`: 473 oude URL's met voorstel 200, 301 of vraag.
- `.gitattributes` (LF) en `.gitignore` (`public/`, `.venv/`, `__pycache__/`, `.DS_Store`) bijgewerkt.
- `MIGRATIE.md` geschreven: inventaris, URL-structuur, redirecttabel, twijfelgevallen, inhoudelijke aanpassingen, wat vervalt.
- Fase 2: `requirements.txt`, `build.py`, `templates/`, `static/css/site.css`, `data/site.yaml`, `.htaccess`-generatie, `tools/check.py`.
- Voorbeeldinhoud: home, disclaimer, P2000, privacy (nieuw), voertuigen met 12-2030, één nieuwsartikel (kerstboom, YouTube als link), uitrukken 2022 (alle 52 regels, volgens de besluiten omgezet). Over ons en Posten Kennemerland zijn nog lege voorbeeldpagina's.
- README en CONTRIBUTING herschreven voor de Python-werkwijze, open bijdrage-gedachte behouden.
- `python build.py` en `python tools/check.py` slagen in een schone venv. Geen horizontale scroll op 390 px breed.

## Open

- Google Maps API-key uit `legacy/config.toml`: getest door Sven op 28-09-2026, Google antwoordt "The provided API key is invalid". De key is dood en onschadelijk; afgehandeld.
- **Onthouden: actuele feiten.** Aantal vrijwilligers is bekend (19, 28-09-2026) en Over ons is herschreven. Nog open: eisen voor nieuwe leden, copyrighttekst, foto's van 12-2001 en 12-1536 (nog niet, 28-09-2026). Gegevens van 12-2060 en 12-2011 kloppen (28-09-2026).
- 12-1536: pagina compleet met gegevens die Sven aanleverde uit Brandbase (27-09-2026): Mercedes-Benz Atego, opbouw en pomp Ziegler, 2018, 35-BLR-2, 272 pk, eigenaar Logistiek en Vakbekwaam Regio (12-1X). Nog nodig: eigen foto's of toestemming voor foto's van anderen.
- Voertuigpagina's 12-2001, 12-2002, 12-2060 en 12-2011 overgezet (27-09-2026, op verzoek van Sven vóór fase 3). Tekst letterlijk uit de oude site, met één correctie: de kop op de MSA-pagina (12-2060) was "Dienstauto" en is "Motorspuitaanhanger" geworden. Gegevens (bouwjaar, opmerkingen e.d.) zijn van de oude site en mogelijk verouderd.
- Idee voor de wervingstekst, nog uit te werken met Sven: "help mee om dorpelijk toegankelijk te houden" (letterlijk genoteerd). Sven werkt dit later uit; tot die tijd een voorlopige kop.
- Uitrukken 2023 t/m 27-09-2026 aangevuld (bron `eigen`). 20 uitrukken tussen 13-09-2022 en 11-01-2023 aangevuld uit P2000-meldingen die Sven plakte (28-09-2026, van p2000.page), bron `p2000`: korte meldingen, alleen straat en plaats (objectnamen weggelaten), intrekkingen en het contactbericht van 21-09-2022 niet meegenomen.
- Open vragen uit `CLAUDE.md`.
- Later (Sven, 28-09-2026): `OPRUIMEN` en `TERUGDRAAIEN` in een aparte GitHub-omgeving `beheer` met goedkeuring, zodat de HA-sleutel die niet zonder Sven kan starten. Zie `PLAN-P2000.md`, "Is het veilig?".

- Publiceren (voorbereid, 27-09-2026): `tools/deploy.py` (FTPS met certificaatcontrole, manifest, eerste keer opruimen) en `.github/workflows/build.yml`. Lokaal getest tegen een test-FTPS-server: weigert zonder manifest, droog opruimen, echt opruimen met beschermde paden, alleen wijzigingen uploaden, verwijderen, geen geldig certificaat. Nog niet tegen de echte server getest. Eerste run van de workflow op `v2` geslaagd (bouwen en controleren; publiceren terecht overgeslagen). Let op: pushes vanuit een Claude-sessie gebruiken het account van Sven en tellen dus als "zijn" push; Claude pusht daarom nooit naar `master`.
- **Testfase (28-09-2026):** de FTP-gegevens wijzen naar het subdomein v2.brandweeruitgeest.nl. Branch `v2` mag tijdens de testfase publiceren (workflow aangepast); Sven moet in de omgeving `productie` bij Deployment branches ook `v2` toestaan. Op host `v2.` stuurt de `.htaccess` `X-Robots-Tag: noindex`. Livegang = Sven wijst het pad van het hoofddomein naar dezelfde map; FTP-gegevens blijven gelijk. Daarna `v2` weer uit de workflow halen.
- **Sven:** GitHub-omgeving `productie` met secrets instellen (geen required reviewer, besluit 28-09-2026), AppVeyor uitzetten, oud FTP-wachtwoord wijzigen, backup maken. Stappen in `MIGRATIE.md` hoofdstuk 7.
- **Onthouden voor terugdraaien:** huidige `.htaccess` op de server (27-09-2026) is een tijdelijke 302 naar https://www.brandweer.nl/kazerne/uitgeest/. Staat in `tools/htaccess-terugdraaien` en `MIGRATIE.md` (Terugdraaien). Workflow-optie `TERUGDRAAIEN` zet hem terug.
- Fase 3 uitgevoerd (28-09-2026), zie `MIGRATIE.md` hoofdstuk 5b. `MIGRATIE_KLAAR = True`: alle controles slagen strikt. CI heeft een cache voor omgezette afbeeldingen. HTML-controle is een nestingcontrole, geen volledige W3C-validatie.
- AVG: bij 29 oude uitrukken met een medische melding is het huisnummer weggehaald (`tools/migrate_hugo.py`, controle in `check.py`). Hectometers als "Provincialeweg 53.7" blijven staan.
- Privacyverklaring: verantwoordelijke brandweer Uitgeest, Molenwerf 25; hosting Cloud86.
- Nieuwsfoto's hebben een algemene alt-tekst; later per foto beschrijven kan.

## Beslissingen van Sven

- 07-12-2026: geen Trivy in GitHub Actions. Eenmalige scan door Claude: geen geheimen in de repo en geen kwetsbaarheden in de eigen pakketten (Pillow, Jinja2, Markdown, PyYAML, MarkupSafe). Alleen meldingen in pakketten die pip zelf meelevert (urllib3, msgpack, setuptools); die komen niet op de site. CodeQL, secret scanning en Dependabot blijven (besluit 28-10-2026).

- 03-11-2026: pull requests `v2` naar `master` voortaan met "Create a merge commit" (#68 als eerste), niet meer squash. Zo staan de commits van `v2` in `master` en toont een volgende pull request alleen de nieuwe commits. Toegestaan: de branchbeveiliging vraagt geen lineaire historie.

- 03-11-2026: posts op Facebook en Instagram bij een melding met een slachtoffer of patiënt (reanimatie, afhijsen, til assistentie, assistentie ambulance, letsel, persoon te water en dergelijke) zonder wervingstekst, vacature en #heldengezocht: dat is niet netjes naar de slachtoffers. Alleen de feiten en de link naar alle uitrukken. Herkenning met `MEDISCH` in `tools/sociaal.py`, dezelfde lijst als het privacyfilter in `check.py`.

- 21-10-2026: Claude werkt voortaan volgens ponytail (kleinste volledige wijziging, zie `CLAUDE.md`). Eerste audit van de hele repo op 21-10-2026, uitkomst onder Volgende stap.

- 27-09-2026: in het dataschema van `data/uitrukken/JJJJ.csv` worden `prio` (1, 2 of 3) en `plaats` verplicht. `plaats` wordt altijd ingevuld, ook bij Uitgeest; "leeg betekent Uitgeest" vervalt. Historische regels zonder prio: niet raden, per jaar tellen in `MIGRATIE.md` en Sven vragen. Historische regels zonder plaats krijgen Uitgeest, behalve regels met wegnummer of hectometrering (A9, N203): niet invullen, vragen. `check.py` faalt op nieuwe regels zonder geldige prio of plaats. Vastgelegd in `CLAUDE.md`.

- 27-09-2026, antwoorden op de vragen van fase 1:
  1. Historische uitrukken zonder prio (568 regels): niet vullen, `prio` blijft leeg.
  2. Uitrukken met weg of hectometrering zonder plaats (235 regels): geen plaats. Wat we niet weten vullen we niet in.
  3. Adres is alleen een plaatsnaam (41 regels): die naam wordt `plaats`, `adres` leeg.
  4. Huisnummers in historische uitrukken (ca. 198 regels, 2013 t/m 2016): blijven staan vanwege historische waarde.
  5. Bedrijfsnamen in historische uitrukken blijven staan.
  6. Laat van de oude site weg wat niet meer nodig is. Er komen voorlopig geen nieuwsberichten, de site wordt vooral een informatiesite. Huidige voertuigen: 12-2030, 12-2001, 12-2002, 12-2060, 12-2011 en 12-1536 (van Vakbekwaamheid, staat op de kazerne in Uitgeest). 12-2031 en 12-2061 zijn er niet meer.
  7. Actuele feiten: Sven komt er later uitgebreid op terug.
  8. Twitter vervalt. Social media: alleen Facebook en Instagram.
  9. `MIGRATIE.md` nog niet gelezen; doorlopen via een vragenlijst.
  Verwerkt in `CLAUDE.md` (dataschema, privacyfilter, inhoudelijke aanpassingen).
- 27-09-2026, vragenlijst `MIGRATIE.md` ronde 1 en 2:
  1. De 31 oude nieuwsartikelen blijven als archief, URL's ongewijzigd.
  2. Geen pagina voor voormalige voertuigen. 12-2031 en 12-2061 via 301 naar `/voertuigen/`. Foto's van 12-2003 gaan niet mee.
  3. Thema-CSS/JS, thema-afbeeldingen en ongebruikte foto's krijgen `410 Gone`.
  4. Posten Kennemerland wordt een lijst met links naar OpenStreetMap.
  5. Instagram: @brandweeruitgeest.
  6. Werving op de homepage. ikwilbijbrandweeruitgeest.nl bestaat niet en komt er voorlopig niet (idee in de ijskast). Werving linkt naar https://www.werkenbijdevrk.nl/vacatures/brandweervrijwilliger/8fa2ec35-00b3-4844-be28-4cba4928301b
  7. Kapotte tekens in 5 uitrukregels herstellen (alleen codering).
- 27-09-2026, vragenlijst ronde 3:
  1. Homepage: werving, laatste uitrukken, adres en contact. Veiligheidstips en voertuigtegels niet op de homepage.
  2. Losse pagina's: Over ons, Betekenis P2000, Disclaimer en Privacy (nieuw). Posten Kennemerland blijft (ronde 1).
  3. Rest van `MIGRATIE.md` doorlopen via verdere vragenrondes.
- 27-09-2026, vragenlijst ronde 4:
  1. Akkoord op `/uitrukken/` en `/uitrukken/JJJJ/`, oude `/JJJJ/` via 301.
  2. Tags en categorieën helemaal weg, ook bij de artikelen.
  3. Alleen YouTube wordt een link; tweets en Facebook-post vervallen zonder link.
  4. Uitrukken per jaar opnieuw doornummeren (1 t/m N op datumvolgorde).
- 27-09-2026, vragenlijst ronde 5:
  1. Foto's: nette bestandsnamen, WebP/AVIF, oude adressen via 301. Akkoord.
  2. Zoekfunctie vervalt. Akkoord.
  3. Huidige favicons houden; 9 blijven op hetzelfde adres, 12 oude formaten via 301.
  4. Akkoord op `MIGRATIE.md` als geheel, start fase 2.
- 27-09-2026, akkoord fase 2:
  1. Uiterlijk akkoord (witte kop, rode accenten, rood wervingsblok, donkere voet).
  2. Nieuwsarchief alleen in de voet. Akkoord.
  3. Bronfoto's in `afbeeldingen/`. Akkoord.
  4. Disclaimer en privacyverklaring in fase 3 herschrijven "zoals het hoort volgens de Europese regels" (AVG/GDPR); contactformulier eruit.
  5. Fase 3 nog niet starten.
- 27-09-2026: uploadplan. Sven zet een nieuwe FTP-server, poort, gebruikersnaam en wachtwoord in GitHub Secrets. Bij de eerste keer moet al het oude weg wat niet nodig is; daarna werkt elke nieuwe versie de site bij. Alleen een push van Sven mag de website bijwerken.
- 27-09-2026, uploadplan vervolg:
  1. De nieuwe FTP-server ondersteunt echt FTPS.
  2. Elke publicatie met één klik goedkeuren (required reviewer in de omgeving `productie`). Vervallen op 28-09-2026: geen goedkeuring.
  3. Alles op de server mag weg bij de eerste livegang. Alleen `.well-known` blijft (nodig voor het HTTPS-certificaat).
  4. Huidige `.htaccess` op de server bewaren voor terugdraaien (zie Open).
- 27-09-2026: alle huidige voertuigen moeten op de site (12-2030, 12-2001, 12-2002, 12-2060, 12-2011). Gedaan, ook 12-1536 (voorlopig zonder foto en details).
- 27-09-2026, nieuwe uitrukken (vanaf 2023):
  1. Huisnummers weghalen en melden.
  2. Geen soorten meldingen verbergen (ook reanimatie en gezondheid tonen).
  3. Korte meldingen zoals op de oude site, via een vertaaltabel in `tools/meldingen.yaml` die Sven kan aanpassen.
- 28-09-2026: P2000-meldingen van p2000.page gebruiken om de ontbrekende uitrukken eind 2022 aan te vullen.
- 28-09-2026:
  1. "PKP N200 Re - Zeeweg 22" (2023): 22 is een hectometerpaal. Blijft staan.
  2. Oefeningen apart tellen (niet als uitruk). Gedaan: jaarpagina en overzicht tonen ze los.
  3. Hulp gevraagd bij het nalopen van `tools/meldingen.yaml`.
  4. Fase 3 mag starten.
  5. Testomgeving: alles eerst op v2.brandweeruitgeest.nl; FTP-gegevens wijzen daar al naar. Bij tevredenheid gaat het hoofddomein naar dezelfde map (alleen het pad verandert).
  6. Google Maps API-key: Sven weet niet meer bij welk Google-account; geldigheid onbekend.

- 28-09-2026, vervolg:
  1. Vertaaltabel meldingen blijft zoals hij is ("Gezondheid", "Stankoverlast", "Ongeval materieel", "Bijstand brandweer", "Afstemverzoek", "Herbezetting kazerne").
  2. `v2` toegevoegd aan de omgeving `productie` (Sven).
  3. Sven kan de workflow niet zelf handmatig starten; Claude start de droge opruim-run.
  4. AVG: huisnummer weghalen bij de 29 oude uitrukken met een medische melding. De overige oude huisnummers blijven.
  5. Verantwoordelijke voor de site: brandweer Uitgeest, Molenwerf 25. Hosting: Cloud86.

- 28-09-2026: droge opruim-run op `v2` door Claude gestart (Sven kon niet zelf starten). FTPS-verbinding met de server werkt; ca. 900 bestanden uploaden, 0 verwijderen (testmap leeg). De run liep zonder goedkeuring: er staat nog geen required reviewer op de omgeving `productie`.

- 28-09-2026: echte opruim-run naar v2.brandweeruitgeest.nl gedaan door Claude, met expliciet akkoord van Sven (run 20). Ca. 900 bestanden geüpload in ruim 16 minuten, 0 verwijderd. De volgende push (run 21) vond 0 wijzigingen: het manifest werkt. Nog steeds geen required reviewer op `productie`, dus elke push naar `v2` publiceert direct naar de testsite.
  - Verbeterpunt: een volledige upload duurt lang (elk bestand een eigen versleutelde verbinding). Normale updates zijn klein en snel.

- 28-09-2026, aanpassingen na bekijken testsite:
  1. Oefeningen zijn geen uitrukken: de 6 oefeningen in de nieuwe regels zijn weg. De oude "Brand oefening" uit 2012 is later ook weggehaald (zie hieronder).
  2. 12-2030: foto's van de binnenkant weg (oude adressen geven 410).
  3. 12-2001: foto's waren van het oude voertuig en zijn weg (410). Nieuwe gegevens: dienstbus DB-9, Mercedes-Benz Vito, opbouw Visser Leeuwarden, SG-508-V, 2018, 136 pk. Gebruikt voor cursussen en afspraken.
  4. 12-2002: kleine verzorging doen we niet meer. Het is een DA-T (dienstauto terrein): uitrukken, o.a. reanimaties, met de MSA naar natuurbranden en naar de boot 12-2011.
  5. Over ons herschreven: kort, huidige voertuigen, 19 vrijwilligers. `tools/migrate_hugo.py` overschrijft Over ons niet meer.
  6. Volgorde voertuigen: 12-2030, 12-2001, 12-2002, 12-2060, 12-2011, 12-1536.

- 28-09-2026, vervolg:
  1. "Brand oefening" van 11-12-2012 weggehaald: oefeningen zijn geen uitrukken. 2012 heeft nu 111 regels. `migrate_hugo.py` slaat de regel over (`LEGACY_WEG`) en `check.py` verwacht voor 2012 de oude telling min 1.
  2. Foto's van 12-2001 en 12-1536: nog niet.
  3. Gegevens van 12-2060 en 12-2011 kloppen.
  4. Sven vroeg om een plan om nieuwe uitrukken automatisch uit P2000 op de site te zetten: `PLAN-P2000.md` (idee, nog niet gebouwd, vragen staan onderaan).

- 28-09-2026, P2000-automatisering (antwoorden Sven):
  1. Bron: liefst volledig automatisch, via een webhook uit zijn Home Assistant (HA ontvangt nu al P2000 van 112radar.nl).
  2. Capcodes brandweer Uitgeest: 0107711 Vrijwilligers, 0107702 Kazernecoördinator, 0107784 Kazernehek, 0107781 Lichtkrant, 0107710 Bevelvoerder van Dienst.
  3. P2000-meldingen van Uitgeest direct publiceren.
  4. Beleid VRK: P2000-meldingen mogen direct geplaatst worden, alle andere informatie over uitrukken pas na 24 uur.
  - Ontwerp en veiligheidsafweging staan in `PLAN-P2000.md`. Nog niet gebouwd, wacht op akkoord.
  - Advies aan Sven: de bestaande HA-webhook `112radar_p2000` is vanaf internet bereikbaar en makkelijk te raden; een willekeurige naam geven.

- 28-09-2026, P2000 vervolg:
  1. Alleen capcode 0107711 (Vrijwilligers) telt als uitruk.
  2. Claude mag de wijzigingen in Home Assistant doen, na akkoord op het plan (`PLAN-P2000.md`, hoofdstuk "Wijzigingen in Home Assistant").
  3. Testfase: P2000 publiceert naar v2.brandweeruitgeest.nl, bij livegang omzetten naar de echte site. Opgenomen in de livegang-checklist (`MIGRATIE.md` hoofdstuk 8).
  4. De herkomst van regels met `bron=eigen` wordt nergens beschreven en er komt geen andere import bij dan P2000. Bijbehorende scripts en teksten verwijderd. Op verzoek van Sven is de historie van `v2` opnieuw opgebouwd als één commit bovenop `master` (force push, 28-09-2026). Sven heeft de oude workflow-runs in GitHub verwijderd.
  5. Plan Home Assistant goedgekeurd, met twee eisen: worden OvD Noord en Uitgeest tegelijk gealarmeerd, dan komt het gewoon als uitruk van Uitgeest op de site; de webhooknaam blijft zoals hij is.
  6. P2000-import en workflow bouwen: "denk het wel", dus eerst bouwen en testen op `v2`, pas daarna HA aanpassen.

- 28-09-2026, P2000-import gebouwd (nog niet actief):
  - `tools/import_p2000.py` en `tools/p2000.yaml`: zet één melding om in een uitruk (bron `p2000`). Alleen capcode 0107711, prio 1 t/m 3, melding via de tabel in `p2000.yaml`, alleen straat of weg met hectometer plus plaats. Overslaan bij intrekking, proefalarm, test en oefening; zelfde straat binnen 30 minuten is dezelfde uitruk; maximaal 10 per dag. Bij twijfel (onbekende melding, plaats of straat) wordt niets geschreven en faalt de run met de P2000-tekst erbij.
  - `.github/workflows/p2000.yml`: start via `workflow_dispatch` (tijdstip, tekst, capcodes), commit naar de branch en publiceert via de omgeving `p2000`. Getest met verzonnen meldingen, nog niet op GitHub gedraaid.
- 28-09-2026: Sven vraagt informatie over de 112NL-app op de site. Nieuwe pagina `/112nl-app/` (tekst van Sven plus de waarschuwing uit de flyer: misbruik van 112 is strafbaar, app niet testen), in de voet van de site en kort genoemd op de homepage.

- 28-09-2026, koppeling Home Assistant:
  - Sven: omgeving `p2000`, token, `rest_command.brandweeruitgeest_p2000` in HA, "Block force pushes" op `v2` weer aan. Of `github-actions[bot]` naar `v2` mag pushen is nog niet zeker.
  - Claude: in "Brandweer: 112radar Notificatie" een losse stap na de `choose` (alias "Uitruk naar brandweeruitgeest.nl"): bij capcode 107711 `rest_command.brandweeruitgeest_p2000` met `ref: v2`, `continue_on_error`. Terugzetten = die laatste stap weghalen.
  - Eerste proef gaf 404: GitHub kent een workflow pas als hij een keer gedraaid heeft. `p2000.yml` draait nu ook bij een push op de P2000-bestanden, alleen een zelftest.
  - Geen required reviewer op `productie` (besluit Sven 28-09-2026): elke push van Sven naar `v2` of `master` publiceert direct.
  - Aparte omgeving `beheer` met goedkeuring voor `OPRUIMEN` en `TERUGDRAAIEN`: nu niet, voor later (Sven, 28-09-2026). Staat bij Open.
  - Proef via HA (28-09-2026): proefalarm kwam aan in GitHub (run 2) en is terecht overgeslagen. De keten HA, token en workflow werkt.
  - Nieuwe pagina 112NL-app alleen in de voet, niet in het hoofdmenu (Sven).

- 28-09-2026, fase 4 weergave: filteren op maand en soort op de jaarpagina's, zonder JS.
  - Maand: sprongankers naar elke maand (bestond al).
  - Soort: zeven groepen (Brand, Automatische melding, Ongeval en hulpverlening, Ambulance en reanimatie, Water, Dieren, Overig), met aantallen. Een link naar `#soort-x` verbergt via CSS `:target` alle andere regels en lege maanden en toont "Je ziet alleen ...". De indeling staat in `SOORTGROEPEN` in `build.py` (op trefwoorden, want de oude meldingen hebben veel schrijfwijzen); de slugs staan ook in `static/css/site.css`.
  - De tabel met totalen per exacte melding blijft. Getest in Chromium op 1200 en 390 px breed.

- 28-09-2026, fase 5 livegang gestart (Sven: filter goed, door naar livegang). Sven gaf de sessie onbeperkt internet om te testen.
  - `tools/controleer_live.py` en workflow "Site controleren": testsite heeft alle 473 oude URL's goed, 69 pagina's 200, headers en caching goed. http naar https is vanuit de sessie niet te testen (proxy), wel in GitHub Actions.
  - Lighthouse op de testsite: performance 98 tot 100, toegankelijkheid 100, best practices 96 (logo 187x56 is te klein voor scherpe schermen), SEO 69 alleen door `noindex` op v2.
  - Hoofddomein en v2 staan op dezelfde server; livegang = hoofddomein naar de map van v2. Stappenplan in `MIGRATIE.md` hoofdstuk 7 ("Livegang: stappenplan").

- 28-09-2026, livegang (antwoorden Sven):
  1. Stap 1 gedaan: AppVeyor uit, wachtwoord gewijzigd, backup gemaakt.
  2. Twee FTP-accounts, zelfde server en poort: `FTP_GEBRUIKER`/`FTP_WACHTWOORD` voor de testsite (v2), `FTP_GEBRUIKER_PROD`/`FTP_WACHTWOORD_PROD` voor de echte site. `v2` blijft dus de testsite.
  3. Pull request `v2` naar `master`: akkoord. Werkwijze daarna: Claude werkt op `v2` en opent per afgeronde stap een pull request, Sven voegt samen. P2000-uitrukken gaan direct naar `master`.
  4. Groter logo (SVG of 3x zo groot): onthouden, later.
  5. Na de push naar `master`: geen verwijzingen naar het testadres in de code van de echte site, nu en later. Verse start: de map van de echte site leegmaken, alleen `.cagefs`, `.cl.selector` en `.well-known` houden (zo leeg mogelijk). Juiste `.htaccess` op beide sites.
  6. Waarschuwing in GitHub Actions over `ubuntu-latest` naar Ubuntu 26 (19-10-2026): runners vastgezet op `ubuntu-24.04`.
  - Uitgevoerd: `BOUW_OMGEVING` (live of test) in `build.py`: alleen de testbouw krijgt `noindex` en `Disallow: /`, de livebouw bevat geen testadres meer. `tools/publiceer.py` kiest de FTP-gegevens per branch (master valt nooit terug op de testgegevens). `deploy.py` beschermt `.cagefs` en `.cl.selector`.

- 28-09-2026, livegang uitgevoerd:
  - Sven voegde pull request #56 samen (squash) en zette de `_PROD`-secrets ook in de omgeving `p2000`. De eerste publicatie vanaf `master` stopte bewust (geen manifest), de `_PROD`-gegevens werkten.
  - `master` samengevoegd in `v2` (inhoud gelijk), zodat volgende pull requests alleen nieuwe wijzigingen tonen.
  - Droog opruimen op de echte site: 889 bestanden uploaden, 417 verwijderen, allemaal van de oude Hugo-site (img, tags, categories, css, js, oude jaar- en voertuigpagina's, oude iconen). Geen mail-, log- of hostingmappen: de FTP-map van het PROD-account is de webmap. Daarna echt opgeruimd (Claude, op verzoek van Sven).

- 28-09-2026, livegang afgerond: echte opruim-run geslaagd, brandweeruitgeest.nl live. Controle op het hoofddomein: 473 oude URL's, 69 pagina's, headers, www en http, 0 fouten (hier en in GitHub Actions). Geen testadres in de site. Home Assistant stuurt P2000 nu naar `master`; proefalarm via `master` terecht overgeslagen.

- 28-09-2026, opruimen repo (akkoord Sven: "ja, ja en ja"):
  1. Pull request #57 (documentatie): Sven voegt samen.
  2. `legacy/` verwijderd, samen met de eenmalige scripts `tools/migrate_hugo.py` en `tools/inventaris_legacy.py` die alleen `legacy/` lazen. `data/legacy-urls.csv` en de tellingen in `check.py` blijven. De bestanden staan nog in de git-historie (ook de ongeldige Google-key in `legacy/config.toml`).
  3. De drie Dependabot-pull requests (#53, #54, #55) voor het Hugo-thema gesloten, met uitleg.

- 29-09-2026: Sven vraagt waar uitrukken als afhijsen en til assistentie zijn gebleven; die moeten blijven bestaan.
  - 2008 t/m 2022: staan er allemaal nog (bijv. "Assistentie Ambulance Afhijsen", "Til Assistentie Ambulance").
  - 2023 t/m nu (`bron=eigen`): de gegevens bevatten alleen de algemene soort, op de site "Gezondheid" (28 regels). Sven leverde de P2000-berichten van capcode 0107711 (p2000.page) aan; op datum en straat gekoppeld: 18 keer "Assistentie ambulance afhijsen", 7 keer "Assistentie ambulance til assistentie" en 3 keer "Assistentie ambulance" (05-04-2023 Wagnerlaan, Akersloot en 03-02-2026 Handelstraat, Akersloot: P2000 zonder detail; 03-05-2024 Meerkoetstraat: niet in de aangeleverde lijst). "Gezondheid" komt niet meer voor.
  - P2000-import: herkende afhijsen alleen als "Assistentie ambulance" en til assistentie helemaal niet. `tools/p2000.yaml` aangevuld: "Assistentie ambulance afhijsen" en "Assistentie ambulance til assistentie", ook in de echte P2000-vorm "Ass. Ambu (afhijsen)" en "Ass. Ambu (tilassistentie)". Sven bevestigt dat de twee ingetrokken meldingen in Akersloot blijven staan; wat 03-05-2024 Meerkoetstraat was is niet bekend, blijft "Assistentie ambulance".
- Besluit Sven 29-09-2026: een ingetrokken alarmering telt als uitruk. Het intrekbericht is geen aparte uitruk: "Brand woning Hogeweg" en daarna de intrekking is samen 1 uitruk "Brand woning, Hogeweg, Uitgeest". Intrekken gebeurt binnen een kwartier (Sven); de import koppelt een intrekbericht daarom aan de uitruk op dezelfde straat binnen het bestaande venster van 30 minuten (`zelfde_uitruk_minuten`); staat die er niet, dan komt de uitruk er één keer bij. Vastgelegd in `CLAUDE.md` en `PLAN-P2000.md`, zelftest aangevuld.

- P2000-import robuuster (29-09-2026): alle 38 berichten van capcode 0107711 uit de tekst van Sven worden goed verwerkt (voorheen 7 afgekeurd). Nieuw: groepen tussen haakjes vooraan ("(Grote BR)" wordt "Grote brand ...", "(Basis pel.1)" wordt Peloton, "(aflossing)" wordt Aflossing), meldingen als "Stank/hind. lucht", "HV materieel (Gaslekkage)", "DV door derden", "BR gerucht", "Ongeval op water", "Herbezet./kazerneren", meer plaatsen (o.a. Heemstede, Santpoort-Noord). Een intrekbericht zonder prio wordt aan de alarmering gekoppeld en anders overgeslagen (zonder prio kan er geen regel komen). "Contact MK"-berichten worden overgeslagen. Onbekende meldingen blijven afgekeurd, zodat Sven het ziet.
- Besluiten Sven 29-09-2026 (P2000-import):
  1. "Gaslucht" als melding voor "Stank/hind. lucht (gaslucht)": akkoord.
  2. Intrekbericht zonder prio en zonder eerdere alarmering wordt overgeslagen: akkoord.
  3. Classificatie van incidenten: klein (1 TS), middel (2 TS en OvD), groot (3 TS en ondersteuning), zeer groot (4 of meer TS, pelotons). Geldt voor BR, HV, WO en IBGS. Op de site: "(Grote BR) BR woning" wordt "Grote brand woning", "(Grote BR) BR duin" wordt "Duinbrand (grote brand)", "(Middel HV) HV weg" wordt "Hulpverlening weg (middel HV)", "(Grote WO)" wordt "(groot WO)", "(Grote IBGS)" wordt "(groot IBGS)". Brand vooraan, de rest erachter: akkoord Sven. Klein krijgt geen toevoeging.
  4. "Pel. GW G3000" is peloton grootwatervoorziening 3000 meter: op de site "Waterpeloton", bijv. "Natuurbrand (waterpeloton)".
  5. Plaatsen: alle woonplaatsen (niet alleen gemeenten) in de veiligheidsregio's Kennemerland, Noord-Holland-Noord, Zaanstreek-Waterland en Amsterdam-Amstelland. Staan in `tools/plaatsen.yaml` (225 plaatsen, samengesteld door Claude; ontbreekt er een, dan keurt de import af en kan hij worden toegevoegd).
- Besluiten Sven 01-10-2026: nieuwe P2000-uitrukken automatisch op Facebook en Instagram, mag van de VRK; alle soorten; beide tegelijk. Gebouwd: `tools/sociaal.py`, afbeeldingen in `build.py`, jobs `facebook` en `instagram` in `p2000.yml` (alleen `master`). Sven: Meta-app en systeemgebruiker aanmaken en `META_TOKEN`, `FB_PAGINA_ID` en `IG_ACCOUNT_ID` in de omgeving `p2000` zetten (zie `PLAN-P2000.md`). Daarna testen bij de eerstvolgende uitruk. Posttekst met werving (Sven, 01-10-2026): "Wil jij de volgende keer ook mee? Word lid van brandweer Uitgeest!", op Facebook met link naar de vacature. Afbeelding goedgekeurd.
- 01-10-2026: Sven heeft #61 samengevoegd en de Meta-secrets in `p2000` gezet. Nieuwe workflow "Facebook en Instagram controleren" (alleen lezen) om token, pagina en account te testen zonder te posten. Gedraaid op 01-10-2026: in orde (Facebook-pagina "Brandweer Uitgeest", Instagram @brandweeruitgeest, gekoppeld). De eerste echte post volgt bij de eerstvolgende uitruk.
- Besluit Sven 01-10-2026: nergens links naar een Claude-sessie, ook niet historisch. Gecontroleerd: geen enkele commit of bestand in de git-historie bevat er een. Wel in de beschrijvingen van pull requests #56, #58, #59, #60 en #61; die zijn aangepast. Voor de toekomst: regel in `CLAUDE.md`, `.claude/settings.json` (vermelding alleen Co-Authored-By), `tools/geen_sessielinks.py` en workflow `geen-sessielinks.yml` (commits, titel en beschrijving van pull requests, bestanden). Sven: in de branchbeveiliging van `master` de check "Geen sessielinks / controleren" verplicht maken.

- 20-10-2026: uitruk Benesserlaan, Uitgeest (reanimatie) kwam niet op de site. Oorzaak: 112radar stuurt per incident een webhook en Home Assistant gaf `incident.body` door, de eerste melding van het incident. Dat was de ambulancetekst ("A2 (dia: ja) 12159 Rit 157864 Benesserlaan Uitgeest"), dus de import keurde hem terecht af (geen prio); runs 22 en 23 van "P2000-uitruk" faalden.
  - Opgelost in HA (akkoord Sven): de stap "Uitruk naar brandweeruitgeest.nl" stuurt nu `trigger_message` door (het P2000-bericht dat de webhook veroorzaakte: `body`, `capcode` plus `linked_capcodes`, `transmitted_at`), met terugval op `incident`. Alleen als 107711 in de capcodes van dat bericht staat. Nog niet gezien bij een echte uitruk.
  - Gemiste uitruk alsnog via de P2000-workflow (run 24) met de tekst van Sven: "P 1 BNH-02 Reanimatie Benesserlaan Uitgeest 122002", 11:56. Staat op de site (nr 72).
  - Run 24 was de eerste echte post: Facebook en Instagram faalden allebei. Facebook: Meta weigert posten met het token van de systeemgebruiker ("publish_actions"); er is een paginatoken nodig. Instagram: Meta kon de afbeelding niet ophalen (code 9004), terwijl hij online staat (200, JPEG 1080x1080, robots.txt staat alles toe). Mogelijk blokkeert de hosting de ophaler van Meta, of was het tijdelijk.
  - `tools/sociaal.py`: Facebook vraagt nu eerst het paginatoken op; Instagram probeert het ophalen nog twee keer na 30 seconden; `controleer` test ook het paginatoken en of Instagram de afbeelding van de laatste P2000-uitruk kan ophalen (container zonder publiceren, vervalt na 24 uur).
  - Nieuw (akkoord Sven 20-10-2026): workflow "Uitruk alsnog op Facebook en Instagram" (`sociaal-alsnog.yml`, alleen master en Sven) en `sociaal.py --uitruk "JJJJ-MM-DD UU:MM"`: een P2000-uitruk van de laatste 7 dagen alsnog posten. Sven geeft Claude toestemming de post van 20-10 11:56 eenmalig te starten, na een geslaagde "Facebook en Instagram controleren". Uiterlijk 26-10 (daarna is de afbeelding weg).
  - 21-10-2026: Sven voegde #64 samen. "Facebook en Instagram controleren" geslaagd: paginatoken in orde, Instagram kon de afbeelding ophalen (de fout van 20-10 was dus tijdelijk of lag aan het tijdstip). Daarna "Uitruk alsnog" voor 2026-10-20 11:56: Facebook en Instagram allebei geplaatst; Sven: "zag er goed uit". Bij de volgende uitruk de automatische posts in "P2000-uitruk" nakijken.

## Volgende stap

Stand 28-12-2026: alles tot en met #70 staat in `master`, er staan geen pull requests open. Op `v2` staat daarna alleen deze update van `VOORTGANG.md` (gaat mee met de volgende pull request).

Wat werkt:
- P2000-keten volledig automatisch: Home Assistant (dongle of FSR, wie het eerst is), import, vastleggen in `master`, publiceren, posten op Facebook en Instagram. Van 1-11 tot en met 28-12 kwamen 13 uitrukken binnen (nr 77 tot en met 89): elk één keer op de site en één keer gepost, de dubbele meldingen van dongle en FSR zijn overgeslagen. Eén run (9-12) werd door GitHub geannuleerd omdat er drie meldingen binnen 8 seconden kwamen; de uitruk kwam via een andere run wel online (de bekende `shortcut:` in `p2000.yml`).
- Posts bij een melding met een slachtoffer of patiënt zonder werving (#68, besluit 03-11-2026).
- Pull requests met "Create a merge commit" (sinds #68).
- Mislukt een post: workflow "Uitruk alsnog op Facebook en Instagram", binnen 7 dagen.
- Beveiliging: CodeQL (wekelijks, geslaagd), Dependabot 0 open meldingen (28-12-2026). Geen Trivy (besluit 07-12-2026).
- Let op bij pull requests: de omgeving zet onder de beschrijving een footer. Een sessielink daarin moet weg; de algemene link naar Claude Code zonder sessie laat de controle door.

28-12-2026: publiceren na #70 mislukte één keer omdat de FTP-server vanaf de runner van GitHub niet bereikbaar was (na 60 seconden geen verbinding). Sven startte de run opnieuw en toen lukte het. Gebeurt dit vaker, dan Cloud86 vragen of hun firewall adressen van GitHub blokkeert. Claude start een publicatie nooit zelf opnieuw.

Audit 21-10-2026 (ponytail), uitgevoerd met akkoord van Sven, in een pull request naar `master`:
- P2000: imports lopen na elkaar (concurrency in `p2000.yml`) en een conflict bij het vastleggen stopt de run met een fout. Eerder kon een tweede melding binnen een minuut een uitruk kwijtraken die toch op Facebook en Instagram kwam.
- Nieuw: `tools/test_import_p2000.py` (20 gevallen: P2000-tekst naar de regel op de site, afkeuren, zelfde uitruk binnen het venster). Draait in "Bouwen en publiceren".
- Opgeruimd: `MIGRATIE_KLAAR` en waarschuwingen in `check.py`, ongebruikte parameter in `htaccess()`, `MAANDEN` maar op één plek, verwijzingen naar het verwijderde `migrate_hugo.py`. De gebouwde site is identiek.
- Secrets (21-10-2026): `productie` heeft `FTP_PASSWORD_PROD`, `p2000` heeft `FTP_WACHTWOORD_PROD`; de reservenaam in de workflows blijft daarom nodig. `FTP_GEBRUIKERSNAAM` in `p2000` wordt nergens gebruikt.

Uitruk 27-10-2026 15:05 niet op de site (Dier in problemen, WTR Uitgeestermeer):
- Sinds 27-10 komt P2000 in Home Assistant van een eigen dongle (`automation.brandweer_p2000_dongle_notificatie`) in plaats van 112radar. Alleen die stuurde door naar de site. De dongle lag eruit, het alarm kwam alleen via FSR (`sensor.incidents`), en daar hing geen doorsturen aan.
- Besluit Sven 27-10-2026: een uitruk van Uitgeest gaat naar de site via de dongle of FSR, wie het eerst is. Nieuwe HA-automatisering `automation.brandweer_uitruk_naar_brandweeruitgeest_nl_via_fsr`: bij een FSR-alarm (`type: incident_alert`) `rest_command.brandweeruitgeest_p2000` met de tekst, `created_at` als tijdstip en capcode 0107711 (FSR geeft geen capcodes). De tweede melding is dezelfde straat binnen 30 minuten en wordt overgeslagen; de imports lopen na elkaar (#65).
- FSR-geschiedenis (17 t/m 27-10) bekeken: `sensor.incidents` wisselt na een alarm heen en weer tussen alarm en intrekbericht (attribuut `trigger: update`, op 20-10 nog een dag later), en een tweede incident kan dezelfde tekst hebben. De automatisering reageert daarom op een nieuw `id` met `trigger: new`, en stuurt `created_at` als tijdstip. Sven: FSR is alleen voor brandweer Uitgeest (27-10-2026).
- Uitruk van 27-10 15:05 met akkoord van Sven alsnog via `rest_command` gestuurd (run 31): op de site als nr 74, Facebook en Instagram geplaatst.

Kwetsbaarheden (27-10-2026): GitHub meldde 3 Dependabot-meldingen (de lijst is voor Claude niet leesbaar). Volgens OSV: Pillow 12 heeft veel lekken die in 13.0.0 zijn opgelost (onze grens was `<13`), en de ondergrenzen van jinja2 en markdown lieten oude, lekke versies toe. `requirements.txt`: Pillow 13, jinja2 vanaf 3.1.6, markdown vanaf 3.8.1. Build, `check.py` en de importtest slagen met Pillow 13; de site is verder gelijk.

28-10-2026:
- Uitruk 27-10 17:52 (Ongeval wegvervoer, A9 Heiloo) kwam via dongle en FSR binnen: de eerste melding zette hem op de site (nr 75) en plaatste hem automatisch op Facebook en Instagram, de tweede werd overgeslagen als dezelfde uitruk. De doorgegeven tekst was het brandweerbericht. De keten werkt volledig automatisch.
- Ponytail-plugin in `.claude/settings.json` gezet (akkoord Sven 28-10-2026, zoals in Ploegapp). `CLAUDE.md` noemde `/ponytail-audit` en `/ponytail-review` al, maar de plugin werd niet geladen. Na een herstart van Claude Code vraagt die eenmalig of de plugin vertrouwd wordt.
- Lokale beveiligingsscans: gitleaks vindt alleen de ongeldige Google Maps-key uit 2017-2018, semgrep 6 valse alarmen, geen open Dependabot-meldingen. Voorstel aan Sven: wekelijkse scans (gitleaks, semgrep), CodeQL en een Claude-review bij pull requests, zoals in Ploegapp.
- Besluiten Sven 28-10-2026 over beveiligingsscans: geen gitleaks en semgrep; in plaats daarvan zet Sven zelf GitHub secret scanning met push protection aan (stond uit). CodeQL ja: door Claude aangezet als "default setup" in de repo-instellingen (Python en Actions, geen workflowbestand). Geen Claude-review bij pull requests.
- Audit (ponytail) 28-10-2026, alle 7 punten met akkoord van Sven uitgevoerd:
  1. "Bouwen en publiceren" bouwt bij publiceren de nieuwste stand van de branch (zoals `p2000.yml`), in plaats van de bouw van het moment van de push. Die oudere bouw kon een intussen vastgelegde P2000-uitruk en de afbeelding voor Instagram weer van de server halen.
  2. `tzdata` in `requirements.txt`, alleen op Windows (akkoord Sven): de importtest draait nu ook op Windows.
  3. `check.py` test zijn eigen privacyfilter (huisnummer, weg, medisch, postcode, telefoon, kenteken) bij elke controle.
  4. Ongebruikte vertaaltabel uit `tools/meldingen.yaml` gehaald; de korte meldingen staan in `tools/p2000.yaml`. `CLAUDE.md` en `PLAN-P2000.md` bijgewerkt.
  5. Telling van oefeningen weg uit `build.py` en de templates (kon nooit iets tellen).
  6. Resten weg uit `build.py`: `jaar_nu`, `data/redirects.csv` (bestond niet).
  7. Workflows draaien in tijdzone Europe/Amsterdam, zodat de jaarwisseling klopt.
  De gebouwde site is gelijk, op één commentaarregel in `.htaccess` na.

Eerstvolgende stappen (28-12-2026):
1. Sven: nagaan of secret scanning met push protection aanstaat (Settings, Advanced Security); Claude kan dat niet lezen.
2. Sven: in de branchbeveiliging van `master` de check "Geen sessielinks / controleren" verplicht maken.
3. Actuele feiten (Sven): eisen voor nieuwe leden, copyrighttekst, wervingstekst op de site.
4. Foto's 12-2001 en 12-1536 (Sven, nog niet).
5. Later: groter logo, omgeving `beheer`, alt-teksten nieuwsfoto's per foto.
