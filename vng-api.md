# Uniform model zaakgericht werken (basis voor ZGW-API's, volgende versie)

**Status:** werkversie 0.1, 9 december 2026
**Doel:** één samenhangend informatiemodel over ImZTC, RGBZ en de ZGW-API's heen, als basis voor een volgende generatie ZGW-API's met als uitgangspunten **dataintegriteit** en **historie**.

> [!NOTE]
> Dit is een eerste uitwerking om op te reageren. De keuzes die ik niet voor je kan maken staan in hoofdstuk 9.

## 1. Samenvatting

- De bronnen beschrijven historie al als modelleerconcept (*materiële* en *formele historie*, per attribuut), maar de ZGW-API's hebben dat nauwelijks overgenomen. Ze werken met veranderlijke resources, URL's als verwijzing en een apart, technisch audittrail.
- Het voorstel is **één set kernpatronen** die overal gelijk wordt toegepast: stabiele identiteit, onveranderlijke versies met twee tijdlijnen (geldigheid en registratie), vastgepinde verwijzingen, feiten die alleen worden toegevoegd, en afgeleide gegevens die niet worden opgeslagen.
- Daarbovenop vier domeinen: **typen** (ImZTC), **zaak** (RGBZ/ZRC), **informatieobject** (DRC) en **besluit** (BRC), plus de koppelingen daartussen.
- Elke bron-eigenschap heeft een plek in de mapping (hoofdstuk 6), met per regel of hij behouden, hernoemd, afgeleid, gesplitst of vervallen is.

## 2. Bronnen en wat ik wel en niet heb gelezen

| Bron | Versie / status | Hoe gelezen |
| --- | --- | --- |
| ImZTC | 2.1 *in gebruik* (de site noemt ook 2.2) | Informatiemodel-PDF v2.1 (juli 2014), voor objecttypen en de historieconcepten |
| RGBZ | 1.0 *in gebruik*; 2.0 is een concept dat nooit officieel werd, een deel is in de ZGW-API's opgenomen | RGBZ 1.0-PDF en 2.0-concept (alleen op historie en informatieobject doorzocht), plus het RGBZ-kernmodel in je GGM (map `ggm`, v1.4.0 van het model) |
| ZGW Zaken API (ZRC) | 1.5.1 | OpenAPI-specificatie uit de repository `gemma-zaken` |
| ZGW Catalogi API (ZTC) | 1.3.2 | idem |
| ZGW Documenten API (DRC) | 1.6.0 | idem |
| ZGW Besluiten API (BRC) | 1.0.2 | idem |
| Voorbeeldpagina `standaard/zaken` | n.v.t. | Beschrijft het model alleen conceptueel; de attribuutdetails komen uit de OpenAPI-specs |

**Niet gelezen of niet gecontroleerd:** StUF-ZKN/ZTC, RSGB, de Klantinteracties-API, Autorisaties (AC) en Notificaties (NRC), en het feitelijke gedrag van implementaties zoals Open Zaak. Uitspraken over wat de API "toestaat" komen uit de specificatie, niet uit een draaiende implementatie. In de ImZTC-PDF heb ik de objecttypen en historieconcepten gelezen, niet elk attribuut.

## 3. Wat de huidige bronnen ons vertellen

### 3.1 Historie is in de modellen aanwezig

- ImZTC 2.1 noemt historie expliciet: versies van zaaktypen moeten onderscheiden kunnen worden, met bij elke versie alle bijbehorende waarden van het zaaktype en de onderliggende statustypen, resultaattypen en informatieobjecttypen.
- ImZTC en RGBZ definiëren per attribuutsoort twee indicaties. **Materiële historie** zegt wanneer een verandering in de werkelijkheid optrad. **Formele historie** zegt wanneer de verandering in de administratie is verwerkt.
- RGBZ 1.0 verklaart die historie voor onder meer *Opschorting*, *Verlenging*, *Archiefnominatie*, *Statustoelichting*, *Resultaatomschrijving*, de relatie *Betrokkene oefent uit Rol* en de meeste attributen van *Enkelvoudig document* (verantwoording van documentversies).

### 3.2 Wat daar in de API's van terechtkwam

