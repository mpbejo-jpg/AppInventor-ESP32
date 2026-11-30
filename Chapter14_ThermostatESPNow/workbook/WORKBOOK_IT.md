# Capitolo 14 – Quaderno di lavoro

Materiale extra per il Capitolo 14 di *App Inventor & ESP32* (**Domotica ESP-NOW: Termostato e Sensore Finestra**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Avanzato |
| **Tempo stimato** | **Il capitolo**: circa 4–5 ore (cablaggio delle due schede 45 min, sketch del termostato 1,5 ore, sketch del sensore finestra 45 min, pairing e prove 30 min, app 1 ora)<br>**Gli esercizi qui sotto**: circa 30–120 minuti ciascuno |
| **Prima fai** | Capitolo 6 (DS18B20), Capitoli 10–11 (display touch) e Capitolo 12 (configurazione WiFi dall'app) |
| **Cosa serve** | Due schede ESP32, display touch ILI9341, sonda DS18B20, resistenza da 4.7 kΩ, modulo relè a 4 canali, contatto reed con magnete, LED con resistenza da 220–330 Ω, tre pulsanti, breadboard e cavetti, un telefono Android |
| **Concetti nuovi** | ESP-NOW: due schede che si parlano senza router · broadcast e unicast · il canale WiFi e perché il sensore deve trovarlo · pairing automatico salvato con `Preferences` · Deep Sleep e risveglio da un pin (`ext0`) su un GPIO compatibile RTC · contatto reed · stadi della ventola con isteresi · WiFi ed ESP-NOW sulla stessa scheda · un web server con lo stato in JSON e una POST per le credenziali |
| **Alla fine sai** | far lavorare insieme due schede ESP32 senza rete, costruire un sensore a batteria che dorme, e comandare un impianto di riscaldamento/raffrescamento da un display touch e da un'app |

> ⚠️ **Sicurezza**: i relè comandano una ventola e una valvola. Durante gli esercizi collega solo carichi a bassa tensione (LED, piccole ventole a batteria), mai la rete elettrica.

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dagli sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Comfort ed Eco

**Obiettivo**: aggiungi all'app due pulsanti: **Comfort** imposta 21 °C, **Eco** imposta 18 °C, con un solo tocco.

**Funziona se**: premendo Comfort o Eco, la temperatura impostata sul display cambia subito a 21 o 18 °C.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Il termostato ha già `/settemp?value=22.5`: i due pulsanti chiamano lo stesso indirizzo usato da + e −, con un valore fisso. Siccome tutte le risposte arrivano in `Web1.GotText` con lo stesso JSON, la schermata si aggiorna da sola.
</details>

### 2. Da quanto è aperta la finestra?

**Obiettivo**: quando la finestra è aperta, il display mostra non solo *WINDOW OPEN* ma anche da quanti minuti è aperta.

**Funziona se**: aprendo la finestra e aspettando, il numero di minuti sul display cresce; chiudendola, il messaggio sparisce.

<details>
<summary>Suggerimento</summary>

Sul termostato salva `millis()` nel momento in cui arriva via ESP-NOW il messaggio "finestra aperta". Finché la finestra resta aperta, ricalcola i minuti una volta al secondo e ridisegna solo quella parte dello schermo, per evitare sfarfallii.
</details>

### 3. Due finestre *(sfida)*

**Obiettivo**: il termostato accetta un solo sensore finestra. Fai in modo che ne accetti due (o più) e blocchi l'impianto se **almeno una** finestra è aperta.

**Funziona se**: aprendo una qualsiasi delle due finestre il termostato si blocca; riparte solo quando sono chiuse tutte e due.

<details>
<summary>Suggerimento</summary>

Il termostato deve ricordare ogni sensore separatamente: la funzione di ricezione ESP-NOW riceve l'indirizzo MAC di chi ha inviato, quindi puoi tenere un array con gli indirizzi MAC e lo stato di ogni finestra. `windowOpen` diventa allora "almeno una aperta". Il Capitolo 16 mostra come il termostato gestisce più nodi accoppiati: guardalo prima di cominciare.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Il LED del sensore finestra lampeggia 3 volte a ogni invio | Il sensore non raggiunge il termostato, spesso perché il router ha cambiato canale WiFi | Rifai il pairing: apri la modalità pairing sul termostato, poi tieni premuto il pulsante di reset del sensore mentre premi il suo EN/RESET |
| Il sensore prova tutti i canali e poi rinuncia | La modalità pairing non era attiva sul termostato | Premi il pulsante di pairing del termostato (*PAIRING MODE ACTIVE*) **prima** di accendere o resettare il sensore |
| La finestra risulta sempre aperta | Il magnete è troppo lontano dal contatto reed, oppure il reed non è tra il GPIO 33 e GND | Avvicina il magnete al contatto reed e controlla i due fili |
| Il sensore finestra non si sveglia mai | Il contatto reed è stato spostato su un pin che non può svegliare l'ESP32 dal Deep Sleep | Usa il GPIO 33, oppure un altro pin compatibile RTC (0, 2, 4, 12–15, 25–27, 32–39) |
| Il termostato non si collega al WiFi al primo tentativo | Alcune schede falliscono il primo tentativo dopo l'accensione | **È previsto**: lo sketch riprova da solo; aspetta qualche secondo |
| L'app non si collega al termostato | L'indirizzo IP è sbagliato, oppure il telefono non è sulla rete di casa | Usa l'indirizzo IP mostrato sul display dopo la configurazione, con il telefono sulla stessa rete |
| I relè restano spenti anche se la stanza è lontana dalla temperatura impostata | La finestra è aperta, la differenza è sotto 0,5 °C, oppure la stagione è sbagliata | Chiudi la finestra; controlla estate/inverno: d'estate il termostato raffresca, d'inverno riscalda |
| La temperatura manca o è sbagliata | La DS18B20 non ha la resistenza di pull-up, oppure non è sul GPIO 26 | DATA al GPIO 26, con la resistenza da 4.7 kΩ verso 3.3V |
| Il display o il touch non funzionano bene | `User_Setup.h` o i valori di calibrazione non sono quelli del tuo display | Usa lo stesso `User_Setup.h` e gli stessi valori di calibrazione del Capitolo 10 |
