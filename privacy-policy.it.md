# EAST — Informativa sulla privacy

_Ultimo aggiornamento: 1° dicembre 2026_

La presente informativa spiega come vengono trattati i dati personali quando
utilizzi l'applicazione EAST (Android, iOS, macOS, Windows, Linux) e i servizi
collegati. Si applica a chiunque utilizzi EAST: gli **Avventurieri**
(giocatori) e le **Sfingi** (creatori adulti verificati che pubblicano enigmi).

Abbiamo cercato di essere brevi e concreti. Se qualcosa non è chiaro, scrivici
a **contact@barracudapps.com**.

## 1. Chi è responsabile dei tuoi dati

Il titolare del trattamento è:

**Barracud'Apps SRL**
Place de l'Université 16/404, 1348 Louvain-la-Neuve, Belgio
Numero di impresa / partita IVA: BE0713756187
Contatto (privacy e assistenza): contact@barracudapps.com

Barracud'Apps SRL non ha nominato un Responsabile della protezione dei dati
(DPO) poiché non è obbligata a farlo; il contatto privacy sopra indicato
gestisce tutte le richieste.

## 2. Quali dati raccogliamo

| Categoria | Dati | Fonte | Interessati |
|---|---|---|---|
| Account | Indirizzo email, password (conservata solo sotto forma di hash da Firebase Authentication), identificativo tecnico, nome visualizzato, avatar facoltativo, lingua, paese, conferma che sei maggiorenne (la tua data di nascita non viene conservata) | Tu | Tutti |
| Account ospite | Un identificativo tecnico, la conferma che sei maggiorenne e il tuo paese (la tua data di nascita non viene conservata), se giochi senza creare un account | Generato | Ospiti |
| Gioco | Enigmi iniziati e risolti, tappa in corso, numero e orario dei tentativi, indizi sbloccati, modalità di accesso (gratuito, pubblicità, pass, acquisto), vittorie, enigmi preferiti, valutazioni che dai, il tuo codice invito e gli amici iscritti con esso | Generati dal tuo utilizzo | Avventurieri |
| Risposte | Le risposte testuali e i codici che invii. L'app invia solo un'impronta (hash) di ciascuna risposta, che il nostro database confronta con le impronte memorizzate delle risposte attese; la risposta che hai digitato non viene conservata | Tu | Avventurieri |
| **Posizione precisa** | La posizione GPS del tuo dispositivo, **solo mentre giochi una tappa geolocalizzata**, per verificare se hai raggiunto la zona obiettivo | Il tuo dispositivo, con il tuo permesso | Avventurieri che giocano enigmi sul territorio |
| Contenuti | Enigmi, tappe, immagini, descrizioni dei premi, zone sulla mappa, messaggi all'assistenza, segnalazioni di contenuti | Tu | Principalmente Sfingi |
| Documenti d'identità | Foto di un documento d'identità (fronte e, se necessario, retro) e un selfie. **Cancellate non appena un amministratore ha preso una decisione** (vedi sezione 2.2) | Tu | Persone che chiedono di diventare Sfinge |
| Esito della verifica d'identità | Stato (in attesa, verificato, respinto, minorenne), paese e, se la indichi, regione, data di nascita, date della richiesta e dell'esame, amministratore che ha esaminato la richiesta, nota d'esame | Tu, generati | Persone che chiedono di diventare Sfinge |
| Pagamenti e dati fiscali | Nome dell'intestatario e IBAN del tuo conto bancario, esito del relativo controllo, saldo e guadagni, richieste di pagamento e bonifici effettuati; e, se si applica la normativa UE DAC7, i dati che dobbiamo comunicare (nome, indirizzo, data di nascita, codice di identificazione fiscale, identificativo del conto bancario, ricavi e commissioni per trimestre), che ti chiediamo di fornire | Tu, generati | Sfingi che ricevono pagamenti |
| Acquisti | Prodotto acquistato, prezzo, valuta, paese del tuo account dello store, data, riferimento della transazione store e ricevuta o token di acquisto emesso dallo store, stato della verifica e del rimborso. I dati delle carte sono gestiti da Apple o Google e non ci raggiungono mai. | Store, il tuo dispositivo | Acquirenti (Android, iOS, macOS) |
| Registro dei ricavi | Scritture contabili per ogni evento di ricavo (tassa di pubblicazione, visualizzazione pubblicitaria, pass, pacchetto di indizi, pagamento, rimborso), calcolate una volta al mese e collegate a un enigma e a identificativi utente | Generati | Chiunque generi ricavi |
| Pubblicità | Identificativo pubblicitario (usato per gli annunci personalizzati solo se li hai accettati e se il dispositivo lo consente), identificativo di installazione di Unity, indirizzo IP, informazioni sul dispositivo e sull'app, interazioni con gli annunci (visualizzazione, visione completa, clic), la tua scelta di consenso, il tuo ID utente tecnico (per confermare la ricompensa di un video guardato fino alla fine) | Unity Ads (Unity Technologies), il tuo dispositivo | Utenti Android e iOS che guardano annunci |
| Dati tecnici e di sicurezza | Indirizzo IP, modello e sistema operativo del dispositivo, versione dell'app, log tecnici conservati dal nostro fornitore di hosting | Il tuo dispositivo, Google | Tutti |

