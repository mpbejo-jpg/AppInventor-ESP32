# Capitolo 4 – Quaderno di lavoro

Materiale extra per il Capitolo 4 di *App Inventor & ESP32* (**Il Controllo Cromatico Avanzato: LED RGB, Potenziometro e Cursori Mobile**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Principiante |
| **Tempo stimato** | **Il capitolo**: circa 1,5 ore (cablaggio 20 min, sketch locale 20 min, sketch Bluetooth e app 50 min)<br>**Gli esercizi qui sotto**: circa 30–45 minuti ciascuno |
| **Prima fai** | Capitoli 1 e 2 |
| **Cosa serve** | Scheda ESP32, LED RGB a catodo comune, potenziometro lineare da 10 kΩ, tre pulsanti, tre resistenze da 220 Ω, breadboard e cavetti, un telefono Android |
| **Concetti nuovi** | PWM e luminosità da 0 a 255 (`ledcWrite`, `analogWrite`) · potenziometro e `map()` da 0–4095 a 0–255 · miscela di rosso, verde e blu · un filtro di tolleranza perché due comandi non si sovrascrivano · un comando di testo con più numeri (`C255,128,0`) e `parseInt()` · il componente `Slider` |
| **Alla fine sai** | regolare la luminosità di un LED, mescolare i colori e far lavorare insieme un comando fisico e il telefono sullo stesso valore |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. L'anteprima del colore

**Obiettivo**: aggiungi all'app un rettangolo colorato che mostri sempre il colore che stai mescolando con i tre cursori.

**Funziona se**: muovendo i cursori, il rettangolo nell'app prende lo stesso colore del LED.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Un `HorizontalArrangement` con un'altezza fissa fa da rettangolo. Nel cassetto **Colors** c'è il blocco `make color`, che riceve una lista di tre numeri (rosso, verde, blu): usalo con le tre variabili globali dei cursori e imposta il risultato come `BackgroundColor`.
</details>

### 2. Un arcobaleno che sfuma

**Obiettivo**: aggiungi all'app un pulsante **Rainbow**. Quando lo premi, il LED comincia a passare lentamente e di continuo per tutti i colori; quando muovi un cursore, l'effetto si ferma e torna il colore scelto.

**Funziona se**: dopo Rainbow il colore cambia da solo in modo graduale, e il primo movimento di un cursore ferma l'effetto.

<details>
<summary>Suggerimento</summary>

L'app invia già comandi che iniziano con `C`. Scegli una nuova lettera, per esempio `R`, e ricordala in una variabile nello sketch. Finché l'effetto è attivo, a ogni giro del loop cambia un poco i tre valori (uno sale mentre un altro scende). Quando arriva un comando `C`, disattiva l'effetto.
</details>

### 3. I cursori seguono il potenziometro *(sfida)*

**Obiettivo**: ora l'app invia i colori all'ESP32, ma se giri il potenziometro i cursori non si muovono. Fai in modo che l'ESP32 invii il nuovo colore all'app, così i cursori mostrano sempre il colore reale del LED.

**Funziona se**: girando il potenziometro, il cursore del colore selezionato si muove da solo nell'app.

<details>
<summary>Suggerimento</summary>

Lato ESP32, quando il potenziometro cambia davvero un valore (dentro il filtro di tolleranza), invia i tre valori al telefono con `SerialBT.println()`, per esempio come `255,128,0`.

Lato app ti serve quello che hai visto nel Capitolo 2: un `Clock` che controlla `BytesAvailableToReceive` e legge il testo con `ReceiveText`. Dividi il testo alle virgole (blocco `split` nel cassetto **Text**) e imposta la `ThumbPosition` dei tre cursori. Attenzione: spostare un cursore dai blocchi fa scattare `PositionChanged`, che rimanda il colore all'ESP32.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| I colori sono scambiati (il rosso appare verde, e così via) | Il tuo LED RGB ha un ordine dei pin diverso | Controlla i pin del tuo LED: l'ordine tipico è Rosso, Catodo, Verde, Blu; non si rompe nulla, basta spostare i fili |
| Il LED è acceso quando dovrebbe essere spento e i colori sembrano invertiti | Il LED è ad **anodo comune**, non a catodo comune | Usa un LED a catodo comune, con il piedino più lungo a GND |
| Il potenziometro non cambia nulla | Il piedino centrale non è sul GPIO 34, oppure quelli esterni non sono su 3.3V e GND | Piedino centrale (cursore) al GPIO 34, piedini esterni uno a 3.3V e l'altro a GND |
| Il potenziometro cambia il colore sbagliato | Cambia solo il colore scelto con i pulsanti; all'avvio è il rosso | Premi il pulsante del colore da regolare: GPIO 4 rosso, GPIO 2 verde, GPIO 15 blu |
| Il potenziometro funziona "al contrario" | I due piedini esterni sono scambiati | **Non è un guasto**; se preferisci l'altro verso, scambia i due fili esterni |
| Il colore scelto nell'app torna indietro da solo dopo un attimo | Il rumore elettrico del potenziometro è più grande della tolleranza del filtro | Nello sketch alza la tolleranza da `> 2` a `> 4` o `> 5` |
| `ESP32_RGB_Ctrl` non compare, oppure l'app si chiude con un errore | Il dispositivo non è stato accoppiato | Prima accoppia `ESP32_RGB_Ctrl` nelle impostazioni Bluetooth del telefono, poi apri l'app |
| I tre cursori non compaiono | I cursori vengono mostrati solo dopo la connessione | Scegli `ESP32_RGB_Ctrl` dall'elenco: i cursori compaiono quando la connessione riesce |
