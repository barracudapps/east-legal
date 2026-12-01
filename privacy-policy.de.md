# EAST — Datenschutzerklärung

_Zuletzt aktualisiert: 1. Dezember 2026_

Diese Erklärung beschreibt, wie personenbezogene Daten verarbeitet werden, wenn
Sie die Anwendung EAST (Android, iOS, macOS, Windows, Linux) und die damit
verbundenen Dienste nutzen. Sie gilt für alle Nutzerinnen und Nutzer von EAST:
**Abenteurer** (Spielende) und **Sphinxe** (verifizierte volljährige
Erstellerinnen und Ersteller, die Rätsel – „Enigmas“ – veröffentlichen).

Wir haben versucht, sie kurz und konkret zu halten. Wenn etwas unklar ist,
schreiben Sie uns an **contact@barracudapps.com**.

## 1. Wer für Ihre Daten verantwortlich ist

Verantwortlicher im Sinne der DSGVO ist:

**Barracud'Apps SRL**
Place de l'Université 16/404, 1348 Louvain-la-Neuve, Belgien
Unternehmens- / USt-IdNr.: BE0713756187
Kontakt (Datenschutz und Support): contact@barracudapps.com

Barracud'Apps SRL hat keinen Datenschutzbeauftragten benannt, da hierzu keine
Pflicht besteht; der oben genannte Datenschutzkontakt bearbeitet alle
Anfragen.

## 2. Welche Daten wir erheben

| Kategorie | Daten | Quelle | Betroffene |
|---|---|---|---|
| Konto | E-Mail-Adresse, Passwort (von Firebase Authentication nur als Hash gespeichert), technische Nutzer-ID, Anzeigename, optionaler Avatar, Sprache, Land, Bestätigung, dass Sie volljährig sind (Ihr Geburtsdatum wird nicht gespeichert) | Sie | Alle |
| Gastkonto | Eine technische Nutzer-ID, die Bestätigung, dass Sie volljährig sind, und Ihr Land (Ihr Geburtsdatum wird nicht gespeichert), wenn Sie ohne Konto spielen | Erzeugt | Gäste |
| Spielverlauf | Begonnene und gelöste Enigmas, aktueller Schritt, Anzahl und Zeitpunkt der Versuche, freigeschaltete Hinweise, Art des Zugangs (kostenlos, Werbung, Pass, Kauf), Siege, Lieblings-Enigmas, Ihre Bewertungen, Ihr Einladungscode und die damit angemeldeten Freunde | Durch Ihre Nutzung erzeugt | Abenteurer |
| Antworten | Die von Ihnen eingereichten Textantworten und Codes. Die App sendet nur einen Fingerabdruck (Hash) jeder Antwort, den unsere Datenbank mit den gespeicherten Fingerabdrücken der erwarteten Antworten vergleicht; die von Ihnen eingegebene Antwort wird nicht gespeichert | Sie | Abenteurer |
| **Genauer Standort** | Die GPS-Position Ihres Geräts, **nur während Sie einen ortsgebundenen Schritt spielen**, um zu prüfen, ob Sie den Zielbereich erreicht haben | Ihr Gerät, mit Ihrer Erlaubnis | Abenteurer, die physische Enigmas spielen |
| Inhalte | Enigmas, Schritte, Bilder, Beschreibungen von Belohnungen, Bereiche auf der Karte, Nachrichten an den Support, Meldungen von Inhalten | Sie | Überwiegend Sphinxe |
| Ausweisdokumente | Fotos eines Ausweisdokuments (Vorderseite und, falls erforderlich, Rückseite) und ein Selfie. **Gelöscht, sobald eine Administratorin oder ein Administrator eine Entscheidung getroffen hat** (siehe Abschnitt 2.2) | Sie | Personen, die beantragen, Sphinx zu werden |
| Ergebnis der Identitätsprüfung | Status (ausstehend, verifiziert, abgelehnt, minderjährig), Land und, sofern Sie sie angeben, Region, Geburtsdatum, Datum des Antrags und der Prüfung, prüfende Administratorin bzw. prüfender Administrator, Prüfvermerk | Sie, erzeugt | Personen, die beantragen, Sphinx zu werden |
| Auszahlungen und Steuern | Name des Kontoinhabers und IBAN Ihres Bankkontos, ob diese geprüft wurden, Guthaben und Einnahmen, Auszahlungsanträge und ausgeführte Überweisungen; sowie, sofern die EU-Vorschriften DAC7 anwendbar sind, die Daten, die wir melden müssen (Name, Anschrift, Geburtsdatum, Steueridentifikationsnummer, Kennung des Bankkontos, Einnahmen und Gebühren pro Quartal), die wir bei Ihnen erfragen | Sie, erzeugt | Sphinxe, die Auszahlungen erhalten |
| Käufe | Gekauftes Produkt, Preis, Währung, Land Ihres Store-Kontos, Datum, Transaktionsreferenz des Stores sowie der vom Store ausgestellte Kaufbeleg bzw. das Kauf-Token, Prüf- und Erstattungsstatus. Kartendaten werden von Apple oder Google verarbeitet und erreichen uns nie. | Stores, Ihr Gerät | Käufer (Android, iOS, macOS) |
| Einnahmenjournal | Buchungen für jedes Einnahmeereignis (Veröffentlichungsgebühr, Werbeansicht, Pass, Hinweispaket, Auszahlung, Erstattung), einmal im Monat berechnet und mit einem Enigma und mit Nutzer-IDs verknüpft | Erzeugt | Alle, die Einnahmen erzeugen |
| Werbung | Werbe-ID (für personalisierte Werbung nur verwendet, wenn Sie zugestimmt haben und Ihr Gerät es erlaubt), Installationskennung von Unity, IP-Adresse, Geräte- und App-Informationen, Interaktionen mit Anzeigen (Einblendung, vollständige Wiedergabe, Klicks), Ihre Einwilligungsentscheidung, Ihre technische Nutzer-ID (um die Belohnung für ein vollständig angesehenes Video zu bestätigen) | Unity Ads (Unity Technologies), Ihr Gerät | Android- und iOS-Nutzer, die Werbung ansehen |
| Technik und Sicherheit | IP-Adresse, Gerätemodell und Betriebssystem, App-Version, von unserem Hosting-Anbieter geführte technische Protokolle | Ihr Gerät, Google | Alle |

