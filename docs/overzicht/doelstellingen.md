# Doelstellingen: Onze Ambities

!!! note "Doelen en stand"
    Deze pagina beschrijft de doelen van het project en per doel wat ervan is gerealiseerd. Wat nog ambitie is, staat uitgewerkt in [Toekomstvisie](../toekomstvisie.md).

## Kernvisie

Wasstraat streeft ernaar om archeologische data-integratie van een moeizame, handmatige bezigheid om te vormen naar een **generieke, configureerbare toolbox** die meerdere Nederlandse gemeenten kan bedienen.

## Strategische Doelen

### 1. Generieke en Configureerbare Aanpak

**Doel:** Het systeem moet werken voor diverse gemeenten, zonder dat de code voor elk geval opnieuw geschreven hoeft te worden.

**Gerealiseerd:**

- **Configuratie-gestuurde mapping**: tabel- en kolomnamen van de bronnen staan in de harmonisatie-Excel, niet in de code
- **Correcties buiten de code**: afwijkende codes, uit te sluiten paden en voorrangsregels staan in `correcties.yml`
- **Gemeenteprofielen**: de logica voor het herkennen van projectcodes en bestandsnamen staat per gemeente in een profiel
- **Synthetische voorbeelddata** waarmee de hele keten zonder Delftse data te doorlopen is, met het Delftse profiel en met het basisprofiel

**Ambitie:** nieuwe objecttypen volledig vanuit de configuratie, profielen als configuratie in plaats van code, en crossviews die verbanden tussen bronnen zichtbaar maken (zie [Toekomstvisie](../toekomstvisie.md)).

Zie [Configuratie](../componenten/configuratie.md) en [Gemeenteprofielen](../componenten/gemeenteprofielen.md).

### 2. Open Source en Openheid

**Doel:** Transparantie, herbruikbaarheid en duurzaamheid op de lange termijn.

**Gerealiseerd:**

- Uitgifte onder de **EUPL-1.2** (open source, commercieel gebruik toegestaan)
- Volledige code en documentatie openbaar op **GitHub**
- Kant-en-klare images per versie, zodat een gemeente installeert zonder te bouwen (zie [Installatie met images](../deployment/installatie-met-images.md))
- Geen vendor lock-in: gebruikers kunnen het systeem aanpassen
- Bijdragen van buiten zijn welkom; de gemeente Den Haag droeg verbeteringen bij aan installatie en configuratie

!!! quote "Publieke Waarde"
    Open source zorgt ervoor dat investeringen in data-harmonisatie iets opleveren voor de gehele publieke sector, niet slechts voor één organisatie.

### 3. Aansluiting op het Gemeentelijk Gegevensmodel (GGM)

**Doel:** Aansluiting bij de standaard data-architectuur van gemeenten.

