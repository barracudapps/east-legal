# EAST — Privacybeleid

_Laatst bijgewerkt: 1 december 2026_

Dit beleid legt uit hoe persoonsgegevens worden verwerkt wanneer u de
EAST-applicatie (Android, iOS, macOS, Windows, Linux) en de bijbehorende
diensten gebruikt. Het geldt voor iedereen die EAST gebruikt: **Avonturiers**
(spelers) en **Sfinxen** (geverifieerde volwassen makers die enigma's
publiceren).

We hebben geprobeerd het kort en concreet te houden. Is iets niet duidelijk,
schrijf ons dan op **contact@barracudapps.com**.

## 1. Wie is verantwoordelijk voor uw gegevens

De verwerkingsverantwoordelijke is:

**Barracud'Apps SRL**
Place de l'Université 16/404, 1348 Louvain-la-Neuve, België
Ondernemings- / btw-nummer: BE0713756187
Contact (privacy en support): contact@barracudapps.com

Barracud'Apps SRL heeft geen functionaris voor gegevensbescherming aangesteld,
omdat dit niet verplicht is; het privacycontact hierboven behandelt alle
verzoeken.

## 2. Welke gegevens we verzamelen

| Categorie | Gegevens | Bron | Wie |
|---|---|---|---|
| Account | E-mailadres, wachtwoord (door Firebase Authentication enkel als hash bewaard), technische gebruikers-ID, weergavenaam, optionele avatar, taal, land, bevestiging dat u meerderjarig bent (uw geboortedatum wordt niet bewaard) | U | Iedereen |
| Gastaccount | Een technische gebruikers-ID, bevestiging dat u meerderjarig bent en uw land (uw geboortedatum wordt niet bewaard), als u speelt zonder account | Gegenereerd | Gasten |
| Spelverloop | Gestarte en opgeloste enigma's, huidige stap, aantal en tijdstip van pogingen, ontgrendelde hints, manier waarop toegang werd verkregen (gratis, advertentie, pas, aankoop), overwinningen, favoriete enigma's, beoordelingen die u geeft, uw uitnodigingscode en de vrienden die zich ermee inschreven | Gegenereerd door uw gebruik | Avonturiers |
| Antwoorden | De tekstantwoorden en codes die u indient. De app verstuurt enkel een vingerafdruk (hash) van elk antwoord, die onze database vergelijkt met de opgeslagen vingerafdrukken van de verwachte antwoorden; het antwoord dat u hebt ingetypt, wordt niet bewaard | U | Avonturiers |
| **Precieze locatie** | De gps-positie van uw toestel, **enkel terwijl u een gelokaliseerde stap speelt**, om na te gaan of u de doelzone hebt bereikt | Uw toestel, met uw toestemming | Avonturiers die fysieke enigma's spelen |
| Inhoud | Enigma's, stappen, afbeeldingen, beschrijvingen van beloningen, zones op de kaart, berichten aan support, meldingen van inhoud | U | Vooral Sfinxen |
| Identiteitsdocumenten | Foto's van een identiteitsdocument (voorkant en, indien nodig, achterkant) en een selfie. **Verwijderd zodra een beheerder een beslissing heeft genomen** (zie punt 2.2) | U | Personen die vragen om Sfinx te worden |
| Resultaat van de identiteitsverificatie | Status (in behandeling, geverifieerd, geweigerd, minderjarig), land en, als u die opgeeft, regio, geboortedatum, datum van de aanvraag en van de beoordeling, beoordelende beheerder, opmerking bij de beoordeling | U, gegenereerd | Personen die vragen om Sfinx te worden |
| Uitbetalingen en belastingen | Naam van de rekeninghouder en IBAN van uw bankrekening, of die gecontroleerd zijn, saldo en inkomsten, uitbetalingsverzoeken en uitgevoerde overschrijvingen; en, als de Europese DAC7-regels van toepassing zijn, de gegevens die we moeten rapporteren (naam, adres, geboortedatum, fiscaal identificatienummer, identificatie van de bankrekening, inkomsten en vergoedingen per kwartaal), die we bij u opvragen | U, gegenereerd | Sfinxen die uitbetalingen ontvangen |
| Aankopen | Gekocht product, prijs, munteenheid, land van uw store-account, datum, transactiereferentie van de store en het aankoopbewijs (receipt) of de token die de store uitgeeft, verificatie- en terugbetalingsstatus. Kaartgegevens worden verwerkt door Apple of Google en komen nooit bij ons terecht. | Stores, uw toestel | Kopers (Android, iOS, macOS) |
| Inkomstenregister | Boekhoudkundige boekingen voor elke inkomstengebeurtenis (publicatievergoeding, advertentieweergave, pas, hintpakket, uitbetaling, terugbetaling), eenmaal per maand berekend en gekoppeld aan een enigma en aan gebruikers-ID's | Gegenereerd | Iedereen die inkomsten genereert |
| Advertenties | Advertentie-ID (enkel gebruikt voor gepersonaliseerde advertenties als u die hebt aanvaard en uw toestel het toelaat), installatie-ID van Unity, IP-adres, toestel- en app-informatie, interacties met advertenties (weergave, volledig bekeken, klikken), uw toestemmingskeuze, uw technische gebruikers-ID (om de beloning voor een volledig bekeken video te bevestigen) | Unity Ads (Unity Technologies), uw toestel | Android- en iOS-gebruikers die advertenties bekijken |
| Technisch en beveiliging | IP-adres, toestelmodel en besturingssysteem, app-versie, technische logs die onze hostingprovider bijhoudt | Uw toestel, Google | Iedereen |

