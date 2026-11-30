# Capitolo 18 – Quaderno di lavoro

Materiale extra per il Capitolo 18 di *App Inventor & ESP32* (**Fotocamera con sensore di movimento e Firebase (ESP32-S3)**): il capitolo in breve, alcuni esercizi da fare da solo e una tabella per risolvere i problemi più comuni.

---

## Il capitolo in breve

| | |
|---|---|
| **Livello** | Avanzato |
| **Tempo stimato** | **Il capitolo**: circa 5–6 ore (Firebase Storage e piano Blaze 45 min, cablaggio 15 min, sketch 2 ore, app con due Screen 2 ore, prove 30 min)<br>**Gli esercizi qui sotto**: circa 30–120 minuti ciascuno |
| **Prima fai** | Capitolo 16 (Firebase, autenticazione, `FirebaseManager`) e Capitolo 12 (configurazione dall'app) |
| **Cosa serve** | Scheda Freenove ESP32-S3 WROOM con fotocamera, sensore PIR HC-SR501, pulsante, breadboard e cavetti, un telefono Android, il progetto Firebase del Capitolo 16 con Storage attivato |
| **Concetti nuovi** | L'ESP32-S3 e la sua PSRAM · la fotocamera integrata, la dimensione delle foto e il clock XCLK · il sensore di movimento PIR e le sue regolazioni · Firebase Storage, il piano Blaze e la sua soglia gratuita · le regole di Storage per gli utenti autenticati · login dallo sketch (email/password) e rinnovo del token · caricare una foto e salvare l'evento con il suo token nel Realtime Database · un LED RGB integrato (WS2812) usato come spia di stato · un'app con due Screen vere |
| **Alla fine sai** | scattare foto con un ESP32, salvarle nel cloud in modo protetto e ritrovarle per data da un'app |

> ⚠️ **Privacy**: la fotocamera fotografa persone. Usala solo dove ne hai il diritto, e avvisa chi vive o passa in quel luogo.

---

## Prova tu

Tre varianti del progetto del capitolo, dalla più facile alla più difficile. Non ci sono istruzioni passo passo: parti dallo sketch e dall'app del capitolo e modificali. Apri i suggerimenti solo se ti blocchi.

### 1. Oggi, con un tocco

**Obiettivo**: nella schermata Photos aggiungi un pulsante **Today** che imposta From e To sulla data di oggi e avvia subito la ricerca. Accanto ai risultati mostra quanti eventi sono stati trovati.

**Funziona se**: premendo Today, l'elenco mostra gli eventi di oggi e l'etichetta il loro numero.

<details>
<summary>Suggerimento</summary>

Basta modificare l'app. Il componente `Clock` ti dà la data di oggi: formattala nello stesso modo delle date scelte con i selettori di data, poi richiama la stessa procedura usata dal pulsante **Search**. Il numero di eventi è la `length of list` dei risultati.
</details>

### 2. Luce per la foto

**Obiettivo**: al buio le foto sono nere. Usa il LED RGB della scheda come piccola luce bianca, accesa solo mentre si scatta la foto.

**Funziona se**: in una stanza buia, mettendo la mano davanti alla fotocamera, la foto la mostra, almeno da vicino.

<details>
<summary>Suggerimento</summary>

Il LED è un WS2812 comandato con `Adafruit_NeoPixel`, lo stesso usato per lo stato. Subito prima dello scatto impostalo a bianco pieno con `setPixelColor()` e `show()`, aspetta un attimo perché la fotocamera adatti l'esposizione, scatta, poi rimetti al LED il suo normale colore di stato. La luce è debole: funziona solo per oggetti vicini alla fotocamera.
</details>

### 3. Un avviso nell'app *(sfida)*

**Obiettivo**: mentre l'app è aperta, una nuova foto non deve aspettare una ricerca: il telefono vibra e mostra *"Motion detected"* appena un nuovo evento viene salvato nel database.

**Funziona se**: con l'app aperta sulla schermata principale, passando davanti al sensore il telefono vibra entro pochi secondi e compare il messaggio.

<details>
<summary>Suggerimento</summary>

L'estensione `FirebaseManager` può ascoltare in tempo reale le modifiche al database, con `StartListening` e l'evento `GotRealtimeUpdate`. Avvia l'ascolto sul percorso degli eventi di oggi dopo il login, e fermalo quando lasci la schermata. Nell'evento usa il componente `Sound` per vibrare e un `Notifier` per il messaggio.
</details>

---

## Problemi comuni

Per i problemi di caricamento dello sketch o del Serial Monitor, vedi anche il quaderno del Capitolo 1.

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| La fotocamera non parte, oppure lo sketch si riavvia alla prima foto | La PSRAM non è attivata, oppure è selezionata la scheda sbagliata | **Strumenti → Scheda → ESP32S3 Dev Module** e **Strumenti → PSRAM → OPI PSRAM** |
| La scheda si scollega dal WiFi o il router la rifiuta | Il clock della fotocamera disturba la radio WiFi di questa scheda | Tieni `xclk_freq_hz` a 6 MHz, come nello sketch; ricordalo anche se parti dall'esempio CameraWebServer |
| Il PIR segnala sempre movimento | Il PIR è alimentato a 3.3V e la sua uscita resta HIGH | Alimenta il VCC del PIR a **5V**; l'uscita OUT resta a 3,3V e va direttamente al GPIO 1 |
| Nessuna foto nel primo minuto dopo l'accensione | **Lo sketch funziona così**: il PIR ha bisogno di circa un minuto per stabilizzarsi | Aspetta un minuto prima di provare |
| Troppe foto dello stesso passaggio | Il tempo minimo tra due foto è troppo breve, oppure il PIR tiene a lungo l'uscita attiva | Alza il tempo tra due scatti in Parameters; abbassa il trimmer del tempo del PIR |
| Il caricamento delle foto fallisce | Storage non è attivato, oppure la regola di Storage non è stata pubblicata | Attiva Storage con il piano Blaze e pubblica `allow read, write: if request.auth != null;` |
| Caricamento e login falliscono anche se il WiFi funziona | Le credenziali inviate alla scheda non sono quelle di un account confermato | Accedi all'app con un account confermato prima di inviare le impostazioni: l'app invia alla scheda le stesse credenziali |
| La ricerca non trova eventi | Nelle date scelte non ci sono foto, oppure hai fatto il login con un altro account | Scegli la data di oggi dopo essere passato davanti al sensore, e usa lo stesso account della scheda |
| La schermata Parameters non salva | Il telefono non è sulla stessa rete della scheda | Ricollega il telefono alla rete di casa; l'IP della scheda viene letto da Firebase |
| Il LED lampeggia lentamente in ambra | La scheda non ha le impostazioni WiFi | Collegati a `RadarCam-Setup` e invia le impostazioni dall'app; per ripartire da zero, tieni premuto il pulsante (GPIO 42) per 3 secondi |
