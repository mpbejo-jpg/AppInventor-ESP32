# Capitolo 19 – Quaderno di lavoro

Materiale extra per il Capitolo 19 di *App Inventor & ESP32* (**Videocitofono: ESP32-S3, WebSocket su Render e notifiche Pushy**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Avanzato |
| **Tempo stimato** | **Il capitolo**: circa 6–8 ore, meglio divise in più sessioni (Pushy 20 min, relay su GitHub e Render 1 ora, cablaggio 30 min, sketch 2 ore, app con tre estensioni 2 ore, prove 1 ora)<br>**Gli esercizi qui sotto**: circa 30–120 minuti ciascuno |
| **Prima fai** | Capitolo 18 (ESP32-S3 con fotocamera) e Capitolo 12 (configurazione dall'app) |
| **Cosa serve** | Scheda Freenove ESP32-S3 WROOM con fotocamera, microfono I2S INMP441, amplificatore I2S MAX98357A con altoparlante da 4 Ω, modulo relè a 1 canale, LED verde con resistenza da 220 Ω, pulsante, breadboard e cavetti, un telefono Android, account gratuiti su Pushy, GitHub e Render |
| **Concetti nuovi** | Il NAT, e perché serve un relay con un indirizzo pubblico · WebSocket: una connessione che resta aperta nei due sensi · messaggi di testo (JSON) e messaggi binari con un byte di tipo · uno stream MJPEG mostrato in un `WebViewer` · audio digitale sul bus I2S: microfono e amplificatore · un piccolo server Node.js pubblicato su Render da un repository GitHub · variabili d'ambiente per le chiavi segrete · notifiche push con Pushy e i topic · le estensioni `PushyMe`, `WebSocketExt` e `AudioStream` |
| **Alla fine sai** | trasmettere video e audio nei due sensi tra un ESP32 e un telefono in qualunque parte del mondo, e svegliare un'app con una notifica push |

> ⚠️ **Privacy e sicurezza**: il videocitofono riprende immagini e voci di chi si presenta alla porta: avvisa le persone e rispetta le regole del tuo paese. Il relè comanda un carico a bassa tensione; non collegarlo a una vera serratura alimentata dalla rete elettrica senza l'aiuto di chi ha esperienza.

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch, dal relay e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Quanto dura la chiamata?

**Obiettivo**: durante una chiamata l'app mostra da quanto tempo è in corso, in minuti e secondi.

**Funziona se**: rispondendo a una chiamata, il contatore parte da 00:00 e cresce ogni secondo; chiudendo la chiamata si ferma.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Usa un `Clock` con intervallo di 1000 ms: avvialo in `WebSocketExt1.Connected`, dove l'app risponde alla chiamata, e fermalo quando la chiamata si chiude. A ogni scatto aumenta un contatore e mostralo diviso in minuti e secondi (`quotient` e `modulo` nel cassetto **Math**).
</details>

### 2. Il registro delle chiamate

**Obiettivo**: aggiungi al relay una pagina `/calls` che mostra nel browser le ultime 10 chiamate, con data, ora e se qualcuno ha risposto.

**Funziona se**: dopo aver suonato qualche volta, aprendo in un browser `https://<tuo servizio>.onrender.com/calls` compare l'elenco.

<details>
<summary>Suggerimento</summary>

Tutto avviene in `server.js`. Tieni un array di chiamate: aggiungi un elemento quando arriva `call_request` e segnalo come risposto quando l'app risponde. Nel server HTTP, oltre a `/mjpeg`, rispondi a `/calls` con una piccola pagina HTML costruita dall'array. Pubblica la modifica su GitHub: Render la pubblica da solo. Ricorda che con il piano gratuito l'elenco si perde quando il servizio va a dormire.
</details>

### 3. Chi ha suonato mentre ero via? *(sfida)*

**Obiettivo**: per ogni chiamata a cui nessuno risponde, il relay conserva una foto del visitatore, e la pagina `/calls` la mostra accanto alla chiamata.

**Funziona se**: suonando senza rispondere, dopo 60 secondi la pagina `/calls` mostra la chiamata come persa, con una foto di chi era alla porta.

<details>
<summary>Suggerimento</summary>

Il relay riceve già ogni fotogramma video dall'ESP32 (i messaggi binari che iniziano con `0x01`). Durante una chiamata tieni in memoria l'ultimo fotogramma. Quando passano i 60 secondi senza risposta, copialo nell'elemento di quella chiamata. Per mostrarlo nella pagina puoi trasformarlo in testo con `buffer.toString('base64')` e metterlo in un `<img src="data:image/jpeg;base64,…">`. Tieni solo poche foto, per non riempire la memoria del piano gratuito.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| L'indirizzo del servizio non mostra *"videodoorphone relay ok"* | La pubblicazione su Render è fallita, oppure il servizio si sta svegliando | Apri i **Logs** su Render; con il piano gratuito la prima richiesta dopo una pausa può richiedere un po' di tempo: aspetta e ricarica |
| La prima chiamata dopo una lunga pausa arriva in ritardo | **Il piano gratuito di Render funziona così**: il servizio dorme quando non viene usato | Non serve fare nulla; le chiamate successive sono veloci |
| La scheda non si collega al relay | L'indirizzo è stato scritto con `https://`, oppure è sbagliato | In Render URL scrivi solo l'indirizzo, per esempio `mioRelay.onrender.com`, senza `https://` |
| La notifica non arriva | Nome del pacchetto su Pushy, chiave segreta o topic non coincidono, oppure l'app non ha il permesso per le notifiche | Controlla il nome del pacchetto (`appinventor.ai_…`), le variabili `PUSHY_API_KEY` e `PUSHY_TOPIC` su Render, e concedi le notifiche all'app |
| Lo sketch non compila | Mancano librerie, oppure la PSRAM non è attivata | Installa **ArduinoJson** e **WebSockets**; scegli **ESP32S3 Dev Module** e **OPI PSRAM** |
| Il video funziona ma non senti nulla dalla porta | Il microfono non è sul canale o sui pin previsti | INMP441: SCK al GPIO 14, WS al GPIO 1, SD al GPIO 21, L/R a GND, VDD a 3.3V |
| Chi è alla porta non ti sente | L'app non ha il permesso del microfono, oppure l'amplificatore non è alimentato | Concedi il microfono; MAX98357A: Vin a 5V, BCLK al GPIO 39, LRC al GPIO 38, DIN al GPIO 47 |
| Un fischio forte o un'eco | L'altoparlante è troppo vicino al microfono | Allontana l'altoparlante dal microfono, oppure orientali in direzioni diverse |
| La chiamata si chiude da sola | **Il relay funziona così**: senza risposta, la chiamata termina dopo 60 secondi | Rispondi entro 60 secondi |
| Open Door non fa nulla | Il modulo relè è impostato per il livello di attivazione opposto, oppure il segnale non è sul GPIO 42 | Controlla il jumper High/Low del modulo e il filo sul GPIO 42 |
