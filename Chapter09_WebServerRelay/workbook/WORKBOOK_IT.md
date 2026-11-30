# Capitolo 9 – Quaderno di lavoro

Materiale extra per il Capitolo 9 di *App Inventor & ESP32* (**Il Relè Comandato via WiFi: l'ESP32 diventa un Web Server**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Intermedio |
| **Tempo stimato** | **Il capitolo**: circa 1,5 ore (cablaggio 15 min, sketch 30 min, app 40 min)<br>**Gli esercizi qui sotto**: circa 20–60 minuti ciascuno |
| **Prima fai** | Capitolo 6 (display OLED) |
| **Cosa serve** | Scheda ESP32, modulo relè a 1 canale 5V, display OLED 128x64 I2C (SH1106), breadboard e cavetti, un telefono Android |
| **Concetti nuovi** | WiFi in modalità Access Point (`softAP`) e l'indirizzo fisso `192.168.4.1` · un web server sull'ESP32 (`WebServer`, `server.on`) · richieste GET con parametri (`/relay?state=ON`) · codici di risposta HTTP (200, 400) · il relè e i due lati del modulo · il componente `Web` di App Inventor, `Get` e `GotText` |
| **Alla fine sai** | trasformare l'ESP32 in un piccolo web server e comandarlo via WiFi da un'app, o da qualunque browser |

> ⚠️ **Sicurezza**: fai questi esercizi solo con carichi a bassa tensione (un LED, una piccola ventola a batteria). Il lato del relè con i morsetti a vite non va mai collegato alla rete elettrica (230V) se non hai esperienza con gli impianti elettrici.

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Senza l'app

**Obiettivo**: comanda il relè usando solo il browser del telefono, senza l'app App Inventor.

**Funziona se**: scrivendo l'indirizzo giusto nel browser, il relè scatta e la pagina mostra la risposta dell'ESP32.

<details>
<summary>Suggerimento</summary>

L'app non fa niente di più di un browser: visita un indirizzo. Collega il telefono alla rete `ESP32_Relay` e apri nel browser `http://192.168.4.1/relay?state=ON`. Poi prova `state=OFF`, un valore sbagliato e l'indirizzo `/ping`: guarda ogni volta cosa risponde l'ESP32.
</details>

### 2. L'app conosce lo stato vero

**Obiettivo**: quando si apre, l'app non sa se il relè è acceso o spento. Aggiungi allo sketch un indirizzo `/status` e usalo nell'app per mostrare lo stato reale appena parte.

**Funziona se**: accendendo il relè, chiudendo l'app e riaprendola, l'app mostra che il relè è acceso.

<details>
<summary>Suggerimento</summary>

Nello sketch aggiungi un `server.on("/status", …)` con una funzione che legge il pin del relè con `digitalRead()` e risponde `ON` oppure `OFF`. Nell'app chiama `Web1.Get` su `/status` in `Screen1.Initialize`. Siccome `GotText` riceve tutte le risposte, controlla l'`url` per distinguere questa richiesta dalle altre.
</details>

### 3. Interruttore a tempo *(sfida)*

**Obiettivo**: aggiungi un parametro alla richiesta, per esempio `/relay?state=ON&minutes=5`: il relè si accende e poi si spegne da solo dopo i minuti scelti. Il display mostra quanto tempo manca.

**Funziona se**: dopo una richiesta con `minutes=1`, il relè si spegne da solo dopo un minuto e il display fa il conto alla rovescia.

<details>
<summary>Suggerimento</summary>

`server.hasArg("minutes")` ti dice se il parametro c'è, e `server.arg("minutes").toInt()` ti dà il valore. Salva il momento in cui il relè deve spegnersi (`millis()` più i minuti in millisecondi) e controllalo in `loop()`. Non usare `delay()`: il web server deve continuare a rispondere. Una normale richiesta OFF deve annullare il timer.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| La rete `ESP32_Relay` non compare sul telefono | Lo sketch non è partito, oppure il telefono cerca solo reti a 5 GHz | Controlla sul Serial Monitor che l'Access Point sia partito; l'ESP32 funziona solo a 2,4 GHz |
| Il telefono si collega alla rete e poi la lascia da solo | La rete non ha accesso a Internet e Android passa ai dati mobili | Conferma "resta connesso" quando Android ti avvisa; se serve, spegni i dati mobili durante la prova |
| L'app mostra un errore e non succede nulla | Il telefono non è sulla rete dell'ESP32, oppure l'indirizzo IP è sbagliato | Collegati a `ESP32_Relay` (password `Relay_123`) e controlla che la casella contenga `192.168.4.1` |
| Il Notifier mostra il codice 400 | La richiesta non è scritta bene: manca il parametro `state`, oppure il valore non è esattamente `ON` o `OFF` | Controlla come viene costruito l'indirizzo nei blocchi: `/relay?state=ON` oppure `/relay?state=OFF`, in maiuscolo |
| Il relè non scatta | VCC non è a 5V, oppure IN non è sul GPIO 26 | VCC al pin V5, GND a GND, IN al GPIO 26 |
| ON spegne il relè e OFF lo accende | Il tuo modulo relè si attiva con livello LOW, mentre lo sketch si aspetta un modulo attivo HIGH | Scambia `HIGH` e `LOW` in `handleRelay()` e in `setup()` |
| Il relè scatta, ma il carico non si accende | Il carico è sui morsetti sbagliati | Usa COM e NO per accendere quando il relè è attivo; NC funziona al contrario |
| Il display resta nero | Le stesse cause del Capitolo 6 | SDA al GPIO 21, SCK al GPIO 22, VDD a 3.3V, GND a GND |