**Non** vendiamo i tuoi dati personali, non ricostruiamo lo storico dei tuoi
spostamenti e, alla data del presente aggiornamento, non utilizziamo strumenti
di analisi di terze parti nell'app. Se ciò dovesse cambiare, aggiorneremo prima
questa informativa.

### 2.1 La posizione nel dettaglio

* EAST chiede il permesso di localizzazione **solo "mentre usi l'app"**. Non
  richiede mai la localizzazione in background.
* La tua posizione viene letta solo mentre una tappa geolocalizzata è aperta
  sullo schermo e viene inviata ai nostri server solo quando chiedi di
  convalidare quella tappa. Il nostro database la confronta con l'obiettivo
  nascosto e risponde "raggiunto" o "non ancora".
* La tua posizione non viene salvata nel tuo profilo né nei tuoi progressi.
  Viene conservata solo la posizione del tuo **ultimo** tentativo di
  convalida per un enigma, in un registro tecnico dei tentativi utilizzato per
  verificare la tappa e limitare il numero di tentativi; viene sostituita dal
  tentativo successivo. Il risultato (tappa convalidata, orario del tentativo)
  viene conservato con i tuoi progressi.
* Puoi negare o revocare il permesso in qualsiasi momento dalle impostazioni
  del dispositivo. Potrai comunque giocare gli enigmi online e le tappe testuali.
* Le zone degli enigmi mostrate sulla mappa sono aree sfocate scelte dalla
  Sfinge, non la posizione di altri giocatori.

### 2.2 Verifica dell'identità delle Sfingi

Per proteggere i giocatori, solo gli adulti possono pubblicare enigmi e ricevere
denaro. Quando scegli *Diventa una Sfinge*, l'app ti chiede il tuo paese (e,
facoltativamente, la tua regione), la tua data di nascita, le foto di un
documento d'identità (fronte e, se necessario, retro) e un selfie.

* Le foto vengono caricate nel nostro spazio di archiviazione dei file (Google
  Cloud Storage, in Europa). **Solo gli amministratori di EAST possono
  aprirle**: l'accesso è limitato da regole di sicurezza e nessun altro utente
  può vederle.
* Un amministratore verifica **manualmente** che il documento corrisponda al
  selfie e ai dati che hai inserito e che tu abbia raggiunto la maggiore età
  nel tuo paese. Non viene utilizzato alcun riconoscimento facciale
  automatizzato.
* **Le foto vengono cancellate non appena viene presa la decisione**
  (verificato, respinto o minorenne). Conserviamo solo l'esito: stato, paese (e
  regione), data di nascita e data dell'esame, per poter dimostrare che il
  ruolo di Sfinge ed eventuali pagamenti sono stati attribuiti a un adulto
  verificato.
* I documenti d'identità non rientrano nelle "categorie particolari" di dati ai
  sensi del GDPR, ma li trattiamo come dati sensibili: non vengono mai
  condivisi, non vengono mai utilizzati per altri scopi e sono cifrati in
  transito e a riposo.
* Se la tua richiesta viene respinta, ti verrà comunicato il motivo e potrai
  presentarne una nuova o contestare la decisione scrivendo a
  contact@barracudapps.com.

