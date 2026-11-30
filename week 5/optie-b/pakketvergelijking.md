# Optie B: bestaand CRM voor Zitwerk (concept)

Status: **eerste versie van Lukas**, gemaakt op 30/11/2026. Alles wat als *aanname* of *te verifiëren* staat, moet het team nog bevestigen. Uren zijn een eigen schatting, geen offerte van een leverancier.

Kaders uit de gezamenlijke offerte (Google Doc): €95/uur excl. btw, 20% buffer, ~20 gebruikers, live binnen 5 maanden, max. €60.000 eenmalig, max. €12.000 terugkerend per jaar, max. €96.000 over 3 jaar.

## 1. Pakketkeuze

Prijzen komen van de officiële prijspagina's (euro, excl. btw, jaarlijkse facturatie, bekeken op 30/11/2026). Voor 20 gebruikers:

| Pakket | Plan | Prijs per gebruiker/maand | Licenties per jaar (20 gebr.) | Eenmalig extra | Past in max. €12.000/jaar? |
|---|---|---|---|---|---|
| **Zoho CRM** | Professional | €23 | **€5.520** | geen | ja |
| Zoho CRM | Enterprise | €40 | €9.600 | geen | ja, maar met koppeling en onderhoud (zie §4) erboven |
| Odoo (Online) | Standard | €24,90 (eerste jaar €19,90) | €5.976 | geen | ja |
| Odoo (Online) | Custom (nodig voor Studio) | €44,90 (eerste jaar €35,90) | €10.776 | geen | te krap met koppeling en onderhoud |
| HubSpot Sales Hub | Professional | €90 | €21.600 | €1.470 verplichte onboarding | **nee** |
| Pipedrive | Growth | €39 | €9.360 | geen | ja, maar offertes vragen de Smart Docs-add-on (vanaf €32,50) |
| Pipedrive | Premium | €59 | €14.160 | geen | **nee** |

### Gekozen: Zoho CRM

Redenen:
- Past ruim binnen het terugkerende budget, ook na koppeling Exact Online en onderhoud.
- Een CRM-pakket zonder ERP-ballast voor een team van 20: minder om op te leiden en te configureren.
- Er bestaan koppelingen met Exact Online in de Zoho Marketplace (o.a. Commercient SYNC), en gegevens kunnen in de EU gehost worden.

### Alternatief 1 dat afviel: HubSpot Sales Hub Professional
Alleen de licenties kosten €21.600 per jaar, bijna het dubbele van het toegelaten maximum van €12.000. Daarbovenop komt €1.470 verplichte onboarding. Een goedkoper plan (Starter) lost dit niet op voor de pijplijn en offertes die Zitwerk nodig heeft *(te verifiëren)*.

### Alternatief 2 dat afviel: Odoo
Het sterkste alternatief, en de eerlijke tweede keuze. Redenen om het toch niet te kiezen:
- Voor extra velden (bv. vervaldatum onderhoudscontract) is Odoo Studio nodig, en die zit alleen in het Custom-plan: €10.776 per jaar. Met een betalende Exact Online-koppeling (Callista: €59 tot €79 per maand) en onderhoud komt dat boven €12.000 per jaar.
- Het is een volledig ERP; Zitwerk vraagt enkel een CRM, dus extra opleiding en configuratie voor modules die niemand vraagt.
- Sterk punt dat we eerlijk benoemen: Odoo is Belgisch, heeft veel Belgische partners en een open-source variant. Dat scoort beter op leveranciersafhankelijkheid dan Zoho.

Pipedrive vermelden we in de vergelijking als derde, maar zonder uitgebreide uitleg: offertes kosten er extra (add-on) en Premium zit boven het budget.

## 2. Scope Optie B (Zoho CRM Professional)

| Onderdeel | Type | Inbegrepen? | Toelichting |
|---|---|---|---|
| Centrale bedrijven, contacten en communicatie zonder duplicaten | Must | Ja | Dubbels samenvoegen vóór import (4 paren). Professional heeft "Find & Merge", "Deduplicate" en een duplicaatcontrole op e-mailadres (Zoho-edities, bijgewerkt 12/05/2026) |
| Pijplijn met fases en directieoverzicht | Must | Ja | Fases aanpassen aan Zitwerk; dashboard voor de directie |
| Offertes uit catalogus met versies en status | Must | Ja, met beperking | Producten, prijslijsten (Price Books) en offertes (Quotes) zitten in Professional. Versies staan niet in de editielijst: werkwijze is een kopie met versienummerveld, geen automatische versiehistoriek |
| Herinneringen offertes en onderhoudscontracten | Must | Ja | Workflowregels op opvolgdatum; extra veld "vervaldatum onderhoudscontract" |
| Rollen en rechten | Must | Ja | Profielen en rollen voor directie, account managers, administratie |
| Import van Excel-data | Must | Ja | 34 bedrijven, 64 contacten, 45 offertes, 12 producten, na opschoning |
| GDPR: toestemming, inzage, verwijdering | Must | Ja | "GDPR Compliance Settings" staan in alle edities; toestemmingsveld met "nee" als standaard tot bevestigd; inzage- en verwijderprocedure |
| Koppeling Outlook en Exact Online | Should | Ja | Outlook-integratie van Zoho; Exact Online via marketplace-connector (kost jaarlijks extra) |
| Smartphone | Should | Ja | Zoho CRM-app |
| Dashboards en forecast | Should | Ja | Eigen dashboards onbeperkt; forecasting tot 10 forecasts in Professional |
| Webformulier naar lead | Should | Ja | Zoho-webformulier |