Wir **verkaufen** Ihre personenbezogenen Daten **nicht**, wir erstellen kein
Bewegungsprofil, und zum Zeitpunkt dieser Aktualisierung verwenden wir in der
App keine Analyse-Tracker von Drittanbietern. Sollte sich das ändern, wird
diese Erklärung vorher angepasst.

### 2.1 Standort im Detail

* EAST fragt die Standortberechtigung **nur „bei Verwendung der App“** an.
  Ein Zugriff im Hintergrund wird nie angefordert.
* Ihre Position wird nur ausgelesen, solange ein ortsgebundener Schritt auf
  dem Bildschirm geöffnet ist, und erst an unsere Server gesendet, wenn Sie
  diesen Schritt validieren möchten. Unsere Datenbank vergleicht sie mit dem
  verborgenen Ziel und antwortet „erreicht“ oder „noch nicht“.
* Ihre Position wird weder in Ihrem Profil noch in Ihrem Fortschritt
  gespeichert. Nur die Position Ihres **letzten** Validierungsversuchs für ein
  Enigma wird in einem technischen Versuchsdatensatz aufbewahrt, der dazu
  dient, den Schritt zu prüfen und die Anzahl der Versuche zu begrenzen; sie
  wird bei Ihrem nächsten Versuch ersetzt. Das Ergebnis (Schritt validiert,
  Zeitpunkt des Versuchs) wird mit Ihrem Fortschritt gespeichert.
* Sie können die Berechtigung jederzeit in den Einstellungen Ihres Geräts
  verweigern oder widerrufen. Online-Enigmas und Textschritte können Sie
  weiterhin spielen.
* Die auf der Karte angezeigten Bereiche der Enigmas sind von der Sphinx
  gewählte, unscharfe Zonen – nicht die Position anderer Spielender.

### 2.2 Identitätsprüfung für Sphinxe

Zum Schutz der Spielenden dürfen nur Volljährige Enigmas veröffentlichen und
Geld erhalten. Wenn Sie *Sphinx werden* wählen, fragt die App nach Ihrem Land
(und, optional, Ihrer Region), Ihrem Geburtsdatum, Fotos eines
Ausweisdokuments (Vorderseite und, falls erforderlich, Rückseite) und einem
Selfie.

