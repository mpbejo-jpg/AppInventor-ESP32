# Chapter 17 – Workbook

Extra material for Chapter 17 of *App Inventor & ESP32* (**Pulse Oximeter with MAX30102: OLED Display, Waveform over BLE and Gemini AI**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Intermediate / Advanced |
| **Estimated time** | **The chapter**: about 3.5–4 hours (wiring 15 min, local sketch 1 hour, BLE sketch 45 min, waveform page 30 min, app with Gemini 1.5 hours)<br>**The exercises below**: about 30–90 minutes each |
| **Do first** | Chapters 5–6 (BLE and OLED display) |
| **What you need** | ESP32 board, OLED display 128x64 I2C (SH1106), MAX30102 sensor module, breadboard and jumper wires, an Android phone, a Gemini API key (free plan) |
| **New concepts** | Photoplethysmography (PPG): seeing the heartbeat with light · how SpO2 is estimated from red and infrared light · the `SparkFun MAX3010x` library and its FIFO · finger detection with a threshold · moving average and discarding outliers · two Notify characteristics: values and waveform · an HTML/JavaScript page in a `WebViewer` that draws a sweeping trace · a 30-second measurement with countdown · a request to Gemini with a prompt built from the data · keeping an API key private |
| **At the end you can** | read a biometric sensor, show a signal in real time on the phone, and ask a generative AI to comment on data |

> ⚠️ **This is not a medical device.** The project and the exercises are for learning only: never use these values for decisions about health.

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. Colored values

**Goal**: color the SpO2 label in the app: green from 95% upwards, orange from 90% to 94%, red below 90%. Add a short note under it: *"For learning only, not a medical device"*.

**It works if**: the color of the label follows the value received, and the note is always visible.

<details>
<summary>Hint</summary>

You only need to change the app. The ESP32 sends a text like `91,96` (heart rate, SpO2): it is already split in the block that updates the labels. After writing the SpO2, choose the `TextColor` with an `if … else if … else`. When the value is `0` (no finger), use a neutral color.
</details>

### 2. A heart that beats on the display

**Goal**: add a small heart icon to the display that blinks at the rhythm of the measured heart rate.

**It works if**: with the finger on the sensor, the heart blinks about as often as the heart rate shown (for example 70 times a minute at 70 bpm), and stays still without a finger.

<details>
<summary>Hint</summary>

Draw a 16×16 icon and turn it into numbers with image2cpp, as in Chapter 7. From the heart rate you get the time between two beats: `60000 / bpm` milliseconds. With `millis()`, light the heart for about 150 ms every time this interval has passed, and do nothing while the rate is not valid. Redraw only the area of the icon. If you want to follow the real peaks instead, look for the moments when the infrared signal stops rising and starts falling.
</details>

### 3. My measurements *(challenge)*

**Goal**: save every 30-second measurement on the phone, with date, average heart rate, average SpO2, condition (at rest or after exercise) and the Gemini comment. Add a screen that shows the list; touching a measurement shows its details.

**It works if**: after a few measurements, closing and reopening the app, the list still shows them all, the newest at the top.

<details>
<summary>Hint</summary>

Use a `TinyDB` with its own `Namespace` (see Chapter 7). You can save a single list of measurements, where each measurement is itself a list of values. At the end of a measurement and after the Gemini answer, add the new item at the beginning of the list and save it again. Show it in a `ListView` with the date and the two averages.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The Serial Monitor shows *"Error: MAX30102 not found. Check wiring."* | The sensor does not answer on the I2C bus | VIN to 3.3V, GND to GND, SCL to GPIO 22 and SDA to GPIO 21, together with the display |
| The sketch does not compile: `MAX30105.h` is missing | The SparkFun library is not installed | In the Library Manager install **SparkFun MAX3010x** |
| The display always shows *"Place your finger"* | The finger does not cover the sensor well, so the infrared value stays below the threshold | Rest your fingertip lightly on the sensor, covering it completely; do not press hard |
| The values jump a lot or are clearly wrong | The finger moves, the hands are cold, or there is nail polish | Keep the finger still, warm your hands, avoid nail polish; wait a few seconds for the average |
| The heart rate changes "in steps" | **This is how the algorithm works**: with 25 readings per second the rate can only take certain values | No action needed; the average and the outlier filter make it stable |
| `ESP32_PulseOximeter` does not appear in the scan | Bluetooth or location is off, or another phone is connected | Turn on Bluetooth and location, allow the permissions, disconnect the other phone |
| The waveform does not appear in the app | The `waveform.html` file is not in Media, or the WebViewer does not load it | Upload `waveform.html` to Media and check the address the app uses to load it |
| Ask to AI gives an error | The API key is missing or wrong, or the free quota is used up | Paste your key into `geminiApiKey` instead of `"YourGeminiApiKey"`; if the quota is over, wait and try again later |
| Ask to AI stays disabled | In 30 seconds there was no valid reading | Repeat the measurement keeping your finger still |