Niet inbegrepen: maatwerkprogrammatie, facturatie en boekhouding in het CRM, het opschonen van data die Zitwerk zelf moet bevestigen (zie importtabel in de gezamenlijke offerte).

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
| Buffer 20% | 51 |
| **Totaal** | **307** |

Eenmalige kost: 307 uur × €95 = **€29.184** (cijfers afgerond; 256 × 1,2 = 307,2 uur).

## 4. Prijs en kost over 3 jaar (excl. btw)

| Kost | Bedrag |
|---|---|
| Eenmalig (implementatie) | €29.184 |
| Licenties per jaar (20 × €23 × 12) | €5.520 |
| Hosting per jaar | €0 (SaaS) |
| AI-tools per jaar | €0 (niet nodig) |
| Koppeling Exact Online per jaar | €1.200 (**aanname**, abonnement connector niet gecontroleerd) |
| Onderhoud per jaar (20 uur × €95) | €1.900 |
| **Terugkerend per jaar** | **€8.620** |
| **Totaal 3 jaar** (29.184 + 3 × 8.620) | **€55.044** |

Binnen het budget: eenmalig €29.184 (max. €60.000), terugkerend €8.620 (max. €12.000), totaal €55.044 (max. €96.000).

Gevoeligheid: als Professional niet volstaat en Enterprise (€40) nodig is, stijgt het terugkerende bedrag naar ongeveer €12.700 per jaar. Dat is **boven** het maximum van €12.000. Dit moeten we in de trial uitklaren voor we Professional beloven.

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
- Zitwerk levert tijdig de bevestigingen voor de data

Uitsluitingen:
- Maatwerkprogrammatie buiten de standaardconfiguratie
- Facturatie en boekhouding in het CRM
- Opschoning van data die enkel Zitwerk kan beslissen

## 8. Nog te doen vóór de pitch

- [x] Editielijst van Zoho gelezen (zoho.com/crm/complete-feature-list.html, bijgewerkt 12/05/2026): offertes, prijslijsten, duplicaten, GDPR-instellingen, forecast, rollen (25) en profielen (15), workflows op datumveld, Outlook-integratie en webformulieren zitten in Professional. Afleiding: de pagina toont vinkjes als icoon, dus "beschikbaar" is afgeleid uit lege cellen naast "-" bij Free en Standard
- [x] Prijzen bevestigd: Professional €23 per gebruiker per maand bij jaarlijkse facturatie, €35 bij maandelijkse
- [ ] **Risico:** Professional laat maximaal 10 marketplace-extensies toe en "sommige extensies zijn niet beschikbaar in Standard en Professional". Nagaan of de Exact Online-connector in Professional werkt, en wat hij kost (nu een aanname van €1.200 per jaar). Zo niet, dan is Enterprise nodig en breekt het terugkerende maximum
- [ ] Goedkeuring van een rol zonder Approval Process: dat zit alleen in Enterprise; bevestigen dat Zitwerk dat niet nodig heeft
- [ ] Zoho-trial openen (jouw beslissing, vraagt een account) om de demo te bouwen en de versie-werkwijze van offertes te testen
- [ ] Uren bespreken met het team en gelijk trekken met Optie A
- [ ] Demo opnemen (±3 min): CSV-import, duplicaat oplossen, nieuwe lead, offerte uit catalogus, pijplijn, herinnering
- [ ] Reflectie van max. 100 woorden en AI-verantwoording invullen

## Bronnen (bekeken op 30/11/2026)

- [Zoho CRM prijzen](https://www.zoho.com/crm/pricing.html)
- [Odoo prijzen](https://www.odoo.com/pricing)
- [HubSpot Sales Hub prijzen (EUR)](https://www.hubspot.com/pricing/sales?currencyCode=EUR)
- [Pipedrive prijzen](https://www.pipedrive.com/en/pricing)
- [Exact Online-koppeling voor Zoho CRM (marketplace)](https://marketplace.zoho.com/crm/exact-online-integration-for-zoho-crm)
- [Exact Online Connector voor Odoo (Callista)](https://www.callista.be/en/page/exact)