* Die Fotos werden in unseren Dateispeicher (Google Cloud Storage, in Europa)
  hochgeladen. **Nur Administratorinnen und Administratoren von EAST können
  sie öffnen**: Der Zugriff ist durch Sicherheitsregeln beschränkt, und keine
  andere Nutzerin und kein anderer Nutzer kann sie sehen.
* Eine Administratorin oder ein Administrator prüft **von Hand**, ob das
  Dokument zum Selfie und zu Ihren Angaben passt und ob Sie in Ihrem Land
  volljährig sind. Es wird keine automatisierte Gesichtserkennung eingesetzt.
* **Die Fotos werden gelöscht, sobald die Entscheidung getroffen ist**
  (verifiziert, abgelehnt oder minderjährig). Wir bewahren nur das Ergebnis
  auf: Status, Land (und Region), Geburtsdatum und Datum der Prüfung, damit
  wir nachweisen können, dass die Sphinx-Rolle und etwaige Auszahlungen einer
  verifizierten volljährigen Person zugutekamen.
* Ausweisdokumente gehören nach der DSGVO nicht zu den „besonderen
  Kategorien“ personenbezogener Daten, wir behandeln sie aber als sensibel:
  Sie werden niemals weitergegeben, niemals für andere Zwecke verwendet und
  bei der Übertragung sowie im Ruhezustand verschlüsselt.
* Wird Ihr Antrag abgelehnt, teilen wir Ihnen den Grund mit; Sie können einen
  neuen Antrag stellen oder die Entscheidung anfechten, indem Sie an
  contact@barracudapps.com schreiben.

### 2.3 Belohnungen

Wenn Sie ein Enigma gewinnen, kann Ihr Anzeigename als Gewinner angezeigt
werden. Um die Belohnung zu liefern, bringen wir Sie mit der Sphinx in
Kontakt, die das Enigma veranstaltet hat, und übermitteln ihr nur, was für die
Lieferung erforderlich ist und was Sie bereit sind anzugeben (zum Beispiel
einen Namen und eine Post- oder E-Mail-Adresse). Die Sphinx verwendet diese
Angaben dann als eigenständiger Verantwortlicher ausschließlich zur Lieferung
der Belohnung.

## 3. Zwecke und Rechtsgrundlagen

| Zweck | Daten | Rechtsgrundlage (DSGVO) |
|---|---|---|
| Ihr Konto einrichten und führen, Ihnen das Spielen ermöglichen, Ihren Fortschritt speichern, Antworten prüfen, Hinweise freigeben | Konto, Spielverlauf, Antworten | Vertragserfüllung (Art. 6 Abs. 1 lit. b) |
| Einen ortsgebundenen Schritt prüfen | Genauer Standort | Vertragserfüllung (Art. 6 Abs. 1 lit. b), mit der von Ihnen auf dem Gerät erteilten Berechtigung, die Sie jederzeit verweigern können |
| Die Identität einer Sphinx prüfen und feststellen, ob sie volljährig ist | Ausweisdokumente, Ergebnis der Identitätsprüfung | Durchführung vorvertraglicher Maßnahmen auf Ihre Anfrage vor Abschluss des Sphinx-Vertrags und Erfüllung dieses Vertrags (Art. 6 Abs. 1 lit. b); rechtliche Verpflichtung, Minderjährige von der Veröffentlichung kostenpflichtiger Inhalte und vom Erhalt von Geld auszuschließen und Betrug zu verhindern (Art. 6 Abs. 1 lit. c) |
| Enigmas veröffentlichen und moderieren, Meldungen bearbeiten | Inhalte, Konto | Vertragserfüllung; berechtigtes Interesse an einer sicheren Plattform; rechtliche Pflichten nach dem EU-Gesetz über digitale Dienste (Art. 6 Abs. 1 lit. b, f, c) |
| Pässe, Hinweispakete, Abonnements und Veröffentlichungsgebühren verkaufen | Käufe | Vertragserfüllung (Art. 6 Abs. 1 lit. b) |
| Den Anteil der Sphinx berechnen und per Banküberweisung auszahlen, nachdem geprüft wurde, dass das Bankkonto der verifizierten Sphinx gehört | Journal, Auszahlungen, Ergebnis der Identitätsprüfung | Vertragserfüllung (Art. 6 Abs. 1 lit. b); rechtliche Verpflichtung zur Betrugsprävention (Art. 6 Abs. 1 lit. c) |
| Bücher führen, an die Steuerbehörden melden (DAC7) | Journal, Käufe, Auszahlungs- und Steuerdaten | Rechtliche Verpflichtung (Art. 6 Abs. 1 lit. c) |
| Belohnte Werbung anzeigen | Werbung, Technik | Vertragserfüllung für die Anzeige, die Sie freiwillig ansehen; **Einwilligung** für personalisierte Werbung und, soweit erforderlich, für das Speichern oder Auslesen von Informationen auf Ihrem Gerät (Art. 6 Abs. 1 lit. a, ePrivacy-Vorschriften). Für nicht personalisierte Werbung stützt sich Unity auf seine eigenen berechtigten Interessen (siehe Abschnitt 4) |
| Käufe mit den Berichten von Google Play und dem App Store abgleichen, bevor ein Anteil einer Sphinx gutgeschrieben wird | Käufe, Journal | Berechtigtes Interesse an Betrugsprävention (Art. 6 Abs. 1 lit. f) |
| Den Dienst absichern, Schummeln und Missbrauch verhindern (Sicherheitsregeln, Begrenzung der Versuche) | Technik, Spielverlauf | Berechtigtes Interesse (Art. 6 Abs. 1 lit. f) |
| Dem Gewinner eine Belohnung liefern | Von Ihnen angegebene Kontaktdaten | Vertragserfüllung (Art. 6 Abs. 1 lit. b) |
| Ihre Anfragen beantworten | Support-Nachrichten | Berechtigtes Interesse; rechtliche Verpflichtung bei Datenschutzanfragen |
| Unsere Rechte in einem Streitfall verteidigen | Relevante Daten | Berechtigtes Interesse (Art. 6 Abs. 1 lit. f) |

