# Capitolo 6 – Quaderno di lavoro

Materiale extra per il Capitolo 6 di *App Inventor & ESP32* (**Termometro con Display OLED e Trasmissione via BLE: Ricerca Dinamica di Servizi e Caratteristiche**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Intermedio |
| **Tempo stimato** | **Il capitolo**: circa 2 ore (cablaggio 20 min, sketch locale 30 min, sketch BLE 30 min, app 45 min)<br>**Gli esercizi qui sotto**: circa 30–60 minuti ciascuno |
| **Prima fai** | Capitolo 5 |
| **Cosa serve** | Scheda ESP32, display OLED 128x64 I2C (SH1106), sensore di temperatura DS18B20, resistenza da 4.7 kΩ, pulsante, breadboard e cavetti, un telefono Android |
| **Concetti nuovi** | Bus I2C e indirizzi dei dispositivi (`0x3C`) · la libreria `U8g2` · OneWire, librerie `OneWire` e `DallasTemperature` · resistenza di pull-up sulla linea dati · due characteristic: una che **notifica** il telefono, una su cui il telefono **scrive** · ricerca di servizi e characteristic dall'app, senza UUID fissi nei blocchi |
| **Alla fine sai** | mostrare dati su un display, leggere un sensore digitale e costruire un'app BLE da riusare per esplorare altri dispositivi |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Minima e massima

**Obiettivo**: aggiungi al display una seconda riga con la temperatura più bassa e quella più alta misurate da quando l'ESP32 è acceso.

**Funziona se**: scaldando il sensore con le dita la massima sale, e i due valori restano lì quando la temperatura torna normale.

<details>
<summary>Suggerimento</summary>

Ti servono due variabili `float`: fai partire la minima molto alta e la massima molto bassa, così la prima lettura valida le sostituisce entrambe. Aggiornale solo quando la lettura è valida (non `DEVICE_DISCONNECTED_C`), poi disegnale in `updateDisplay()`.
</details>

### 2. Allarme caldo nell'app

**Obiettivo**: aggiungi all'app una `TextBox` per una temperatura di allarme. Quando la temperatura ricevuta è più alta, lo sfondo dello schermo diventa rosso e il telefono vibra una volta.

**Funziona se**: impostando l'allarme poco sopra la temperatura della stanza e scaldando il sensore con le dita, lo schermo diventa rosso; quando si raffredda, torna normale.

<details>
<summary>Suggerimento</summary>

L'ESP32 invia un testo come `23.5 C`. Nel blocco che riceve le notifiche dividi il testo allo spazio (blocco `split` nel cassetto **Text**) e prendi il primo elemento: è il numero. Confrontalo con la `TextBox`. Per la vibrazione usa il componente `Sound` (cassetto **Media**) e il suo blocco `Vibrate`, e fai vibrare solo quando l'allarme **comincia**, non a ogni lettura.
</details>

### 3. Scegli l'intervallo di lettura *(sfida)*

**Obiettivo**: la temperatura viene letta ogni secondo. Aggiungi allo sketch una **terza characteristic**, su cui il telefono può scrivere l'intervallo in secondi (da 1 a 10), e usala dall'app.

**Funziona se**: dopo aver scritto `5`, l'etichetta dell'app si aggiorna ogni 5 secondi.

<details>
<summary>Suggerimento</summary>

Copia il modo in cui viene creata la characteristic dell'unità: un nuovo UUID (per esempio che termina con `…90ae`), la proprietà **Write** e un `onWrite` che trasforma il testo in numero con `toInt()` e controlla che sia tra 1 e 10. Nell'app, grazie alla ricerca dinamica, la nuova characteristic compare nella lista dopo **Get Services** senza cambiare nessun UUID nei blocchi: ti servono solo una `TextBox`, un pulsante e un `WriteStrings` verso la characteristic che scegli.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Il display resta nero | SDA e SCL sono scambiati, oppure VDD non è collegato | SDA al GPIO 21, SCK/SCL al GPIO 22, VDD a 3.3V, GND a GND |
| Il display mostra puntini a caso o l'immagine è spostata | Il tuo display usa un controller diverso (per esempio SSD1306 invece di SH1106) | Controlla il modello del tuo display e scegli nello sketch il costruttore `U8G2_…` corrispondente |
| Il Serial Monitor mostra *"Error: sensor not responding."* | Manca la resistenza da 4.7 kΩ, oppure il pin dei dati non è sul GPIO 4 | Pin centrale del DS18B20 al GPIO 4, con la resistenza da 4.7 kΩ tra questo pin e 3.3V |
| Il DS18B20 scalda pochi secondi dopo l'accensione | Il sensore è montato al contrario | **Togli subito l'alimentazione** e controlla: faccia piatta verso di te, pin in basso, da sinistra: GND, DATA, 3.3V |
| La temperatura resta ferma a 85.0 °C | 85 °C è il valore che il DS18B20 mostra prima della prima misura vera: spesso significa che il sensore non è alimentato bene | Controlla che il pin destro del DS18B20 sia a 3.3V |
| Il pulsante fisico non cambia l'unità | Il pulsante non è tra il GPIO 25 e GND | Un piedino al GPIO 25, quello opposto a GND |
| Dopo Get Services la lista è vuota o molto corta | I servizi vengono letti troppo presto, oppure la connessione non è completa | Aspetta la connessione, poi premi di nuovo Get Services |
| L'etichetta della temperatura non si aggiorna mai | In **Temperature** hai scelto la characteristic sbagliata | Temperature: la characteristic che termina con `…90ac`; Change: quella che termina con `…90ad` |
| Il pulsante dell'unità nell'app non fa nulla | Non è stata scelta la characteristic per **Change** | Premi Change e scegli la characteristic che termina con `…90ad` |