We **verkopen** uw persoonsgegevens **niet**, we bouwen geen geschiedenis van
uw verplaatsingen op en we gebruiken op het moment van deze update geen
analysetrackers van derden in de app. Verandert dat, dan wordt dit beleid eerst
aangepast.

### 2.1 Locatie in detail

* EAST vraagt de locatietoestemming **enkel "tijdens gebruik van de app"**. De
  app vraagt nooit locatietoegang op de achtergrond.
* Uw positie wordt enkel uitgelezen terwijl een gelokaliseerde stap op het
  scherm open staat, en wordt pas naar onze servers gestuurd wanneer u vraagt
  die stap te valideren. Onze database vergelijkt ze met het verborgen doel en
  antwoordt "bereikt" of "nog niet".
* Uw positie wordt niet bewaard in uw profiel of voortgang. Enkel de positie
  van uw **laatste** validatiepoging voor een enigma wordt bewaard, in een
  technisch pogingsrecord dat dient om de stap te controleren en het aantal
  pogingen te beperken; ze wordt vervangen bij uw volgende poging. Het
  resultaat (stap gevalideerd, tijdstip van de poging) wordt bij uw voortgang
  bewaard.
* U kunt de toestemming op elk moment weigeren of intrekken in de instellingen
  van uw toestel. U kunt dan nog steeds online enigma's en tekststappen spelen.
* De zones van enigma's op de kaart zijn vervaagde zones die de Sfinx kiest,
  niet de positie van andere spelers.

### 2.2 Identiteitsverificatie van Sfinxen

Om spelers te beschermen mogen enkel volwassenen enigma's publiceren en geld
ontvangen. Wanneer u kiest voor *Sfinx worden*, vraagt de app naar uw land
(en, optioneel, uw regio), uw geboortedatum, foto's van een identiteitsdocument
(voorkant en, indien nodig, achterkant) en een selfie.

* De foto's worden geüpload naar onze bestandsopslag (Google Cloud Storage, in
  Europa). **Enkel beheerders van EAST kunnen ze openen**: de toegang wordt
  beperkt door beveiligingsregels en geen enkele andere gebruiker kan ze zien.
* Een beheerder controleert **manueel** of het document overeenstemt met de
  selfie en met de gegevens die u hebt ingevuld, en of u de
  meerderjarigheidsleeftijd in uw land hebt bereikt. Er wordt geen
  geautomatiseerde gezichtsherkenning gebruikt.
* **De foto's worden verwijderd zodra de beslissing is genomen** (geverifieerd,
  geweigerd of minderjarig). We bewaren enkel het resultaat: status, land (en
  regio), geboortedatum en de datum van de beoordeling, zodat we kunnen
  aantonen dat de Sfinx-rol en eventuele uitbetalingen naar een geverifieerde
  volwassene gingen.
* Identiteitsdocumenten zijn geen "bijzondere categorieën" van gegevens in de
  zin van de AVG, maar we behandelen ze als gevoelig: ze worden nooit gedeeld,
  nooit voor iets anders gebruikt en versleuteld tijdens de overdracht en in
  rust.
* Wordt uw aanvraag geweigerd, dan krijgt u te horen waarom en kunt u een
  nieuwe aanvraag indienen of de beslissing betwisten door te schrijven naar
  contact@barracudapps.com.

