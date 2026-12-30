---
titel: Connector intake
systeem: Dynamics 365 CE
type: Target
niet_in_intake: isdisabled
---

# Inleiding

Dit document beschrijft de benodigde informatie voor het configureren van de connector in HelloID. Lees het document door en beantwoord de vragen door de geel gemarkeerde velden in te vullen.

# Invullen van het intakedocument

In dit document staat aangegeven wat de connector in het doelsysteem kan en welke gegevens ervoor nodig zijn.

# Connectiegegevens

Vul in de gele velden de gevraagde waarden in.

| Instelling | Beschrijving | Waarde | Voorbeeld/Advies |
| --- | --- | --- | --- |
| Client ID | Client ID van de App Registration | ✏️ | |
| Tenant ID | Tenant ID van de omgeving | ✏️ | |
| BaseUrl | URL van de Dynamics-instantie | ✏️ | |
| Client Secret | Secret van de App Registration | **Niet hier invullen** | Plak het secret op de eerste implementatiedag zelf in HelloID. |

<!-- pagina-einde -->

# Algemene informatie

De Microsoft Dynamics 365 CE-connector is een PowerShell v2-doelconnector die via de Dynamics Web API gebruikersaccounts beheert. Authenticatie gaat via een App Registration in Entra ID. De correlatie gaat op het externe ID van de persoon tegen `hda_personnelnumber`, en de manager wordt automatisch gevuld. Naast accounts ondersteunt de connector beveiligingsrollen en een bookable resource (voor planning en urenregistratie) als permissies. Standaard kunnen geen rollen worden toegekend aan geblokkeerde accounts. Hiervoor moet in Dynamics de instelling *AllowRoleAssignmentOnDisabledUsers* aan staan.

## Ondersteunde acties

- **Aanmaken en bijwerken:** Ja
- **Activeren en blokkeren:** Ja
- **Verwijderen:** Nee, de API biedt geen verwijderactie. Daarom kan ook via reconciliation niet worden verwijderd.

## Naamgeneratie

### Voorkeur naamgebruik

Vanuit het HR-systeem wordt de naamvoorkeur van de medewerker meegegeven. Aan de hand daarvan bepalen we of de medewerker alleen de geboortenaam gebruikt, of een combinatie van de geboortenaam en partnernaam. Binnen HelloID hanteren wij standaard vier naamvoorkeuren:

- B: Geboortenaam
- BP: Geboortenaam – Partnernaam
- P: Partnernaam
- PB: Partnernaam – Geboortenaam

<!-- pagina-einde -->

### Specifieke naamgeneratie

Geef hier aan hoe HelloID de naamgeneratie moet toepassen. Pas het formaat aan met de voorbeelden in onderstaande tabellen.

**Voorbeeldgegevens:**

| | |
| --- | --- |
| Voornamen | **Hendrika Cornelia** |
| Roepnaam | **Janine** |
| Initialen | **H.C.** |
| Geboorte tussenvoegsels | **van den** |
| Geboorteachternaam (B) | **Boele** |
| Partner tussenvoegsels | **de** |
| Partnerachternaam (P) | **Vries** |

**LastName**

| P/B | Klantspecifiek | Voorbeeld |
| --- | --- | --- |
| B | ✏️ | Boele |
| BP | ✏️ | Boele – de Vries |
| P | ✏️ | Vries |
| PB | ✏️ | Vries – van den Boele |

Indien de bovenstaande gegevens leeg blijven, dan wordt de conventie van het AD-account aangehouden.

<!-- pagina-einde -->

### Welke velden moet HelloID hernoemen bij een update?

Een update is een speciale stap in een enforcement. Een update treedt op wanneer aan ten minste één van de voorwaarden is voldaan. De voorwaarden zijn terug te vinden op [docs.helloid.com](https://docs.helloid.com/en/provisioning/enforcement.html#update-10855). Wanneer een update plaatsvindt zal HelloID alle velden bijwerken die gekenmerkt zijn om te mogen bijwerken. In onderstaande tabel staan de velden die op basis van een naamvoorkeur zijn samengesteld.

| Naam | Hernoemen (Ja/Nee) | Advies/Best practice |
| --- | --- | --- |
| FirstName | ✏️ | **Ja** |
| LastName | ✏️ | **Ja** |
| DomainName | ✏️ | **Ja** |
| InternalEmailAddress | ✏️ | **Ja** |
| BusinessUnitId | ✏️ | **Ja** |

<!-- pagina-einde -->

### Attributen

#### Uitleg

In dit hoofdstuk wordt vastgelegd welke velden binnen de connector worden gebruikt, en wat de herkomst is van de bijbehorende waarden. Dit kan een vaste tekstwaarde zijn, of een verwijzing naar een veld uit het gekoppelde bronsysteem. Vermeld in dat geval de exacte veldnaam uit de bron, zodat deze correct meegenomen kan worden in de mapping.

Indien nodig kan aanvullende logica toegepast worden om veldwaarden dynamisch te berekenen. Gebruik alleen de attributen die relevant zijn voor de organisatie.

**Toepassing van attributen bij acties**

In principe worden attributen alleen gebruikt bij het aanmaken of bijwerken van een medewerker. Mocht er bij het activeren of blokkeren van accounts extra informatie gewijzigd moeten worden, geef dit dan aan in de kolom *Toelichting* van de mapping-tabel.

#### Mapping

| Attribuut | Bronveld | Toelichting/voorbeeld | Update ja/nee |
| --- | --- | --- | --- |
| FirstName | ✏️ Person.Name.NickName | | ✏️ |
| LastName | ✏️ | Zie Specifieke naamgeneratie | ✏️ |
| hda_personnelnumber | ✏️ Person.ExternalId | Correlatieveld | ✏️ |
| InternalEmailAddress | ✏️ AD-mailadres | | ✏️ |
| DomainName | ✏️ AD UserPrincipalName | | ✏️ |
| Address1_telephone1 | ✏️ Person.Contact.Business.Phone.Fixed | | ✏️ |
| BusinessUnitId | ✏️ Vaste waarde | Object-ID van de business unit | ✏️ |
| parentsystemuserid | ✏️ Manager uit het primaire contract | De connector zoekt het Dynamics-ID van de manager op | ✏️ |
| Test1 | ✏️ | Testveld | ✏️ |
| Test2 | ✏️ | Testveld | ✏️ |
| Test3 | ✏️ | Testveld | ✏️ |

## Permissies

In HelloID is het mogelijk om permissies uit te delen via de Business Rules. In een Business Rule geef je via het filter aan welke personen recht hebben op de entitlements. Geef in onderstaande tabel op welke medewerkers welke permissies moeten krijgen.

#### Mapping permissies

| Filter op HR-attribuut | Filterwaarde/condition | Permissie/entitlement |
| --- | --- | --- |
| Bijv. Afdeling | Bijv. Afdeling 1 met code 12345 | Bijv. Groep A, Groep B |
| ✏️ | ✏️ | ✏️ |
| ✏️ | ✏️ | ✏️ |

<!-- pagina-einde -->

# Checklist

Gebruik deze checklist om te controleren of alles volledig is.

| Onderdeel | Gereed (Ja/Nee) |
| --- | --- |
| Het intakedocument is ingevuld | ✏️ |
| De App Registration is aangemaakt en het client secret ligt klaar | ✏️ |