| # | Bevinding | Bewijs in de specificatie | Risico |
| --- | --- | --- | --- |
| F1 | Verwijzingen tussen resources zijn URL's | Alle verwijzingen (`zaaktype`, `informatieobject`, `besluit`, `betrokkene`, ...) zijn `string:uri` | Identiteit is gekoppeld aan locatie; geen vastgepinde versie; verhuizen of herpubliceren breekt verwijzingen |
| F2 | Zaken, rollen, resultaten, zaakobjecten, ZIO's en besluiten zijn wijzigbaar of verwijderbaar | ZRC: `PUT/PATCH/DELETE` op `/zaken`, `/resultaten`, `/zaakobjecten`, `/zaakinformatieobjecten`; `DELETE` op `/rollen`; BRC: `PUT/PATCH/DELETE` op `/besluiten` | Eerdere toestand is weg; alleen een audittrail blijft |
| F3 | Audittrail is technisch, niet domeingericht | `AuditTrail` bevat `actie`, HTTP-`resultaat`, `hoofdObject`, en `wijzigingen.oud/nieuw` als losse JSON | Niet per attribuut bevraagbaar; "wat wisten we op datum X" is niet te beantwoorden zonder replay |
| F4 | Typen hebben geldigheid per resource, niet per versie | In de ZTC hebben statustype, resultaattype, roltype en eigenschap een optionele `beginGeldigheid`; zaaktype, besluittype en informatieobjecttype een verplichte. Alle typen zijn los wijzigbaar (`PUT/PATCH/DELETE`) | Een zaaktype-versie is niet als geheel bevroren; ImZTC bedoelt juist de versie als geheel |
| F5 | Opschorting en verlenging zijn één waarde op de zaak | `Zaak.opschorting = {indicatie, reden}`, `Zaak.verlenging = {reden, duur}` | Geen periode, geen meerdere keren; doorlooptijd is niet te reconstrueren |
| F6 | Rol heeft geen einde | `Rol` kent alleen `registratiedatum`; de resource is niet wijzigbaar maar wel verwijderbaar | Wie was wanneer behandelaar gaat verloren bij verwijderen |
| F7 | Afgeleide en gekopieerde waarden worden opgeslagen | `Zaak.einddatum`, `status`, `resultaat`, `deelzaken` (alleen lezen); `Status.indicatieLaatstGezetteStatus` (volgens de beschrijving afleidbaar uit de historie); `Rol.omschrijving` en `omschrijvingGeneriek` (uit roltype); `ZaakEigenschap.naam` (uit ZTC); `zaaktypeIdentificatie` op elk type | Kan afwijken van de bron; niet duidelijk welke waarde leidend is |
| F8 | Archiefgegevens staan als wijzigbare velden op de zaak | `archiefnominatie`, `archiefstatus`, `archiefactiedatum`, `startdatumBewaartermijn`, `selectielijstklasse` op `Zaak` | De basis van de bepaling (welke resultaattype-versie, welke brondatum) wordt niet vastgelegd |
| F9 | Dubbele of overlappende relaties | ZIO (ZRC) en OIO (DRC) voor dezelfde koppeling, de documentatie wijst ZIO aan als leidend; `Besluit.zaak` (BRC) naast `ZaakBesluit` (ZRC); BIO (BRC) naast OIO | Twee waarheden die uit de pas kunnen lopen |
| F10 | Versionering alleen in de DRC | `EnkelvoudigInformatieObject.versie` en `beginRegistratie`; ZRC, BRC en ZTC kennen geen versienummer | Ongelijke behandeling van gelijksoortige historiebehoefte |
| F11 | Kopieën van externe registraties zitten in de zaak | ZRC bevat ruim twintig `Object...`-schema's (adres, pand, kadastraal object, ...) en `RolNatuurlijkPersoon` met o.a. BSN, geslachtsnaam en geboortedatum | Momentopname zonder bronvermelding of peildatum; privacyrisico |
| F12 | Statussen zijn al toevoegen-only | De ZRC heeft geen `PUT/PATCH/DELETE` op `/statussen` | Positief voorbeeld: dit patroon trekken we door |

## 4. Uitgangspunten voor de volgende versie

| # | Uitgangspunt | Toelichting |
| --- | --- | --- |
| U1 | **Alleen toevoegen** | Een wijziging maakt een nieuwe versie of een nieuw feit. Bestaande registraties worden niet overschreven of verwijderd. Een foutieve registratie wordt gecorrigeerd door een nieuwe die ernaar verwijst. |
| U2 | **Twee tijdlijnen** | Elke versie heeft een *geldigheid* (wanneer waar in de werkelijkheid, materiële historie) en een *registratie* (wanneer wij het wisten, formele historie). Beide worden bevraagbaar. |
| U3 | **Stabiele identiteit, los van versie en locatie** | Een entiteit heeft een onveranderlijke `id` (UUID). Het functionele kenmerk (zaaknummer) is een apart attribuut. Een URL is een adres, geen identiteit. |
| U4 | **Verwijzen met bedoeling** | Een verwijzing is *vastgepind* (naar een specifieke versie, bijvoorbeeld de zaaktype-versie waaronder de zaak is gestart) of *zwevend* (de versie die op de peildatum geldt). Per relatie ligt vast welke van de twee geldt. |
| U5 | **Afgeleid wordt niet opgeslagen** | Wat uit andere gegevens volgt (huidige status, einddatum, deelzaken) is een berekende weergave. Wat een *beslissing op een moment* is (zoals een archiefbepaling) wordt wel vastgelegd, samen met de gegevens waarop het berust. |
| U6 | **Eén leidende relatie** | Elke koppeling (zaak-informatieobject, zaak-besluit, ...) wordt op één plek vastgelegd, met een eigen periode. De omgekeerde richting is een zoekvraag. |
| U7 | **Aggregaten bewaken hun regels** | Integriteitsregels (hoofdstuk 7) gelden binnen een zaakdossier en worden bij schrijven afgedwongen, niet achteraf gecontroleerd. |
| U8 | **Audit is domeinhistorie** | Wie, wanneer, waarom en op welke grondslag zit in de registratiegegevens van elke versie. Het technische HTTP-log is een apart, niet-normatief gegeven. |
| U9 | **Eén patroon voor alle domeinen** | Typen, zaken, documenten en besluiten gebruiken dezelfde kernpatronen en dezelfde tijd- en versiebegrippen. |
| U10 | **Vernietigen is een gebeurtenis** | Wettelijke vernietiging en het recht op verwijdering conflicteren met "nooit verwijderen". Dat wordt expliciet gemodelleerd (hoofdstuk 5.6), niet stilzwijgend. |

## 5. Het uniforme model

### 5.1 Kernpatronen

Deze patronen komen in alle domeinen terug.