### 2.3 Beloningen

Wanneer u een enigma wint, kan uw weergavenaam als winnaar worden getoond. Om
de beloning te leveren, brengen we u in contact met de Sfinx die het enigma
heeft georganiseerd en delen we met hem of haar enkel wat nodig is voor de
levering en wat u bereid bent te verstrekken (bijvoorbeeld een naam en een
post- of e-mailadres). De Sfinx gebruikt deze gegevens vervolgens als
zelfstandige verwerkingsverantwoordelijke, uitsluitend om de beloning te
leveren.

## 3. Waarom we uw gegevens gebruiken en op welke rechtsgrond

| Doel | Gegevens | Rechtsgrond (AVG) |
|---|---|---|
| Uw account aanmaken en beheren, u laten spelen, uw voortgang bewaren, antwoorden controleren, hints onthullen | Account, spelverloop, antwoorden | Uitvoering van de overeenkomst (art. 6, lid 1, b)) |
| Een gelokaliseerde stap controleren | Precieze locatie | Uitvoering van de overeenkomst (art. 6, lid 1, b)), met de toestemming die u op uw toestel verleent; u kunt die op elk moment weigeren |
| De identiteit van een Sfinx nagaan en controleren of die meerderjarig is | Identiteitsdocumenten, resultaat van de identiteitsverificatie | Op uw verzoek genomen maatregelen vóór het sluiten van de Sfinx-overeenkomst en uitvoering van die overeenkomst (art. 6, lid 1, b)); wettelijke verplichting om te verhinderen dat minderjarigen betaalde inhoud publiceren en geld ontvangen, en om fraude te voorkomen (art. 6, lid 1, c)) |
| Enigma's publiceren en modereren, meldingen behandelen | Inhoud, account | Uitvoering van de overeenkomst; gerechtvaardigd belang bij een veilig platform; wettelijke verplichtingen onder de Europese digitaledienstenverordening (art. 6, lid 1, b), f), c)) |
| Passen, hintpakketten, abonnementen en publicatievergoedingen verkopen | Aankopen | Uitvoering van de overeenkomst (art. 6, lid 1, b)) |
| Het aandeel van de Sfinx berekenen en per bankoverschrijving uitbetalen, na controle dat de bankrekening toebehoort aan de geverifieerde Sfinx | Register, uitbetalingen, resultaat van de identiteitsverificatie | Uitvoering van de overeenkomst (art. 6, lid 1, b)); wettelijke verplichting om fraude te voorkomen (art. 6, lid 1, c)) |
| Boekhouding voeren, rapporteren aan de belastingdienst (DAC7) | Register, aankopen, uitbetalingen en fiscale gegevens | Wettelijke verplichting (art. 6, lid 1, c)) |
| Beloonde advertenties tonen | Advertenties, technisch | Uitvoering van de overeenkomst voor de advertentie die u kiest te bekijken; **toestemming** voor gepersonaliseerde advertenties en voor het opslaan of uitlezen van informatie op uw toestel waar vereist (art. 6, lid 1, a), ePrivacy-regels). Voor niet-gepersonaliseerde advertenties steunt Unity op zijn eigen gerechtvaardigde belangen (zie punt 4) |
| Aankopen toetsen aan de rapporten van Google Play en de App Store voordat een aandeel aan een Sfinx wordt toegekend | Aankopen, register | Gerechtvaardigd belang bij fraudepreventie (art. 6, lid 1, f)) |
| De dienst beveiligen, valsspelen en misbruik voorkomen (beveiligingsregels, limieten op pogingen) | Technisch, spelverloop | Gerechtvaardigd belang (art. 6, lid 1, f)) |
| Een beloning aan de winnaar leveren | Contactgegevens die u verstrekt | Uitvoering van de overeenkomst (art. 6, lid 1, b)) |
| Uw vragen beantwoorden | Supportberichten | Gerechtvaardigd belang; wettelijke verplichting voor verzoeken over gegevensbescherming |
| Onze rechten verdedigen in een geschil | Relevante gegevens | Gerechtvaardigd belang (art. 6, lid 1, f)) |

Wanneer we ons op gerechtvaardigd belang baseren, kunt u bezwaar maken (zie
punt 7).

## 4. Advertenties en toestemming

EAST toont **enkel beloonde advertenties wanneer u ervoor kiest** er een te
bekijken (om een enigma of een hint gratis te ontgrendelen). Advertenties
worden geleverd door **Unity Ads**, een dienst van Unity Technologies (enkel
op Android en iOS; er zijn geen advertenties op desktop).

