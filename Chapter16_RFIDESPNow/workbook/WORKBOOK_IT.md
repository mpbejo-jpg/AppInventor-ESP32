# Capitolo 16 – Quaderno di lavoro

Materiale extra per il Capitolo 16 di *App Inventor & ESP32* (**Domotica: RFID, MQTT e Firebase Realtime Database**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Avanzato |
| **Tempo stimato** | **Il capitolo**: circa 6–8 ore, meglio divise in più sessioni (progetto Firebase 30 min, cablaggio dei tre nodi 1 ora, tre sketch 3 ore, app 2 ore, pairing e prove 1 ora)<br>**Gli esercizi qui sotto**: circa 45–120 minuti ciascuno |
| **Prima fai** | Capitoli 14 e 15 |
| **Cosa serve** | Tre schede ESP32, il materiale del Capitolo 14 (termostato e sensore finestra) e del Capitolo 15 (nodo RFID), un telefono Android con NFC, un account gratuito Firebase e l'istanza CloudAMQP del Capitolo 15 |
| **Concetti nuovi** | Un sistema di tre nodi con un nodo centrale · un unico formato di messaggio ESP-NOW per tutti i nodi, con un tipo di messaggio · un'unica finestra di pairing per più nodi, e una pressione lunga per cancellarli · inoltro dei comandi da MQTT a ESP-NOW · Firebase Realtime Database: un albero JSON, regole basate su `$uid`, autenticazione Email/password · l'estensione `FirebaseManager` · un'unica Screen con molti arrangement e una variabile `Position` |
| **Alla fine sai** | progettare un piccolo sistema domotico in cui ogni nodo ha il suo compito, e conservare i dati condivisi in un database nel cloud protetto da un login |

> ⚠️ **Sicurezza**: come nei Capitoli 14 e 15, negli esercizi i relè comandano solo carichi a bassa tensione.

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dagli sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Cerca un badge

**Obiettivo**: con molti badge l'elenco diventa lungo. Aggiungi una `TextBox` sopra l'elenco: mentre scrivi, l'elenco mostra solo i badge il cui nome contiene il testo scritto.

**Funziona se**: scrivendo qualche lettera di un nome restano solo i badge corrispondenti; svuotando la casella tornano tutti.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Tieni in una variabile globale l'elenco completo scaricato da Firebase e costruisci una seconda lista con i soli elementi il cui nome `contains` il testo (porta entrambi in minuscolo con `downcase`). Mostra la seconda lista nella `ListView` e usa l'evento `TextChanged` della `TextBox`. Quando tocchi un elemento, ricorda che la sua posizione si riferisce alla lista filtrata.
</details>

### 2. Badge con scadenza

**Obiettivo**: quando aggiungi un badge puoi anche dargli una data di scadenza (per esempio per un ospite). Nell'elenco i badge scaduti compaiono in rosso e l'app propone di cancellarli.

**Funziona se**: aggiungendo un badge con la data di ieri, compare in rosso nell'elenco, e confermando la cancellazione sparisce da Firebase e dal nodo RFID.

<details>
<summary>Suggerimento</summary>

Firebase non ha uno schema fisso: accanto al nome del badge puoi salvare un nuovo campo, per esempio `expires`, come testo `yyyy/MM/dd`. Nell'app usa un `DatePicker` per sceglierla e confrontala con la data di oggi tramite il componente `Clock`. Per cancellare riusa la procedura del pulsante **Delete**, che toglie il badge da Firebase e invia il comando via MQTT.
</details>

### 3. Chi è entrato? *(sfida)*

**Obiettivo**: ogni volta che un badge viene avvicinato al lettore, l'app mostra chi era (il nome salvato in Firebase) e se l'accesso è stato concesso, anche quando sei fuori casa.

**Funziona se**: avvicinando un badge al lettore, entro pochi secondi l'app mostra il nome del badge e il risultato.

<details>
<summary>Suggerimento</summary>

Il nodo RFID non parla con MQTT: parla solo con il termostato. Aggiungi un nuovo tipo di messaggio (per esempio `MSG_BADGE_ACCESS = 6`) che il nodo RFID invia al termostato dopo ogni lettura, con l'UID e il risultato. Il termostato lo pubblica su un nuovo topic, per esempio `home/badge/access`. Nell'app cerca l'UID nell'elenco scaricato da Firebase per trovare il nome. Ricorda di aggiornare il formato del messaggio in **tutti e tre** gli sketch.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1. Per il sensore finestra e il termostato, vedi anche il quaderno del Capitolo 14.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Sign In fallisce anche con la password giusta | L'indirizzo email non è stato confermato, oppure Email/password non è attivato | Apri il link ricevuto per email; in Firebase, **Authentication → Metodo di accesso**, attiva Email/password |
| L'app non riesce a leggere o scrivere i badge | La regola basata su `$uid` non è stata pubblicata, oppure `databaseURL` e `apiKey` sono sbagliati | Pubblica la regola nella scheda **Rules** e ricopia i due valori dalle impostazioni dell'app web |
| Il nodo RFID non si accoppia: il LED blu non lampeggia 4 volte | La finestra di pairing del termostato è chiusa | Premi il pulsante di pairing del termostato (*PAIRING MODE ACTIVE*), poi premi brevemente il pulsante del nodo RFID |
| Un badge viene aggiunto nell'app ma il nodo RFID lo rifiuta ancora | Il nodo RFID non è accoppiato, oppure il termostato non è collegato al broker | Controlla il pairing; controlla sul Serial Monitor del termostato che MQTT sia collegato e che il comando arrivi |
| Lo stato del termostato non compare nell'app | I dati MQTT non sono stati inviati al termostato, oppure l'app non è collegata al broker | Ripeti la configurazione dalla rete `Thermostat_Setup` con broker, porta 8883, utente e password |
| Dopo una pressione lunga sul pulsante di pairing, sensore finestra e nodo RFID non funzionano più | **Il termostato funziona così**: 5 secondi sul pulsante di pairing cancellano tutti i nodi accoppiati | Accoppia di nuovo i due nodi, come nella prima configurazione |
| L'app non legge l'UID con l'NFC | L'estensione non funziona nel Companion, oppure l'NFC è spento | Crea l'APK e installalo, e accendi l'NFC |
| Il nodo RFID ha perso l'accoppiamento ma non vuoi perdere i badge | — | Tieni premuto il pulsante del nodo RFID per 5 secondi: cancella solo l'accoppiamento, non l'elenco dei badge |
