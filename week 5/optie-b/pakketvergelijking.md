# Optie B: bestaand CRM voor Zitwerk (concept)

Status: **eerste versie van Lukas**, gemaakt op 30/11/2026. Alles wat als *aanname* of *te verifiëren* staat, moet het team nog bevestigen. Uren zijn een eigen schatting, geen offerte van een leverancier.

Kaders uit de gezamenlijke offerte (Google Doc): €95/uur excl. btw, 20% buffer, ~20 gebruikers, live binnen 5 maanden, max. €60.000 eenmalig, max. €12.000 terugkerend per jaar, max. €96.000 over 3 jaar.

## 1. Pakketkeuze

Prijzen komen van de officiële prijspagina's (euro, excl. btw, jaarlijkse facturatie, bekeken op 30/11/2026). Voor 20 gebruikers:

| Pakket | Plan | Prijs per gebruiker/maand | Licenties per jaar (20 gebr.) | Eenmalig extra | Past de terugkerende raming binnen €12.000/jaar? |
|---|---|---|---|---|---|
| **Zoho CRM** | Professional | €23 | **€5.520** | geen | ja, geraamd op €7.960 |
| Zoho CRM | Enterprise | €40 | €9.600 | geen | nee, geraamd op €12.040 bij dezelfde connector en hetzelfde onderhoud |
| Odoo (Online) | Standard | €24,90 (eerste jaar €19,90) | €5.976 | geen | zonder Studio voor de gevraagde extra velden |
| Odoo (Online) | Custom (nodig voor Studio) | €44,90 (eerste jaar €35,90) | €10.776 | geen | vanaf jaar twee boven budget met connector en onderhoud |
| HubSpot Sales Hub | Professional | €90 per Sales Seat | €21.600 bij 20 Sales Seats | €1.470 verplichte onboarding | **nee** bij 20 Sales Seats |

### Gekozen: Zoho CRM

Redenen:
- Past ruim binnen het terugkerende budget, ook na koppeling Exact Online en onderhoud.
- Een CRM-pakket zonder ERP-ballast voor een team van 20: minder om op te leiden en te configureren.
- De Gunfactor biedt een Exact Online-connector voor Professional aan. De leverancier vermeldt ondersteuning voor Exact Online België. In Zoho kunnen de CRM-gegevens in de EU gehost worden.

### Alternatief 1 dat afviel: HubSpot Sales Hub Professional
Twintig Sales Seats kosten €21.600 per jaar, boven het maximum van €12.000. Verplichte onboarding kost eenmalig €1.470. Het bedrag hangt af van het aantal Sales Seats dat Zitwerk nodig heeft. Starter biedt pijplijnen. Voor een goedkopere configuratie moeten de offertefuncties, automatisering en licenties per rol apart worden gecontroleerd.

### Alternatief 2 dat afviel: Odoo
Het sterkste alternatief, en de eerlijke tweede keuze. Redenen om het toch niet te kiezen:
- Voor extra velden zoals de vervaldatum van onderhoudscontracten biedt Odoo Studio in het Custom-plan. Met de Callista-connector vanaf €708 per jaar en dezelfde onderhoudsraming van €1.900 komt dit op minstens €11.224 in het eerste jaar en €13.384 per jaar vanaf jaar twee. De raming veronderstelt dat de connector past bij de beoogde hosting en synchronisatie.
- Odoo biedt een brede ERP-suite. Voor Zitwerk zouden we de configuratie en opleiding beperken tot de CRM- en verkoopmodules die het nodig heeft.
- Sterk punt dat we eerlijk benoemen: Odoo is Belgisch, heeft veel Belgische partners en een open-source variant. Dat scoort beter op leveranciersafhankelijkheid dan Zoho.

## 2. Scope Optie B (Zoho CRM Professional)

