# Chapter 19 – Workbook

Extra material for Chapter 19 of *App Inventor & ESP32* (**Video Doorphone: ESP32-S3, WebSocket on Render and Pushy Notifications**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Advanced |
| **Estimated time** | **The chapter**: about 6–8 hours, better split over several sessions (Pushy 20 min, relay on GitHub and Render 1 hour, wiring 30 min, sketch 2 hours, app with three extensions 2 hours, tests 1 hour)<br>**The exercises below**: about 30–120 minutes each |
| **Do first** | Chapter 18 (ESP32-S3 with camera) and Chapter 12 (setup from the app) |
| **What you need** | Freenove ESP32-S3 WROOM board with camera, INMP441 I2S microphone, MAX98357A I2S amplifier with a 4 Ω speaker, 1-channel relay module, green LED with a 220 Ω resistor, push button, breadboard and jumper wires, an Android phone, free accounts on Pushy, GitHub and Render |
| **New concepts** | NAT, and why a relay with a public address is needed · WebSocket: a connection that stays open in both directions · text messages (JSON) and binary messages with a type byte · an MJPEG stream shown in a `WebViewer` · digital audio on the I2S bus: microphone and amplifier · a small Node.js server, published on Render from a GitHub repository · environment variables for secret keys · push notifications with Pushy and topics · the `PushyMe`, `WebSocketExt` and `AudioStream` extensions |
| **At the end you can** | stream video and two-way audio between an ESP32 and a phone anywhere in the world, and wake up an app with a push notification |

> ⚠️ **Privacy and safety**: the doorphone records images and voices of the people at the door: tell them, and respect the rules of your country. The relay drives a low-voltage load; do not connect it to a real lock powered by the mains without help from someone with experience.

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch, relay and app, and change them. Open the hints only if you get stuck.

### 1. How long is the call?

**Goal**: during a call, the app shows how long it has been going on, in minutes and seconds.

**It works if**: answering a call, the counter starts from 00:00 and grows every second; closing the call, it stops.

<details>
<summary>Hint</summary>

You only need to change the app. Use a `Clock` with a 1000 ms interval: start it in `WebSocketExt1.Connected`, where the app answers the call, and stop it when the call closes. At every tick, add one to a counter and show it divided into minutes and seconds (`quotient` and `modulo` in the **Math** drawer).
</details>

### 2. The call log

**Goal**: add a `/calls` page to the relay that shows in the browser the last 10 calls, with date, time and whether someone answered.

**It works if**: after ringing a few times, opening `https://<your service>.onrender.com/calls` in a browser shows the list.

<details>
<summary>Hint</summary>

Everything happens in `server.js`. Keep an array of calls: add an item when `call_request` arrives, and mark it as answered when the app answers. In the HTTP server, besides `/mjpeg`, answer `/calls` with a small HTML page built from the array. Push the change to GitHub: Render publishes it by itself. Remember that on the free plan the list is lost when the service goes to sleep.
</details>

### 3. Who rang while I was away? *(challenge)*

**Goal**: for every call that nobody answers, the relay keeps a photo of the visitor, and the `/calls` page shows it next to the call.

**It works if**: ringing without answering, after 60 seconds the `/calls` page shows the call as missed, with a photo of who was at the door.

<details>
<summary>Hint</summary>

The relay already receives every video frame from the ESP32 (binary messages that start with `0x01`). During a call, keep the last frame in memory. When the 60 seconds pass without an answer, copy it into the item of that call. To show it in the page you can turn it into text with `buffer.toString('base64')` and put it in an `<img src="data:image/jpeg;base64,…">`. Keep only a few photos, so as not to fill the memory of the free plan.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The service address does not show *"videodoorphone relay ok"* | The deploy on Render failed, or the service is waking up | Open the **Logs** on Render; on the free plan the first request after a pause can take a while: wait and reload |
| The first call after a long pause arrives late | **This is how the free plan of Render works**: the service sleeps when unused | No action needed; the following calls are fast |
| The board does not connect to the relay | The address was written with `https://`, or it is wrong | In Render URL write only the address, for example `myrelay.onrender.com`, without `https://` |
| The notification does not arrive | Package name on Pushy, secret key or topic do not match, or the app has no permission for notifications | Check the package name (`appinventor.ai_…`), the variables `PUSHY_API_KEY` and `PUSHY_TOPIC` on Render, and allow notifications for the app |
| The sketch does not compile | Missing libraries, or the PSRAM is not enabled | Install **ArduinoJson** and **WebSockets**; choose **ESP32S3 Dev Module** and **OPI PSRAM** |
| Video works but you hear nothing from the door | The microphone is not on the expected channel or pins | INMP441: SCK to GPIO 14, WS to GPIO 1, SD to GPIO 21, L/R to GND, VDD to 3.3V |
| The person at the door does not hear you | The app has no microphone permission, or the amplifier is not powered | Allow the microphone; MAX98357A: Vin to 5V, BCLK to GPIO 39, LRC to GPIO 38, DIN to GPIO 47 |
| A loud whistle or echo | The speaker is too close to the microphone | Move the speaker away from the microphone, or point them in different directions |
| The call closes by itself | **This is how the relay works**: without an answer, the call ends after 60 seconds | Answer within 60 seconds |
| Open Door does nothing | The relay module is set for the opposite trigger level, or the signal is not on GPIO 42 | Check the High/Low jumper of the module and the wire on GPIO 42 |