| Patroon | Inhoud |
| --- | --- |
| **Entiteit** | `id` (UUID, onveranderlijk). Optioneel een functioneel kenmerk (`identificatie`) dat uniek is binnen een bronorganisatie. |
| **Versie** | Eén record per toestand van een entiteit: `entiteitId`, `versienummer` (oplopend), de eigenlijke gegevens, `geldigVanaf`, `geldigTot`, `geregistreerdOp`, `vervallenOp` en de **registratiegegevens**. Een versie is na registratie onveranderlijk. De huidige toestand is de versie waarvan `vervallenOp` leeg is. |
| **Geldigheid** (materieel) | `geldigVanaf` en `geldigTot`, halfopen interval; een lege `geldigTot` betekent "nog geldig". Dit is wanneer het in de werkelijkheid zo was. |
| **Registratie** (formeel) | `geregistreerdOp` en `vervallenOp`. Altijd door de server gezet, nooit door de aanroeper. Dit is wanneer wij het wisten. |
| **Registratiegegevens** | `geregistreerdDoor` (actor), `namens` (optioneel), `applicatie`, `gebeurtenis` (code uit een gebeurtenissenlijst, bijvoorbeeld `zaak.gestart` of `correctie.invoerfout`), `toelichting`, `correlatieId`, `corrigeert` (verwijzing naar de versie of het feit dat hiermee wordt gecorrigeerd). |
| **Feit** | Een gebeurtenis die plaatsvond (status gezet, resultaat vastgesteld, opschorting). Alleen toevoegen. Heeft `gebeurdOp` (of een periode) plus registratiegegevens. Een correctie is een nieuw feit met `corrigeert`. |
| **Koppeling** | Een relatie met eigen identiteit tussen twee entiteiten, met een eigen geldigheid. Voorbeelden: zaak-informatieobject, zaak-zaakobject. |
| **Verwijzing** | `{ soort, id, versie?, register? }`. Is `versie` ingevuld, dan is de verwijzing vastgepind; anders wordt hij bij elke vraag opgelost op de peildatum. `register` is nodig voor entiteiten buiten deze API-set (bijvoorbeeld een persoon of object in een ander register). |
| **Typeversie** | Een versie van een type (zaaktype, besluittype, ...) met levenscyclus `concept` → `vastgesteld` → `vervallen`. Vastgestelde typeversies zijn onveranderlijk. |
| **Afgeleid** | In de tabellen hieronder gemarkeerd met ▲. Geen opslag; wel beschikbaar als weergave (read-model). |

**Peildatums:** elke leesvraag kan twee parameters meekrijgen, `geldigOp` (materiële tijd) en `bekendOp` (formele tijd). Zonder parameters geldt "nu" voor beide.

### 5.2 Overzicht van de domeinen

```mermaid
erDiagram
    CATALOGUS ||--o{ ZAAKTYPE : bevat
    CATALOGUS ||--o{ BESLUITTYPE : bevat
    CATALOGUS ||--o{ INFORMATIEOBJECTTYPE : bevat
    ZAAKTYPE ||--|{ ZAAKTYPEVERSIE : "heeft versies"
    ZAAKTYPEVERSIE }o--o{ BESLUITTYPE : "staat toe"
    ZAAKTYPEVERSIE }o--o{ INFORMATIEOBJECTTYPE : "staat toe"

    ZAAK ||--|{ ZAAKVERSIE : "heeft versies"
    ZAAK }o--|| ZAAKTYPEVERSIE : "gestart onder (vastgepind)"
    ZAAK ||--o{ STATUS : feit
    ZAAK ||--o{ RESULTAAT : feit
    ZAAK ||--o{ OPSCHORTING : feit
    ZAAK ||--o{ VERLENGING : feit
    ZAAK ||--o{ ROL : koppeling
    ZAAK ||--o{ EIGENSCHAPWAARDE : versie
    ZAAK ||--o{ ZAAKRELATIE : koppeling
    ZAAK ||--o{ ZAAKOBJECT : koppeling
    ZAAK ||--o{ ARCHIVERINGSBEPALING : feit
    ZAAK ||--o{ ZAAKINFORMATIEOBJECT : koppeling
    ZAAK ||--o{ ZAAKBESLUIT : koppeling

    INFORMATIEOBJECT ||--|{ INFORMATIEOBJECTVERSIE : "heeft versies"
    INFORMATIEOBJECT ||--o{ ZAAKINFORMATIEOBJECT : "in dossier"
    INFORMATIEOBJECT ||--o{ BESLUITINFORMATIEOBJECT : "legt vast"
    INFORMATIEOBJECT ||--o{ GEBRUIKSRECHT : feit
    INFORMATIEOBJECT ||--o{ VERZENDING : feit

    BESLUIT ||--|{ BESLUITVERSIE : "heeft versies"
    BESLUIT ||--o{ ZAAKBESLUIT : "uitkomst van"
    BESLUIT ||--o{ BESLUITINFORMATIEOBJECT : koppeling
```

### 5.3 Typen-domein (ImZTC / Catalogi API)

Het zaaktype is het aggregaat. Een **zaaktype-versie** bevat als één geheel alle typen die erbij horen. Zo wordt de ImZTC-bedoeling ("bij elke versie alle bijbehorende waarden") letterlijk afgedwongen en verdwijnt de losse geldigheid per statustype of roltype.

```mermaid
erDiagram
    CATALOGUS ||--o{ ZAAKTYPE : bevat
    ZAAKTYPE ||--|{ ZAAKTYPEVERSIE : versies
    ZAAKTYPEVERSIE ||--|{ STATUSTYPE : omvat
    ZAAKTYPEVERSIE ||--|{ RESULTAATTYPE : omvat
    ZAAKTYPEVERSIE ||--o{ ROLTYPE : omvat
    ZAAKTYPEVERSIE ||--o{ EIGENSCHAP : omvat
    ZAAKTYPEVERSIE ||--o{ ZAAKOBJECTTYPE : omvat
    ZAAKTYPEVERSIE ||--o{ ZAAKTYPE_IOTYPE : omvat
    ZAAKTYPEVERSIE ||--o{ ZAAKTYPEN_RELATIE : omvat
    ZAAKTYPE_IOTYPE }o--|| INFORMATIEOBJECTTYPE : verwijst
    ZAAKTYPEVERSIE }o--o{ BESLUITTYPE : "toegestaan"
    RESULTAATTYPE }o--|| RESULTAATTYPEOMSCHRIJVING : "referentielijst"
    RESULTAATTYPE }o--|| SELECTIELIJSTKLASSE : "referentielijst"
```

