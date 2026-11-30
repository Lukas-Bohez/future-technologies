# Optie B: Zoho-trial en demoplan

Voor Lukas (optie B, Zoho CRM Professional). Concept van 30/11/2026. Wat ik niet van Zoho zelf kon nalezen, staat als *te testen*.

## Deel 1: de trial aanmaken (doe jij zelf)

Een account aanmaken en een wachtwoord kiezen doe je zelf. Ik doe dat niet voor je.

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

De volledige CSV's staan in de groepschat (`zitwerk-bedrijven.csv`, `-contactpersonen.csv`, `-offertes.csv`, `-producten.csv`). Ik heb enkel de eerste vijf rijen gezien.

Opschoning volgens de gezamenlijke offerte, **vóór** de import:
- 4 dubbele bedrijven (ID 1/31, 5/32, 8/33, 22/34): in de demo laten we er minstens één bewust staan en tonen we het samenvoegen
- contactpersonen zonder toestemming: behandelen als "nee"
- onlogische offertebedragen en toekomstige opvolgdata: markeren, niet stilletjes "repareren"

Importvolgorde en veldkoppeling:

| Volgorde | CSV | Zoho-module | Opmerking |
|---|---|---|---|
| 1 | bedrijven | Accounts | Extra velden: type, sector, gemeente, btw-nummer, oorspronkelijk ID |
| 2 | contactpersonen | Contacts | Veld `toestemming_mailing` als eigen veld; koppel aan het bedrijf via naam of via het oorspronkelijke ID *(te testen welke het eenvoudigst werkt; mogelijk een kolom met bedrijfsnaam toevoegen)* |
| 3 | producten | Products (+ Price Book) | `artikelnummer` als productcode |
| 4 | offertes | Deals | `status` wordt de fase; extra datumveld "Laatste opvolging"; bedrag en offertedatum meenemen |

Extra veld voor de demo: **vervaldatum onderhoudscontract**, zoals in de gezamenlijke offerte afgesproken.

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

- De vier volledige CSV's (nu alleen als bijlage in de chat)
- Bevestiging van uurtarief en buffer, zodat de uren van A en B vergelijkbaar zijn
- Beslissing over wie de demo's van A en B aan elkaar plakt (Jarne: data en demo's)