### 2.3 Premi

Quando vinci un enigma, il tuo nome visualizzato può essere mostrato come
vincitore. Per la consegna del premio, ti mettiamo in contatto con la Sfinge che
lo ha organizzato e le comunichiamo solo quanto necessario alla consegna e che
accetti di fornire (ad esempio un nome e un indirizzo postale o email). La Sfinge
utilizza quindi questi dati in qualità di titolare autonomo, al solo scopo di
consegnare il premio.

## 3. Perché utilizziamo i tuoi dati e su quale base giuridica

| Finalità | Dati | Base giuridica (GDPR) |
|---|---|---|
| Creare e gestire il tuo account, permetterti di giocare, salvare i progressi, verificare le risposte, rivelare gli indizi | Account, gioco, risposte | Esecuzione del contratto (art. 6, par. 1, lett. b) |
| Verificare una tappa geolocalizzata | Posizione precisa | Esecuzione del contratto (art. 6, par. 1, lett. b), con il permesso del dispositivo che concedi; puoi negarlo in qualsiasi momento |
| Verificare l'identità di una Sfinge e che sia maggiorenne | Documenti d'identità, esito della verifica d'identità | Misure precontrattuali adottate su tua richiesta prima della conclusione del contratto di Sfinge ed esecuzione di tale contratto (art. 6, par. 1, lett. b); obbligo di legge di impedire ai minori di pubblicare contenuti a pagamento e di ricevere denaro e di prevenire le frodi (art. 6, par. 1, lett. c) |
| Pubblicare e moderare gli enigmi, gestire le segnalazioni | Contenuti, account | Esecuzione del contratto; legittimo interesse a una piattaforma sicura; obblighi di legge ai sensi del Regolamento UE sui servizi digitali (art. 6, par. 1, lett. b, f, c) |
| Vendere pass, pacchetti di indizi, abbonamenti e tasse di pubblicazione | Acquisti | Esecuzione del contratto (art. 6, par. 1, lett. b) |
| Calcolare e versare la quota della Sfinge tramite bonifico bancario, dopo aver verificato che il conto bancario appartenga alla Sfinge verificata | Registro, pagamenti, esito della verifica d'identità | Esecuzione del contratto (art. 6, par. 1, lett. b); obbligo di legge di prevenire le frodi (art. 6, par. 1, lett. c) |
| Tenere la contabilità, effettuare le comunicazioni all'amministrazione fiscale (DAC7) | Registro, acquisti, pagamenti e dati fiscali | Obbligo di legge (art. 6, par. 1, lett. c) |
| Mostrare annunci con ricompensa | Pubblicità, dati tecnici | Esecuzione del contratto per l'annuncio che scegli di guardare; **consenso** per gli annunci personalizzati e per l'archiviazione o la lettura di informazioni sul dispositivo ove richiesto (art. 6, par. 1, lett. a, normativa ePrivacy). Per gli annunci non personalizzati, Unity si basa sui propri legittimi interessi (vedi sezione 4) |
| Confrontare gli acquisti con i rendiconti di Google Play e dell'App Store prima di accreditare qualsiasi quota alla Sfinge | Acquisti, registro | Legittimo interesse alla prevenzione delle frodi (art. 6, par. 1, lett. f) |
| Proteggere il servizio, prevenire imbrogli e abusi (regole di sicurezza, limiti di frequenza) | Dati tecnici, gioco | Legittimo interesse (art. 6, par. 1, lett. f) |
| Consegnare un premio al vincitore | Dati di contatto da te forniti | Esecuzione del contratto (art. 6, par. 1, lett. b) |
| Rispondere alle tue richieste | Messaggi all'assistenza | Legittimo interesse; obbligo di legge per le richieste in materia di protezione dei dati |
| Difendere i nostri diritti in caso di controversia | Dati pertinenti | Legittimo interesse (art. 6, par. 1, lett. f) |

Quando ci basiamo sul legittimo interesse, puoi opporti (vedi sezione 7).

## 4. Pubblicità e consenso

EAST mostra **annunci con ricompensa solo quando scegli** di guardarne uno
(per sbloccare gratuitamente un enigma o un indizio). Gli annunci sono forniti
da **Unity Ads**, un servizio di Unity Technologies (solo su Android e iOS;
nessuna pubblicità su desktop).

