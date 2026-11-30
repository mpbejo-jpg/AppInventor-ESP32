# Capitolo 5 – Quaderno di lavoro

Materiale extra per il Capitolo 5 di *App Inventor & ESP32* (**Controllo di un Servo Motore: Comando Locale e Pilotaggio via BLE con Giroscopio**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Principiante / Intermedio |
| **Tempo stimato** | **Il capitolo**: circa 1,5–2 ore (cablaggio 15 min, sketch locale 20 min, sketch BLE 30 min, app con estensione 45 min)<br>**Gli esercizi qui sotto**: circa 30–60 minuti ciascuno |
| **Prima fai** | Capitoli 1–4 |
| **Cosa serve** | Scheda ESP32, micro servo SG90, due pulsanti, breadboard e cavetti, un telefono Android con accelerometro |
| **Concetti nuovi** | Servo motore e libreria `ESP32Servo` · `millis()` per muoversi a piccoli passi · Bluetooth Low Energy: server, service, characteristic, UUID · l'advertising e perché va riavviato dopo una disconnessione · le estensioni di App Inventor (`.aix`) · l'estensione `BluetoothLE` e `WriteStrings` · l'accelerometro e la "zona morta" |
| **Alla fine sai** | portare un servo a un angolo preciso, creare un dispositivo BLE sull'ESP32 e inviargli i valori di un sensore del telefono |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Blocca la posizione

**Obiettivo**: aggiungi all'app un interruttore **Hold**. Quando è attivo, il servo resta dov'è anche se inclini il telefono; quando è spento, torna a seguire il telefono.

**Funziona se**: con Hold attivo puoi inclinare il telefono come vuoi e il servo non si muove.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Il valore viene inviato dal blocco `Clock1.Timer`, ogni 100 ms. Quando l'interruttore cambia, spegni o riaccendi la proprietà `TimerEnabled` del Clock. Attento a non riaccenderlo mentre l'app è disconnessa.
</details>

### 2. Cursore o inclinazione

**Obiettivo**: aggiungi uno `Slider` da -90 a 90 e un interruttore che scelga la sorgente: l'accelerometro, come nel capitolo, oppure il cursore.

**Funziona se**: in modalità cursore il servo segue lo slider e ignora l'inclinazione del telefono; in modalità inclinazione funziona come prima.

<details>
<summary>Suggerimento</summary>

Lo sketch non va cambiato: accetta già valori da -90 a 90. Nell'app, dentro `Clock1.Timer`, scegli quale valore inviare con un `if` che guarda l'interruttore. Il resto del blocco (arrotondamento, `make a list`, `WriteStrings`) resta uguale.
</details>

### 3. L'app vede l'angolo vero *(sfida)*

**Obiettivo**: quando muovi il servo con i pulsanti sulla breadboard, l'app non ne sa nulla. Fai in modo che l'ESP32 comunichi all'app l'angolo reale del servo e mostralo in un'etichetta.

**Funziona se**: tenendo premuto un pulsante fisico, l'etichetta nell'app segue l'angolo, da 0 a 180.

<details>
<summary>Suggerimento</summary>

Il capitolo usa una sola characteristic, su cui scrive il telefono. Aggiungine una seconda con la proprietà **Notify** (con un nuovo UUID) e, ogni volta che l'angolo cambia, chiama su di essa `setValue()` e `notify()`. Nell'app, dopo la connessione, registrati su quella characteristic con `RegisterForStrings` e mostra il valore nell'evento `StringsReceived`. Il Capitolo 6 spiega questo schema nel dettaglio.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Lo sketch non compila: manca la libreria del servo | La libreria `ESP32Servo` non è installata | Dal Library Manager installa **ESP32Servo** di Kevin Harrington / John K. Bennett |
| Il servo non si muove per niente | Il filo del segnale non è sul GPIO 18, oppure il filo rosso non è a 5V | Filo giallo (o arancione) al GPIO 18, rosso al pin V5, marrone a GND |
| Il servo scatta a vuoto, oppure l'ESP32 si riavvia da solo | Il servo assorbe più corrente di quella che la porta USB del computer riesce a dare | Alimenta il servo con un'uscita 5V esterna, collegando la sua GND anche a un pin GND dell'ESP32 |
| Il servo trema anche con il telefono in piano | Le letture dell'inclinazione non sono mai esattamente zero | L'app ha una zona morta da -1 a 1: allargala un poco, per esempio da -1,5 a 1,5 |
| Il servo gira al contrario rispetto al telefono | Dipende da come tieni il telefono e da come è montato il servo | **Non è un guasto**; se preferisci l'altro verso, cambia il segno del valore nell'app |
| `ESP32-Servo` non compare premendo Scan | Bluetooth o posizione spenti sul telefono, permessi non concessi all'app, oppure un altro telefono è già connesso | Accendi Bluetooth e posizione, concedi i permessi, scollega l'altro telefono; con il BLE **non** si accoppia nelle impostazioni del telefono |
| Dopo Disconnect l'ESP32 non si trova più | L'advertising non è stato riavviato | Mantieni la chiamata `BLEDevice::startAdvertising()` in `onDisconnect`; nel frattempo premi il tasto EN/RESET della scheda |
| Connesso, ma il servo non segue il telefono | Il Clock non è attivo, oppure il blocco usa `WriteString` invece di `WriteStrings`, oppure gli UUID non coincidono | Attiva il Clock in `Connected`, usa `WriteStrings` con `make a list`, copia gli UUID dallo sketch |
