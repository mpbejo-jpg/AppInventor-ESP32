# Capitolo 8 – Quaderno di lavoro

Materiale extra per il Capitolo 8 di *App Inventor & ESP32* (**Sensore di Parcheggio: Misurazione con sensore Laser, LED RGB e Segnale Acustico via BLE**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Intermedio |
| **Tempo stimato** | **Il capitolo**: circa 2 ore (cablaggio 15 min, sketch locale 30 min, sketch BLE 30 min, app 45 min)<br>**Gli esercizi qui sotto**: circa 30–60 minuti ciascuno |
| **Prima fai** | Capitolo 4 (LED RGB) e Capitoli 5–6 (BLE) |
| **Cosa serve** | Scheda ESP32, sensore di distanza VL53L1X, LED RGB a catodo comune, tre resistenze da 220 Ω, breadboard e cavetti, un telefono Android |
| **Concetti nuovi** | Sensore laser a tempo di volo e libreria `SparkFun_VL53L1X` · un colore graduale dal verde al rosso con `map()` · una characteristic con **Notify** che invia ogni nuova misura · il componente `Sound` e un file audio in Media · un `Clock` il cui intervallo cambia con la distanza (`UpdateBeepInterval`) |
| **Alla fine sai** | misurare una distanza con precisione, trasformare un numero in un colore e in un suono graduali, e cambiare i tempi di un'app mentre funziona |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Una distanza colorata

**Obiettivo**: nell'app mostra la distanza in centimetri invece che in millimetri, e colora l'etichetta: verde oltre 50 cm, giallo tra 20 e 50 cm, rosso sotto i 20 cm.

**Funziona se**: avvicinando la mano al sensore, il numero scende e il colore dell'etichetta passa dal verde al giallo al rosso.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Nel blocco che riceve la distanza, dividi per 10 e arrotonda il risultato. Poi usa un `if … else if … else` per scegliere il `TextColor` dell'etichetta.
</details>

### 2. Stop!

**Obiettivo**: sotto i 10 cm il LED sulla breadboard non deve essere solo rosso: deve **lampeggiare** rosso velocemente, come un vero avviso.

**Funziona se**: sotto i 10 cm il LED lampeggia rosso; sopra i 10 cm torna al normale colore graduale.

<details>
<summary>Suggerimento</summary>

Lo sketch ha già `DIST_NEAR = 100` (10 cm). Quando la distanza è sotto questo valore, accendi e spegni il rosso usando `millis()` invece di `delay()`, così le misure e le notifiche BLE continuano.
</details>

### 3. Scegli la distanza di avviso *(sfida)*

**Obiettivo**: il beep parte entro 1 metro, e a 1 metro il LED è tutto verde. Fai scegliere questa distanza all'utente dall'app (per esempio 50 cm per un garage piccolo), e inviala anche all'ESP32.

**Funziona se**: dopo aver impostato 50 cm, il beep parte solo entro 50 cm e il LED è tutto verde da 50 cm in poi.

<details>
<summary>Suggerimento</summary>

Il limite lontano è scritto due volte: `DIST_FAR = 1000` nello sketch e lo stesso valore nell'app, usato da `UpdateBeepInterval`. Nell'app sostituiscilo con una variabile globale presa da una `TextBox` o da uno `Slider`. Nello sketch aggiungi una characteristic con la proprietà **Write** che riceve il nuovo valore e lo salva in una variabile al posto della `const`.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Lo sketch non compila: manca la libreria del sensore | La libreria SparkFun non è installata | Dal Library Manager installa **SparkFun VL53L1X** di SparkFun Electronics |
| Il Serial Monitor mostra *"Error: VL53L1X not detected"* e non succede altro | Il sensore non risponde sul bus I2C | VIN a 3.3V, GND a GND, SCL al GPIO 22, SDA al GPIO 21; controlla le scritte sul tuo modulo, perché l'ordine dei pin cambia tra i produttori |
| La distanza è strana o sempre uguale | La finestrella del sensore è coperta (per esempio dalla pellicola protettiva) o sporca | Togli la pellicola protettiva, se c'è, e pulisci la finestrella |
| La distanza salta su alcuni oggetti | Superfici molto scure o lucide, oppure il sole forte, disturbano il laser | Prova con un oggetto chiaro e opaco, lontano dalla luce diretta del sole |
| I colori del LED sono scambiati | I colori del LED sono sui pin sbagliati, oppure il tuo LED ha un ordine dei pin diverso | Rosso sul GPIO 25, verde sul GPIO 26, blu sul GPIO 27, piedino più lungo (catodo) a GND |
| Il telefono non fa mai beep | **L'app funziona così** oltre il metro, oppure il volume del telefono è basso | Avvicina la mano entro un metro e alza il volume multimediale del telefono |
| Il beep non si sente proprio | Il file `beep.wav` non è in Media, oppure non è impostato come `Source` di `Sound1` | Carica `beep.wav` in Media e sceglilo nella proprietà `Source` |
| `ESP32_ParkingSensor` non compare nella scansione | Bluetooth o posizione spenti, oppure è connesso un altro telefono | Accendi Bluetooth e posizione, concedi i permessi, scollega l'altro telefono |