| Onderdeel | Type | Inbegrepen? | Toelichting |
|---|---|---|---|
| Centrale bedrijven, contacten en communicatie zonder duplicaten | Must | Ja | Dubbels samenvoegen vóór import (4 paren). Professional heeft "Find & Merge", "Deduplicate" en een duplicaatcontrole op e-mailadres (Zoho-edities, bijgewerkt 12/05/2026) |
| Pijplijn met fases en directieoverzicht | Must | Ja | Fases aanpassen aan Zitwerk; dashboard voor de directie |
| Offertes uit catalogus met versies en status | Must | Ja, met beperking | Producten, prijslijsten (Price Books) en offertes (Quotes) zitten in Professional. Versies staan niet in de editielijst: werkwijze is een kopie met versienummerveld, geen automatische versiehistoriek |
| Herinneringen offertes en onderhoudscontracten | Must | Ja, deels ingericht | Taakregel op de laatste opvolgdatum voor deals in fase ‘offerte’. E-mail en herinnering op de contractvervaldatum moeten nog worden ingericht of getest. |
| Rollen en rechten | Must | Ja | Profielen voor directie, account managers en administratie. Acceptatietest met aparte gebruikers. Verkopers zien hun toegewezen klanten en directie krijgt het totaaloverzicht. |
| Import van Excel-data | Must | Ja | 34 bronbedrijven werden na het samenvoegen van vier dubbele paren als 30 bedrijven geïmporteerd. Ook geïmporteerd: 64 contacten, 45 offertes als deals en 12 producten. |
| GDPR: toestemming, inzage, verwijdering | Must | Ja | "GDPR Compliance Settings" staan in alle edities; toestemmingsveld met "nee" als standaard tot bevestigd; inzage- en verwijderprocedure |
| Koppeling Outlook en Exact Online | Should | Ja, voorwaardelijk | Zoho biedt Outlook-integratie. De Gunfactor ondersteunt Professional voor zijn Exact Online-connector. Test beide koppelingen met de omgeving van Zitwerk. |
| Smartphone | Should | Ja | Zoho CRM-app |
| Dashboards en forecast | Should | Ja | Eigen dashboards onbeperkt; forecasting tot 10 forecasts in Professional |
| Webformulier naar lead | Should | Ja | Zoho-webformulier |
| AI-ondersteuning: samenvatting van mails, voorstel voor een volgende actie, kans-op-winst-score | Could | Nee | Buiten de basisofferte. De gekozen scope rekent zonder AI-tools. |
| Klantenportaal om offertes digitaal goed te keuren | Could | Nee | Buiten de basisofferte. Offertes worden intern in Zoho opgevolgd. |
| Integratie met de planning van installatieploegen | Could | Nee | Buiten de basisofferte. De geraamde koppelingen zijn Outlook en Exact Online. |

Niet inbegrepen: maatwerkprogrammatie, facturatie en boekhouding in het CRM, het opschonen van data die Zitwerk zelf moet bevestigen (zie importtabel in de gezamenlijke offerte).

Schermafbeeldingen van de prijspagina's (30/11/2026) staan in `screenshots/`: `zoho-prijzen-…`, `odoo-prijzen-…` en `hubspot-prijzen-…`. De ingerichte Zoho-omgeving (pijplijn, offerte, herinnering) staat er ook, zie `demo-en-trial.md`.

## 3. Urenraming (aanname van Lukas)

| Onderdeel | Uren |
|---|---|
| Analyse | 24 |
| Configuratie | 60 |
| Import Excel-data (opschonen, samenvoegen, importeren, controleren) | 32 |
| Koppelingen (Outlook 8, Exact Online 32) | 40 |
| Testen | 24 |
| Opleiding (20 gebruikers, 3 sessies plus handleiding) | 24 |
| Projectleiding | 28 |
| Nazorg | 24 |
| **Subtotaal** | **256** |
| Buffer 20% | 51,2 |
| **Totaal** | **307,2** |

Eenmalige kost: 307,2 uur × €95 = **€29.184**.

## 4. Prijs en kost over 3 jaar (excl. btw)

| Kost | Bedrag |
|---|---|
| Eenmalig (implementatie) | €29.184 |
| Licenties per jaar (20 × €23 × 12) | €5.520 |
| Hosting per jaar | €0 (SaaS) |
| AI-tools per jaar | €0 (niet nodig) |
| Koppeling Exact Online per jaar | €540 (De Gunfactor, openbaar standaardtarief van €45 per maand) |
| Onderhoud per jaar (20 uur × €95) | €1.900 |
| **Terugkerend per jaar** | **€7.960** |
| **Totaal 3 jaar** (€29.184 + 3 × €7.960) | **€53.064** |

De raming valt binnen de drie budgetplafonds. Eenmalig €29.184 van €60.000, jaarlijks €7.960 van €12.000 en over drie jaar €53.064 van €96.000.

De leverancier noemt Professional als minimum voor deze connector. Als een andere vereiste toch Enterprise nodig maakt, stijgt het jaartotaal bij dezelfde connectorprijs en hetzelfde onderhoud naar **€12.040**, €40 boven het maximum.

## 5. Risico's