**Gerealiseerd:** het gegevensmodel van de Wasstraat volgt het domeinmodel Archeologie van het [GGM](https://www.gemeentelijkgegevensmodel.nl): dezelfde kernentiteiten (project, vindplaats, put, vlak, spoor, vulling, vondst, artefact) en hetzelfde depotmodel. De Wasstraat brengt gemeentelijke data daarmee naar een model dat landelijk voor gemeenten is gedefinieerd. Zie [Gegevensmodel](../architectuur/gegevensmodel.md#aansluiting-op-het-ggm) voor de entiteiten naast elkaar.

**Ambitie:** uitwisseling met andere gemeentelijke informatiesystemen (gebouwen, kadaster, vergunningen) via het GGM, en een export volgens de databasedefinities van het GGM.

### 4. Ondersteuning van Meerdere Gemeenten

**Doel:** De Wasstraat inzetbaar maken voor andere Nederlandse gemeenten dan Delft.

**Gerealiseerd:** de Wasstraat is generiek gemaakt in het project *Innovatie Wasstraat Archeologische Data* (2025-2026), met een bijdrage uit het Innovatiefonds Nederlandse Archeologie van Stichting Reuvens. De Delftse aannames zijn uit de code gehaald; een gemeente stelt de Wasstraat in met een gemeenteprofiel, de harmonisatie-Excel en `correcties.yml`, en installeert hem uit gepubliceerde images.

**Ambitie:**

- Toepassing bij meer gemeenten, onder meer bij de overstap naar een nieuw registratiesysteem
- Harmonisatie van werkwijzen tussen gemeenten
- Gedeelde lessen en voorbeelden

### 5. FAIR Data Principes

**Doel:** Archeologische gegevens moeten aan de FAIR-principes voldoen.

| Principe | Gerealiseerd | Ambitie |
|----------|--------------|---------|
| **F (Findable)** | Zoekindex over alle gegevens binnen de installatie | Metadata vindbaar via landelijke zoekdiensten |
| **A (Accessible)** | Webapplicatie en eerste API-endpoints | Publieke interfaces en API's |
| **I (Interoperable)** | Eén doelmodel dat het GGM volgt; ABR-thesaurus voor materialen | RDF, CIDOC CRM en URI's per entiteit |
| **R (Reusable)** | Open licentie, het bronrecord bewaard bij elk resultaat, documentatie | Gepubliceerde datasets met herkomstgegevens |

### 6. Aansluiting Nationale Standaarden

**Doel:** Integratie met landelijke erfgoed-infrastructuur.

| Standaard | Doel | Stand |
|-----------|------|-------|
| **ABR** (Archeologisch Basisregister) | Landelijke definitie van archeologische begrippen | Gerealiseerd: artefacten verwijzen naar ABR-materialen en -submaterialen |
| **GGM** | Gemeentelijk Gegevensmodel | Gerealiseerd: het gegevensmodel volgt het domeinmodel Archeologie |
| **Archis** | Landelijk archeologisch informatiesysteem | Ambitie |
| **CIDOC CRM** | Semantische beschrijving van cultureel erfgoed | Ambitie |
| **DANS e-Depot** | Langetermijnarchivering van onderzoeksdata | Ambitie |

### 7. Technische Innovatie

**Doel:** Demonstratie van geavanceerde data-engineering technieken.

**Technologische Highlights:**

- **Polymorfische data in MongoDB** (`Single_Store`), met een relationeel eindmodel in PostgreSQL
- **Configuratie-gestuurde transformaties**: tabel- en kolomnamen in de harmonisatie-Excel, correcties in `correcties.yml`
- **Incrementeel laden** met stabiele sleutels en een verwerkingsrapport per run
- **Zoeken** in Elasticsearch, ook met onnauwkeurige termen
- **Moderne DevOps**: Docker Compose, gepubliceerde multi-arch images, geautomatiseerde tests

Dit toont aan dat erfgoeddata net zo geavanceerd beheerd kan worden als bedrijfskritieke data.

### 8. Gebruikerservaring

**Doel:** Archeologische data moet gemakkelijk toegankelijk zijn voor diverse gebruikersgroepen.

**Implementatie:**

- **Webinterface** (Flask-AppBuilder): zoeken, bladeren, een kaart van de projecten, statistieken (gerealiseerd)
- **API's**: programmatische toegang voor onderzoekers (eerste endpoints onder `/api/v1/` gerealiseerd)
- **GIS-dashboards en geo-services** (ambitie)
- **Exports naar BI-gereedschap** zoals Power BI of Tableau (ambitie)
- **Rapporten**: automatisch gegenereerde overzichten en analyses (ambitie; per verwerkingsrun is er al een verwerkingsrapport)

## Stand per succescriterium

| Criterium | Stand |
|-----------|-------|
| **Generieke software** die zonder code-aanpassingen bij meerdere gemeenten is in te zetten | Gerealiseerd als software: de Delftse collectie is er volledig mee verwerkt, en de keten is getest met synthetische data met het Delftse profiel en het basisprofiel. Een gemeente met een eigen naamgeving van bestanden heeft daarvoor een eigen profiel nodig |
| **Open source** met bijdragen van organisaties buiten E-Space | Gerealiseerd: bijdragen van de gemeente Den Haag |
| **Aansluiting op het GGM** | Gerealiseerd: het gegevensmodel volgt het domeinmodel Archeologie |
| **FAIR-datasets** beschikbaar via landelijke portalen | Ambitie |
| **Onderzoek** op basis van data uit de Wasstraat | Ambitie |
| **Kosteneffectiviteit** van harmonisatie met de Wasstraat | Niet gemeten |
| **Beheer** na afloop van het innovatieproject | E-Space beheert de repository; afspraken met afnemers over beheer en het terugleveren van verbeteringen zijn een vervolgstap |

## Leeswijzer

- Voor context over waarom dit project nodig is, zie [Inleiding](inleiding.md)
- Voor de technische details hoe we deze problemen adresseren, zie [Probleemstelling](probleemstelling.md)
- Voor implementatie-documentatie, verwijzen we naar de technische handleidingen elders in deze documentatie
