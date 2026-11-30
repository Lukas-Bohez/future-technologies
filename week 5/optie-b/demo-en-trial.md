# Optie B: Zoho-trial en demoplan

Voor Lukas (optie B, Zoho CRM Professional). Concept van 30/11/2026. Wat ik niet van Zoho zelf kon nalezen, staat als *te testen*.

## Stand van zaken in Zoho (30/11/2026, 15:30)

Omgeving: Europees datacenter (`crm.zoho.eu`), organisatie "zitwerk bv", **Professional-trial van 15 dagen**, gestart op 30/11/2026 (loopt dus tot ongeveer 15/12/2026; neem de demo vóór dan op). Er zijn geen betaalgegevens ingegeven. Hoofdvaluta: euro.

| Onderdeel | Stand |
|---|---|
| Voorbeelddata van Zoho | verwijderd |
| Bedrijven | 30 geïmporteerd, met eigen velden Zitwerk ID, BTW-nummer, Account manager, Bron, Account manager te bevestigen |
| Contacten | 64 geïmporteerd en gekoppeld aan hun bedrijf via de bedrijfsnaam; eigen velden Toestemming mailing, Toestemming aangevuld, E-mail aan te vullen, Mailbaar |
| Producten | 12 geïmporteerd (productcode = artikelnummer) |
| Offertes (Deals) | 45 geïmporteerd in de pijplijn "Zitwerk verkoop"; eigen velden Zitwerk ID, Account manager, Laatste opvolging, Vervaldatum contract, Testdata-vlag |
| Pijplijn | "Zitwerk verkoop" met de fases lead, bezoek, offerte, onderhandeling, gewonnen, verloren (standaardpijplijn) |
| Controle | open pijplijn 5 + 6 + 14 + 3 = 28 dossiers, samen €919.800: gelijk aan de gezamenlijke offerte |
| Herinnering | workflowregel "Opvolging offerte na 14 dagen": 14 dagen na "Laatste opvolging" een taak voor de eigenaar, enkel in de fase "offerte" |
| Voorbeeldofferte | "Akoestische panelen open kantoor - Vanhoutte Accountants": 10 × ZW-AK-500 plus 2 × ZW-DI-700, subtotaal €3.850 excl. btw, gekoppeld aan bedrijf, contactpersoon en deal |

Schermafbeeldingen staan in de map `screenshots/`.

### Keuzes en beperkingen die in de pitch eerlijk gezegd moeten worden

- **Afsluitdatum:** Zoho vraagt bij elke deal een afsluitdatum. De 5 leads zonder offertedatum (Zitwerk ID 7, 16, 33, 36, 41) kregen **31/12/2026 als placeholder**. Voor alle andere deals is de afsluitdatum de datum van de offerte. Dit is een technische noodoplossing en geen gegeven van Zitwerk.
- **Testdata:** de kolom `vervaldatum_testdata` bevat "TESTDATA - niet echt, vervangen door Zitwerk". De contractvervaldata zijn dus testdata; ze zitten in het veld "Testdata-vlag".
- **Duplicaten:** de opgeschoonde bedrijven bevatten de 4 samengevoegde paren niet meer. Voor demostap 2 moet er nog een dubbel bedrijf bij.
- **Account manager:** de namen uit de CSV zijn geen Zoho-gebruikers (de trial heeft één gebruiker), dus staan ze in een tekstveld. Als eigenaar van elk record staat Lukas Bohez.
- **Herinnering in de demo:** een workflow op datum start pas op een toekomstige datum. Voor bestaande offertes (laatste opvolging maanden geleden) gaat de taak dus niet meer automatisch af. Voor de demo: pas bij één offerte "Laatste opvolging" aan naar vandaag en toon de regel, of toon een lijst met offertes die al meer dan 14 dagen niet zijn opgevolgd (11 volgens de gezamenlijke offerte).
- **Versies van offertes:** Zoho heeft geen automatische offerteversies; werkwijze is een kopie met versienummer.
- **Nog niet getest:** de Exact Online-koppeling, de Outlook-koppeling, en of de Exact Online-connector in Professional werkt.

## Deel 1: de trial aanmaken (gedaan, ter info)

Het Zoho-account is door Lukas zelf aangemaakt. Het stond eerst op de Free Edition; de Professional-trial is daarna gestart via "Try Other Editions".