* **Onze eigen toestemmingsvraag.** Vóór uw eerste beloonde video vraagt EAST
  of u **gepersonaliseerde advertenties** aanvaardt, dat wil zeggen
  advertenties die op basis van de advertentie-ID van uw toestel op uw
  interesses worden afgestemd. U kunt *Accepteren* of *Weigeren* antwoorden.
  EAST gebruikt het IAB Transparency & Consent Framework niet, en ook geen
  andere toestemmingstool van derden.
* **Waar uw keuze wordt bewaard.** Uw antwoord wordt **enkel op uw toestel**
  opgeslagen en als toestemmingssignaal in de zin van de AVG doorgegeven aan
  de Unity Ads-SDK. Zolang u niet hebt geantwoord, meldt EAST aan Unity dat u
  **geen** toestemming hebt gegeven, zodat enkel niet-gepersonaliseerde
  advertenties kunnen worden getoond. EAST meldt Unity ook dat zijn gebruikers
  een leeftijdscontrole hebben doorlopen (de app is voorbehouden aan
  volwassenen, zie punt 8).
* **Weigert u**, dan krijgt u nog steeds beloonde video's, maar die zijn niet
  gepersonaliseerd. Unity kan toch beperkte gegevens verwerken (uw IP-adres,
  bijvoorbeeld om de advertentie af te stemmen op uw regio, een installatie-ID
  van Unity, toestel- en app-informatie en de technische gebruikers-ID die
  EAST doorgeeft om de beloning te bevestigen) om contextuele advertenties te
  tonen, te beperken hoe vaak dezelfde advertentie verschijnt, fraude te
  voorkomen en de weergave van advertenties te meten, zoals beschreven in het
  privacybeleid van Unity. Unity verricht deze verwerkingen onder zijn eigen
  verantwoordelijkheid.
* **U kunt uw keuze altijd wijzigen** via **Profiel → Privacykeuzes voor
  advertenties**. De nieuwe keuze geldt voor de volgende advertenties; het
  intrekken van uw toestemming doet geen afbreuk aan de rechtmatigheid van de
  verwerking daarvóór.
* **In elke Unity-advertentie** kunt u ook op het pictogram **Data Privacy**
  tikken om te zien welke gegevens Unity voor deze app over uw toestel bewaart
  en uw keuzes rechtstreeks bij Unity te maken. Voor elk ander verzoek aan
  Unity (inzage, wissing, bezwaar) schrijft u naar **DPO@unity3d.com**
  (contactpunt in de EU: Unity Technologies ApS, Niels Hemmingsens Gade 24,
  1153 Kopenhagen, Denemarken).
* Op iOS vraagt EAST geen toestemming via App Tracking Transparency; de
  advertentie-ID van uw iPhone of iPad wordt dus niet ter beschikking gesteld
  van Unity.