**Catalogus**

| Attribuut | Opmerking |
| --- | --- |
| `id`, `domein`, `rsin` | Het functionele kenmerk van een catalogus is de combinatie `rsin` + `domein` (ImZTC 2.1, inleiding) |
| `naam`, `contactpersoonBeheer*` | Als Catalogi API 1.3.2 |
| `versie`, `begindatumVersie` | Vervallen: vervangen door de typeversies |

**Zaaktype en zaaktype-versie**

| Waar | Attribuut | Opmerking |
| --- | --- | --- |
| Zaaktype | `id`, `identificatie` (uniek binnen catalogus), `catalogus` | Onveranderlijk |
| Zaaktype-versie | `versienummer`, `status` (concept, vastgesteld, vervallen), geldigheid | Vervangt `beginGeldigheid`, `eindeGeldigheid`, `versiedatum`, `beginObject`, `eindeObject` en `concept` |
| | `omschrijving`, `omschrijvingGeneriek`, `doel`, `aanleiding`, `toelichting`, `onderwerp`, `trefwoorden`, `vertrouwelijkheidaanduiding`, `indicatieInternOfExtern`, `handelingInitiator`, `handelingBehandelaar`, `verantwoordelijke`, `referentieproces`, `verantwoordingsrelatie`, `productenOfDiensten` | Ongewijzigd uit ZTC/ImZTC |
| | `doorlooptijd`, `servicenorm`, `opschortingEnAanhoudingMogelijk`, `verlengingMogelijk`, `verlengingstermijn` | Ongewijzigd; de berekening van de uiterlijke einddatum leunt hierop |
| | `publicatieIndicatie`, `publicatietekst` | Ongewijzigd |
| | `selectielijstProcestype` | Verwijzing naar de Selectielijst, vastgepind op de lijstversie |
| | `broncatalogus`, `bronzaaktype` | Herkomst (bij hergebruik uit een andere catalogus) |
| | `deelzaaktypen` | Verwijzing naar zaaktypen (zwevend) |

**Leden van de zaaktype-versie** (elk lid heeft een stabiele `id` over versies heen, zodat je ziet welk statustype in versie 3 hetzelfde is als in versie 2)

| Lid | Attributen |
| --- | --- |
| Statustype | `volgnummer`, `omschrijving`, `omschrijvingGeneriek`, `statustekst`, `informeren`, `doorlooptijd`, `toelichting`, `checklistitems`, `verplichteEigenschappen`; `isEindstatus` ▲ (volgt uit het hoogste `volgnummer`) |
| Resultaattype | `omschrijving`, `resultaattypeomschrijving` (verwijzing referentielijst), `selectielijstklasse` (verwijzing, vastgepind), `toelichting`, `archiefnominatie`, `archiefactietermijn`, `brondatumArchiefprocedure`, `procestermijn`, `indicatieSpecifiek`, `procesobjectaard`, `besluittypen`, `verplichteInformatieobjecttypen` |
| Roltype | `omschrijving`, `omschrijvingGeneriek`; **nieuw:** `maxGelijktijdig` (bijvoorbeeld 1 voor initiator) |
| Eigenschap | `naam`, `definitie`, `specificatie`, `toelichting`, `statustype` |
| Zaakobjecttype | `objecttype`, `relatieOmschrijving`, `anderObjecttype` |
| Zaaktype-informatieobjecttype | `informatieobjecttype` (vastgepind), `volgnummer`, `richting`, `statustype` |
| Zaaktypen-relatie | `zaaktype` (identificatie, mogelijk extern), `aardRelatie`, `toelichting` |

**Besluittype en informatieobjecttype** blijven op catalogusniveau, omdat ImZTC ze zo ziet (te hergebruiken over zaaktypen). Ze krijgen hetzelfde typeversie-patroon (`versienummer`, status, geldigheid). Een zaaktype-versie verwijst er **vastgepind** naar. Gevolg: een nieuwe versie van een informatieobjecttype raakt bestaande zaaktype-versies pas als er een nieuwe zaaktype-versie wordt vastgesteld.

### 5.4 Zaak-domein (RGBZ / Zaken API)

```mermaid
erDiagram
    ZAAK ||--|{ ZAAKVERSIE : versies
    ZAAK ||--o{ STATUS : feit
    ZAAK ||--o{ RESULTAAT : feit
    ZAAK ||--o{ OPSCHORTING : feit
    ZAAK ||--o{ VERLENGING : feit
    ZAAK ||--o{ ROL : koppeling
    ZAAK ||--o{ EIGENSCHAPWAARDE : versie
    ZAAK ||--o{ ZAAKRELATIE : koppeling
    ZAAK ||--o{ ZAAKOBJECT : koppeling
    ZAAK ||--o{ ZAAKVERWIJZING : koppeling
    ZAAK ||--o{ ARCHIVERINGSBEPALING : feit
    ZAAK ||--o{ ARCHIEFSTATUSWIJZIGING : feit
    ZAAK ||--o| VERNIETIGING : feit
    RESULTAAT ||--o{ ARCHIVERINGSBEPALING : "basis van"
```

**Zaak en zaakversie**

