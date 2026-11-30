# Chapter 9 – Workbook

Extra material for Chapter 9 of *App Inventor & ESP32* (**The Relay Controlled over Wi-Fi: the ESP32 Becomes a Web Server**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Intermediate |
| **Estimated time** | **The chapter**: about 1.5 hours (wiring 15 min, sketch 30 min, app 40 min)<br>**The exercises below**: about 20–60 minutes each |
| **Do first** | Chapter 6 (OLED display) |
| **What you need** | ESP32 board, 1-channel 5V relay module, OLED display 128x64 I2C (SH1106), breadboard and jumper wires, an Android phone |
| **New concepts** | Wi-Fi in Access Point mode (`softAP`) and the fixed address `192.168.4.1` · a web server on the ESP32 (`WebServer`, `server.on`) · GET requests with parameters (`/relay?state=ON`) · HTTP response codes (200, 400) · the relay and the two sides of the module · the App Inventor `Web` component, `Get` and `GotText` |
| **At the end you can** | turn the ESP32 into a small web server and control it from an app, or from any browser, over Wi-Fi |

> ⚠️ **Safety**: do these exercises with low-voltage loads only (an LED, a small fan powered by a battery). The side of the relay with the screw terminals must never be connected to the mains (230V) unless you have experience with electrical systems.

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. Without the app

**Goal**: control the relay using only the phone's browser, without the App Inventor app.

**It works if**: typing the right address in the browser, the relay clicks and the page shows the ESP32's answer.

<details>
<summary>Hint</summary>

The app does nothing more than a browser does: it visits an address. Connect the phone to the `ESP32_Relay` network and open `http://192.168.4.1/relay?state=ON` in the browser. Then try `state=OFF`, a wrong value, and the `/ping` address: look at what the ESP32 answers each time.
</details>

### 2. The app knows the real state

**Goal**: when the app opens, it does not know whether the relay is on or off. Add a `/status` address to the sketch, and use it in the app to show the real state as soon as it starts.

**It works if**: switching the relay on, closing the app and opening it again, the app shows that the relay is on.

<details>
<summary>Hint</summary>

In the sketch, add a `server.on("/status", …)` with a function that reads the relay pin with `digitalRead()` and answers `ON` or `OFF`. In the app, call `Web1.Get` on `/status` in `Screen1.Initialize`. Since `GotText` receives all the answers, check the `url` to tell this request apart from the others.
</details>

### 3. Timer switch *(challenge)*

**Goal**: add a parameter to the request, for example `/relay?state=ON&minutes=5`: the relay switches on and then switches off by itself after the chosen minutes. The display shows how much time is left.

**It works if**: after a request with `minutes=1`, the relay switches off by itself after a minute, and the display counts down.

<details>
<summary>Hint</summary>

`server.hasArg("minutes")` tells you whether the parameter is there, and `server.arg("minutes").toInt()` gives you the value. Store the moment when the relay must switch off (`millis()` plus the minutes in milliseconds) and check it in `loop()`. Do not use `delay()`: the web server must keep answering. A normal OFF request should cancel the timer.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The `ESP32_Relay` network does not appear on the phone | The sketch is not running, or the phone is looking only for 5 GHz networks | Check on the Serial Monitor that the Access Point started; the ESP32 works only at 2.4 GHz |
| The phone connects to the network, then leaves it by itself | The network has no Internet access and Android switches to mobile data | Confirm "stay connected" when Android warns you; if needed, turn mobile data off during the test |
| The app shows an error and nothing happens | The phone is not on the ESP32 network, or the IP address is wrong | Connect to `ESP32_Relay` (password `Relay_123`) and check that the box contains `192.168.4.1` |
| The Notifier shows code 400 | The request is not written correctly: the `state` parameter is missing, or its value is not exactly `ON` or `OFF` | Check how the address is built in the blocks: `/relay?state=ON` or `/relay?state=OFF`, in capital letters |
| The relay does not click | VCC is not on 5V, or IN is not on GPIO 26 | VCC to the V5 pin, GND to GND, IN to GPIO 26 |
| ON switches the relay off and OFF switches it on | Your relay module is active-LOW, while the sketch expects an active-HIGH module | Swap `HIGH` and `LOW` in `handleRelay()` and in `setup()` |
| The relay clicks, but the load does not switch | The load is on the wrong terminals | Use COM and NO to switch on when the relay is active; NC works the other way round |
| The display stays black | The same causes as in Chapter 6 | SDA to GPIO 21, SCK to GPIO 22, VDD to 3.3V, GND to GND |