1. Ga naar [zoho.com/crm](https://www.zoho.com/crm/) en kies de knop om gratis te proberen (de tekst kan verschillen).
2. Gebruik een e-mailadres dat jij beheert. De data in de demo is fictief; zet er geen echte persoonsgegevens in.
3. Kies land **België** en let erop dat je in het **Europese datacenter** terechtkomt (adres van de omgeving eindigt op `zoho.eu`). Dat is een GDPR-argument in de pitch, en achteraf wisselen is niet eenvoudig *(te testen)*.
4. Vraagt Zoho om betaalgegevens? Stop dan en bespreek het met het team. Voor een demo hoort dat niet nodig te zijn.
5. **Let op het verschil tussen trial en Professional.** Een trial kan meer functies hebben dan het plan dat we offreren. Zoho heeft een pagina "feature availability of Trial edition" (link onderaan de [editielijst](https://www.zoho.com/crm/complete-feature-list.html)). Gebruik in de demo **niets** wat enkel in Enterprise zit, bijvoorbeeld:
   - Approval Process
   - Layout Rules
   - meer dan 3 Blueprints
   - meer dan 10 pijplijnen of 25 custom modules

   Anders belooft de demo iets wat de offerte niet dekt.

## Deel 2: data voorbereiden (met Jarne)

Jarne heeft de opgeschoonde bestanden in de team-repo gezet (commit `f38b897`, 30/11/2026):

| Bestand | Rijen | Extra kolommen t.o.v. het origineel |
|---|---|---|
| `zitwerk-bedrijven-opgeschoond.csv` | 30 (was 34) | `samengevoegd_met_id`, `account_manager_te_bevestigen` |
| `zitwerk-contactpersonen-opgeschoond.csv` | 64 | `oorspronkelijk_bedrijf_id`, `toestemming_aangevuld`, `email_ontbreekt`, `mailbaar` |
| `zitwerk-offertes-opgeschoond.csv` | 45 | `vervaldatum_contract`, `vervaldatum_testdata` |
| `zitwerk-producten-opgeschoond.csv` | 12 | geen |

Gevolgen voor de demo:
- **Stap 2 (duplicaat oplossen)** kan niet met de opgeschoonde bedrijven: de 4 dubbele paren zijn al samengevoegd. Voor de demo moet er een dubbel record in zitten. Vraag Jarne om het oorspronkelijke bestand erbij te houden, of voeg zelf één bewust dubbel bedrijf toe.
- Het veld **vervaldatum onderhoudscontract** bestaat al in de offertes (`vervaldatum_contract`). Importeer het als datumveld; dan hoeven we het niet apart toe te voegen.
- `mailbaar` en `toestemming_aangevuld` kunnen rechtstreeks als velden mee, zodat de GDPR-regel ("alleen mailbaar bij toestemming en e-mail") zichtbaar is.
- `vervaldatum_testdata` lijkt een kolom voor de testdata: nagaan wat Jarne ermee bedoelt vóór je haar importeert.

Opschoning volgens de gezamenlijke offerte, die bij de import nog telt:
- contactpersonen zonder toestemming: behandelen als "nee"
- onlogische offertebedragen en toekomstige opvolgdata: markeren, niet stilletjes "repareren"

Importvolgorde en veldkoppeling:

| Volgorde | CSV | Zoho-module | Opmerking |
|---|---|---|---|
| 1 | bedrijven | Accounts | Extra velden: type, sector, gemeente, btw-nummer, oorspronkelijk ID |
| 2 | contactpersonen | Contacts | Veld `toestemming_mailing` als eigen veld; koppel aan het bedrijf via naam of via het oorspronkelijke ID *(te testen welke het eenvoudigst werkt; mogelijk een kolom met bedrijfsnaam toevoegen)* |
| 3 | producten | Products (+ Price Book) | `artikelnummer` als productcode |
| 4 | offertes | Deals | `status` wordt de fase; extra datumveld "Laatste opvolging"; bedrag en offertedatum meenemen |

Extra veld voor de demo: **vervaldatum onderhoudscontract** (komt uit `vervaldatum_contract`, zoals in de gezamenlijke offerte afgesproken).

## Deel 3: demoscript (±3 minuten, 6 stappen uit de gezamenlijke offerte)

| # | Stap | Wat je toont | ± tijd |
|---|---|---|---|
| 1 | CSV-data tonen | Bedrijven, contacten, offertes en producten staan in Zoho na de import | 30 s |
| 2 | Duplicaat oplossen | Twee Delta Logistiek-records vinden met Find & Merge en samenvoegen; contacten schuiven mee | 30 s |
| 3 | Nieuwe lead | Lead aanmaken (webformulier is een mooie extra) en omzetten naar bedrijf, contact en deal | 30 s |
| 4 | Offerte uit catalogus | In de deal een offerte maken met producten uit de prijslijst (bv. ZW-BU-100) | 40 s |
| 5 | Door de pijplijn | Deal van fase "offerte" naar de volgende fase slepen in de Kanban-weergave | 20 s |
| 6 | Herinnering | Workflow die een taak en e-mail maakt als een offerte >14 dagen niet opgevolgd is | 30 s |

Voor stap 6 klopt het verhaal met de data: **11 van de 14 offertes met status "offerte" zijn al meer dan 2 weken niet opgevolgd** (stand 30/11/2026). Laat de workflow die direct zien.

Technisch voor stap 6 *(te testen)*: workflowregel op het datumveld "Laatste opvolging", met een geplande actie die 14 dagen later een taak voor de eigenaar maakt. Zoho noemt dit "Execute Based on Date Field Value" en "Reminder for Workflow Tasks"; beide staan in Professional.

## Deel 4: opnemen

- Neem op met de Windows-schermopname (Win+G, daarna de opnameknop) of een tool naar keuze
- Houd het onder 3 minuten, zodat het met optie A binnen de 6 minuten blijft
- Oefen één keer zonder opname; maak een kopie van de schone data zodat je opnieuw kunt beginnen
- Bewaar het filmpje buiten Git (groot) en deel de link in de inlevering

## Wat je nog nodig hebt van het team

- Het oorspronkelijke bedrijvenbestand met de dubbels (voor demostap 2) en uitleg over `vervaldatum_testdata`
- Bevestiging van uurtarief en buffer, zodat de uren van A en B vergelijkbaar zijn
- Beslissing over wie de demo's van A en B aan elkaar plakt (Jarne: data en demo's)