| Risico | Maatregel |
|---|---|
| Data | Opschoning vóór import; Zitwerk bevestigt onduidelijke gevallen (fases, eigenaars, toekomstige opvolgdata) |
| Adoptie | Opleiding in 3 sessies, een kampioen per team, eerste weken extra begeleiding |
| GDPR | Standaard "geen toestemming" tot bevestigd; EU-datacenter kiezen; verwerkersovereenkomst met Zoho |
| Afhankelijkheid van leverancier | Regelmatige export van alle data; contractduur en prijsstijging bespreken; Exact Online-connector is een tweede afhankelijkheid |

## 6. Planning (maand 1 tot 5)

1. Analyse, trial, definitieve plankeuze en bevestiging van de dataopschoning
2. Configuratie pijplijn, producten, rollen
3. Import en koppelingen
4. Testen met Zitwerk en opleiding
5. Livegang en nazorg

## 7. Aannames en uitsluitingen

Aannames:
- Uurtarief €95, buffer 20%, ~20 gebruikers, jaarlijkse facturatie
- Prijzen zoals gepubliceerd op 30/11/2026; die kunnen wijzigen
- Zitwerk beschikt al over een Exact Online-abonnement en levert tijdig de bevestigingen voor de data en de gewenste synchronisatie.
- Voor de connector rekenen we met het openbare standaardtarief. Eventuele externe onboarding of leveranciersmaatwerk valt buiten de basisraming.

Uitsluitingen:
- Maatwerkprogrammatie buiten de standaardconfiguratie
- Facturatie en boekhouding in het CRM
- Opschoning van data die enkel Zitwerk kan beslissen

## 8. Nog te doen vóór de pitch

- [x] Editielijst van Zoho gelezen (zoho.com/crm/complete-feature-list.html, bijgewerkt 12/05/2026): offertes, prijslijsten, duplicaten, GDPR-instellingen, forecast, rollen (25) en profielen (15), workflows op datumveld, Outlook-integratie en webformulieren zitten in Professional. Afleiding: de pagina toont vinkjes als icoon, dus "beschikbaar" is afgeleid uit lege cellen naast "-" bij Free en Standard
- [x] Prijzen bevestigd: Professional €23 per gebruiker per maand bij jaarlijkse facturatie, €35 bij maandelijkse
- [x] De Gunfactor vermeldt €45 per maand, ondersteuning voor Exact Online België en Professional als minimale Zoho-editie.
- [ ] Bevestig het standaardtarief voor Zitwerk. Test de synchronisatie van klanten en verkooporders, inclusief veldkoppeling, richting en het voorkomen van dubbele records. Test Outlook op mail en agenda. De Exact Online-connector vereist actieve modules voor bedrijven, contacten, verkooporders, facturen en producten.
- [ ] Goedkeuring van een rol zonder Approval Process: dat zit alleen in Enterprise; bevestigen dat Zitwerk dat niet nodig heeft
- [x] Professional-trial ingericht. Zie het [demoplan](demo-en-trial.md).
- [ ] Offerteversies via een kopie met versienummer doorlopen en herinneringen voor e-mail en onderhoudscontracten testen.
- [ ] Uren bespreken met het team en gelijk trekken met Optie A
- [ ] Demo opnemen (±3 min) met het [script van zes stappen](demo-en-trial.md#deel-3-demoscript-3-minuten-6-stappen-uit-de-gezamenlijke-offerte).
- [ ] Reflectie van max. 100 woorden en AI-verantwoording invullen

## Bronnen (bekeken op 30/11/2026)

- [Zoho CRM prijzen](https://www.zoho.com/crm/pricing.html)
- [Odoo prijzen](https://www.odoo.com/pricing)
- [HubSpot Sales Hub prijzen (EUR)](https://www.hubspot.com/pricing/sales?currencyCode=EUR)
- [De Gunfactor: tarief, ondersteunde Exact Online-regio's en minimale Zoho-editie](https://degunfactor.com/exact-online-voor-zoho-crm/)
- [Exact Online-koppeling van De Gunfactor in de Zoho Marketplace](https://marketplace.zoho.eu/app/crm/exact-online-integration-for-zoho-crm)
- [HubSpot-licenties per rol](https://knowledge.hubspot.com/account-management/manage-seats)
- [Exact Online Connector voor Odoo (Callista)](https://www.callista.be/en/page/exact)
- [Klantcase Zitwerk met de drie Could-vereisten](https://github.com/KnockaertTibo/Zitwerk-CRM/blob/593410011fc3aaee27908214fec6cf39b304ee51/optie-a/docs/klantcase.md)
