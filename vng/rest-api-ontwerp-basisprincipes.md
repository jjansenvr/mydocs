# REST API ontwerp: basisprincipes

Instructie voor het opzetten van een goede REST API: eerst hoe je het domein in objecten modelleert, daarna welke technische regels de [API Design Rules (ADR)](https://developer.overheid.nl/kennisbank/api-ontwikkeling/standaarden/api-design-rules/cheat-sheet) daaraan toevoegen.

## Doel en leeswijzer

Elke regel in dit document is gemarkeerd, zodat direct zichtbaar is wat uit de standaard komt en wat een aanvulling is. De ADR zegt niets over hoe je objecten en sub-objecten afbakent. Het modelleergedeelte (hoofdstuk 1 t/m 4) is dus volledig een aanvulling op de ADR.

Gangbare REST-termen blijven in het Engels (resource, child, parent, collection, nested, embedded, value object), omdat de Nederlandse vertaling vaak een andere lading heeft. De namen in de API zelf, zoals URL's en properties, blijven Nederlands volgens de ADR.

| Label | Betekenis |
| --- | --- |
| **[ADR]** | Regel uit de ADR Cheat Sheet, hier samengevat |
| **[AANVULLING]** | Ontwerpregel die de ADR aanvult, maar er niet in staat |
| **[AANVULLING, ADR-PROOF]** | Aanvullende regel die bewust is afgestemd op de ADR, bijvoorbeeld door Nederlandse namen en meervoud |
| **[KEUZE]** | Punt waarover de ADR zwijgt en dat je per API expliciet moet vastleggen |

## 1. Wat is een object (resource)? [AANVULLING]

Een object, in REST-termen een resource, is een begrip uit het domein dat je als zelfstandige eenheid benoemt en benadert, zoals een klant, bestelling of factuur.

Een resource omvat het object met al zijn embedded sub-objecten en nested sub-collections. Samen vormen ze één eenheid die je in één aanroep aanmaakt, wijzigt of verwijdert en die altijd consistent moet zijn (zie hoofdstuk 4). Naar andere resources verwijs je met een id of link.

- **Eigen identiteit.** Je wijst het aan met een stabiele identifier en een URL: `/klanten/123`.
- **Eigen levenscyclus.** Het wordt aangemaakt, gewijzigd en eventueel verwijderd.
- **Zelfstandig naamwoord.** De URL benoemt het ding, de HTTP method bepaalt de actie. Dus `POST /bestellingen` en niet `/maak-bestelling-aan`. *[AANVULLING, ADR-PROOF]*
- **Niet hetzelfde als een databasetabel.** Het object is wat de consument van de API nodig heeft, niet je interne opslagmodel.

Het onderscheid tussen entity en value object bepaalt later of iets een eigen URL krijgt.

| | Entity | Value object |
| --- | --- | --- |
| Identiteit | Eigen id | Bepaald door de waarden zelf |
| Voorbeeld | Klant, Bestelling | Adres, Bedrag (waarde + valuta), Periode |
| Benaderbaar via eigen URL | Ja | Meestal nee |

## 2. Sub-objecten: wanneer en met welk doel [AANVULLING]

Een sub-object is een object binnen een ander object (*embedded*), zonder eigen URL. Je maakt er een als dat een van deze drie doelen dient.

### Structuur aanbrengen

Velden die inhoudelijk bij elkaar horen groepeer je, zodat de payload leesbaar en uitbreidbaar blijft. Toets: horen de velden samen en hebben ze zonder elkaar weinig betekenis? Dan is een sub-object logisch.

```json
{
  "id": "123",
  "naam": "Jansen BV",
  "bezoekadres": {
    "straat": "Dorpsstraat",
    "huisnummer": "1",
    "postcode": "1234AB",
    "plaats": "Utrecht"
  }
}
```

Query keys schrijf je in `lowerCamelCase`. *[ADR]*

### Herhaling faciliteren

Komt dezelfde structuur op meerdere plekken voor (adres, bedrag, periode), definieer hem dan één keer en hergebruik hem, in OpenAPI via `$ref`. Dat geeft consistente namen, validatie en documentatie, en consumenten schrijven één keer code voor `Bedrag`.

### Autorisatieverschillen faciliteren

Als andere rollen delen van een object mogen zien of wijzigen (contactgegevens versus financiële gegevens), groepeer je die in een eigen sub-object. Dat maakt het eenvoudiger om per rol of scope te bepalen welk deel van een object zichtbaar of wijzigbaar is.

Autorisatie binnen één object is wel lastig te borgen en te cachen. Zijn de rechtenverschillen structureel of groot, maak er dan een aparte sub-resource van met een eigen endpoint, zodat je op URL- of scope-niveau kunt autoriseren welke functie of welk deel een rol mag gebruiken. Welke instanties (welke klant, welke bestelling) een aanroeper mag benaderen regelt dat niet: dat is een aparte check per object (zie BOLA hieronder).

**[ADR]** Een sub-resource die één keer per parent bestaat is een singular resource en heet in het enkelvoud (/core/naming-collections), zoals `/klanten/123/financieel`. Een sub-collection met meerdere items heet in het meervoud, zoals `/klanten/123/bestellingen`.

### Object-level authorization (BOLA) [AANVULLING]

Een sub-object of sub-resource voor andere rechten regelt wat een rol mag zien, maar beschermt niet tegen Broken Object Level Authorization (BOLA). Daarbij past een aanroeper een identifier in de URL aan en komt zo bij een object waar hij niet bij mag. In de OWASP API Security Top 10 (2023) staat BOLA op nummer 1.

De ADR bevat hiervoor geen regel. Autorisatie valt buiten de ADR en is uitgewerkt in het NL GOV OAuth-profiel, en het beveiligingshoofdstuk van de ADR gaat over transport (TLS, security headers, CORS). Identifiers staan bovendien in URI's, logs en links en zijn dus niet geheim. Daarom gelden deze eigen regels:

- Controleer bij elk verzoek server-side of de aanroeper dit specifieke object mag benaderen. Dat geldt ook voor sub-resources, en bij een collection filter je op wat de aanroeper mag zien.
- Een geldig token of een rol is niet genoeg. De rol zegt wat je mag doen, niet bij welke objecten.
- Leg de check op één centrale plek, zodat hij niet per endpoint vergeten kan worden.
- Gebruik de resource als autorisatiegrens. Embedded sub-objecten volgen de autorisatie van hun resource, en heeft een deel andere rechten, dan wordt het een sub-resource.

Autorisatie werkt op drie niveaus, en een sub-resource of rol lost alleen de eerste twee op:

- **Function level (BFLA):** mag deze rol deze operatie of dit endpoint gebruiken? Dit regel je met rollen of scopes, ook op URL-niveau.
- **Property level (BOPLA):** mag deze rol deze velden zien of wijzigen? Dit regel je met een sub-object of sub-resource, of met maskeren.
- **Object level (BOLA):** mag deze aanroeper dit specifieke object, deze instantie? Dit kan alleen per verzoek, op basis van de identiteit in het token en de eigenschappen van het object.

## 3. Wanneer komt een sub-object in een eigen collection? [AANVULLING]

Een sub-object blijft embedded zolang het een eigenschap van de parent is. Het wordt een eigen collection (sub-resource of top-level resource) zodra een of meer van deze criteria gelden.

| Criterium | Toelichting |
| --- | --- |
| Eigen identiteit | Je moet ernaar kunnen verwijzen of linken, bijvoorbeeld `/bestellingen/9/bestelregels/2` |
| Eigen levenscyclus | Het wordt los aangemaakt, gewijzigd of verwijderd, zonder dat je de parent meestuurt |
| Onbegrensd of groot aantal | Het aantal kan groeien, dus je hebt pagination, filtering en sorting nodig |
| Los opvraagbaar of doorzoekbaar | Consumenten willen ze ook los van de parent vinden, bijvoorbeeld `GET /bestellingen?klantId=123` |
| Eigen autorisatie | Andere rechten dan de parent (zie hoofdstuk 2) |
| Gedeeld door meerdere parents | Een many-to-many relatie hoort niet in één parent |
| Andere wijzigingsfrequentie | Dat speelt een rol bij caching en concurrency (ETags, versies) |

Embedded laten doe je bij een one-to-one relatie, een kleine vaste set, een value object zonder identiteit of data die je altijd samen met de parent nodig hebt.

### Nested URL of top-level collection?

- **Nested URL**, bijvoorbeeld `/klanten/123/bestellingen`, gebruik je als het child niet kan bestaan zonder de parent en de parent de natuurlijke context is. De ADR adviseert (SHOULD) een nested URI voor een child dat alleen bestaat in de context van zijn parent (/core/nested-child). Een losse singular resource, zoals /comments/123, mag op een hoger niveau blijven staan om diepe nesting te voorkomen. *[ADR]*
- **Top-level collection**, bijvoorbeeld `/bestellingen?klantId=123`, gebruik je als het child zelfstandig betekenis heeft of meerdere parents kan hebben. *[AANVULLING]*
- **Maximaal twee niveaus nesting.** Dieper wordt onhandig, dan verwijs je met een link of id. *[AANVULLING]* De ADR stelt hier geen grens aan.
- **Filters bevatten geen gevoelige gegevens.** Een filter als `?klantId=123` mag, maar een BSN, naam of e-mailadres hoort niet in de URI, omdat dat in logs terechtkomt. *[ADR]*
- **Een filter beperkt alleen, het geeft nooit toegang.** De identiteit van de aanroeper komt uit het token, niet uit een query-parameter of pad. Een waarde als `klantId=123` of `/klanten/123/bestellingen` wordt server-side getoetst aan wat de aanroeper mag zien en versmalt alleen die set. Een waarde buiten die set geeft een lege lijst, of 403 of 404, maar nooit data. *[AANVULLING]*

### Beslisvolgorde in het kort [AANVULLING]

1. Heeft het een eigen identiteit en moet ik ernaar kunnen verwijzen? Zo nee: **embedded sub-object**, met structuur, herhaling of autorisatie als motivatie.
1. Zo ja: kan het niet zonder parent bestaan? Dan een **nested sub-resource**.
1. Kan het zelfstandig bestaan of heeft het meerdere parents? Dan een **top-level collection**, met een verwijzing (id of link) vanuit de parent.

De eerste vraag bepaalt of er een eigen URL komt, de tweede kiest tussen een nested sub-resource en een top-level collection. *[AANVULLING]*

```mermaid
flowchart TD
    q1{"Eigen identiteit nodig?<br/>Ernaar verwijzen of linken"}
    emb["Embedded sub-object<br/>Geen eigen URL"]
    doel["Doel van het sub-object:<br/>structuur, herhaling, autorisatie"]
    q2{"Bestaat het zonder parent?<br/>Eigen levenscyclus"}
    sub["Nested sub-resource<br/>Nested URL"]
    top["Top-level collection<br/>Verwijzen met id"]

    q1 -- Nee --> emb
    emb --> doel
    q1 -- Ja --> q2
    q2 -- Nee --> sub
    q2 -- Ja --> top
```

## 4. Data-integriteit bij het aanmaken van resources [AANVULLING]

Een goed objectontwerp lost een deel van het integriteitsprobleem op: een object met sub-objecten post je in één keer, zodat het aanmaken slaagt of mislukt als geheel. Het lost het probleem alleen deels op. Bij legacy REST API's met een te hoge granulariteit bestaat een samenhangend geheel uit veel losse resources. Een aanmaakproces kan dan halverwege falen en laat onvolledige of inconsistente data achter. Hiervoor zijn vijf aanpakken.

| Aanpak | Hoe werkt het | Voorwaarde | Beperking |
| --- | --- | --- | --- |
| Databasetransactie | Het hele object, inclusief sub-objecten, wordt in één aanroep gepost en in één databasetransactie opgeslagen: alles of niets | De objectstructuur laat het toe, zodat alle data binnen één transactiegrens valt | Werkt niet als het geheel uit meerdere resources of systemen bestaat |
| SAGA-pattern | De transactie wordt van buitenaf beheerd: een reeks aanroepen, waarbij een fout de eerdere stappen laat terugdraaien met compensating actions | Elke actie op de API kan worden teruggedraaid | Tussenstanden zijn al zichtbaar voor anderen, en de compensating action kan zelf mislukken |
| Winkelwagenmethode | Eerst wordt een functionele transactie opgezet (de winkelwagen), daar worden onderdelen aan toegevoegd, en met een functionele actie wordt gecommit | Het domein kent een tussenstaat, en verlaten winkelwagens worden opgeruimd | Extra resource met een eigen levenscyclus |
| Events als basis van de opslag | De interne opslag is gebaseerd op events en de state wordt daaruit afgeleid. Terugdraaien is makkelijker, want je voegt een compensating event toe | De interne werking van de opslag wordt hierop ingericht | Grote ingreep in de interne architectuur |
| Status field | Een status field maakt een post of wijziging definitief, bijvoorbeeld van `concept` naar `definitief` | Consumenten gebruiken alleen definitieve data | Loopt het patroon vast, dan is een correctie lastig uit te voeren |

### Wat is hier een resource? [AANVULLING]

Bij de databasetransactie valt de transactiegrens samen met de resource. Een resource is dan het object met al zijn embedded sub-objecten en nested sub-collections: alles wat je in één aanroep aanmaakt, wijzigt of verwijdert en wat samen altijd consistent moet zijn. In domain-driven design heet zo'n geheel een aggregate.

Houd die grens zo klein mogelijk. Laat resources niet in elkaar verweven raken door steeds meer collections te nesten of te embedden, want dan groeit de transactiegrens mee en eindig je met één grote API waarin alles van alles afhangt. Verwijs naar andere resources met een id of link, zoals een bestelregel naar een product met `productId`. Zo'n verwijzing valt buiten de transactie. Moet die toch consistent blijven, dan heb je een van de andere aanpakken nodig.

In de winkelwagenmethode modelleer je het committen als zelfstandig naamwoord, zodat je binnen de ADR blijft. Dus `POST /winkelwagens/7/bevestigingen` in plaats van `/winkelwagens/7/bevestig`. *[AANVULLING, ADR-PROOF]*

Verloopt de verwerking asynchroon, bijvoorbeeld bij een SAGA of bij events, dan past de status code `202 Accepted`. *[ADR]*

### Voorstel voor de volgorde van keuze [AANVULLING]

1. Ontwerp het object zo dat één aanroep één databasetransactie is. Dat is de eenvoudigste oplossing.
1. Kan dat niet, bijvoorbeeld door de granulariteit van een legacy API, en kent het domein een tussenstaat? Gebruik dan de winkelwagenmethode of een status field.
1. Gaat de transactie over meerdere API's of systemen? Gebruik dan een SAGA, maar alleen als elke actie kan worden teruggedraaid.
1. Bouw je de opslag nieuw en wil je historie en makkelijk herstel? Baseer hem dan op events.

## 5. Technische regels uit de ADR [ADR]

Deze regels komen uit de [ADR Cheat Sheet](https://developer.overheid.nl/kennisbank/api-ontwikkeling/standaarden/api-design-rules/cheat-sheet), een extract van de [volledige API Design Rules](https://logius-standaarden.github.io/API-Design-Rules/#normative-design-rules). De regels zijn gecontroleerd tegen de [NLGov REST API Design Rules 2.2.0](https://gitdocumentatie.logius.nl/publicatie/api/adr/2.2.0/) van juni 2026.

| Onderwerp | Regel | Label |
| --- | --- | --- |
| OpenAPI | Bied een OpenAPI Specification als JSON aan op de standaardlocatie `openapi.json` achter de baseUrl. Het document moet zonder authenticatie en met een ruime CORS-policy (`Access-Control-Allow-Origin: *`) op te halen zijn. | [ADR] |
| Taal | Interface en documentatie horen in het Nederlands (SHOULD), tenzij er een officieel Engels glossarium of bestaande Engelse documentatie is. | [ADR] |
| Contact | Voor publiek beschikbare API's hoort het OpenAPI-document een `contact`-object met `name` (team), `url` (bijvoorbeeld een issuetracker) en `email` (bijvoorbeeld een teamadres) te bevatten, en geen algemeen organisatieadres. De ADR-linter eist alle drie de velden. | [ADR] |
| Versioning | Gebruik semantic versioning (`major.minor.patch`), geef de volledige versie mee in een `API-Version` header en neem de major version op in het pad, bijvoorbeeld `/v1`. Zet dat ook in `servers` van de OpenAPI-specificatie. | [ADR] |
| Response bodies | Gebruik `application/json`, `lowerCamelCase` voor properties (gangbaar, geen kernregel in ADR 2.2.0) en Problem Details met status, title en detail voor error responses. | [ADR] |
| URI's | Collections staan in het Nederlandse meervoud, koppelwoorden in `kebab-case` (`open-source-projecten`). Een URI eindigt niet op een slash (een request met slash geeft een 404). Query keys zijn lowerCamelCase. Een URI bevat geen gevoelige informatie. | [ADR] |

### HTTP methods [ADR]

| Method | Gebruik | Voorbeeld |
| --- | --- | --- |
| GET | Collection of resource ophalen | `GET /rijksmonumenten`, `GET /rijksmonumenten/12` |
| POST | Nieuwe resource maken | `POST /rijksmonumenten` |
| PUT | Resource in zijn geheel vervangen | `PUT /rijksmonumenten/12` |
| PATCH | Resource gedeeltelijk wijzigen | `PATCH /rijksmonumenten/12` |
| DELETE | Resource verwijderen | `DELETE /rijksmonumenten/12` |

### Status codes [ADR]

| Code | Betekenis | Wanneer |
| --- | --- | --- |
| 200 | Ok | GET, PUT, PATCH of DELETE is geslaagd |
| 201 | Created | POST, als de nieuwe resource direct wordt teruggegeven |
| 202 | Accepted | De request start een asynchrone verwerking |
| 400 | Bad request | De request is ongeldig, meestal een foute body bij POST, PUT of PATCH |
| 404 | Not found | De URI of de resource bestaat niet |

### Autorisatiefouten [AANVULLING]

De ADR vraagt in /core/http-response-code om semantisch passende statuscodes en geen technische details in de response. De cheat sheet noemt 401 en 403 niet, dus dit is een aanvulling op de tabel hierboven:

- `401`: het token ontbreekt of is ongeldig.
- `403`: de aanroeper mag deze functie nooit gebruiken, ongeacht het object.
- `404`: het object bestaat niet, of de aanroeper mag het niet zien. Beide gevallen geven exact dezelfde response, inclusief title en detail in de Problem Details. Zo kan een aanvaller via de foutmelding niet vaststellen welke identifiers bestaan.

### Hulpmiddelen

Controleer je ontwerp met de [API Design Rules Checker](https://developer.overheid.nl/kennisbank/api-ontwikkeling/tools/api-design-rules-linter) en maak een specificatie met de [OpenAPI Spec generator](https://developer.overheid.nl/kennisbank/api-ontwikkeling/tools/openapi-specification-generator).

## 6. Uitgewerkt voorbeeld: klant, bestelling, bestelregel, adres

Het voorbeeld past de modelleerregels (hoofdstuk 1 t/m 4) toe, in de naamgeving van de ADR (hoofdstuk 5).

| Object | Vorm | URL | Reden |
| --- | --- | --- | --- |
| Klant | Entity | `/klanten/123` | Eigen identiteit en levenscyclus |
| Bezoekadres | Embedded value object, property `bezoekadres` | geen eigen URL | Structuur, en hergebruik van het type `Adres` |
| Bestelling | Top-level collection | `/bestellingen`, `/bestellingen?klantId=123` | Los doorzoekbaar, eigen levenscyclus |
| Bestelregel | Nested sub-resource | `/bestellingen/9/bestelregels/2` | Bestaat niet zonder bestelling, heeft wel een eigen id |
| Product | Top-level collection | `/producten/55` | Gedeeld door veel bestelregels, die verwijzen met `productId` |
| Financiële gegevens | Nested sub-resource | `/klanten/123/financieel` | Andere autorisatie dan de klant |

De sub-resource voor financiële gegevens heet in het enkelvoud, omdat er per klant één is: een singular resource volgens de ADR. **[ADR]** Een sub-collection met meerdere items heet in het meervoud.

Een bestelregel in de response ziet er zo uit. Het bedrag is een embedded value object dat je overal hergebruikt:

```json
{
  "id": "2",
  "productId": "55",
  "aantal": 3,
  "prijs": { "bedrag": 12.50, "valuta": "EUR" }
}
```

De bijbehorende aanroepen volgen de ADR methods en status codes:

| Aanroep | Resultaat |
| --- | --- |
| `POST /bestellingen/9/bestelregels` | `201` met de nieuwe bestelregel, of `400` met Problem Details bij een ongeldige body |
| `GET /bestellingen/9/bestelregels/2` | `200`, of `404` als de bestelling of regel niet bestaat of niet van de aanroeper is |
| `PATCH /bestellingen/9/bestelregels/2` | `200` met de gewijzigde regel |
| `DELETE /bestellingen/9/bestelregels/2` | `200` |

## 7. Overzicht: ADR, aanvulling of keuze

De ADR bepaalt de vorm van de API (namen, methods, codes, versies). Alles over het afbakenen van objecten en sub-objecten is een aanvulling.

| Onderwerp | Herkomst | Toelichting |
| --- | --- | --- |
| Definitie van object, entity en value object | [AANVULLING] | Niet in de ADR |
| Doelen van sub-objecten: structuur, herhaling, autorisatie | [AANVULLING] | Niet in de ADR |
| Object-level authorization (BOLA) | [AANVULLING] | De ADR heeft hier geen regel voor, zie hoofdstuk 2 |
| Filters en identifiers in de URL versmallen alleen, geven nooit toegang | [AANVULLING] | Hoofdstuk 3, identiteit komt uit het token |
| 401, 403 en 404 bij autorisatiefouten (404 ook voor niet-zichtbare objecten) | [AANVULLING] | Sluit aan bij /core/http-response-code, hoofdstuk 5 |
| Criteria voor een eigen collection | [AANVULLING] | Niet in de ADR |
| Beslisvolgorde embedded, nested sub-resource of top-level | [AANVULLING] | Niet in de ADR |
| Maximaal twee niveaus nesting | [AANVULLING] | De ADR stelt geen limiet |
| Aanpakken voor data-integriteit bij het aanmaken van resources | [AANVULLING] | Niet in de ADR, zie hoofdstuk 4 |
| Het committen als zelfstandig naamwoord modelleren | [AANVULLING, ADR-PROOF] | Sluit aan bij /core/resource-operations (operation als sub-resource) |
| Zelfstandig naamwoord in de URL, actie in de HTTP method | [AANVULLING, ADR-PROOF] | Sluit aan bij de ADR-tabel met HTTP methods |
| Nederlandse namen, meervoud, kebab-case, lowerCamelCase voor query keys | [ADR] | Staat in de ADR |
| Nested URI voor een child dat alleen in de context van zijn parent bestaat | [ADR] | SHOULD (/core/nested-child) |
| Geen gevoelige gegevens in de URI | [ADR] | Staat in de ADR |
| HTTP methods en status codes, waaronder 202 bij asynchrone verwerking | [ADR] | Hoofdstuk 5 |
| Versioning, OpenAPI, contact, Problem Details | [ADR] | Hoofdstuk 5 |
| Singular resource in het enkelvoud, collection in het meervoud | [ADR] | /core/naming-collections |

### Aanpassingen ten opzichte van de eerste versie

| Eerste versie | Nu | Reden |
| --- | --- | --- |
| `/orders/9/regels/2` | `/bestellingen/9/bestelregels/2` | De ADR vraagt Nederlandse namen, geen mix van talen |
| `/orders?klant=123` | `/bestellingen?klantId=123` | Idem, en query keys zijn lowerCamelCase |
| Geen regels over versioning, fouten en documentatie | Toegevoegd in hoofdstuk 5 | Komt uit de ADR |
| Geen waarschuwing over gevoelige gegevens in URI's | Toegevoegd in hoofdstuk 3 | Komt uit de ADR |
| Geen aandacht voor data-integriteit bij het aanmaken van resources | Toegevoegd als hoofdstuk 4 | Een object met sub-objecten lost het probleem maar deels op |
| Enkelvoudige sub-resource als open keuze | Enkelvoud voor een singular resource, meervoud voor een collection | /core/naming-collections regelt dit |
| Geen regel over object-level authorization | BOLA toegevoegd in hoofdstuk 2 | Staat niet in de ADR |
| Nested child als ADR-voorschrift | Nested URI als advies (SHOULD) | /core/nested-child |
| Rol of scope als oplossing voor autorisatie, en filter ?klantId=123 als prima | Rol en scope gelden voor functie en property, een filter versmalt alleen, en een object-check per verzoek is verplicht | BOLA staat niet in de ADR; een client-waarde mag nooit identiteit bepalen |
| 404 alleen als het object niet bestaat | 404 ook als het object niet van de aanroeper is; 401 en 403 toegevoegd | Voorkomt dat foutmeldingen bestaan van objecten verraden (/core/http-response-code) |
