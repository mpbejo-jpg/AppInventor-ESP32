# Capitolo 7 – Quaderno di lavoro

Materiale extra per il Capitolo 7 di *App Inventor & ESP32* (**Radio FM con TEA5767 e Display OLED: Ricerca Stazioni, Slider e Salvataggio Preferiti via BLE**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Intermedio |
| **Tempo stimato** | **Il capitolo**: circa 2,5–3 ore (cablaggio 20 min, sketch locale 40 min, sketch BLE 40 min, app 1 ora)<br>**Gli esercizi qui sotto**: circa 45–60 minuti ciascuno |
| **Prima fai** | Capitoli 5 e 6 |
| **Cosa serve** | Scheda ESP32, display OLED 128x64 I2C (SH1106), modulo radio FM TEA5767, tre pulsanti, condensatore ceramico da 100 nF (consigliato), cuffie, breadboard e cavetti, un telefono Android |
| **Concetti nuovi** | Due dispositivi sullo stesso bus I2C (`0x3C` e `0x60`) · parlare con un modulo direttamente con `Wire`, senza una libreria dedicata · frequenza, livello del segnale, mute · un'icona bitmap creata con image2cpp · tre characteristic BLE: frequenza (notify), sintonia diretta e comandi (write) · `TinyDB` e il suo `Namespace` · `Notifier` · immagini usate come pulsanti |
| **Alla fine sai** | comandare un modulo registro per registro, dividere il lavoro di un dispositivo su più canali BLE e salvare dati in modo permanente sul telefono |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. È una preferita?

**Obiettivo**: quando la radio è sintonizzata su una stazione che hai già salvato, l'app mostra il suo nome (per esempio "★ Radio Uno") accanto alla frequenza.

**Funziona se**: sintonizzandoti su una frequenza salvata, con i pulsanti o con lo slider, compare il nome; su qualunque altra frequenza sparisce.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Nel blocco che riceve la frequenza, scorri le stazioni salvate in `TinyDB` e confronta la loro frequenza con quella ricevuta. Confrontale come numeri, oppure come testo con lo stesso numero di decimali: `100.3` e `100.30` non sono lo stesso testo.
</details>

### 2. La radio ricorda l'ultima stazione

**Obiettivo**: quando spegni e riaccendi l'ESP32, la radio riparte dall'ultima stazione che stavi ascoltando, invece che dalla frequenza iniziale dello sketch.

**Funziona se**: dopo esserti sintonizzato su una stazione, spegnendo e riaccendendo, il display mostra la stessa frequenza.

<details>
<summary>Suggerimento</summary>

Usa la libreria `Preferences` (la spiega nel dettaglio il Capitolo 11): salva la frequenza ogni volta che cambia e leggila in `setup()` prima del primo `tuneTo()`. Se non è ancora stato salvato nulla, usa la frequenza iniziale. Per non consumare la memoria, salva solo quando la frequenza è rimasta uguale per qualche secondo.
</details>

### 3. Le tacche del segnale nell'app *(sfida)*

**Obiettivo**: il display mostra già quanto è forte il segnale (da 0 a 15). Mostra la stessa informazione nell'app, per esempio come barra o come numero.

**Funziona se**: sintonizzandoti su una stazione forte e su una debole, la barra nell'app cambia come quella del display.

<details>
<summary>Suggerimento</summary>

Lo sketch legge già `signalLevel`. Puoi aggiungerlo al testo che invia la characteristic della frequenza (per esempio `100.3;12`), oppure creare una nuova characteristic con **Notify**. Nell'app dividi il testo al `;` e usa il numero per la larghezza di un arrangement o per un'etichetta. Se cambi il formato del testo della frequenza, aggiorna tutti i blocchi che lo leggono.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Il display funziona, ma la radio non risponde | Il TEA5767 non è alimentato a 5V, oppure sul tuo modulo i pin sono in un ordine diverso | VDD del TEA5767 a 5V, SDA al GPIO 21, SCL al GPIO 22; controlla le scritte sul tuo modulo |
| Il display ha smesso di funzionare dopo aver aggiunto la radio | Un filo del bus condiviso è sbagliato | Entrambi i moduli condividono SDA (GPIO 21) e SCL (GPIO 22): ricontrolla ogni collegamento |
| Si sente solo rumore e la ricerca non trova stazioni | Manca l'antenna o è troppo corta | Collega l'antenna e stendila; prova vicino a una finestra |
| Si sentono fruscii o ticchettii | Il rumore elettrico dell'ESP32 arriva al modulo radio | Controlla prima l'antenna, poi aggiungi il condensatore da 100 nF il più vicino possibile a VCC e GND del TEA5767 |
| Nessun suono, ma la frequenza cambia | Il mute è attivo, oppure le cuffie non sono collegate bene | Premi il pulsante del mute (GPIO 27) e controlla il collegamento delle cuffie |
| Dopo la connessione l'app non mostra nessuna frequenza | **L'app funziona così**: la frequenza arriva solo quando cambia | Premi un pulsante sulla breadboard o nell'app: da quel momento la frequenza si aggiorna da sola |
| Lo slider sintonizza solo quando sollevi il dito | **L'app funziona così**: invia la frequenza alla fine del movimento | Trascina lo slider e rilascialo sulla frequenza che vuoi |
| Vedi stazioni salvate che non hai mai salvato | Con il Companion i progetti condividono lo stesso spazio di `TinyDB` | Dai alla proprietà `Namespace` di `TinyDB` un nome unico, per esempio `FMRadioBLE` |
| `ESP32-Radio` non compare nella scansione | Bluetooth o posizione spenti, oppure è connesso un altro telefono | Accendi Bluetooth e posizione, concedi i permessi, scollega l'altro telefono |