| Waar | Attribuut | Opmerking |
| --- | --- | --- |
| Zaak | `id`, `identificatie`, `bronorganisatie`, `zaaktypeVersie` (vastgepind) | Onveranderlijk. Overzetten naar een andere zaaktype-versie is een expliciete gebeurtenis `zaaktype.gemigreerd`, met een nieuwe zaakversie |
| Zaakversie | `omschrijving`, `toelichting`, `verantwoordelijkeOrganisatie`, `opdrachtgevendeOrganisatie`, `registratiedatum`, `startdatum`, `einddatumGepland`, `uiterlijkeEinddatumAfdoening`, `publicatiedatum`, `communicatiekanaal`, `vertrouwelijkheidaanduiding`, `betalingsindicatie`, `laatsteBetaaldatum`, `zaakgeometrie`, `kenmerken`, `productenOfDiensten` | Zoals ZRC, nu met historie |
| Afgeleid ▲ | `huidigeStatus`, `einddatum`, `huidigResultaat`, `deelzaken`, `indicatieLaatstGezetteStatus`, `betalingsindicatieWeergave`, lijsten van rollen, zaakobjecten, enz. | Geen opslag |

**Feiten**

| Feit | Attributen | Opmerking |
| --- | --- | --- |
| **Status** | `zaak`, `statustype` (id binnen de zaaktype-versie van de zaak), `gezetOp`, `toelichting`, `gezetDoor` (verwijzing naar rol), `informatieobjecten` (via koppeling) | Zoals nu in ZRC (al alleen toevoegen) |
| **Resultaat** | `zaak`, `resultaattype`, `vastgesteldOp`, `toelichting` | Wordt een feit. Een ander resultaat is een nieuw feit met `corrigeert`. Op elk moment geldt hooguit één resultaat |
| **Opschorting** | `zaak`, `van`, `tot` (leeg = loopt nog), `reden` | Vervangt `Zaak.opschorting`. Meerdere periodes mogelijk |
| **Verlenging** | `zaak`, `besloten`, `duur`, `reden` | Vervangt `Zaak.verlenging`. Meerdere verlengingen mogelijk |
| **Archiveringsbepaling** | `zaak`, `resultaat`, `resultaattypeVersie` (momentopname van de regels), `archiefnominatie`, `archiefactietermijn`, `brondatum` + `brondatumBepaling` (hoe vastgesteld), `startdatumBewaartermijn`, `archiefactiedatum`, `selectielijstklasse`, `procesobject` | Vervangt de vijf archiefvelden op `Zaak`. Wordt vastgelegd bij het bereiken van de eindstatus en opnieuw (met `corrigeert`) bij een gewijzigd resultaat |
| **Archiefstatuswijziging** | `zaak`, `archiefstatus` (nog_te_archiveren, gearchiveerd, gearchiveerd_procestermijn_onbekend, overgedragen), `gewijzigdOp` | De huidige archiefstatus ▲ is de laatste wijziging |

**Koppelingen** (met geldigheid, dus ook "was gekoppeld van-tot")

| Koppeling | Attributen | Opmerking |
| --- | --- | --- |
| **Rol** | `zaak`, `roltype`, `betrokkene` (verwijzing, met `register`), `afwijkendeNaamBetrokkene`, `roltoelichting`, `indicatieMachtiging`, `contactpersoon` | Nu mét `geldigVanaf`/`geldigTot`; `omschrijving` en `omschrijvingGeneriek` zijn afgeleid ▲ uit het roltype. Persoonsgegevens: zie beslispunt B5 |
| **Eigenschapwaarde** | `zaak`, `eigenschap`, `waarde` | Versie-patroon; `naam` ▲ komt uit de eigenschap |
| **Zaakrelatie** | `zaak`, `naarZaak` (verwijzing, ook extern), `soort` | `soort` is `hoofdzaak`, `vervolg`, `onderwerp` of `bijdrage`. Vervangt `Zaak.hoofdzaak` en `relevanteAndereZaken`; deelzaken ▲ is de omgekeerde richting |
| **Zaakobject** | `zaak`, `object` (verwijzing met `register`), `zaakobjecttype`, `relatieomschrijving` | De objectgegevens zelf horen in het bronregister; de ruim twintig typespecifieke schema's verdwijnen uit de kern (zie B5) |
| **Zaakverwijzing** | `zaak`, `soort` (verzoek, contactmoment, klantcontact), `verwijzing` | Eén patroon voor `ZaakVerzoek`, `ZaakContactMoment` en `KlantContact` |

### 5.5 Informatieobject-domein (RGBZ / Documenten API)

| Waar | Attribuut | Opmerking |
| --- | --- | --- |
| Informatieobject | `id`, `identificatie`, `bronorganisatie` | Onveranderlijk |
| Informatieobjectversie | `creatiedatum`, `titel`, `auteur`, `vertrouwelijkheidaanduiding`, `status`, `formaat`, `taal`, `bestandsnaam`, `bestandsomvang`, `inhoud` (verwijzing), `beschrijving`, `verschijningsvorm`, `ondertekening`, `integriteit` (algoritme, waarde, datum), `trefwoorden`, `inhoudIsVervallen`, `informatieobjecttype` (vastgepind) | Zoals DRC. `versienummer` is het algemene versienummer; of de inhoud wijzigde ▲ volgt uit een ander `integriteit.waarde` |
| Gebruiksrecht (feit) | `informatieobject`, `startdatum`, `einddatum`, `omschrijvingVoorwaarden` | Zoals DRC |
| Verzending (feit) | `informatieobject`, `betrokkene`, `aardRelatie`, `verzenddatum`, `ontvangstdatum`, adresgegevens, `kanaal` | Zoals DRC; de verouderde velden op het document zijn al verplaatst |
| Vervallen | `locked`, `Bestandsdeel`, de lock-mechaniek | Technisch (grote uploads, gelijktijdigheid): wordt API-mechanisme (zie 8), geen domeinobject |
| Vervallen | `ObjectInformatieObject` | Omgekeerde richting van de leidende koppelingen ▲ |

Het feit dat RGBZ 1.0 voor de meeste documentattributen beide soorten historie verklaart, past direct op het versie-patroon.

