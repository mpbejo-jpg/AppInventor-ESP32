# Capitolo 15 – Quaderno di lavoro

Materiale extra per il Capitolo 15 di *App Inventor & ESP32* (**Controllo Accessi RFID via MQTT**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Avanzato |
| **Tempo stimato** | **Il capitolo**: circa 3,5–4 ore (istanza CloudAMQP 20 min, cablaggio 30 min, sketch 1,5 ore, app con due estensioni e APK 1 ora)<br>**Gli esercizi qui sotto**: circa 30–90 minuti ciascuno |
| **Prima fai** | Capitolo 12 (configurazione WiFi dall'app e `Preferences`) |
| **Cosa serve** | Scheda ESP32, lettore RFID RC522, tag MIFARE Classic, modulo relè a 1 canale, LED RGB (o tre LED) con tre resistenze, pulsante, breadboard e cavetti, un telefono Android **con NFC**, un account gratuito CloudAMQP |
| **Concetti nuovi** | RFID, tag passivi e UID dei tag MIFARE Classic · il lettore RC522 sul bus SPI e la libreria `MFRC522` · una whitelist salvata in `Preferences`, una chiave per ogni UID · MQTT: broker, topic, publish e subscribe · un broker MQTT gratuito nel cloud (CloudAMQP) con TLS sulla porta 8883 · la libreria `PubSubClient` · lettura dell'UID con l'NFC del telefono (estensione `MifareInfo`) · creare e installare un APK |
| **Alla fine sai** | riconoscere i badge RFID, gestire un elenco di accessi da ovunque e far dialogare un'app e una scheda attraverso un broker MQTT su Internet |

> ⚠️ **Sicurezza**: negli esercizi il relè comanda un LED o un carico a bassa tensione. Non collegarlo a una vera elettroserratura alimentata dalla rete elettrica senza l'aiuto di chi ha esperienza con gli impianti elettrici.

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Il registro delle conferme

**Obiettivo**: l'app riceve le conferme dell'ESP32 su `home/badge/status` (`ADDED:…`, `REMOVED:…`). Mostrale in una lista, con l'ora in cui sono arrivate, la più recente in alto.

**Funziona se**: dopo aver aggiunto e tolto qualche badge, la lista mostra ogni operazione con il suo orario.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Nel blocco che riceve i messaggi MQTT, quando il topic è `home/badge/status`, aggiungi un elemento all'inizio di una lista globale (`insert list item` all'indice 1) con l'ora presa dal componente `Clock` e il testo del messaggio. Mostra la lista in una `ListView`.
</details>

### 2. Apri la porta dall'app

**Obiettivo**: aggiungi all'app un pulsante **Open**. Apre la porta (relè per 3 secondi, LED verde) anche senza badge, da ovunque.

**Funziona se**: premendo Open, anche con il telefono sui dati mobili, il relè scatta per 3 secondi e il LED diventa verde.

<details>
<summary>Suggerimento</summary>

Scegli un nuovo topic, per esempio `home/door/open`. Nello sketch iscriviti a questo topic nello stesso punto in cui ti iscrivi a quelli dei badge, e quando arriva un messaggio richiama la stessa funzione che parte con un badge valido. Nell'app il pulsante pubblica un testo qualsiasi su quel topic. Conferma l'apertura su `home/badge/status`, così compare anche nel registro dell'esercizio 1.
</details>

### 3. Registro degli accessi e aggiunta rapida *(sfida)*

**Obiettivo**: ogni volta che viene letto un badge, l'ESP32 comunica all'app se l'accesso è stato concesso o negato. Nell'app, toccando un badge negato nella lista, il suo UID viene copiato nella schermata Tag, pronto per essere aggiunto con **Add**.

**Funziona se**: avvicinando al lettore un badge sconosciuto, compare nell'app come negato; toccandolo e premendo Add, la volta dopo lo stesso badge apre la porta.

<details>
<summary>Suggerimento</summary>

In `pollRfid()` hai già l'UID e il risultato di `isBadgeValid()`: pubblicali su un nuovo topic, per esempio `home/badge/access`, come `GRANTED:A35F1208` oppure `DENIED:A35F1208`. Nell'app dividi il messaggio ai `:` (blocco `split`), tieni gli eventi in una lista e, in `AfterPicking` della `ListView`, copia l'UID nel campo `tbTag`.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Il lettore non legge nessun badge | L'RC522 è alimentato a 5V, oppure un filo SPI è sbagliato | Alimentazione a **3.3V**; RST al GPIO 22, SDA (CS) al GPIO 21, SCK al GPIO 18, MISO al GPIO 19, MOSI al GPIO 23 |
| Il LED blu continua a lampeggiare | La scheda non è collegata al WiFi | Controlla nome e password della rete di casa; se sono sbagliati, tieni premuto il pulsante di reset (GPIO 33) per 5 secondi e ripeti la configurazione con `RFID_Setup` |
| Il WiFi va, ma MQTT non si collega | Host, porta, utente o password non coincidono con i dati di CloudAMQP | Copiali esattamente da **MQTT details**, con la porta 8883 |
| L'app non legge l'UID del badge | L'estensione `MifareInfo` non funziona nel Companion, oppure l'NFC è spento | Crea l'APK e installalo; accendi l'NFC nelle impostazioni del telefono; avvicina il badge al retro del telefono |
| Un badge aggiunto dall'app viene ancora rifiutato | L'UID scritto nell'app è diverso da quello che vede il lettore | Confrontalo con il Serial Monitor (*"Badge detected: …"*): l'ESP32 usa lettere esadecimali maiuscole senza spazi, per esempio `A35F1208` |
| L'app non riceve le conferme | L'app non è collegata al broker, oppure non è iscritta a `home/badge/status` | Controlla che l'app si colleghi dopo il salvataggio dei dati MQTT e si iscriva al topic di stato |
| Acceso e spento del relè sono invertiti | Il tuo modulo relè si attiva con il livello opposto | Scambia nello sketch i livelli scritti sul pin del relè |
| Le impostazioni non arrivano alla scheda | Il telefono non è collegato alla rete `RFID_Setup` | Collegati a `RFID_Setup`, conferma "resta connesso", poi premi Save nell'app |