* **La nostra richiesta di consenso.** Prima del tuo primo video con
  ricompensa, EAST ti chiede se accetti gli **annunci personalizzati**, cioè
  annunci scelti in base ai tuoi interessi tramite l'identificativo
  pubblicitario del dispositivo. Puoi rispondere *Accetta* o *Rifiuta*. EAST
  non utilizza l'IAB Transparency & Consent Framework né altri strumenti di
  consenso di terze parti.
* **Dove viene conservata la tua scelta.** La tua risposta è memorizzata
  **solo sul tuo dispositivo** e trasmessa all'SDK Unity Ads come segnale di
  consenso ai sensi del GDPR. Finché non hai risposto, EAST comunica a Unity
  che **non** hai prestato il consenso: possono quindi essere mostrati solo
  annunci non personalizzati. EAST comunica inoltre a Unity che i suoi utenti
  hanno superato una verifica dell'età (l'app è riservata agli adulti, vedi
  sezione 8).
* **Se rifiuti**, continui a ricevere video con ricompensa, ma non
  personalizzati. Unity può comunque trattare dati limitati (il tuo indirizzo
  IP, ad esempio per adattare l'annuncio alla tua regione, un identificativo
  di installazione di Unity, informazioni sul dispositivo e sull'app e l'ID
  utente tecnico che EAST trasmette per confermare la ricompensa) per mostrare
  annunci contestuali, limitare la frequenza con cui compare lo stesso
  annuncio, prevenire le frodi e misurare l'erogazione degli annunci, come
  descritto nell'informativa sulla privacy di Unity. Unity effettua questi
  trattamenti sotto la propria responsabilità.
* **Puoi cambiare la tua scelta in qualsiasi momento** da **Profilo → Scelte
  sulla privacy degli annunci**. La nuova scelta si applica agli annunci
  successivi; la revoca del consenso non pregiudica la liceità del trattamento
  effettuato in precedenza.
* **In ogni annuncio Unity** puoi anche toccare l'icona **Data Privacy** per
  vedere i dati che Unity conserva sul tuo dispositivo per questa app ed
  esercitare le tue scelte direttamente presso Unity. Per qualsiasi altra
  richiesta a Unity (accesso, cancellazione, opposizione), scrivi a
  **DPO@unity3d.com** (punto di contatto nell'UE: Unity Technologies ApS,
  Niels Hemmingsens Gade 24, 1153 Copenaghen, Danimarca).
* Su iOS, EAST non chiede il permesso App Tracking Transparency;
  l'identificativo pubblicitario del tuo iPhone o iPad non viene quindi messo
  a disposizione di Unity.

