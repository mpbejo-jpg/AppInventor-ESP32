# Chapter 18 – Workbook

Extra material for Chapter 18 of *App Inventor & ESP32* (**Camera with Motion Sensor and Firebase (ESP32-S3)**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Advanced |
| **Estimated time** | **The chapter**: about 5–6 hours (Firebase Storage and Blaze plan 45 min, wiring 15 min, sketch 2 hours, app with two Screens 2 hours, tests 30 min)<br>**The exercises below**: about 30–120 minutes each |
| **Do first** | Chapter 16 (Firebase, authentication, `FirebaseManager`) and Chapter 12 (setup from the app) |
| **What you need** | Freenove ESP32-S3 WROOM board with camera, HC-SR501 PIR sensor, push button, breadboard and jumper wires, an Android phone, the Firebase project of Chapter 16 with Storage enabled |
| **New concepts** | The ESP32-S3 and its PSRAM · the on-board camera, photo size and the XCLK clock · PIR motion sensor and its settings · Firebase Storage, the Blaze plan and its free threshold · Storage rules for authenticated users · login from the sketch (email/password) and token refresh · uploading a photo and saving the event with its token in the Realtime Database · an on-board RGB LED (WS2812) used as a status light · an app with two real Screens |
| **At the end you can** | take photos with an ESP32, save them in the cloud in a protected way, and find them by date from an app |

> ⚠️ **Privacy**: the camera takes photos of people. Use it only in places where you are allowed to, and tell the people who live or pass there.

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. Today, with one touch

**Goal**: in the Photos screen, add a **Today** button that sets From and To to today's date and starts the search immediately. Next to the results, show how many events were found.

**It works if**: pressing Today, the list shows today's events and the label shows their number.

<details>
<summary>Hint</summary>

You only need to change the app. The `Clock` component gives you today's date: format it in the same way as the dates chosen with the date pickers, then call the same procedure used by the **Search** button. The number of events is the `length of list` of the results.
</details>

### 2. Light for the photo

**Goal**: in the dark, the photos are black. Use the board's RGB LED as a small white light, switched on only while the photo is taken.

**It works if**: in a dark room, holding your hand in front of the camera, the photo shows it, at least up close.

<details>
<summary>Hint</summary>

The LED is a WS2812 driven with `Adafruit_NeoPixel`, the same one used for the status. Right before the capture, set it to full white with `setPixelColor()` and `show()`, wait a moment so that the camera adapts its exposure, take the photo, then give the LED back its normal status color. The light is weak: it works only for objects close to the camera.
</details>

### 3. A warning in the app *(challenge)*

**Goal**: while the app is open, a new photo should not wait for a search: the phone vibrates and shows *"Motion detected"* as soon as a new event is saved in the database.

**It works if**: with the app open on the main screen, passing in front of the sensor the phone vibrates within a few seconds and the message appears.

<details>
<summary>Hint</summary>

The `FirebaseManager` extension can listen for changes in the database in real time, with `StartListening` and the `GotRealtimeUpdate` event. Start listening on the path of today's events after the login, and stop listening when you leave the screen. In the event, use the `Sound` component to vibrate and a `Notifier` for the message.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The camera does not start, or the sketch restarts at the first photo | The PSRAM is not enabled, or the wrong board is selected | **Tools → Board → ESP32S3 Dev Module** and **Tools → PSRAM → OPI PSRAM** |
| The board disconnects from Wi-Fi or the router refuses it | The camera clock disturbs the Wi-Fi radio of this board | Keep `xclk_freq_hz` at 6 MHz, as in the sketch; remember it also if you start from the CameraWebServer example |
| The PIR always reports motion | The PIR is powered at 3.3V and its output stays HIGH | Power VCC of the PIR at **5V**; the OUT output stays at 3.3V and goes directly to GPIO 1 |
| No photo in the first minute after switching on | **This is how the sketch works**: the PIR needs about a minute to settle | Wait a minute before testing |
| Too many photos of the same passage | The minimum time between photos is too short, or the PIR keeps its output on for a long time | Raise the time between two photos in Parameters; turn the PIR time trimmer down |
| The photo upload fails | Storage is not enabled, or the Storage rule has not been published | Enable Storage with the Blaze plan and publish `allow read, write: if request.auth != null;` |
| Upload and login fail even though Wi-Fi works | The credentials sent to the board are not those of a confirmed account | Log in to the app with a confirmed account before sending the settings: the app sends the board the same credentials |
| The search finds no events | There are no photos in the chosen dates, or you are logged in with another account | Choose today's date after passing in front of the sensor, and use the same account the board uses |
| The Parameters screen does not save | The phone is not on the same network as the board | Reconnect the phone to the home network; the IP of the board is read from Firebase |
| The LED blinks slowly in amber | The board has no Wi-Fi settings | Connect to `RadarCam-Setup` and send the settings from the app; to start again, hold the button (GPIO 42) for 3 seconds |
