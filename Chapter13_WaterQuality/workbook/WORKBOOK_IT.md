# Capitolo 13 – Quaderno di lavoro

Materiale extra per il Capitolo 13 di *App Inventor & ESP32* (**Monitoraggio della qualità dell'acqua (TDS, Torbidità, Temperatura + ThingSpeak)**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Intermedio |
| **Tempo stimato** | **Il capitolo**: circa 3,5–4 ore (campioni e sketch di calibrazione 1 ora, canale ThingSpeak 20 min, cablaggio 20 min, sketch principale 45 min, app 1 ora)<br>**Gli esercizi qui sotto**: circa 30–90 minuti ciascuno |
| **Prima fai** | Capitolo 6 (DS18B20) e Capitolo 12 (configurazione da Access Point, invio dei dati online, grafici) |
| **Cosa serve** | Scheda ESP32, sensore TDS ("TDS Meter Analog Sensor V1.0"), sensore di torbidità JD23-2 (tipo SEN0189), sonda DS18B20 waterproof, pulsante, LED con resistenza da 220 Ω, breadboard e cavetti, acqua distillata, sale da cucina, farina o latte, una bilancia, un telefono Android, un account gratuito ThingSpeak |
| **Concetti nuovi** | TDS e torbidità · taratura di sensori analogici con campioni di riferimento preparati in casa · compensazione del TDS in base alla temperatura · uno sketch di calibrazione interattivo guidato dal Serial Monitor · canali, campi e API key di scrittura e lettura di ThingSpeak · lettura dell'ultima riga per trovare l'indirizzo IP della scheda · tre grafici contemporaneamente · fuso orario e numero massimo di risultati |
| **Alla fine sai** | trasformare una tensione in una misura vera attraverso la taratura, e registrare e consultare più grandezze su una piattaforma IoT |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. L'ultima lettura a colpo d'occhio

**Obiettivo**: quando si apre l'app, la schermata principale mostra gli ultimi valori di TDS, torbidità e temperatura, e colora il TDS: verde sotto i 300 ppm, arancione da 300 a 600 ppm, rosso oltre.

**Funziona se**: aprendo l'app, i valori coincidono con l'ultima riga del canale ThingSpeak, con il colore giusto.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. All'avvio l'app legge già l'ultima riga del canale per trovare l'indirizzo IP (`field4`): la stessa risposta contiene anche `field1`, `field2` e `field3`. Mostrali in tre etichette e scegli il `TextColor` di quella del TDS con un `if … else if … else`. Le fasce di colore sono solo un esempio: adattale al tuo uso.
</details>

### 2. Letture più stabili

**Obiettivo**: ogni valore viene da un solo `analogRead()`, quindi può saltare un poco da una lettura all'altra. Rendi più stabili le letture analogiche.

**Funziona se**: con le sonde ferme nella stessa acqua, i valori inviati a ThingSpeak cambiano molto meno da una lettura all'altra.

<details>
<summary>Suggerimento</summary>

Invece di una sola lettura, fanne per esempio 21 a pochi millisecondi di distanza, mettile in un array, ordinale e usa quella di mezzo (la **mediana**): una singola lettura sbagliata non cambia più il risultato. Fallo per entrambi i sensori analogici, prima della conversione in volt.
</details>

### 3. Nessuna lettura persa senza WiFi *(sfida)*

**Obiettivo**: se il WiFi cade, le letture di quel periodo vanno perse. Conservale nella memoria dell'ESP32 e inviale tutte a ThingSpeak quando la connessione torna, ognuna con il suo orario.

**Funziona se**: spegnendo il router per qualche minuto e poi riaccendendolo, il canale mostra anche le letture dei minuti senza WiFi.

<details>
<summary>Suggerimento</summary>

Tieni le letture in un array usato come buffer circolare, ognuna con l'ora in cui è stata fatta (per avere l'ora vera, guarda l'esercizio 3 del Capitolo 11 sull'NTP). Quando la connessione torna, inviale con la funzione **bulk write** di ThingSpeak, che accetta molte righe in un'unica richiesta JSON, ognuna con il suo `created_at`. Leggi la documentazione di ThingSpeak per il formato esatto e i suoi limiti.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Il Serial Monitor segnala un errore della DS18B20 e manca la temperatura | La sonda non risponde sul GPIO 4 | DATA della schedina della sonda al GPIO 4, VCC a 3.3V, GND a GND; il TDS viene comunque compensato usando 25 °C |
| Il TDS è sempre 0 | La sonda non è collegata alla schedina, non è nell'acqua, oppure AOUT non è sul GPIO 35 | Inserisci la sonda nel jack della schedina, immergila e controlla AOUT sul GPIO 35 |
| I valori di TDS o torbidità non hanno senso | Le tre costanti dello sketch di calibrazione non sono state copiate in `WaterQuality.ino` | Esegui di nuovo lo sketch di calibrazione (comandi `T`, `A`, `D`) e copia le tre costanti che stampa |
| La torbidità cambia se muovi la sonda o accendi la luce | Il sensore misura la luce: la luce ambiente lo disturba | Fai le misure in un contenitore scuro, oppure copri il sensore |
| Sul Serial Monitor la risposta di ThingSpeak non è 200, oppure il numero di riga è 0 | La Write API Key è sbagliata, oppure i dati vengono inviati troppo spesso | Ricopia la Write API Key; con l'account gratuito non inviare più spesso di ogni 15 secondi |
| L'app non trova l'indirizzo IP della scheda | Il canale non ha il quarto campo, oppure Channel ID e Read API Key sono sbagliati | Crea il canale con quattro campi (TDS, Turbidity, Temperature, Ip Address) e controlla le impostazioni nell'app |
| La schermata Parameters non salva l'intervallo | Il telefono non è sulla stessa rete dell'ESP32 | Ricollega il telefono alla rete di casa e riapri l'app |
| Gli orari nei grafici sono sbagliati | Il fuso orario nella schermata Parameters non è il tuo | Scegli il tuo fuso orario in Parameters |
| I grafici mostrano solo una parte del periodo | Il numero massimo di risultati è troppo basso | Alza il numero di risultati in Parameters, oppure scegli un periodo più breve |
| Dopo aver cambiato router l'ESP32 non si collega più | Sono ancora salvate le vecchie credenziali WiFi | Tieni premuto il pulsante di reset (GPIO 27) per 5 secondi e ripeti la configurazione con la rete `WaterQuality_Setup` |
