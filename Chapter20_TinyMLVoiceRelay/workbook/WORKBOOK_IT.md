# Capitolo 20 – Quaderno di lavoro

Materiale extra per il Capitolo 20 di *App Inventor & ESP32* (**Comandi vocali con il TinyML: Edge Impulse, ESP32, MQTT e Gemini**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Avanzato |
| **Tempo stimato** | **Il capitolo**: circa 6–8 ore, meglio divise in più sessioni (download e preparazione del dataset 1 ora, progetto Edge Impulse e addestramento 1,5 ore, cablaggio 20 min, due sketch 2 ore, app con Gemini 2 ore)<br>**Gli esercizi qui sotto**: circa 30–180 minuti ciascuno |
| **Prima fai** | Capitolo 15 (MQTT e CloudAMQP), Capitolo 17 (OLED e Gemini) e Capitolo 19 (microfono INMP441) |
| **Cosa serve** | ESP32 Dev Module (ESP-WROOM-32), microfono I2S INMP441, display OLED 1.3" SH1106, modulo relè a 4 canali 5V, pulsante, breadboard e cavetti, un telefono Android, account gratuiti su Edge Impulse e CloudAMQP, una API key di Gemini |
| **Concetti nuovi** | TinyML: addestramento nel cloud, inferenza sul microcontrollore · quantizzazione (int8) · keyword spotting e perché è diverso dal riconoscimento vocale · il dataset Google Speech Commands e un sottoinsieme bilanciato · un impulse di Edge Impulse: finestra audio, blocco MFCC, classificazione · rete neurale, cicli di addestramento, learning rate, data augmentation · accuratezza e model testing · esportare una libreria Arduino e `run_classifier()` · soglia di confidenza e filtro sul volume · comandi di due parole con un tempo limite · un messaggio MQTT retained · frasi libere interpretate da Gemini |
| **Alla fine sai** | addestrare una piccola rete neurale, farla girare su un ESP32 senza Internet e combinarla con una grande intelligenza artificiale nel cloud |

> ⚠️ **Sicurezza**: come nei capitoli precedenti, durante gli esercizi i relè comandano solo carichi a bassa tensione.

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dagli sketch, dal modello e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Il registro dei comandi vocali

**Obiettivo**: l'ESP32 pubblica ogni comando vocale eseguito su `home/relay/voice`. Mostrali nell'app in una lista, con l'orario, il più recente in alto.

**Funziona se**: dopo aver detto qualche comando al microfono, l'app li mostra tutti con il loro orario.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Nel blocco che riceve i messaggi MQTT, quando il topic è `home/relay/voice`, aggiungi un elemento all'inizio di una lista globale (`insert list item` all'indice 1) con l'ora presa dal `Clock` e il testo del messaggio, poi mostra la lista in una `ListView`. Tieni solo gli ultimi 20 elementi.
</details>

### 2. Quanto è sicuro il modello?

**Obiettivo**: quando l'ESP32 riconosce una parola, il display mostra anche la probabilità, per esempio *"Heard: three (92%) - on/off?"*. Poi prova valori diversi di `CONFIDENCE_THRESHOLD`.

**Funziona se**: il display mostra la percentuale; con la soglia a 0.70 l'ESP32 reagisce più facilmente ma sbaglia di più, con 0.90 sbaglia di meno ma a volte non ti sente.

<details>
<summary>Suggerimento</summary>

Il risultato di `run_classifier()` contiene un punteggio per ogni etichetta: lo sketch usa già il più alto per confrontarlo con `CONFIDENCE_THRESHOLD`. Moltiplicalo per 100, arrotondalo e aggiungilo al messaggio passato a `showMessage()`. Per provare la soglia, prova ogni valore con gli stessi 20 comandi e conta quanti vengono eseguiti bene e quanti sbagliati.
</details>

### 3. Una parola nuova: "stop" *(sfida)*

**Obiettivo**: insegna al modello una parola nuova, **stop**, che spegne tutti e quattro i relè con una sola parola.

**Funziona se**: dicendo "stop", tutti i relè si spengono, il display lo conferma e l'app aggiorna lo stato.

<details>
<summary>Suggerimento</summary>

"stop" è già nel dataset, ma lo script la usa tra le parole `unknown`: spostala da `$unknownWords` a `$keywords` e crea di nuovo la cartella del dataset. In Edge Impulse cancella i vecchi dati, carica quelli nuovi, rigenera le caratteristiche e addestra il modello: le uscite diventano nove. Esporta di nuovo la libreria (mantiene il nome `VoiceRelay_inferencing`) e, nello sketch, gestisci la nuova etichetta: a differenza di `on` e `off`, non ha bisogno di un numero prima.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Lo sketch non compila: manca `VoiceRelay_inferencing` | La libreria esportata da Edge Impulse non è stata installata | **Sketch → Includi libreria → Aggiungi libreria da file .ZIP** e scegli il file `.zip` esportato |
| Il caricamento fallisce perché lo sketch è troppo grande | Lo schema delle partizioni lascia troppo poco spazio al programma | **Strumenti → Flash Size → 4MB** e **Partition Scheme → Huge APP** |
| Non viene mai riconosciuta nessuna parola | Il microfono non è collegato come previsto, oppure L/R non è a GND | WS al GPIO 25, SCK al GPIO 26, SD al GPIO 33, L/R e GND a GND, VDD a 3.3V |
| Nessuna parola riconosciuta, e la stanza è rumorosa oppure parli piano | Il filtro sul volume non lascia passare l'audio | Imposta `PRINT_AUDIO_LEVEL` a `true`, leggi i livelli sul Serial Monitor e adatta `VOICE_RMS_THRESHOLD` |
| Due parole dette di seguito non vengono riconosciute | Il modello ascolta un secondo alla volta: le due parole finiscono nella stessa finestra | Fai una breve pausa tra il numero e l'azione |
| "on" o "off" detti da soli non fanno nulla | **Lo sketch funziona così**: serve sempre prima un numero; tutti accesi/spenti si comandano dall'app | Di' il numero, poi l'azione, per esempio "three", pausa, "on" |
| Il display mostra *"Timeout - say a number"* | Dopo il numero non è arrivata nessuna azione entro 3 secondi | Di' "on" oppure "off" entro 3 secondi dal numero |
| I relè si accendono quando dovrebbero spegnersi | Il tuo modulo si attiva con un livello alto, non basso | Imposta `RELAY_ACTIVE_LOW` a `false` |
| Il display mostra *"Setup mode"* | La scheda non ha le impostazioni WiFi o MQTT | Collegati a `TinyML_VoiceRelay_Setup` e invia le impostazioni dall'app; per ripartire da zero, tieni premuto il pulsante (GPIO 27) per 5 secondi |
| L'app non capisce le frasi libere | La chiave di Gemini manca o è sbagliata, la quota è esaurita, oppure la lingua scelta non è quella in cui parli | Controlla la chiave nelle impostazioni, scegli la lingua giusta in Edit Relay e dai un nome a ogni stanza |
| In Edge Impulse l'accuratezza è molto sotto l'80% | Le etichette sono sbagliate, oppure l'addestramento è stato fatto senza data augmentation | Controlla che le etichette siano le otto previste, attiva l'augmentation e addestra di nuovo |
