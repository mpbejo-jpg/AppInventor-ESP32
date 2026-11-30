# Capitolo 11 – Quaderno di lavoro

Materiale extra per il Capitolo 11 di *App Inventor & ESP32* (**Orologio con Meteo: ESP32, ILI9341, DS3231 e OpenWeatherMap**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Intermedio |
| **Tempo stimato** | **Il capitolo**: circa 3–3,5 ore (account OpenWeatherMap 10 min, cablaggio 20 min, sketch 1,5 ore, app con estensione 1 ora)<br>**Gli esercizi qui sotto**: circa 30–90 minuti ciascuno |
| **Prima fai** | Capitolo 10 (stesso display, stesso `User_Setup.h` e stessi valori di calibrazione) |
| **Cosa serve** | Scheda ESP32, display touch ILI9341, modulo RTC DS3231 con batteria CR1220, pulsante, breadboard e cavetti, un telefono Android, un account gratuito OpenWeatherMap |
| **Concetti nuovi** | Access Point per la prima configurazione, poi Stazione sulla rete di casa · impostazioni salvate nella memoria permanente dell'ESP32 (`Preferences`) · l'orologio RTC DS3231 e `lostPower()` · il bus I2C spostato su pin liberi (`Wire.begin(32, 33)`) · chiamate HTTPS a un'API web e lettura della risposta JSON · un'icona meteo ricavata da un codice · pressione lunga per resettare le impostazioni · l'estensione `OpenWeatherMapExt` |
| **Alla fine sai** | costruire un dispositivo che si configura da un'app, ricorda le impostazioni, tiene l'ora e prende dati da Internet |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Il giorno della settimana

**Obiettivo**: aggiungi alla schermata dell'orologio il nome del giorno (lunedì, martedì…).

**Funziona se**: il display mostra il giorno giusto, e a mezzanotte cambia.

<details>
<summary>Suggerimento</summary>

L'ora letta dal DS3231 è un oggetto `DateTime`, che ha `dayOfTheWeek()`: restituisce un numero da 0 (domenica) a 6 (sabato). Prepara un array con i sette nomi e usa il numero come indice. Disegna il testo nello stesso punto in cui viene disegnata la data, cancellando prima quello vecchio.
</details>

### 2. Presentazione automatica

**Obiettivo**: il display passa da orologio a meteo solo quando lo tocchi. Fallo cambiare da solo ogni 10 secondi, lasciando funzionare anche il tocco.

**Funziona se**: senza toccare nulla, il display alterna orologio e meteo ogni 10 secondi; un tocco cambia subito schermata.

<details>
<summary>Suggerimento</summary>

Ricorda quando è cambiata l'ultima volta la schermata (`millis()`). In `loop()`, se sono passati più di 10 secondi, richiama lo stesso codice che usa il tocco per cambiare schermata e aggiorna il tempo. Fallo solo se il meteo è configurato, come fa il tocco.
</details>

### 3. L'ora arriva da Internet *(sfida)*

**Obiettivo**: nel capitolo data e ora le invia l'app. Visto che l'ESP32 è collegato a Internet, fai in modo che imposti da solo il DS3231, prendendo l'ora esatta da un server dell'ora (NTP).

**Funziona se**: dopo un reset delle impostazioni e una nuova configurazione WiFi, l'orologio mostra l'ora giusta senza usare la schermata Clock dell'app.

<details>
<summary>Suggerimento</summary>

`configTzTime()` (compresa nel pacchetto delle schede ESP32) si collega a un server NTP e gestisce anche il fuso orario e l'ora legale, per esempio con `"CET-1CEST,M3.5.0,M10.5.0/3"` per l'Italia e la Spagna. Una volta collegato, `getLocalTime()` riempie una struttura `tm`: usala per costruire un `DateTime` e scrivilo nel DS3231 con `rtc.adjust()`. Fallo una volta dopo la connessione e poi, per esempio, una volta al giorno.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Il meteo non arriva per la prima ora | La nuova API key di OpenWeatherMap non è ancora attiva | **Non è un errore nel codice**: dopo la registrazione può volerci fino a un'ora; aspetta e riprova |
| La "Min" di oggi sembra troppo alta | Le previsioni partono da adesso: le ore più fredde della giornata possono essere già passate | **Non è un errore di calcolo**, è un limite dell'API |
| Dopo uno spegnimento l'ora è sbagliata e riparte da una data provvisoria | La batteria CR1220 del DS3231 manca o è scarica | Inserisci una batteria CR1220 nuova e invia di nuovo data e ora dall'app |
| L'RTC non risponde | Il DS3231 è sui pin I2C predefiniti, che qui sono occupati | SDA del DS3231 al GPIO 32, SCL al GPIO 33 |
| Il touch reagisce nel punto sbagliato | I valori di calibrazione non sono quelli del tuo display | Copia in `touchCalibration` gli stessi cinque numeri usati nel Capitolo 10 |
| L'app non riesce a inviare le impostazioni WiFi | Il telefono non è collegato alla rete dell'ESP32 | Collegati a `ESP32_ArtClock_Setup` (password `12345678`) e conferma "resta connesso" |
| L'app non riesce a inviare data, ora o meteo | Il telefono non è sulla stessa rete di casa dell'ESP32, oppure l'indirizzo IP è sbagliato | Ricollega il telefono alla rete di casa e usa l'IP mostrato in alto a destra sul display |
| Toccando il display il meteo non compare | Il meteo non è ancora stato configurato | Invia città e unità di misura dalla schermata Weather dell'app |
| Dopo aver cambiato router l'orologio non si collega più | Sono ancora salvate le vecchie credenziali WiFi | Tieni premuto il pulsante di reset (GPIO 27) per 3 secondi e ripeti la prima configurazione |
