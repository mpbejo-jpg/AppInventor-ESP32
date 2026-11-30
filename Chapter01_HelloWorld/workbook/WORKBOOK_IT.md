# Capitolo 1 – Quaderno di lavoro

Materiale extra per il Capitolo 1 di *App Inventor & ESP32* (**Il Mio Primo Progetto: LED, Pulsante e Controllo da Telefono**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Principiante |
| **Tempo stimato** | **Il capitolo**: circa 1–1,5 ore (cablaggio 15 min, sketch locale 15 min, sketch Bluetooth e app 45 min)<br>**Gli esercizi qui sotto**: circa 30 minuti ciascuno |
| **Prima fai** | Capitolo 0: Arduino IDE con il pacchetto delle schede ESP32, un account App Inventor e l'app Companion sul telefono |
| **Cosa serve** | Scheda ESP32, LED rosso, resistenza da 220 Ω, pulsante, breadboard e cavetti, un telefono Android |
| **Concetti nuovi** | GPIO come ingresso e uscita · `INPUT_PULLUP` · `digitalRead` / `digitalWrite` · Serial Monitor · Bluetooth Classic (`BluetoothSerial`) · accoppiamento di un dispositivo · `ListPicker`, `BluetoothClient`, `SendText` · il blocco `if…then…else` · l'operatore OR (`\|\|`) |
| **Alla fine sai** | leggere un pulsante, comandare un LED e controllare l'ESP32 da un'app costruita da te |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Un pulsante che commuta

**Obiettivo**: nella Parte 1 il LED resta acceso solo mentre tieni premuto il pulsante. Modifica lo sketch in modo che **ogni pressione cambi lo stato del LED**: premi una volta e si accende, premi di nuovo e si spegne.

**Funziona se**: il LED resta nel nuovo stato quando rilasci il pulsante, e ogni pressione cambia lo stato una sola volta.

<details>
<summary>Suggerimento</summary>

Ti serve una variabile che ricordi lo stato del LED e un modo per accorgerti del **momento** in cui il pulsante passa da rilasciato (`HIGH`) a premuto (`LOW`), non solo del fatto che è premuto. Tieni la lettura precedente in un'altra variabile e confrontala con quella nuova.

Se a volte una pressione cambia lo stato due volte, i contatti del pulsante "rimbalzano": una breve pausa dopo ogni pressione rilevata risolve il problema.
</details>

### 2. Un terzo comando: lampeggio

**Obiettivo**: aggiungi all'app un pulsante **Blink**. Quando lo premi, il LED comincia a lampeggiare (mezzo secondo acceso, mezzo secondo spento) e continua finché non premi **On** oppure **Off**.

**Funziona se**: il LED lampeggia dopo Blink, resta acceso fisso dopo On, si spegne dopo Off, e il pulsante fisico funziona sempre.

<details>
<summary>Suggerimento</summary>

Nell'app il nuovo pulsante invia un nuovo carattere, per esempio `"2"`. Nello sketch il comando non è più solo acceso/spento: invece di una `bool` conviene una variabile con tre valori possibili (spento, acceso, lampeggio).

Per far lampeggiare il LED senza bloccare il resto del loop non usare un `delay()` lungo: usa `millis()` per controllare quanto tempo è passato dall'ultimo cambio.
</details>

### 3. L'ESP32 risponde all'app *(sfida)*

**Obiettivo**: finora il telefono parla e l'ESP32 ascolta. Ora fai parlare anche l'ESP32: quando premi il **pulsante fisico**, l'etichetta dell'app mostra `"Button pressed"`, e quando lo rilasci `"Button released"`.

**Funziona se**: l'etichetta cambia entro una frazione di secondo quando premi e rilasci il pulsante sulla breadboard.

<details>
<summary>Suggerimento</summary>

Lato ESP32, `SerialBT.println()` invia un testo al telefono. Invia il messaggio solo quando lo stato del pulsante **cambia**, non a ogni giro del loop, altrimenti inondi l'app di messaggi.

Lato app, il telefono deve controllare a intervalli regolari se è arrivato qualcosa: ti servono un componente `Clock`, `BluetoothClient1.BytesAvailableToReceive` e `ReceiveText`. È proprio quello che spiega il Capitolo 2: questa sfida è un buon assaggio.
</details>

---

## Problemi comuni

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Il caricamento fallisce con *"Failed to connect to ESP32"* | La scheda non entra in modalità di caricamento, il cavo USB è solo di ricarica o la porta è sbagliata | Tieni premuto il pulsante **BOOT** mentre l'IDE mostra *Connecting…*; prova un altro cavo USB; controlla **Strumenti → Porta** |
| Il Serial Monitor mostra simboli strani | La velocità del Serial Monitor non coincide con quella dello sketch | Imposta il Serial Monitor a **115200 baud** |
| Il LED non si accende mai | LED montato al contrario oppure manca il collegamento a GND | Il piedino lungo (anodo) va verso il GPIO 4 attraverso la resistenza, quello corto (catodo) a GND; controlla prima di tutto il filo di GND |
| Il LED è sempre acceso, anche senza premere (Parte 1) | I due fili del pulsante sono su piedini della stessa coppia interna, quindi il circuito è sempre chiuso | Usa due piedini del pulsante **diagonalmente opposti** |
| Premendo il pulsante non succede nulla, il Serial Monitor mostra sempre `1` | Il pulsante non è collegato al GPIO 5 o a GND | Controlla che un piedino vada al GPIO 5 e quello opposto a GND |
| Lo Sketch 2 non compila: *"Bluetooth is not enabled!"* | È selezionata una scheda senza Bluetooth Classic (per esempio ESP32-S3) | Seleziona **ESP32 Dev Module** in **Strumenti → Scheda** |
| `ESP32_HelloWorld` non compare nell'elenco dell'app | Il dispositivo non è stato accoppiato, oppure il Bluetooth del telefono è spento | Prima accoppia `ESP32_HelloWorld` nelle impostazioni Bluetooth del telefono, poi apri l'app |
| Il dispositivo compare, ma l'etichetta mostra *"Disconnected!"* | È caricato lo Sketch 1 invece del 2, l'ESP32 non è alimentato o è già collegato un altro telefono | Carica lo Sketch 2, controlla l'alimentazione, scollega l'altro telefono |
| *"Connected!"*, ma On e Off non fanno nulla | L'app invia caratteri diversi da quelli che lo sketch si aspetta | I pulsanti devono inviare esattamente `"1"` e `"0"`; controlla il Serial Monitor: ogni carattere ricevuto viene stampato lì |
| Dopo On, il pulsante fisico non spegne più il LED | **Non è un guasto**: il LED è acceso se il pulsante è premuto **oppure** se l'app lo ha chiesto | Premi **Off** nell'app; da quel momento il pulsante funziona come nella Parte 1 |