### 5.6 Besluit-domein (RGBZ / Besluiten API)

| Waar | Attribuut | Opmerking |
| --- | --- | --- |
| Besluit | `id`, `identificatie`, `verantwoordelijkeOrganisatie`, `besluittype` (vastgepind) | Onveranderlijk |
| Besluitversie | `datum`, `toelichting`, `bestuursorgaan`, `ingangsdatum`, `vervaldatum`, `vervalreden`, `publicatiedatum`, `verzenddatum`, `uiterlijkeReactiedatum` | Zoals BRC |
| Zaakbesluit (koppeling) | `besluit`, `zaak` | Eén leidende koppeling; vervangt zowel `Besluit.zaak` als `ZaakBesluit` |
| Besluitinformatieobject (koppeling) | `besluit`, `informatieobject` | Zoals BRC, nu met geldigheid |

> [!WARNING]
> Een besluit heeft een eigen *werkingsperiode* (`ingangsdatum` tot `vervaldatum`). Dat is een inhoudelijk gegeven van het besluit en iets anders dan de `geldigVanaf`/`geldigTot` van de registratie. Ik stel voor die namen strikt gescheiden te houden.

### 5.7 Vernietiging en het recht op verwijdering

"Nooit verwijderen" botst met de Archiefwet (vernietigen is verplicht na de bewaartermijn) en met de AVG. Voorstel:

- **Vernietiging** is een feit op de zaak: `vernietigdOp`, `grondslag` (bijvoorbeeld verwijzing naar een vernietigingslijst), `verklaring`.
- Daarbij worden de **inhoud en persoonsgegevens fysiek verwijderd** uit alle versies en feiten van het dossier. Wat blijft is een minimale *grafsteen*: `id`, `identificatie`, `zaaktype`, start- en einddatum, en het vernietigingsfeit zelf.
- **Rectificatie of wissen op verzoek** (AVG) werkt op dezelfde manier met een beperktere reikwijdte: gegevens in oude versies worden *geredigeerd* (waarde vervangen door een redactiemarkering met een verwijzing naar de grondslag), terwijl de structuur van de historie intact blijft.

De exacte inhoud van de grafsteen en de redactieregels moeten met informatiebeheer en de archivaris worden afgestemd (B4).

## 6. Mapping van de bronnen naar het uniforme model

*Wijziging:* **=** behouden, **↻** hernoemd of verplaatst, **▲** afgeleid, **⇄** gesplitst of samengevoegd, **✚** nieuw, **✕** vervalt.

### 6.1 Typen

| Bron | Element | Nieuw | Wijz. |
| --- | --- | --- | --- |
| ImZTC / ZTC | Zaaktype (alle inhoudelijke attributen) | Zaaktype-versie | = |
| ZTC | `beginGeldigheid`, `eindeGeldigheid`, `versiedatum`, `beginObject`, `eindeObject`, `concept` op zaaktype | Geldigheid + `status` van de typeversie | ⇄ |
| ZTC | Geldigheidsvelden op statustype, resultaattype, roltype, eigenschap, zaakobjecttype | Geërfd van de zaaktype-versie | ✕ |
| ZTC | `zaaktypeIdentificatie` op elk lid | Volgt uit de eigenaar-versie | ▲ |
| ZTC | `Statustype.isEindstatus` | Afgeleid uit hoogste `volgnummer` | ▲ |
| ZTC | `Catalogus.versie`, `begindatumVersie` | Vervangen door typeversies | ✕ |
| ZTC | Besluittype, informatieobjecttype (eigen resources) | Typeversie op catalogusniveau, vastgepind vanuit zaaktype-versie | ↻ |
| ImZTC 2.1 | Indicatie materiële/formele historie per attribuut | Algemeen patroon voor alle versies | ⇄ |

### 6.2 Zaak

