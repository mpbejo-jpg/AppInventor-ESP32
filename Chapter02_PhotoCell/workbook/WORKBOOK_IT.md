# Capitolo 2 – Quaderno di lavoro

Materiale extra per il Capitolo 2 di *App Inventor & ESP32* (**Monitorare la Luce Ambientale: Sensore di Luce e Interrogazione via Bluetooth**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Principiante |
| **Tempo stimato** | **Il capitolo**: circa 1–1,5 ore (cablaggio 15 min, sketch locale 20 min, sketch Bluetooth e app 45 min)<br>**Gli esercizi qui sotto**: circa 30 minuti ciascuno |
| **Prima fai** | Capitolo 1 |
| **Cosa serve** | Scheda ESP32, fotoresistenza (LDR), resistenza da 10 kΩ, resistenza da 220 Ω, LED rosso, breadboard e cavetti, un telefono Android |
| **Concetti nuovi** | Ingresso analogico e `analogRead` · partitore di tensione · resistenza di pull-down · soglia · comunicazione a domanda e risposta (il telefono chiede con `?`, l'ESP32 risponde) · componente `Clock` · `ReceiveText` · `HorizontalArrangement` usato come "pseudo-LED" colorato |
| **Alla fine sai** | leggere un sensore analogico, reagire a una soglia e chiedere un valore all'ESP32 dal telefono a intervalli regolari |

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Mostra il numero

**Obiettivo**: lo pseudo-LED dice solo "buio" o "luce". Aggiungi all'app un'etichetta che mostri anche il **valore** inviato dall'ESP32.

**Funziona se**: il numero nell'app cambia quando copri e scopri la fotoresistenza, e coincide con quello del Serial Monitor.

<details>
<summary>Suggerimento</summary>

L'app riceve già il valore con `ReceiveText` per decidere il colore dello pseudo-LED. Ti servono solo una nuova `Label` e un blocco in più che ci scriva dentro il testo ricevuto.
</details>

### 2. Cambia la soglia dal telefono

**Obiettivo**: nel capitolo la soglia è fissa nello sketch (`LIGHT_THRESHOLD`). Aggiungi all'app una `TextBox` e un pulsante **Set**, per inviare una nuova soglia all'ESP32 senza ricaricare lo sketch.

**Funziona se**: dopo aver inviato una soglia più alta o più bassa, il LED si accende con più o meno luce, e il Serial Monitor mostra il nuovo valore.

<details>
<summary>Suggerimento</summary>

L'ESP32 ascolta già il carattere `?`. Scegli un altro messaggio per il nuovo comando, per esempio una `T` seguita dal numero (`T1500`). Nello sketch, quando il primo carattere è `T`, leggi il resto del testo con `toInt()` e salvalo in una variabile che prende il posto della soglia fissa (`LIGHT_THRESHOLD` è una `const`, quindi non può cambiare).

Ricorda che anche l'app confronta il valore con la stessa soglia 1500 per colorare lo pseudo-LED: nei blocchi sostituisci quel numero con una variabile globale, aggiornata quando premi **Set**.
</details>

### 3. Niente più sfarfallio *(sfida)*

**Obiettivo**: quando la luce è proprio intorno alla soglia, il LED può accendersi e spegnersi di continuo. Rendi il passaggio pulito: il LED si accende sotto un valore e si spegne solo sopra un valore **più alto**.

**Funziona se**: passando lentamente la mano sopra la fotoresistenza, il LED cambia stato una sola volta, senza sfarfallare.

<details>
<summary>Suggerimento</summary>

Usa due soglie invece di una, distanti qualche centinaio di punti, e una variabile che ricordi se il LED è acceso. Se il LED è spento controlli solo la soglia bassa, se è acceso solo quella alta. Questa tecnica si chiama **isteresi**: la usano anche i termostati.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Il Serial Monitor mostra sempre 0 | La fotoresistenza non è collegata a 3.3V, oppure il punto di lettura non è sul GPIO 4 | Un capo della fotoresistenza va a 3.3V, l'altro al GPIO 4 insieme alla resistenza da 10 kΩ |
| I valori saltano a caso | La resistenza da 10 kΩ manca o non è collegata a GND, quindi il pin resta "libero" | Controlla che l'altro capo della resistenza da 10 kΩ vada a GND |
| La logica è invertita: il LED si accende con la luce e si spegne al buio | Fotoresistenza e resistenza da 10 kΩ sono scambiate di posto | La fotoresistenza va a 3.3V, la resistenza da 10 kΩ a GND |
| Il LED non si accende mai, nemmeno al buio | La soglia non è adatta alla luce della tua stanza | Leggi i valori reali sul Serial Monitor coprendo e scoprendo il sensore, e regola `LIGHT_THRESHOLD` (e il 1500 nei blocchi dell'app) |
| Il LED non si accende ma i valori sono giusti | LED montato al contrario oppure non collegato al GPIO 2 | Piedino lungo verso il GPIO 2 attraverso la resistenza da 220 Ω, piedino corto a GND |
| `ESP32_Light_Sensor` non compare nell'elenco dell'app | Il dispositivo non è stato accoppiato | Prima accoppia `ESP32_Light_Sensor` nelle impostazioni Bluetooth del telefono, poi apri l'app |
| Connesso, ma lo pseudo-LED non cambia mai colore | Il `Clock` non è attivo, quindi l'app non invia mai `?` | Controlla che il Clock venga attivato dopo la connessione; sul Serial Monitor dovresti vedere arrivare le richieste |
| Dopo aver cambiato `LIGHT_THRESHOLD`, pseudo-LED e LED vero non sono d'accordo | L'app confronta il valore con una soglia sua, 1500, scritta nei blocchi | Cambia il numero anche nel blocco `Clock1.Timer`, in modo che coincida con lo sketch |