Soweit wir uns auf ein berechtigtes Interesse stützen, können Sie
widersprechen (siehe Abschnitt 7).

## 4. Werbung und Einwilligung

EAST zeigt **belohnte Werbung nur, wenn Sie sich dafür entscheiden**, eine
Anzeige anzusehen (um ein Enigma oder einen Hinweis kostenlos freizuschalten).
Die Anzeigen stammen von **Unity Ads**, einem Dienst von Unity Technologies
(nur auf Android und iOS; auf dem Desktop gibt es keine Werbung).

* **Unsere eigene Einwilligungsabfrage.** Vor Ihrem ersten belohnten Video
  fragt EAST, ob Sie **personalisierte Werbung** akzeptieren, also Anzeigen,
  die anhand der Werbe-ID Ihres Geräts auf Ihre Interessen zugeschnitten
  werden. Sie können mit *Akzeptieren* oder *Ablehnen* antworten. EAST
  verwendet weder das IAB Transparency & Consent Framework noch ein anderes
  Einwilligungstool von Dritten.
* **Wo Ihre Entscheidung gespeichert wird.** Ihre Antwort wird **nur auf Ihrem
  Gerät** gespeichert und als Einwilligungssignal im Sinne der DSGVO an das
  Unity-Ads-SDK übermittelt. Solange Sie nicht geantwortet haben, teilt EAST
  Unity mit, dass Sie **nicht** eingewilligt haben; es kann dann nur nicht
  personalisierte Werbung angezeigt werden. EAST teilt Unity außerdem mit,
  dass seine Nutzer eine Altersprüfung durchlaufen haben (die App ist
  Erwachsenen vorbehalten, siehe Abschnitt 8).
* **Wenn Sie ablehnen**, erhalten Sie weiterhin belohnte Videos, nur nicht
  personalisiert. Unity kann dennoch begrenzte Daten verarbeiten (Ihre
  IP-Adresse, etwa um die Anzeige an Ihre Region anzupassen, eine
  Installationskennung von Unity, Geräte- und App-Informationen sowie die
  technische Nutzer-ID, die EAST zur Bestätigung der Belohnung übermittelt),
  um kontextbezogene Werbung anzuzeigen, die Häufigkeit derselben Anzeige zu
  begrenzen, Betrug zu verhindern und die Auslieferung der Werbung zu messen,
  wie in der Datenschutzerklärung von Unity beschrieben. Unity führt diese
  Verarbeitung in eigener Verantwortung durch.