| Bron | Element | Nieuw | Wijz. |
| --- | --- | --- | --- |
| ZRC | `Zaak.url` | `Zaak.id` (UUID) | ↻ |
| ZRC | `Zaak.zaaktype` (URL) | `zaaktypeVersie` (vastgepind) | ↻ |
| ZRC | `Zaak.identificatie`, `bronorganisatie` | Zaak (onveranderlijk) | = |
| ZRC / RGBZ | `omschrijving`, `toelichting`, datums, `communicatiekanaal`, `vertrouwelijkheidaanduiding`, `zaakgeometrie`, `kenmerken`, betalingsgegevens | Zaakversie | = |
| ZRC | `einddatum` | Datum van de eindstatus | ▲ |
| ZRC | `status`, `resultaat` (URL's), `indicatieLaatstGezetteStatus` | Laatste feit | ▲ |
| ZRC | `deelzaken`, `eigenschappen`, `rollen`, `zaakobjecten`, `zaakinformatieobjecten` (lijsten) | Omgekeerde richting van koppelingen | ▲ |
| ZRC | `hoofdzaak`, `relevanteAndereZaken` | Zaakrelatie | ⇄ |
| ZRC | `verlenging`, `opschorting` | Verlenging, Opschorting (feiten met periode) | ⇄ |
| ZRC | `archiefnominatie`, `archiefstatus`, `archiefactiedatum`, `startdatumBewaartermijn`, `selectielijstklasse`, `processobject*` | Archiveringsbepaling, Archiefstatuswijziging | ⇄ |
| RGBZ 1.0 | Zaakniveau, indicatie deelzaken | Afgeleid uit Zaakrelatie | ▲ |
| ZRC | `DELETE /zaken` | Vernietiging (feit) | ✕ |
| ZRC | `Status` | Status (feit); `statustype` binnen de zaaktype-versie | = |
| ZRC | `Resultaat` | Resultaat (feit) | ↻ |
| ZRC | `Rol` (incl. inline persoonsgegevens) | Rol (koppeling met geldigheid), `betrokkene` als verwijzing | ↻ |
| ZRC | `Rol.omschrijving`, `omschrijvingGeneriek` | Uit het roltype | ▲ |
| ZRC | `ZaakEigenschap` | Eigenschapwaarde; `naam` ▲ | ↻ |
| ZRC | `ZaakObject` en de `Object...`-subschema's | Zaakobject (verwijzing); objectgegevens in het bronregister | ↻ |
| ZRC | `ZaakVerzoek`, `ZaakContactMoment`, `KlantContact` | Zaakverwijzing | ⇄ |
| ZRC | `ZaakInformatieobject` | Zaakinformatieobject (leidende koppeling, met geldigheid) | = |
| ZRC | `ZaakInformatieobject.vernietigingsdatum` | Uit de Archiveringsbepaling | ▲ |
| ZRC | `ZaakBesluit` | Zaakbesluit (leidende koppeling) | = |
| ZRC / DRC / BRC | `AuditTrail` | Registratiegegevens op elke versie; HTTP-log buiten het model | ✕ |

### 6.3 Informatieobject en besluit

| Bron | Element | Nieuw | Wijz. |
| --- | --- | --- | --- |
| DRC | `EnkelvoudigInformatieObject` | Informatieobject + versies | ⇄ |
| DRC | `versie`, `beginRegistratie` | `versienummer`, `geregistreerdOp` | ↻ |
| DRC | `informatieobjecttype` (URL) | Vastgepind op typeversie | ↻ |
| DRC | `Gebruiksrechten`, `Verzending` | Feiten | = |
| DRC | `ObjectInformatieObject` | Omgekeerde richting | ▲ |
| DRC | `locked`, `BestandsDeel`, lock-endpoints | API-mechanisme | ✕ |
| BRC | `Besluit` | Besluit + versies | ⇄ |
| BRC | `Besluit.zaak` | Zaakbesluit | ↻ |
| BRC | `BesluitInformatieObject` | Koppeling met geldigheid | = |

## 7. Integriteitsregels

Deze regels gelden bij schrijven. Een schrijfopdracht die ze schendt wordt geweigerd.

| # | Regel |
| --- | --- |
| I1 | Registraties zijn onveranderlijk. Wijzigen of corrigeren voegt een versie of feit toe en zet `vervallenOp` op de vervangen versie. |
| I2 | Voor een gegeven entiteit en een gegeven `bekendOp` overlappen de geldigheden van versies niet. |
| I3 | Een zaak verwijst naar een **vastgestelde** zaaktype-versie die geldig was op de `startdatum`. |
| I4 | `Status.statustype`, `Resultaat.resultaattype`, `Rol.roltype`, `Eigenschapwaarde.eigenschap` en `Zaakobject.zaakobjecttype` zijn leden van de zaaktype-versie van de zaak. |
| I5 | `Zaakinformatieobject` en `Zaakbesluit` verwijzen naar een informatieobjecttype of besluittype dat de zaaktype-versie toestaat. |
| I6 | Statussen zijn tijdsgeordend: `gezetOp` is niet eerder dan de laatste status, tenzij het een correctie is. |
| I7 | Een eindstatus vereist een geldig resultaat. De einddatum ▲ is het moment van de eindstatus. Daarna volgen alleen correcties, archiveringsfeiten en een expliciete heropening (B6). |
| I8 | Op elk moment is er hooguit één geldig resultaat per zaak. |
| I9 | Het aantal gelijktijdig geldige rollen van een roltype blijft binnen `maxGelijktijdig`. |
| I10 | Verplichte informatieobjecttypen en eigenschappen voor een statustype (uit de zaaktype-versie) moeten aanwezig zijn voordat die status wordt gezet. |
| I11 | Een archiveringsbepaling vereist een eindstatus en een resultaat. `archiefactiedatum` is gelijk aan `brondatum` plus `archiefactietermijn`. |
| I12 | Vernietiging is alleen toegestaan bij nominatie `vernietigen` en als `archiefactiedatum` is verstreken. |
| I13 | Een koppeling (zaak-informatieobject, zaak-besluit, ...) heeft hooguit één geldige instantie per paar op elk moment. |
| I14 | Elke verwijzing naar een ander register wordt bij schrijven gecontroleerd en krijgt een `verificatie` (`geverifieerd` of `onbevestigd`) met tijdstip. |
| I15 | Elke schrijfopdracht op een bestaande entiteit bevat het verwachte `versienummer` (optimistisch vergrendelen). |
| I16 | `geregistreerdOp` en `vervallenOp` worden door de server gezet. `gebeurdOp` van een feit ligt niet in de toekomst. |

## 8. Van model naar API (aanzet)

Toets met de beslisvolgorde uit je `rest-api-ontwerp-basisprincipes.md`: heeft iets een eigen identiteit en levenscyclus, dan is het een resource; een waardeobject (periode, bedrag, adres) wordt ingebed.

| Resource | Methoden | Opmerking |
| --- | --- | --- |
| `/zaken`, `/zaken/{id}` | `POST`, `GET`, `PATCH` (maakt een nieuwe versie) | Geen `DELETE` |
| `/zaken/{id}/versies` | `GET` | Alle versies, filter op `geldigOp`/`bekendOp` |
| `/statussen`, `/resultaten`, `/opschortingen`, `/verlengingen`, `/archiveringsbepalingen` | `POST`, `GET` | Alleen toevoegen; correctie via `POST` met `corrigeert` |
| `/rollen`, `/zaakobjecten`, `/zaakinformatieobjecten`, `/zaakbesluiten` | `POST`, `GET`, `PATCH` voor het beëindigen van de geldigheid | Geen `DELETE`; "beëindigen" zet `geldigTot` |
| `/zaaktypen/{id}/versies` | `POST` (concept), `PATCH` (alleen concept), `POST .../vaststellen`, `POST .../laten-vervallen` | Vastgestelde versies zijn onveranderlijk |
| `/informatieobjecten/{id}/versies` | `POST`, `GET` | Inhoud via een apart upload-mechanisme |
| `/gebeurtenissen` | `GET` | Afgeleid uit de registratiegegevens; vervangt `/audittrail` |

Alle `GET`-vragen accepteren `geldigOp` en `bekendOp`. Schrijfopdrachten gebruiken `If-Match` of een versieveld (I15) en een idempotentiesleutel.

## 9. Beslispunten voor jou

| # | Vraag | Mijn voorstel |
| --- | --- | --- |
| B1 | **Granulariteit van versies:** per entiteit (hele record) of per attribuut(groep)? RGBZ declareert historie per attribuut. | Per entiteit, omdat dat eenvoudiger te implementeren en te bevragen is. Per-attribuut kan later als bovenlaag. |
| B2 | **Vastpinnen of zwevend** per verwijzing | Vastpinnen: zaak naar zaaktype-versie, zaaktype-versie naar besluittype en informatieobjecttype, document naar informatieobjecttype. Zwevend: verwijzingen naar zaaktypen en objecten in andere registers. |
| B3 | **Opslagmodel:** bitemporele tabellen of event sourcing? Het model is hierin neutraal. | Bitemporele tabellen met events als afgeleide weergave. |
| B4 | **Vernietiging en AVG:** inhoud van de grafsteen en de redactieregels | Af te stemmen met informatiebeheer en archivaris; de aanzet staat in 5.7. |
| B5 | **Persoonsgegevens en objectgegevens in de zaak:** momentopname (kopie met bron en peildatum) of alleen verwijzing? | Alleen verwijzing, behalve waar een wettelijke reden bestaat om de toestand op dat moment vast te leggen. |
| B6 | **Heropenen van een zaak** na de eindstatus | Expliciet feit `zaak.heropend` met reden, dat een nieuwe status mogelijk maakt. |
| B7 | **Uiterlijke einddatum:** afleiden uit startdatum, doorlooptijd, verlengingen en opschortingen, of vastleggen? | Standaard afleiden; vastleggen alleen bij een afwijkende wettelijke termijn. |
| B8 | **Migratie van ZGW 1.x:** hoe vullen we de tijdlijnen voor bestaande data? | `geldigVanaf` uit `startdatum` of `registratiedatum`, `geregistreerdOp` uit de beschikbare audittrail; waar dat ontbreekt een expliciete markering "gereconstrueerd". |
| B9 | **Scope:** Autorisaties, Notificaties, Verzoeken en Klantinteracties zitten niet in dit model. | Eerst deze vier domeinen, daarna aanhaken via `Zaakverwijzing`. |
| B10 | **Naamgeving:** Nederlandse ZGW-namen behouden (herkenbaar voor bestaande gebruikers). | Ja, behalve waar de betekenis verandert (bijvoorbeeld `geldigVanaf` versus `werkingsperiode`). |

## 10. Voorbeeld: historie in de praktijk

Een zaak start op 1 maart. Op 12 maart wordt de omschrijving gecorrigeerd. Op 15 maart wordt de zaak opgeschort. Op 20 maart blijkt dat de opschorting al op 14 maart begon.

| Feit of versie | Wat | Geldig | Geregistreerd |
| --- | --- | --- | --- |
| Zaakversie 1 | omschrijving "Aanvraag vergunning" | vanaf 1 maart | 1 maart, vervallen op 12 maart |
| Zaakversie 2 | omschrijving "Aanvraag omgevingsvergunning" (corrigeert versie 1) | vanaf 1 maart | vanaf 12 maart |
| Opschorting 1 | van 15 maart, reden "aanvullende gegevens" | vanaf 15 maart | 15 maart, vervallen op 20 maart |
| Opschorting 2 | van 14 maart (corrigeert opschorting 1) | vanaf 14 maart | vanaf 20 maart |

Zo zijn deze vragen te beantwoorden:

- *Wat was de omschrijving op 5 maart volgens wat we nu weten?* Versie 2 (geldigOp 5 maart, bekendOp nu).
- *Wat dachten we op 6 maart dat de omschrijving was?* Versie 1 (bekendOp 6 maart).
- *Sinds wanneer was de zaak opgeschort?* 14 maart, maar tot 20 maart dachten we 15 maart.

## 11. Voorgestelde vervolgstappen

1. Beslispunten B1 tot en met B6 doornemen; die bepalen de vorm van de resources.
2. Het model uitwerken als machine-leesbare definitie (bijvoorbeeld in de GGM-vorm of als OpenAPI-componenten) zodat de mapping in hoofdstuk 6 te toetsen is.
3. Een representatieve zaak (bijvoorbeeld melding openbare ruimte uit de tutorial) end-to-end modelleren en door de invarianten van hoofdstuk 7 halen.

## Bronnen

- [ImZTC](https://vng-realisatie.github.io/ImZTC/) en het informatiemodel v2.1 (PDF in de repository)
- [RGBZ](https://vng-realisatie.github.io/RGBZ/), RGBZ 1.0 en het 2.0-concept (PDF's in de repository)
- [GEMMA Zaken](https://vng-realisatie.github.io/gemma-zaken/) en de pagina [Zaken](https://vng-realisatie.github.io/gemma-zaken/standaard/zaken/)
- OpenAPI-specificaties ZRC 1.5.1, ZTC 1.3.2, DRC 1.6.0 en BRC 1.0.2 uit de repository `VNG-Realisatie/gemma-zaken`
- Gemeentelijk Gegevensmodel, model *Kern RGBZ* (lokaal in `C:\VNG\ggm`)
