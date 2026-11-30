# Optie B: Zoho-trial en demoplan

Voor Lukas (optie B, Zoho CRM Professional). Concept van 30/11/2026. Wat ik niet van Zoho zelf kon nalezen, staat als *te testen*.

## Stand van zaken in Zoho (30/11/2026, 15:30)

Omgeving: Europees datacenter (`crm.zoho.eu`), organisatie "zitwerk bv", **Professional-trial van 15 dagen**, gestart op 30/11/2026 (loopt dus tot ongeveer 15/12/2026; neem de demo vóór dan op). Er zijn geen betaalgegevens ingegeven. Hoofdvaluta: euro.

| Onderdeel | Stand |
|---|---|
| Voorbeelddata van Zoho | verwijderd |
| Bedrijven | 34 in de bron, 30 geïmporteerd na het samenvoegen van vier dubbele paren. Eigen velden omvatten Zitwerk ID, btw-nummer, Account manager, Bron en Account manager te bevestigen. |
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
- **Testdata.** De contractvervaldata zijn fictief en staan in het datumveld ‘Vervaldatum contract’. Het aparte veld ‘Testdata-vlag’ markeert deze data zodat Zitwerk ze vóór livegang kan vervangen.
- **Duplicaten:** de opgeschoonde bedrijven bevatten de 4 samengevoegde paren niet meer. Voor demostap 2 moet er nog een dubbel bedrijf bij.
- **Account manager:** de namen uit de CSV zijn geen Zoho-gebruikers (de trial heeft één gebruiker), dus staan ze in een tekstveld. Als eigenaar van elk record staat Lukas Bohez.
- **Herinnering in de demo.** Toon de taakregel en de lijst met achterstallige offertes. Test met een aparte deal of Zoho de taak daadwerkelijk aanmaakt. Verifieer e-mail apart.
- **Versies van offertes:** Zoho heeft geen automatische offerteversies; werkwijze is een kopie met versienummer.
- **Nog te testen.** De Outlook-integratie, de Exact Online-synchronisatie in Zitwerks omgeving en een herinnering op de contractvervaldatum. De Gunfactor vermeldt ondersteuning voor Professional en Exact Online België.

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
- Importeer `vervaldatum_testdata` als markering in ‘Testdata-vlag’.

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
| 1 | Importresultaat en pijplijn | Toon de geïmporteerde aantallen en het kanbanbord. De uitgangssituatie telt 28 open dossiers voor €919.800. | 25 s |
| 2 | Duplicaat oplossen | Voeg vooraf een dubbel testbedrijf toe. Toon met Find & Merge welk bedrijf je behoudt en controleer het gekoppelde contact. | 25 s |
| 3 | Nieuwe lead | Maak een testlead aan en zet die om naar een bedrijf, contact en deal. Gebruik deze demodeal ook in stap 4 en 5. | 30 s |
| 4 | Offerte uit catalogus | Maak bij de nieuwe demodeal een offerte met 10 × ZW-AK-500 (€189 per stuk) en 2 × ZW-DI-700 (€980 per stuk). Toon het subtotaal van €3.850 excl. btw. Zet het dealbedrag op €3.850 en de dealfase op ‘offerte’. | 40 s |
| 5 | Door de pijplijn | Sleep dezelfde demodeal van ‘offerte’ naar ‘onderhandeling’. | 20 s |
| 6 | Herinnering | Toon de taakregel en daarnaast het overzicht van achterstallige offertes. | 30 s |

Het screenshot van Vanhoutte toont een voorbeeldofferte van €3.850 bij een geïmporteerde deal van €14.500. Doe stappen 3 tot 5 met dezelfde nieuwe demodeal, zodat het offerte- en dealbedrag in het doorlopende voorbeeld overeenkomen.

Voor stap 6 toont het screenshot de datumtrigger om 08.00 uur, 14 dagen na ‘Laatste opvolging’. De taak is de directe actie zodra de regel afgaat, met ‘offerte’ als vereiste fase. Test dit met een aparte testdeal en een opvolgdatum waarbij de regel de volgende ochtend kan afgaan.

Voor de achterstallige lijst gebruik je alleen fase ‘offerte’. Bij peildatum 30/11/2026 is de grens **vóór 16/11/2026**. In de bron-CSV hebben **7** deals een ‘Laatste opvolging’ vóór die grens. Bij een lege opvolgdatum gebruik je voor de lijst de oorspronkelijke offertedatum. Bij de geïmporteerde deals in deze fase staat die in ‘Afsluitdatum’. Dat levert **4** extra deals op, dus **11 van de 14**. De automatische regel kijkt naar ‘Laatste opvolging’. De vier deals met een leeg veld komen via de offertedatum in de overzichtslijst. [Opgeschoonde offertes uit de teamrepo](https://github.com/KnockaertTibo/Zitwerk-CRM/blob/593410011fc3aaee27908214fec6cf39b304ee51/zitwerk-offertes-opgeschoond.csv)

## Deel 4: opnemen

- Neem op met de Windows-schermopname (Win+G, daarna de opnameknop) of een tool naar keuze
- Houd het onder 3 minuten, zodat het met optie A binnen de 6 minuten blijft
- Oefen één keer zonder opname; maak een kopie van de schone data zodat je opnieuw kunt beginnen
- Bewaar het filmpje buiten Git (groot) en deel de link in de inlevering

## Wat je nog nodig hebt van het team

- Bevestiging van uurtarief en buffer, zodat de uren van A en B vergelijkbaar zijn
- Beslissing over wie de demo's van A en B aan elkaar plakt (Jarne: data en demo's)