* **Sie können Ihre Entscheidung jederzeit ändern** unter **Profil →
  Datenschutzoptionen für Werbung**. Die neue Entscheidung gilt für die
  folgenden Anzeigen; der Widerruf Ihrer Einwilligung berührt nicht die
  Rechtmäßigkeit der zuvor erfolgten Verarbeitung.
* **In jeder Unity-Anzeige** können Sie außerdem auf das Symbol **Data
  Privacy** tippen, um die Daten einzusehen, die Unity für diese App über Ihr
  Gerät gespeichert hat, und Ihre Entscheidungen direkt gegenüber Unity zu
  treffen. Für alle anderen Anfragen an Unity (Auskunft, Löschung,
  Widerspruch) schreiben Sie an **DPO@unity3d.com** (Kontaktstelle in der EU:
  Unity Technologies ApS, Niels Hemmingsens Gade 24, 1153 Kopenhagen,
  Dänemark).
* Unter iOS fragt EAST keine Berechtigung über App Tracking Transparency an;
  die Werbe-ID Ihres iPhones oder iPads wird Unity daher nicht zur Verfügung
  gestellt.

Datennutzung durch Unity:
[Datenschutzerklärung von Unity für Spieler und App-Nutzer](https://unity.com/legal/game-player-and-app-user-privacy-policy) (auf Englisch).

## 5. Empfänger Ihrer Daten

Wir setzen die folgenden Dienstleister ein. Auftragsverarbeiter handeln nur
nach unseren Weisungen auf Grundlage eines Auftragsverarbeitungsvertrags.

| Empfänger | Rolle | Zweck | Ort und Garantie bei Drittlandübermittlung |
|---|---|---|---|
| Google Ireland Ltd / Google LLC — Firebase (Authentication, Cloud Firestore, Cloud Storage) | Auftragsverarbeiter | Hosting, Datenbank, Authentifizierung, Dateispeicherung (einschließlich der Fotos von Ausweisdokumenten bis zur Prüfung) | Datenbank in der Region **europe-west1 (Belgien)**, Dateien in Cloud Storage in **Europa (europe-west)**. Möglicher Zugriff aus den USA: EU-US Data Privacy Framework (Google LLC ist zertifiziert) und Standardvertragsklauseln |
| Unity Technologies SF (USA), Kontaktstelle in der EU: Unity Technologies ApS (Kopenhagen, Dänemark) — Unity Ads | Eigenständiger Verantwortlicher | Ausspielung und Messung belohnter Werbung (personalisiert nur mit Ihrer Einwilligung), Verhinderung von Werbebetrug, Bestätigung, dass ein Video vollständig angesehen wurde | USA: von der Europäischen Kommission erlassene Standardvertragsklauseln (laut der Datenschutzerklärung von Unity) |
| Apple Distribution International Ltd, Google Commerce Ltd | Eigenständige Verantwortliche | In-App-Käufe und Abonnements als Verkäufer (Merchant of Record) | Ihre eigenen Datenschutzerklärungen |
| Unsere Bank — [Bank noch festzulegen] | Eigenständiger Verantwortlicher für ihre eigenen bankrechtlichen Pflichten | Ausführung der Auszahlungen an Sphinxe per SEPA-Überweisung (erhält Namen des Kontoinhabers, IBAN, Betrag und Verwendungszweck) | EU (SEPA) |
| Anbieter der Kartenkacheln (in der App konfiguriert) | Auftragsverarbeiter / Empfänger technischer Daten | Anzeige der Karte (erhält Ihre IP-Adresse und den angefragten Kartenausschnitt) | Im Bildschirm „Über“ der App genannt; wird vor dem Start hier aufgeführt |
| Die Sphinx, die ein von Ihnen gewonnenes Enigma veranstaltet hat | Eigenständiger Verantwortlicher | Lieferung Ihrer Belohnung | In der Regel in der EU; die Sphinx muss die DSGVO einhalten |
| Belgische Steuerverwaltung (FÖD Finanzen / SPF Finances) und andere zuständige Behörden | Eigenständige Verantwortliche | DAC7-Meldung, behördliche Anfragen | Belgien / EU |
| Unsere Buchhaltung und Rechtsberater | Zur Berufsverschwiegenheit verpflichtet | Buchhaltung, Rechtskonformität | Belgien |

Wenn wir neue Auftragsverarbeiter einsetzen (z. B. einen Zahlungsdienstleister),
wird diese Erklärung vorher angepasst.

Öffentliche Informationen: Ihr Anzeigename, Ihr Avatar und die Anzahl Ihrer
gelösten Enigmas, die Enigmas, die Sie als Sphinx veröffentlichen, sowie Ihr
Name als Gewinner eines Enigmas sind für andere Nutzer sichtbar.

## 6. Speicherdauer

| Daten | Speicherdauer |
|---|---|
| Konto, Profil, Spielverlauf | Solange Ihr Konto besteht. Löschung innerhalb von 30 Tagen nach Löschung Ihres Kontos |
| Inaktive Gastkonten | Löschung nach 12 Monaten ohne Nutzung |
| Genauer Standort | Nur die Position Ihres letzten Versuchs je Enigma, die bei jedem neuen Versuch ersetzt wird |
| Ergebnis der Identitätsprüfung (Status, Land, Region, Geburtsdatum, Datum der Prüfung) | Solange Ihr Sphinx-Konto besteht, danach 5 Jahre nach Ende der Geschäftsbeziehung, um nachzuweisen, dass Auszahlungen an eine verifizierte volljährige Person erfolgten (Praxis der Geldwäscheprävention) — _mit einem Rechtsbeistand zu prüfen_ |
| Ausweisdokumente (Fotos des Dokuments, Selfie) | Gelöscht, sobald eine Administratorin oder ein Administrator über Ihren Antrag entschieden hat |
| Bankverbindung (Name des Kontoinhabers, IBAN) | Solange Sie Sphinx sind; ausgeführte Überweisungen verbleiben in den nachstehenden Buchhaltungsunterlagen |
| Einnahmenjournal, Rechnungen, Kauf- und Auszahlungsbelege | **10 Jahre** nach Ende des Geschäftsjahres (belgisches Buchführungsrecht). Bei Kontolöschung bleiben die Journalbuchungen erhalten, werden aber, soweit gesetzlich zulässig, anonymisiert |
| DAC7-Daten | So lange, wie die DAC7-Vorschriften es verlangen (zwischen 5 und 10 Jahren) |
| Veröffentlichte Enigmas | Solange sie veröffentlicht sind und bis zu 12 Monate nach ihrem Ende, danach anonymisiert; die Namen der Gewinner können in der öffentlichen Historie eines Enigmas verbleiben, sofern Sie uns nicht um Entfernung bitten |
| Support-Nachrichten und Meldungen | 3 Jahre nach dem letzten Kontakt |
| Kontaktdaten des Gewinners für eine Belohnung (an die Sphinx des Rätsels weitergegeben) | Bis 12 Monate, nachdem die Belohnung als erhalten oder verschickt markiert wurde |
| Server- und Sicherheitsprotokolle | 30 Tage (bis zu 1 Jahr bei Sicherheitsvorfällen) |
| Werbe-Einwilligungsentscheidung | Nur auf Ihrem Gerät gespeichert (und an das Unity-Ads-SDK übermittelt), bis Sie sie ändern oder die App deinstallieren. Bei Unity gespeicherte Daten: siehe die Datenschutzerklärung von Unity |

## 7. Ihre Rechte

Nach der DSGVO haben Sie das Recht auf:

* **Auskunft** über Ihre Daten und eine Kopie davon;
* **Berichtigung** unrichtiger Daten (die meisten können Sie in der App
  ändern);
* **Löschung** Ihrer Daten („Recht auf Vergessenwerden“);
* **Einschränkung** der Verarbeitung;
* **Datenübertragbarkeit** (Erhalt der von Ihnen bereitgestellten Daten in
  einem maschinenlesbaren Format);
* **Widerspruch** gegen Verarbeitungen auf Grundlage eines berechtigten
  Interesses;
* jederzeitigen **Widerruf Ihrer Einwilligung**, ohne dass die Rechtmäßigkeit
  der bis dahin erfolgten Verarbeitung berührt wird;
* nicht einer ausschließlich auf einer automatisierten Verarbeitung
  beruhenden Entscheidung unterworfen zu werden (wir treffen keine solchen
  Entscheidungen: Anträge, Sphinx zu werden, werden von einer Person geprüft,
  siehe Abschnitt 2.2).

Senden Sie Ihre Anfrage an **contact@barracudapps.com** von der mit Ihrem
Konto verknüpften E-Mail-Adresse. Wir antworten innerhalb eines Monats
(verlängerbar um zwei Monate bei komplexen Anfragen). Wir können Angaben zur
Bestätigung Ihrer Identität anfordern.

### Konto löschen

Sie können Ihr Konto jederzeit löschen:

* **in der App**: *Profil → Einstellungen → Mein Konto löschen*; oder
* **per E-Mail**: Schreiben Sie von der E-Mail-Adresse Ihres Kontos an
  contact@barracudapps.com mit dem Betreff „Mein Konto löschen“.

Die Löschung entfernt Ihr Profil, Ihren Fortschritt, Entwürfe und Ihre
Anmeldedaten. Wir bewahren – soweit möglich anonymisiert – die Buchhaltungs-
und Steuerunterlagen auf, zu deren Aufbewahrung wir gesetzlich verpflichtet
sind (Abschnitt 6). Wenn Sie eine Sphinx mit positivem Guthaben sind, zahlen
wir zunächst jeden verfügbaren Betrag oberhalb des Mindestbetrags aus oder
fragen Sie, wie Sie vorgehen möchten; laufende Enigmas werden beendet und ihre
Spielenden informiert.

### Beschwerden

Sie können eine Beschwerde bei der belgischen Aufsichtsbehörde einlegen:

**Datenschutzbehörde (APD/GBA)**
Rue de la Presse 35 / Drukpersstraat 35, 1000 Brüssel, Belgien
contact@apd-gba.be — www.dataprotectionauthority.be

oder bei der Aufsichtsbehörde des EU-Landes, in dem Sie wohnen oder arbeiten.
Wir würden uns freuen, wenn Sie uns zunächst die Gelegenheit geben, Ihr
Anliegen zu klären.

## 8. Kinder

* EAST ist **Erwachsenen** vorbehalten: Sie müssen in Ihrem Land volljährig
  und **mindestens 18 Jahre alt** sein, um EAST zu nutzen, mit einem Konto
  oder als Gast.
* Die App fragt einmalig, beim ersten Start, nach Ihrem Geburtsdatum. Wir
  speichern es nicht: Wir bewahren nur die Tatsache, dass Sie volljährig sind,
  und Ihr Land auf.
* Sind Sie jünger, wird Ihr Konto **sofort gelöscht**.
* **Sphinxe sind Erwachsene**, deren Identität unser Team anhand eines
  Ausweisdokuments prüft.
* Wenn Sie glauben, dass uns eine minderjährige Person personenbezogene Daten
  übermittelt hat, kontaktieren Sie uns unter contact@barracudapps.com; wir
  löschen sie.

## 9. Sicherheit

Die Daten werden bei der Übertragung (TLS) und im Ruhezustand von unserem
Hosting-Anbieter verschlüsselt. Erwartete Antworten werden nur als
Fingerabdrücke (Hashes) gespeichert und können, wie die Zielorte, niemals von
Spielenden gelesen werden. Die Sicherheitsregeln der Datenbank und des
Dateispeichers legen fest, wer welche Daten lesen darf: Fotos von
Ausweisdokumenten können nur von Administratorinnen und Administratoren von
EAST geöffnet werden und werden nach der Prüfung gelöscht; Bankverbindungen
können nur von ihrem Inhaber und von Administratorinnen und Administratoren
von EAST gelesen werden. Der Zugriff auf Produktionsdaten ist auf die
Personen beschränkt, die ihn benötigen, und durch starke Authentifizierung
geschützt. Bei einer Verletzung des Schutzes personenbezogener
Daten, die voraussichtlich ein Risiko für Sie darstellt, benachrichtigen wir
die Aufsichtsbehörde und, soweit erforderlich, Sie.

## 10. Änderungen

Wir können diese Erklärung aktualisieren, zum Beispiel wenn wir eine Funktion
hinzufügen. Die neue Fassung wird in der App angezeigt; über wesentliche
Änderungen informieren wir Sie, bevor sie wirksam werden. Das Datum oben
bezeichnet stets die aktuelle Fassung.

## 11. Kontakt

Barracud'Apps SRL — Place de l'Université 16/404, 1348 Louvain-la-Neuve, Belgien
contact@barracudapps.com