Uso dei dati da parte di Unity:
[informativa sulla privacy di Unity per giocatori e utenti di app](https://unity.com/legal/game-player-and-app-user-privacy-policy) (in inglese).

## 5. Chi riceve i tuoi dati

Ci avvaliamo dei fornitori di servizi indicati di seguito. I responsabili del
trattamento agiscono solo su nostra istruzione, sulla base di un accordo sul
trattamento dei dati.

| Destinatario | Ruolo | Finalità | Ubicazione e garanzie per il trasferimento |
|---|---|---|---|
| Google Ireland Ltd / Google LLC — Firebase (Authentication, Cloud Firestore, Cloud Storage) | Responsabile del trattamento | Hosting, database, autenticazione, archiviazione dei file (comprese le foto dei documenti d'identità fino all'esame) | Database nella regione **europe-west1 (Belgio)**, file in Cloud Storage in **Europa (europe-west)**. Possibile accesso dagli Stati Uniti: EU–US Data Privacy Framework (Google LLC è certificata) e clausole contrattuali tipo |
| Unity Technologies SF (Stati Uniti), con Unity Technologies ApS (Copenaghen, Danimarca) come punto di contatto nell'UE — Unity Ads | Titolare autonomo | Erogazione e misurazione degli annunci con ricompensa (personalizzati solo con il tuo consenso), prevenzione delle frodi pubblicitarie, conferma che un video è stato guardato fino alla fine | Stati Uniti: clausole contrattuali tipo adottate dalla Commissione europea (secondo l'informativa sulla privacy di Unity) |
| Apple Distribution International Ltd, Google Commerce Ltd | Titolari autonomi | Acquisti in-app e abbonamenti in qualità di venditore (merchant of record) | Le rispettive informative sulla privacy |
| La nostra banca — [banca da confermare] | Titolare autonomo per i propri obblighi bancari | Esecuzione dei pagamenti alle Sfingi tramite bonifico SEPA (riceve nome dell'intestatario, IBAN, importo e causale) | UE (SEPA) |
| Fornitore delle tessere cartografiche (configurato nell'app) | Responsabile / destinatario di dati tecnici | Visualizzazione della mappa (riceve il tuo indirizzo IP e la zona della mappa richiesta) | Indicato nella schermata "Informazioni" dell'app; da elencare qui prima del lancio |
| La Sfinge che ha organizzato un enigma che hai vinto | Titolare autonomo | Consegna del premio | Di norma nell'UE; la Sfinge deve rispettare il GDPR |
| Amministrazione fiscale belga (SPF Finances / FOD Financiën) e altre autorità competenti | Titolari autonomi | Comunicazioni DAC7, richieste di legge | Belgio / UE |
| Il nostro commercialista e i nostri consulenti legali | Vincolati dal segreto professionale | Contabilità, conformità normativa | Belgio |

Se introdurremo nuovi responsabili del trattamento (ad es. un fornitore di
servizi di pagamento), aggiorneremo prima la presente informativa.

Informazioni pubbliche: il tuo nome visualizzato, il tuo avatar e il numero di
enigmi risolti, gli enigmi che pubblichi come Sfinge e il tuo nome come
vincitore di un enigma sono visibili agli altri utenti.

## 6. Per quanto tempo conserviamo i dati

| Dati | Conservazione |
|---|---|
| Account, profilo, gioco | Finché esiste il tuo account. Cancellati entro 30 giorni dalla cancellazione dell'account |
| Account ospite inattivi | Cancellati dopo 12 mesi di inutilizzo |
| Posizione precisa | Solo la posizione del tuo ultimo tentativo per enigma, sostituita a ogni nuovo tentativo |
| Esito della verifica d'identità (stato, paese, regione, data di nascita, data dell'esame) | Finché esiste il tuo account di Sfinge, poi 5 anni dalla fine del rapporto per dimostrare che i pagamenti sono stati effettuati a un adulto verificato (prassi antiriciclaggio) — _da validare con un legale_ |
| Documenti d'identità (foto del documento, selfie) | Cancellati non appena un amministratore ha preso la decisione sulla tua richiesta |
| Coordinate bancarie (nome dell'intestatario, IBAN) | Finché sei una Sfinge; i bonifici effettuati restano nei documenti contabili indicati di seguito |
| Registro dei ricavi, fatture, documenti di acquisto e di pagamento | **10 anni** dalla chiusura dell'esercizio (normativa contabile belga). In caso di cancellazione dell'account, le scritture del registro sono conservate ma anonimizzate ove la legge lo consenta |
| Dati DAC7 | Per il periodo richiesto dalla normativa DAC7 (tra 5 e 10 anni) |
| Enigmi pubblicati | Finché sono pubblicati e fino a 12 mesi dopo la loro conclusione, poi anonimizzati; i nomi dei vincitori possono rimanere nello storico pubblico di un enigma, salvo tua richiesta di rimozione |
| Messaggi all'assistenza e segnalazioni | 3 anni dall'ultimo scambio |
| Dati di contatto del vincitore per un premio (condivisi con la Sfinge dell'enigma) | Fino a 12 mesi dopo che il premio è segnato come ricevuto o spedito |
| Log del server e di sicurezza | 30 giorni (fino a 1 anno in caso di incidenti di sicurezza) |
| Scelta di consenso pubblicitario | Memorizzata solo sul tuo dispositivo (e trasmessa all'SDK Unity Ads) finché non la modifichi o disinstalli l'app. Dati conservati da Unity: vedi l'informativa sulla privacy di Unity |

## 7. I tuoi diritti

Ai sensi del GDPR hai il diritto di:

* **accedere** ai tuoi dati e riceverne una copia;
* **rettificare** i dati inesatti (la maggior parte è modificabile nell'app);
* ottenere la **cancellazione** dei tuoi dati ("diritto all'oblio");
* ottenere la **limitazione** del trattamento;
* alla **portabilità** dei dati (ricevere i dati che hai fornito in un formato
  leggibile da dispositivo automatico);
* **opporti** al trattamento basato sul legittimo interesse;
* **revocare il consenso** in qualsiasi momento, senza pregiudicare il
  trattamento effettuato in precedenza;
* non essere sottoposto a una decisione basata unicamente su un trattamento
  automatizzato (non adottiamo decisioni di questo tipo: le richieste per
  diventare Sfinge sono esaminate da una persona, vedi sezione 2.2).

Invia la tua richiesta a **contact@barracudapps.com** dall'indirizzo email
associato al tuo account. Rispondiamo entro un mese (prorogabile di due mesi
per le richieste complesse). Potremmo chiederti informazioni per confermare la
tua identità.

### Eliminare il tuo account

Puoi eliminare il tuo account in qualsiasi momento:

* **nell'app**: *Profilo → Impostazioni → Elimina il mio account*; oppure
* **via email**: scrivi a contact@barracudapps.com dall'indirizzo email del tuo
  account con oggetto "Elimina il mio account".

L'eliminazione rimuove il tuo profilo, i tuoi progressi, le bozze dei tuoi
contenuti e i dati di accesso. Conserviamo, anonimizzati ove possibile, i
documenti contabili e fiscali che siamo tenuti per legge a conservare
(sezione 6). Se sei una Sfinge con un saldo positivo, prima versiamo l'importo
disponibile superiore al minimo o ti chiediamo come procedere; gli enigmi attivi
vengono chiusi e i loro giocatori informati.

### Reclami

Puoi proporre reclamo all'Autorità belga per la protezione dei dati:

**Autorité de protection des données / Gegevensbeschermingsautoriteit (APD/GBA)**
Rue de la Presse 35 / Drukpersstraat 35, 1000 Bruxelles, Belgio
contact@apd-gba.be — www.dataprotectionauthority.be

oppure all'autorità del paese dell'UE in cui vivi o lavori (in Italia, il
Garante per la protezione dei dati personali). Ti saremmo grati se ci dessi
prima la possibilità di rispondere alle tue preoccupazioni.

## 8. Minori

* EAST è riservato agli **adulti**: per usarlo, con un account o come ospite,
  devi aver raggiunto la maggiore età nel tuo paese e avere **almeno 18
  anni**.
* L'app ti chiede la data di nascita una sola volta, al primo avvio. Non la
  conserviamo: teniamo solo il fatto che sei maggiorenne e il tuo paese.
* Se non hai raggiunto tale età, il tuo account viene **cancellato
  immediatamente**.
* **Le Sfingi sono adulti** la cui identità è verificata dal nostro team sulla
  base di un documento d'identità.
* Se ritieni che un minore ci abbia fornito dati personali, contattaci
  all'indirizzo contact@barracudapps.com e li cancelleremo.

## 9. Sicurezza

I dati sono cifrati in transito (TLS) e a riposo dal nostro fornitore di
hosting. Le risposte attese sono conservate solo sotto forma di impronte (hash)
e, come le posizioni obiettivo, non possono mai essere lette dai giocatori. Le
regole di sicurezza del database e dello spazio di archiviazione dei file
stabiliscono chi può leggere ciascun dato: le foto dei documenti d'identità
possono essere aperte solo dagli amministratori di EAST e vengono cancellate
dopo l'esame; le coordinate bancarie possono essere lette solo dal loro
titolare e dagli amministratori di EAST. L'accesso ai dati di produzione è
limitato alle persone che ne hanno bisogno ed è protetto da autenticazione
forte. In caso di violazione dei dati che possa
presentare un rischio per te, informeremo l'autorità e, ove richiesto, anche te.

## 10. Modifiche

Potremmo aggiornare la presente informativa, ad esempio quando aggiungiamo una
funzionalità. Mostreremo la nuova versione nell'app e, in caso di modifiche
significative, ti informeremo prima che si applichino. La data in alto indica
sempre l'ultima versione.

## 11. Contatti

Barracud'Apps SRL — Place de l'Université 16/404, 1348 Louvain-la-Neuve, Belgio
contact@barracudapps.com
