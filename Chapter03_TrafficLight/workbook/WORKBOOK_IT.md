# Capitolo 3 – Quaderno di lavoro

Materiale extra per il Capitolo 3 di *App Inventor & ESP32* (**Semaforo Intelligente: Ciclo Automatico e Chiamata Pedonale via Bluetooth**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Principiante |
| **Tempo stimato** | **Il capitolo**: circa 1,5 ore (cablaggio 20 min, sketch locale 20 min, sketch Bluetooth e app 50 min)<br>**Gli esercizi qui sotto**: circa 30–45 minuti ciascuno |
| **Prima fai** | Capitoli 1 e 2 |
| **Cosa serve** | Scheda ESP32, LED rosso, giallo e verde, tre resistenze da 220 Ω, pulsante, breadboard e cavetti, un telefono Android |
| **Concetti nuovi** | Un ciclo di fasi con tempi fissi · cicli `for` che controllano gli ingressi durante una pausa · una richiesta ricordata in una variabile (`pedestrianCallActive`) · Bluetooth nei due sensi: l'app invia `P`, l'ESP32 invia `G`, `Y` o `R` a ogni cambio di fase · tre indicatori colore nell'app |
| **Alla fine sai** | costruire un programma che passa da una fase all'altra da solo e reagisce alle richieste di un pulsante o del telefono |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. "Richiesta ricevuta"

**Obiettivo**: dopo aver premuto il pulsante di richiesta attraversamento nell'app, niente ti dice che la richiesta è stata accettata. Fai in modo che il pulsante diventi grigio e resti disattivato finché non arriva il rosso, poi si riattivi.

**Funziona se**: il pulsante resta disattivato dal momento in cui lo premi fino a quando si accende l'indicatore rosso dell'app.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Nel blocco `Click` del pulsante, dopo l'invio di `P`, imposta la sua proprietà `Enabled` a falso. Nel blocco che riceve le lettere dall'ESP32, quando la lettera è `R`, rimettila a vero.
</details>

### 2. Modalità notte

**Obiettivo**: aggiungi all'app un pulsante **Night** e un pulsante **Day**. In modalità notte il semaforo fa solo lampeggiare il giallo; in modalità giorno torna al ciclo normale.

**Funziona se**: dopo Night lampeggia solo il LED giallo, l'app mostra l'indicatore giallo, e dopo Day riparte il ciclo verde–giallo–rosso.

<details>
<summary>Suggerimento</summary>

Scegli due lettere nuove, per esempio `N` e `D`. In `checkInputs()` cambiano una variabile `bool`, proprio come `P` cambia `pedestrianCallActive`. All'inizio di `loop()`, se la modalità notte è attiva, fai lampeggiare il giallo e salta il ciclo normale. Continua a chiamare `checkInputs()` durante il lampeggio, altrimenti l'ESP32 non sentirà mai la `D`.
</details>

### 3. Un semaforo senza `delay()` *(sfida)*

**Obiettivo**: nello sketch del capitolo i 3 o 5 secondi di rosso sono un unico `delay()`: durante il rosso l'ESP32 non controlla né il pulsante né il Bluetooth. Riscrivi il ciclo in modo che gli ingressi vengano controllati **sempre**, anche durante il rosso.

**Funziona se**: una richiesta fatta durante il rosso non va persa e allunga il rosso **successivo**.

<details>
<summary>Suggerimento</summary>

Invece di aspettare, ricorda in quale fase sei e quando è cominciata (`millis()`). A ogni giro di `loop()` controlla gli ingressi, poi controlla se il tempo della fase attuale è finito: solo allora passa alla fase successiva. Questo modo di scrivere i programmi si chiama **macchina a stati**, e lo ritroverai nei capitoli successivi.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| I colori si accendono nell'ordine sbagliato | Due LED sono su pin scambiati | Rosso sul GPIO 4, giallo sul GPIO 2, verde sul GPIO 15 |
| Un LED non si accende mai | LED montato al contrario, resistenza mancante o pin sbagliato | Piedino lungo verso il GPIO attraverso la resistenza da 220 Ω, piedino corto a GND |
| Un piccolo LED blu sulla scheda lampeggia insieme al giallo | Su molte schede ESP32 il GPIO 2 comanda anche un LED integrato | **Non è un guasto**: puoi ignorarlo |
| Premendo il pulsante durante il rosso non succede nulla | **Lo sketch funziona così**: gli ingressi vengono controllati solo durante il verde e il giallo | Premi durante il verde o il giallo; l'esercizio 3 mostra come cambiare questo comportamento |
| Dopo la richiesta il rosso non si allunga | La richiesta viene usata al **prossimo** rosso, non a quello in corso | Premi durante il verde o il giallo e aspetta il rosso: dura 5 secondi invece di 3 |
| `ESP32_HelloWorld` non compare nell'elenco dell'app | Il dispositivo non è stato accoppiato | Prima accoppia `ESP32_HelloWorld` nelle impostazioni Bluetooth del telefono, poi apri l'app |
| Il telefono mostra due dispositivi `ESP32_HelloWorld` | Il Capitolo 1 usava lo stesso nome: se hai usato una scheda diversa, il vecchio accoppiamento è ancora lì | Elimina il vecchio accoppiamento dalle impostazioni Bluetooth del telefono, oppure scegli il dispositivo giusto |
| Connesso, ma i tre indicatori non cambiano mai | Il `Clock` non è attivo, oppure l'app non riconosce le lettere | Controlla che il Clock venga attivato dopo la connessione e che i blocchi confrontino il testo con `R`, `Y` e `G` |
