# Capitolo 12 – Quaderno di lavoro

Materiale extra per il Capitolo 12 di *App Inventor & ESP32* (**Monitoraggio della qualità dell'aria (SDS011 + Google Sheet)**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Intermedio |
| **Tempo stimato** | **Il capitolo**: circa 3–3,5 ore (foglio Google e Apps Script 45 min, cablaggio 20 min, sketch 1 ora, app 1 ora)<br>**Gli esercizi qui sotto**: circa 30–90 minuti ciascuno |
| **Prima fai** | Capitoli 9 e 11 (web server, configurazione da Access Point, `Preferences`) |
| **Cosa serve** | Scheda ESP32, sensore di particolato SDS011, pulsante, LED con resistenza da 220–330 Ω, breadboard e cavetti, un telefono Android, un account Google |
| **Concetti nuovi** | PM2.5 e PM10 · comunicazione seriale (UART) con TX e RX incrociati, e una seconda porta seriale hardware · lettura di un pacchetto di dati e controllo del checksum · un foglio Google usato come database · una Web App Apps Script (`doGet`) che scrive righe, invia email e restituisce JSON · pubblicare e ripubblicare una Web App · il componente `Chart` · lo storico tra due date |
| **Alla fine sai** | registrare online e gratis i dati di un sensore, ricevere un allarme via email e consultare lo storico in un grafico sul telefono, anche fuori casa |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch, dallo script e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. La media del periodo

**Obiettivo**: nella schermata Charts, dopo una ricerca, mostra in un'etichetta la media di PM2.5 e PM10 del periodo scelto.

**Funziona se**: cercando un periodo con dati, l'etichetta mostra due medie plausibili, che cambiano se cambi le date.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. La risposta di `mode=history` viene già decodificata in una lista di record, ognuno con `pm25` e `pm10`. Scorri la lista con un blocco `for each item`, somma i valori in due variabili locali e dividi per la lunghezza della lista. Attento alla lista vuota: non dividere per zero.
</details>

### 2. L'ultima lettura nella schermata principale

**Obiettivo**: quando si apre l'app, la schermata principale mostra gli ultimi PM2.5 e PM10 registrati, con l'ora della lettura.

**Funziona se**: aprendo l'app, i valori coincidono con l'ultima riga del foglio.

<details>
<summary>Suggerimento</summary>

Aggiungi allo script un nuovo `mode`, per esempio `mode=last`, che legge l'ultima riga del foglio e la restituisce in JSON, come fa `getHistory()` per più righe. Ricorda di pubblicare una **nuova versione** della distribuzione, altrimenti la modifica non ha effetto. Nell'app chiama questo indirizzo in `Screen1.Initialize`.
</details>

### 3. Fai riposare il sensore *(sfida)*

**Obiettivo**: ventola e laser dell'SDS011 lavorano sempre, anche se la lettura avviene ogni 5 minuti. Metti il sensore a riposo tra una lettura e l'altra, e risveglialo circa 30 secondi prima di ogni lettura.

**Funziona se**: tra una lettura e l'altra la ventola dell'SDS011 si ferma, e i valori inviati al foglio restano validi.

<details>
<summary>Suggerimento</summary>

L'SDS011 accetta comandi sulla sua linea RX: uno lo mette a riposo, un altro lo risveglia (cerca "SDS011 sleep command" nella documentazione del sensore). Sono pacchetti di 19 byte che iniziano con `0xAA 0xB4` e finiscono con un checksum e `0xAB`. Inviali con `sdsSerial.write()`. Dopo il risveglio il sensore ha bisogno di un po' di tempo prima che la misura sia affidabile: aspetta circa 30 secondi prima di leggere.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Il Serial Monitor mostra *"SDS011: no valid frame received within timeout."* | TX e RX non sono incrociati, oppure il sensore non è alimentato | TXD del sensore al GPIO 16, RXD al GPIO 17, 5V a 5V, GND a GND |
| La ventola dell'SDS011 non gira | Il sensore è alimentato a 3.3V invece che a 5V | Collega il pin 5V del sensore al 5V dell'ESP32 |
| Nel foglio non vengono aggiunte righe | L'indirizzo della Web App è sbagliato, oppure l'accesso non è impostato su "Chiunque" | Ricopia l'indirizzo da **Esegui il deployment → Gestisci distribuzioni**; controlla che l'accesso sia "Chiunque" |
| Hai modificato lo script, ma non cambia nulla | Lo script non è stato ripubblicato | **Esegui il deployment → Gestisci distribuzioni**, matita, **Nuova versione**: così l'indirizzo resta lo stesso |
| L'email di allarme non arriva | Non è stato concesso il permesso di invio email, oppure la soglia è più alta del valore letto | Autorizza di nuovo lo script; per la prova imposta una soglia più bassa; controlla anche la cartella spam |
| Arriva una sola email anche se l'aria resta cattiva | **Lo sketch funziona così**: una email per ogni superamento, e al massimo una all'ora | Non serve fare nulla |
| Gli orari nel foglio sono sbagliati di una o più ore | Il fuso orario dello script non è il tuo | In Apps Script, **Impostazioni progetto**, scegli il tuo fuso orario |
| La schermata Parameters non salva | Il telefono non è sulla stessa rete dell'ESP32 | Ricollega il telefono alla rete di casa; l'IP viene letto dalla cella E1 del foglio |
| Il grafico è vuoto | Nelle date scelte non ci sono letture, oppure la prima riga del foglio non è quella delle intestazioni | Scegli date con dati; la prima riga deve contenere `Timestamp`, `PM2_5`, `PM10` |
| Dopo aver cambiato router l'ESP32 non si collega più | Sono ancora salvate le vecchie credenziali WiFi | Tieni premuto il pulsante di reset (GPIO 27) per 5 secondi e ripeti la prima configurazione con la rete `AirQuality_Setup` |
