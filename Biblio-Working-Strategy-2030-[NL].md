
# Biblio 2030

_Gebaseerd op het [Universiteitsbibliotheek Gent Transitieplan](https://lib.ugent.be/nl/info/ub2030/) (gecondenseerde versie)._
_Deels gerealiseerd, deels in ontwikkeling._

_We zetten geen stappen in het product zonder researchers,_
_proxies en bibliotheekmedewerkers de juiste tools te geven._

Om open kenniscreatie te bevorderen,
binnen en buiten de universitaire gemeenschap, 
bouwt de Universiteitsbibliotheek Gent
een **onafhankelijke kennisinfrastructuur van UGent,** die:

- publicaties automatisch binnenhaalt waar mogelijk;
- onderzoekers minimale administratieve input laat leveren;
- auteurs ondersteunt om eigenaar* te blijven van hun metadata;
- curatoren/reviewers records helpt cureren tot kwalitatieve output;
- metadata zo open als mogelijk en zo gesloten als nodig deelt;
- metadata duurzaam en veilig bewaart;
- om een **kwalitatieve, primaire bron** te blijven.


_* Publieke informatie: over de velden waar zij zeggenschap over hebben – mogen ze zelf bepalen welke inhoud, hoe die inhoud er uit ziet, en hoe die gedeeld word._

## 0. Biblio als onafhankelijke infrastructuur

> “bewust geopteerd … onafhankelijk te zijn van externe, commerciële systemen”
> “waarborgen van digitale en academische soevereiniteit”
> “beschermd tegen externe invloeden”

### Onafhankelijkheid


Biblio beheert zelf
- identifiers
- metadata
- opslag

Geen afhankelijkheid van één externe partij.

## Interoperabiliteit 
- Open standaarden
- Geen lock-in
- Metadata blijft leesbaar op langere termijn
  _te nuanceren; vb. archivering VS leesbaarheid data_

## Praktische realiteit

Ingestie is afhankelijk van externe bronnen.
- Onafhankelijk op de laag van opslag, identifiers en curatie.
- Pragmatisch afhankelijk, van kwaliteit en prijs, op de laag van data-ingestion van:
  - open bronnen zoals OpenAlex/Crossref/DataCite/OpenAire
    <!-- Barcelona Declaration on Open Research Information: ondertekenen? Afweging met commerciële databanken. -->
  - commerciële bronnen zoals WoS
    <!-- Nog verder gaan: als universiteit onafhankelijk worden van WoS, en niet meer valideren tegen één "preferred" bron. -->

👉 Strategische infrastructuur voor onafhankelijkheid.

_*Wanneer de kwaliteit van externe bronnen daalt of commerciële partijen zoals Clarivate of Elsevier hun API-voorwaarden aanpassen, komt onze curatie-flow onder druk te staan._


## 1. Biblio als knooppunt

> “integreren … met relevante institutionele en externe systemen … registratieproces te verlichten”

Biblio moet niet de plek zijn waar het werk begint,
het is de plek waar data samenkomt.
<!-- Levende publicaties: records niet locken en niet "hard" classificeren, om psychologische drempels te verlagen. -->

### Productrichting:
- **Pull van**: uitgevers, ORCID, interne systemen zoals GISMO.
- **Beschikbaar stellen van data**: rapportages, profielen, externe platformen (FWO, BOF, EU-grants).

### Gevolgen voor het proces:

- **Niet alle output zal eerst nog door onderzoekers bevestigd moeten worden**, wanneer wij beslissen dat bepaalde bronnen de juiste vertrouwensscore bereiken (vb. Plato krijgt een hoge score).
  <!-- Nuance: zo halen we verantwoordelijkheid weg bij de onderzoeker. Vb. VABB-records die wij invoeren, laat de onderzoeker soms weghalen omdat ze niet in de juiste categorie zitten. Af te wegen: hoe vaak gebeurt dit versus wat brengt het op? -->

- **Niet alle verrijkingen moeten op hetzelfde moment gebeuren**, vb.
  <!-- Policy-vereisten komen aan bod tijdens de deposit, bijkomstige zaken op een ander moment. -->
  - De onderzoeker voegt iets toe tijdens de deposit, systeem vult automatisch aan en stelt dingen voor ter bevestiging
  - Curator / reviewer voegt iets toe of bevestigt voorstellen tijdens het curatieproces
  - Systeem voegt toe tijdens beschikbaar maken voor externe partijen
  - Tijdens rapportering / bibliometrie worden nog datapunten toegevoegd door systeem en administratie voor relevante instanties.
    <!-- Snapshots transparant maken op het moment van rapportering. -->

## 2. Inhoudelijke redactionele curatie van automatisch gegenereerde en geïmporteerde data

> “Het registratieproces … verschuift naar redactiewerk op meer automatisch gegenereerde data.”
> “maatschappelijke en technologische evoluties vertalen naar nieuwe diensten”

### Gevolgen voor het proces:
- Metadata zal steeds vaker via **machines worden geïmporteerd en gegenereerd**.*
  <!-- Records blijven informatie krijgen van geconnecteerde bronnen. Wanneer stoppen we met updaten? -->
- Mensen blijven een essentieel onderdeel van het proces “**Human in the loop**”.
- Mensen verschuiven naar **inhoudelijke, kwalitatieve redactie**: curatie, revisie, correctie en verrijking.**
- **Auteurs blijven eigenaar van de metadata** waar zij zeggenschap over hebben: hoe die inhoud er uit ziet, en hoe die gedeeld wordt.
- Handmatige invoer wordt minder gebruikt, maar **formulieren blijven een permanent onderdeel van de infrastructuur**.

### Gevolgen voor het product:
- Ingest-pipelines (DOI, ORCID, API's).
- Bronvergelijking
- Vertrouwensscores
- Curatie-interfaces voor curatoren.
- Dashboards voor researchers en proxies
- Deduplicatie
- Optimaliseer de UX van formulieren voor categorieën die auto-import nooit zal vangen.
- ...


👉 Biblio wordt hoofdzakelijk een inhoudelijk redactioneel systeem.



* _Voor ~70% van de outputtypes (tijdschriftartikelen met DOI's, preprints, datasets met DataCite DOI's) – en dus ~90% van het volume. Voor de "long tail" (boekhoofdstukken van kleine uitgevers, conferentieverslagen zonder DOI, artistieke output, software, beleidsrapporten, thesissen, interne rapporten, performances) zal auto-import de komende 5+ jaar slechts 0–30% dekking bieden. Dit zijn exact de outputs die de UGent belangrijk vindt voor evaluatie en Open Science-rapportage._

** _Belangrijk: we zijn een betrouwbare bron. Er blijft steeds een “human in the loop” die een check doet. Er wordt nooit gegenereerde data zomaar naar buiten gestuurd, maar wel voorgesteld aan een mens die kan bevestigen, aanpassen of verwerpen. We gebruiken deze technologie niet zonder onze curatoren en reviewers de juiste tools te geven._

## 3. Accepteer imperfecte data → kwaliteit wordt bereikt in cycli

> “controleren en verbeteren … in dialoog met de onderzoeker”
> “open en transparante toegang tot kenniscreatie voor iedereen”

### Gevolgen voor het proces:

- **Onderzoekers leveren de essentiële informatie aan** die machines en curatoren nodig hebben om kwaliteit te bereiken*.
- Invoer mag "slordig" zijn voor niet-essentiële informatie.
- Kwaliteit wordt bereikt via curatiecycli**.

### Gevolgen voor het product:

- In de basis een "non-blocking" indienproces.
- Versiebeheer van metadata op veldniveau.
- Heldere statussen
  <!-- Vb. concept / opgenomen / ter beoordeling / gevalideerd / ... -->
  <!-- Statussen in taal die duidelijk maakt dat hier mensen naar kijken. -->

👉 We hebben behoefte aan statussen en transparantie in aanpassingen.

*_Als de Researcher UI te minimalistisch wordt, zal de data zo mager zijn dat het curatie- en reviewproces explodeert. Het risico bestaat dat we het probleem verschuiven naar de curator en reviewer in plaats van het op te lossen._

**_De onderzoekers zien enkel de voor hen relevante velden – die iemand anders niet kan invullen. Ze vullen geen velden in die geïmporteerd kunnen worden uit andere betrouwbare bronnen of velden waar de curatoren en reviewers verantwoordelijk voor zijn. Curatoren en reviewers kunnen wel vragen stellen aan onderzoekers en proxies indien nodig. Elke rol en bron in Biblio krijgt ook een gewicht, dat ervoor zorgt dat het duidelijk is wie uiteindelijk zeggenschap heeft. Transparantie in wat, door wie, wanneer werd aangepast is belangrijk. Eigenaarschap en autonomie moeten glashelder zijn om dit te laten werken._
_Onze datakwaliteit moet gegarandeerd zijn voor rapportages aan externe partners zoals de overheid._

## 4. Begeleiding naar Open Access en hergebruik

> “rol verschuift … naar begeleiding …
> "gebruik van kennis- en informatiebronnen”
> “zo open als mogelijk, zo gesloten als nodig”

### Implicatie voor het proces
- **Onderzoekers** worden zo snel mogelijk begeleid naar **deposit, met zo open en herbruikbaar mogelijke publicatie**.
  <!-- Onderzoekers wachten te lang met deposit, omdat ze anders geen A1 krijgen. -->
- Bibliotheekmedewerkers (& interface)
  - worden kennisexperts die bewustzijn verspreiden over **Open Access** (visibiliteit) en **hergebruik** (licenties).
    <!-- Training nodig voor begeleiding rond Open Access en licenties. -->
  - cureren in kader van kwaliteit (bibliotheek) en gefinancierd onderzoek (bibliometrie, rapportering)
  - Ontzorging


### Implicatie voor het product:

Twee volledig verschillende UX-lagen:

- **Submit-en-review-UX (Researcher)** → eenvoudig, focus op de essentie, vergevingsgezind.
- **Curatie-UX (Librarian)** → krachtig, batch-georiënteerd, hoge informatiedichtheid.

👉 Als beide dezelfde interface gebruiken, hebben we gefaald.

## 5. Biblio als een transparante, trusted repository

> “Schakel zijn in een open kennisecosysteem”
> “…controleren en verbeteren, in dialoog met de onderzoeker,
> van de metadatakwaliteit van gepubliceerde onderzoeksoutput
> aangeboden voor de academische bibliografie (Biblio)…”

Knowledge graph
- De waarde in Biblio ligt in de informatie die het verbindt. Geen enkele externe bron houdt dit betrouwbaar bij.
- Focus op: kwaliteit, vindbaarheid, koppeling, hergebruik.

Wat alleen Biblio kan bieden en genadeloos op inzet:
- **UGent-specifieke affiliatiegeschiedenis**: welke vakgroep, welke faculteit, op het moment van het werk. 
- **Projectkoppelingen**: outputs verbinden aan gefinancierd onderzoek (FWO, BOF, EU-grants).
- **Verbindingen tussen types**: de dataset achter het artikel, de software achter de dataset, de thesis achter het conferentiepaper.
- **Institutionele stempel**: een record dat de redactie is gepasseerd heeft meer gewicht.



### Gevolgen voor het product:

- Persistent identifiers
- Sterke, "first-class" koppelingen
- MCP's / API's > UI*

👉 Dit is ons "waarom". We bouwen de referentie van de UGent-onderzoeksoutput.

*_API's en machine-interfaces zijn belangrijker voor 'exposure' dan de UI. Citation managers, overheidsrapportagetools en onderzoeksevaluatoren consumeren de waarde van Biblio programmatisch. De publieke UI is het menselijk leesbare bewijs dat de data goed is._
**_“Bestaat het wel?” Wordt een grotere uitdaging._

# Trade-offs



## 1. Wie is de eigenaar van "correctheid"?

Het spanningsveld: hoge kwaliteit metadata vs. lage belasting vs. gedeelde verantwoordelijkheid. 

Besluit: We dwingen het niet vooraf af (traag, accuraat), maar accepteren correctie achteraf (snel, rommelig).


## 2. Evolutie, geen revolutie

We moeten 200 jaar backwards compatibel blijven,
en toekomstgericht blijven denken – zodat we tegelijkertijd
een betrouwbare bron blijven maar onszelf niet irrelevant maken.

We gaan steeds volgende doelen moeten afwegen:
- open access (missie), financiering (strategie)
- kwaliteit (bibliotheek), kwantiteit (drempel)

…bijgevolg ook knopen moeten doorhakken: 

- Types (verouderde, complexe lijst)
- Velden (wie is waarvoor verantwoordelijk,
welke velden zijn verouderd, welke meerwaarde per veld,
welke meerwaarde bij “verbeteren”?)
- Statussen voor intern / extern huishouden (nu op basis van classificatie)
- Welke bronnen vertrouwen we, op welke bronnen stemmen we
(vb. “betrouwbare” WoS, maar slecht voor de community VS open bronnen zoals OpenAire, OpenAlex, die betrouwbaarder kunnen worden met meer steun?)

## 3. Prioriteren

We gaan duidelijker onze features en doelen moeten prioriteren,
om aan het veranderende landschap tegemoet te komen.

Dit moet vertaald worden naar functies waar de gebruiker direct wat aan heeft.

- **Meer data, meer verkeer.** Onze infrastructuur moet dit aankunnen.
- **Verschuiving van verwachtingen van onze onderzoekers en ons publiek**
  - Onderzoekers verwachten anders aan te kunnen leveren, meer automatisatie
  - Ons publiek verwacht informatie anders te kunnen consumeren, via Ai, minder via zoekmachines.

vb. Een feature zoals een markeerstift wordt minder relevant, automatisch gemarkeerde geïmporteerde data wel. Alleen zo kunnen we een verschil maken voor onze onderzoekers en onze collega’s.

<!-- TBD: hoe impact kwalificeren – open / reproduceerbaarheid / citaties / mentions / valorisatie. -->

<!-- Mogelijke trade-offs uit een oudere draft:
4. Van ondersteuning naar automatisering. We moeten zorgen dat mensen aan boord komen en blijven. Daarom zetten we nu in op "support" in plaats van automatisering. Maar het doel is automatisering. De verschuiving: ondersteuning → automatisering (ondersteuning uiteindelijk alleen voor randgevallen).
5. Infrastructuur IS het product. Infrastructuur is geen backend, het is het product: ingestkwaliteit, ontdubbeling, koppeling, snelheid (latency). Dit moet vertaald worden naar functies waar de gebruiker direct wat aan heeft.
-->
