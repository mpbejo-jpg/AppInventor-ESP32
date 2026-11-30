# Capitolo 10 – Quaderno di lavoro

Materiale extra per il Capitolo 10 di *App Inventor & ESP32* (**Tris (Tic Tac Toe) su Display Touch ILI9341: Locale e in Rete via WiFi**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Intermedio |
| **Tempo stimato** | **Il capitolo**: circa 3 ore (User_Setup.h e calibrazione del touch 30 min, cablaggio 20 min, gioco locale 45 min, gioco in rete e app 1,5 ore)<br>**Gli esercizi qui sotto**: circa 30–90 minuti ciascuno |
| **Prima fai** | Capitolo 9 |
| **Cosa serve** | Scheda ESP32, display TFT SPI 2.8" con ILI9341 e touch XPT2046, breadboard e cavetti, un telefono Android |
| **Concetti nuovi** | Display TFT a colori sul bus SPI · la libreria `TFT_eSPI` e il suo file `User_Setup.h` · calibrazione del touch (`calData`) · disegnare forme e testo · una griglia 3×3 in un array a due dimensioni · controllo di righe, colonne e diagonali · un web server con più indirizzi e risposte JSON · un'unica funzione che decide ogni mossa (`makeMove`) · il componente `Canvas` e l'interrogazione periodica con un `Clock` |
| **Alla fine sai** | disegnare un'interfaccia su un display touch, scrivere le regole di un gioco e tenere sincronizzati due dispositivi attraverso un unico "arbitro" |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Nuova partita dal telefono

**Obiettivo**: a fine partita, solo un tocco sul display ne fa iniziare una nuova. Aggiungi all'app un pulsante **New game** che faccia la stessa cosa.

**Funziona se**: dopo una vittoria o un pareggio, premendo New game nell'app la griglia si svuota su entrambi gli schermi.

<details>
<summary>Suggerimento</summary>

Lo sketch ha già l'indirizzo `/reset`: basta modificare l'app. Il pulsante chiama `Web1.Get` su `http://` + IP + `/reset`. Ricorda che `GotText` riceve tutte le risposte: controlla l'`url` per gestire anche questa.
</details>

### 2. Il punteggio

**Obiettivo**: l'ESP32 conta le vittorie di X, quelle di O e i pareggi. Il punteggio compare sul display e nell'app.

**Funziona se**: dopo qualche partita, display e app mostrano gli stessi tre numeri.

<details>
<summary>Suggerimento</summary>

Aggiungi allo sketch tre contatori e aumenta quello giusto nel punto in cui si decide il risultato della partita. Aggiungili al JSON costruito da `buildStateJson()`, per esempio `"xWins":2`. Nell'app la risposta di `/state` viene già decodificata: leggi le nuove chiavi e mostrale in un'etichetta.
</details>

### 3. Gioca contro l'ESP32 *(sfida)*

**Obiettivo**: nella versione locale fai giocare l'ESP32 come O da solo: dopo ogni mossa di X sceglie una casella e gioca.

**Funziona se**: puoi giocare una partita intera da solo contro il display, e l'ESP32 non gioca mai su una casella occupata.

<details>
<summary>Suggerimento</summary>

Comincia in modo semplice: scegli una casella libera a caso. Poi rendilo più furbo, in quest'ordine: se O può vincere con una mossa, gioca lì; altrimenti, se X sta per vincere, bloccalo; altrimenti prendi il centro, poi un angolo. Per provare "se gioco qui, vinco?", metti il simbolo nella casella, chiama `checkWinner()`, poi svuota di nuovo la casella.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Lo sketch non compila, oppure il display resta bianco | `User_Setup.h` di `TFT_eSPI` non è stato configurato | Attiva `ILI9341_DRIVER`, commenta i pin dell'ESP8266 e imposta i pin dell'ESP32 come mostrato a inizio capitolo |
| Il display resta bianco anche dopo la configurazione | Un filo di controllo è sbagliato | CS al GPIO 5, RESET al GPIO 4, DC al GPIO 2, SDI al GPIO 23, SCK al GPIO 18, SDO al GPIO 19 |
| Il tocco mette il simbolo nella casella sbagliata, o specchiato | I valori di calibrazione non sono quelli del tuo display | Esegui una volta l'esempio `Touch_calibrate` di `TFT_eSPI` e copia i suoi cinque numeri in `calData` |
| Il touch non risponde per niente | T_CS non è sul GPIO 21, oppure `TOUCH_CS` non è impostato in `User_Setup.h` | T_CS al GPIO 21 e `#define TOUCH_CS 21` in `User_Setup.h` |
| Nella Parte 2 il display resta scuro | La retroilluminazione è ancora a 3.3V invece che sul GPIO 15 | Nella Parte 2 collega il pin LED del display al GPIO 15 |
| L'app mostra *"Invalid Ip Address!"* | La casella dell'indirizzo IP è vuota | Scrivi `192.168.4.1` e premi Start |
| L'app mostra un errore a ogni richiesta | Il telefono non è sulla rete dell'ESP32 | Collegati a `TicTacToe_ESP32` (password `tictactoe123`) e conferma "resta connesso" quando Android ti avvisa |
| L'app rifiuta la tua mossa | **Il gioco funziona così**: X inizia sempre e gioca sul display, O gioca nell'app, e le caselle occupate non si possono usare | Aspetta il tuo turno e scegli una casella libera |
| Le mosse del display compaiono nell'app con un piccolo ritardo | **L'app funziona così**: chiede lo stato ogni mezzo secondo | Non serve fare nulla |