Gebruik van gegevens door Unity:
[privacybeleid van Unity voor spelers en app-gebruikers](https://unity.com/legal/game-player-and-app-user-privacy-policy) (in het Engels).

## 5. Wie uw gegevens ontvangt

We werken met de volgende dienstverleners. Verwerkers handelen enkel op onze
instructies, op basis van een verwerkersovereenkomst.

| Ontvanger | Rol | Waarvoor | Locatie en waarborg bij doorgifte |
|---|---|---|---|
| Google Ireland Ltd / Google LLC — Firebase (Authentication, Cloud Firestore, Cloud Storage) | Verwerker | Hosting, database, authenticatie, bestandsopslag (inclusief foto's van identiteitsdocumenten tot de beoordeling) | Database in de regio **europe-west1 (België)**, bestanden in Cloud Storage in **Europa (europe-west)**. Mogelijke toegang vanuit de VS: EU-VS Data Privacy Framework (Google LLC is gecertificeerd) en modelcontractbepalingen |
| Unity Technologies SF (Verenigde Staten), met Unity Technologies ApS (Kopenhagen, Denemarken) als contactpunt in de EU — Unity Ads | Zelfstandige verwerkingsverantwoordelijke | Beloonde advertenties tonen en meten (enkel gepersonaliseerd met uw toestemming), advertentiefraude voorkomen, bevestigen dat een video volledig werd bekeken | Verenigde Staten: door de Europese Commissie vastgestelde modelcontractbepalingen (volgens het privacybeleid van Unity) |
| Apple Distribution International Ltd, Google Commerce Ltd | Zelfstandige verwerkingsverantwoordelijken | In-app-aankopen en abonnementen als verkoper (merchant of record) | Hun eigen privacybeleid |
| Onze bank — [bank te bevestigen] | Zelfstandige verwerkingsverantwoordelijke voor haar eigen bankverplichtingen | Uitvoering van uitbetalingen aan Sfinxen per SEPA-overschrijving (ontvangt de naam van de rekeninghouder, het IBAN, het bedrag en de referentie) | EU (SEPA) |
| Leverancier van kaarttegels (ingesteld in de app) | Verwerker / ontvanger van technische gegevens | Weergave van de kaart (ontvangt uw IP-adres en het gevraagde kaartgebied) | Vermeld in het scherm "Over" in de app; wordt vóór de lancering hier opgenomen |
| De Sfinx die een enigma organiseerde dat u hebt gewonnen | Zelfstandige verwerkingsverantwoordelijke | Levering van uw beloning | Doorgaans in de EU; de Sfinx moet de AVG naleven |
| Belgische belastingadministratie (FOD Financiën / SPF Finances) en andere bevoegde autoriteiten | Zelfstandige verwerkingsverantwoordelijken | DAC7-rapportering, wettelijke verzoeken | België / EU |
| Onze boekhouder en juridische adviseurs | Gebonden door beroepsgeheim | Boekhouding, juridische naleving | België |

Als we nieuwe verwerkers inschakelen (bv. een betaaldienstverlener), wordt dit
beleid vooraf bijgewerkt.

Openbare informatie: uw weergavenaam, avatar en aantal opgeloste enigma's, de
enigma's die u als Sfinx publiceert, en uw naam als winnaar van een enigma zijn
zichtbaar voor andere gebruikers.

## 6. Hoe lang we gegevens bewaren

| Gegevens | Bewaartermijn |
|---|---|
| Account, profiel, spelverloop | Zolang uw account bestaat. Verwijderd binnen 30 dagen nadat u uw account hebt verwijderd |
| Inactieve gastaccounts | Verwijderd na 12 maanden zonder gebruik |
| Precieze locatie | Enkel de positie van uw laatste poging per enigma, vervangen bij elke nieuwe poging |
| Resultaat van de identiteitsverificatie (status, land, regio, geboortedatum, datum van de beoordeling) | Zolang uw Sfinx-account bestaat, daarna 5 jaar na het einde van de relatie om aan te tonen dat uitbetalingen aan een geverifieerde volwassene werden gedaan (praktijk inzake witwasbestrijding) — _te valideren met een jurist_ |
| Identiteitsdocumenten (foto's van het document, selfie) | Verwijderd zodra een beheerder over uw aanvraag heeft beslist |
| Bankgegevens (naam van de rekeninghouder, IBAN) | Zolang u Sfinx bent; uitgevoerde overschrijvingen blijven in de boekhoudkundige gegevens hieronder |
| Inkomstenregister, facturen, aankoop- en uitbetalingsgegevens | **10 jaar** na het einde van het boekjaar (Belgisch boekhoudrecht). Bij verwijdering van het account worden de registerboekingen bewaard, maar geanonimiseerd waar de wet dat toelaat |
| DAC7-gegevens | Zolang vereist door de DAC7-regels (tussen 5 en 10 jaar) |
| Gepubliceerde enigma's | Zolang ze gepubliceerd zijn en tot 12 maanden na afloop, daarna geanonimiseerd; namen van winnaars kunnen in de openbare geschiedenis van een enigma blijven staan, tenzij u ons vraagt ze te verwijderen |
| Supportberichten en meldingen | 3 jaar na het laatste contact |
| Contactgegevens van de winnaar voor een beloning (gedeeld met de Sfinx van het raadsel) | Tot 12 maanden nadat de beloning als ontvangen of verstuurd is gemarkeerd |
| Server- en beveiligingslogs | 30 dagen (tot 1 jaar bij beveiligingsincidenten) |
| Toestemmingskeuze voor advertenties | Enkel op uw toestel bewaard (en doorgegeven aan de Unity Ads-SDK) tot u ze wijzigt of de app verwijdert. Gegevens die Unity bewaart: zie het privacybeleid van Unity |

## 7. Uw rechten

Onder de AVG hebt u het recht op:

* **inzage** in uw gegevens en een kopie ervan;
* **rectificatie** van onjuiste gegevens (de meeste kunt u in de app wijzigen);
* **wissing** van uw gegevens ("recht op vergetelheid");
* **beperking** van de verwerking;
* **overdraagbaarheid** van gegevens (de gegevens die u hebt verstrekt
  ontvangen in een machineleesbaar formaat);
* **bezwaar** tegen verwerking op basis van gerechtvaardigd belang;
* het op elk moment **intrekken van uw toestemming**, zonder dat dit de eerder
  uitgevoerde verwerking aantast;
* niet onderworpen te worden aan een uitsluitend op geautomatiseerde
  verwerking gebaseerde beslissing (we nemen zulke beslissingen niet:
  aanvragen om Sfinx te worden, worden door een mens beoordeeld, zie punt 2.2).

Stuur uw verzoek naar **contact@barracudapps.com** vanaf het e-mailadres dat
aan uw account is gekoppeld. We antwoorden binnen één maand (verlengbaar met
twee maanden voor complexe verzoeken). We kunnen u om informatie vragen om uw
identiteit te bevestigen.

### Uw account verwijderen

U kunt uw account op elk moment verwijderen:

* **in de app**: *Profiel → Instellingen → Mijn account verwijderen*; of
* **per e-mail**: schrijf naar contact@barracudapps.com vanaf het e-mailadres
  van uw account met als onderwerp "Mijn account verwijderen".

Verwijdering wist uw profiel, voortgang, concepten van inhoud en
aanmeldgegevens. We bewaren, waar mogelijk geanonimiseerd, de boekhoudkundige
en fiscale gegevens die we wettelijk moeten bijhouden (punt 6). Bent u een
Sfinx met een positief saldo, dan betalen we eerst elk beschikbaar bedrag boven
het minimum uit of vragen we u hoe u wilt verdergaan; lopende enigma's worden
beëindigd en hun spelers worden op de hoogte gebracht.

### Klachten

U kunt een klacht indienen bij de Belgische toezichthoudende autoriteit:

**Gegevensbeschermingsautoriteit (GBA)**
Drukpersstraat 35, 1000 Brussel, België
contact@apd-gba.be — www.gegevensbeschermingsautoriteit.be

of bij de autoriteit van het EU-land waar u woont of werkt. We stellen het op
prijs als u ons eerst de kans geeft uw bezorgdheid weg te nemen.

## 8. Kinderen

* EAST is voorbehouden aan **volwassenen**: u moet in uw land meerderjarig
  zijn, en **minstens 18 jaar oud**, om EAST te gebruiken, met een account of
  als gast.
* De app vraagt uw geboortedatum één keer, bij de eerste start. We bewaren die
  niet: we houden enkel bij dat u meerderjarig bent, en uw land.
* Bent u jonger, dan wordt uw account **onmiddellijk verwijderd**.
* **Sfinxen zijn volwassenen** van wie ons team de identiteit controleert aan
  de hand van een identiteitsdocument.
* Denkt u dat een minderjarige ons persoonsgegevens heeft bezorgd, neem dan
  contact met ons op via contact@barracudapps.com; we verwijderen ze.

## 9. Beveiliging

Gegevens worden versleuteld tijdens de overdracht (TLS) en in rust door onze
hostingprovider. Verwachte antwoorden worden enkel als vingerafdrukken (hashes)
bewaard en kunnen, net als doellocaties, nooit door spelers worden gelezen. De
beveiligingsregels van de database en van de bestandsopslag bepalen wie welk
gegeven mag lezen: foto's van identiteitsdocumenten kunnen enkel door
beheerders van EAST worden geopend en worden na de beoordeling verwijderd;
bankgegevens kunnen enkel door hun eigenaar en door beheerders van EAST worden
gelezen. Toegang tot productiegegevens is beperkt tot de personen die ze nodig
hebben en beschermd met sterke authenticatie. Bij een datalek dat waarschijnlijk
een risico voor u inhoudt, brengen we de autoriteit en, waar vereist, u op de
hoogte.

## 10. Wijzigingen

We kunnen dit beleid bijwerken, bijvoorbeeld wanneer we een functie toevoegen.
We tonen de nieuwe versie in de app en informeren u bij belangrijke
wijzigingen vooraleer ze van toepassing worden. De datum bovenaan geeft altijd
de laatste versie aan.

## 11. Contact

Barracud'Apps SRL — Place de l'Université 16/404, 1348 Louvain-la-Neuve, België
contact@barracudapps.com
