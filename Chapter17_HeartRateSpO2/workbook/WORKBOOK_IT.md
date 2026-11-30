# Capitolo 17 – Quaderno di lavoro

Materiale extra per il Capitolo 17 di *App Inventor & ESP32* (**Saturimetro con MAX30102: Display OLED, Forma d'Onda via BLE e utilizzo dell'IA Gemini**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Intermedio / Avanzato |
| **Tempo stimato** | **Il capitolo**: circa 3,5–4 ore (cablaggio 15 min, sketch locale 1 ora, sketch BLE 45 min, pagina della forma d'onda 30 min, app con Gemini 1,5 ore)<br>**Gli esercizi qui sotto**: circa 30–90 minuti ciascuno |
| **Prima fai** | Capitoli 5–6 (BLE e display OLED) |
| **Cosa serve** | Scheda ESP32, display OLED 128x64 I2C (SH1106), modulo sensore MAX30102, breadboard e cavetti, un telefono Android, una API key di Gemini (piano gratuito) |
| **Concetti nuovi** | Fotopletismografia (PPG): vedere il battito con la luce · come si stima la SpO2 dalla luce rossa e infrarossa · la libreria `SparkFun MAX3010x` e la sua FIFO · rilevamento del dito con una soglia · media mobile e scarto dei valori anomali · due characteristic Notify: valori e forma d'onda · una pagina HTML/JavaScript in un `WebViewer` che disegna una traccia a scorrimento · una misura di 30 secondi con conto alla rovescia · una richiesta a Gemini con un prompt costruito dai dati · tenere privata una API key |
| **Alla fine sai** | leggere un sensore biometrico, mostrare un segnale in tempo reale sul telefono e chiedere a un'intelligenza artificiale generativa di commentare dei dati |

> ⚠️ **Non è un dispositivo medico.** Il progetto e gli esercizi hanno solo scopo didattico: non usare mai questi valori per decisioni sulla salute.

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Valori colorati

**Obiettivo**: colora l'etichetta della SpO2 nell'app: verde dal 95% in su, arancione dal 90% al 94%, rosso sotto il 90%. Aggiungi sotto una breve nota: *"Solo a scopo didattico, non è un dispositivo medico"*.

**Funziona se**: il colore dell'etichetta segue il valore ricevuto, e la nota è sempre visibile.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. L'ESP32 invia un testo come `91,96` (battito, SpO2): viene già diviso nel blocco che aggiorna le etichette. Dopo aver scritto la SpO2, scegli il `TextColor` con un `if … else if … else`. Quando il valore è `0` (dito assente), usa un colore neutro.
</details>

### 2. Un cuore che batte sul display

**Obiettivo**: aggiungi al display una piccola icona a forma di cuore che lampeggia al ritmo del battito misurato.

**Funziona se**: con il dito sul sensore, il cuore lampeggia più o meno tante volte quanto indica il battito (per esempio 70 volte al minuto a 70 bpm), e resta fermo senza dito.

<details>
<summary>Suggerimento</summary>

Disegna un'icona 16×16 e trasformala in numeri con image2cpp, come nel Capitolo 7. Dal battito ricavi il tempo tra due battiti: `60000 / bpm` millisecondi. Con `millis()` accendi il cuore per circa 150 ms ogni volta che è passato questo intervallo, e non fare nulla finché il battito non è valido. Ridisegna solo la zona dell'icona. Se invece vuoi seguire i picchi veri, cerca i momenti in cui il segnale infrarosso smette di salire e comincia a scendere.
</details>

### 3. Le mie misure *(sfida)*

**Obiettivo**: salva sul telefono ogni misura di 30 secondi, con data, battito medio, SpO2 media, condizione (a riposo o dopo uno sforzo) e il commento di Gemini. Aggiungi una schermata che mostra l'elenco; toccando una misura se ne vedono i dettagli.

**Funziona se**: dopo qualche misura, chiudendo e riaprendo l'app, l'elenco le mostra ancora tutte, la più recente in alto.

<details>
<summary>Suggerimento</summary>

Usa un `TinyDB` con un suo `Namespace` (vedi il Capitolo 7). Puoi salvare un'unica lista di misure, in cui ogni misura è a sua volta una lista di valori. Alla fine di una misura e dopo la risposta di Gemini, aggiungi il nuovo elemento all'inizio della lista e salvala di nuovo. Mostrala in una `ListView` con la data e le due medie.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Il Serial Monitor mostra *"Error: MAX30102 not found. Check wiring."* | Il sensore non risponde sul bus I2C | VIN a 3.3V, GND a GND, SCL al GPIO 22 e SDA al GPIO 21, insieme al display |
| Lo sketch non compila: manca `MAX30105.h` | La libreria SparkFun non è installata | Dal Library Manager installa **SparkFun MAX3010x** |
| Il display mostra sempre *"Place your finger"* | Il dito non copre bene il sensore, quindi il valore infrarosso resta sotto la soglia | Appoggia leggermente il polpastrello sul sensore, coprendolo del tutto; non premere forte |
| I valori saltano molto o sono chiaramente sbagliati | Il dito si muove, le mani sono fredde, oppure c'è lo smalto | Tieni fermo il dito, scalda le mani, evita lo smalto; aspetta qualche secondo per la media |
| Il battito cambia "a scalini" | **L'algoritmo funziona così**: con 25 letture al secondo il battito può avere solo certi valori | Non serve fare nulla; la media e il filtro dei valori anomali lo rendono stabile |
| `ESP32_PulseOximeter` non compare nella scansione | Bluetooth o posizione spenti, oppure è connesso un altro telefono | Accendi Bluetooth e posizione, concedi i permessi, scollega l'altro telefono |
| La forma d'onda non compare nell'app | Il file `waveform.html` non è in Media, oppure il WebViewer non lo carica | Carica `waveform.html` in Media e controlla l'indirizzo con cui l'app lo carica |
| Ask to AI dà un errore | La API key manca o è sbagliata, oppure la quota gratuita è esaurita | Incolla la tua chiave in `geminiApiKey` al posto di `"YourGeminiApiKey"`; se la quota è finita, aspetta e riprova più tardi |
| Ask to AI resta disattivato | In 30 secondi non c'è stata nessuna lettura valida | Ripeti la misura tenendo fermo il dito |
