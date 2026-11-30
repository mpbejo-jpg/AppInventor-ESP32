# Chapter 15 – Workbook

Extra material for Chapter 15 of *App Inventor & ESP32* (**RFID Access Control over MQTT**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Advanced |
| **Estimated time** | **The chapter**: about 3.5–4 hours (CloudAMQP instance 20 min, wiring 30 min, sketch 1.5 hours, app with two extensions and APK 1 hour)<br>**The exercises below**: about 30–90 minutes each |
| **Do first** | Chapter 12 (Wi-Fi setup from the app and `Preferences`) |
| **What you need** | ESP32 board, RC522 RFID reader, MIFARE Classic tags, 1-channel relay module, RGB LED (or three LEDs) with three resistors, push button, breadboard and jumper wires, an Android phone **with NFC**, a free CloudAMQP account |
| **New concepts** | RFID, passive tags and the UID of MIFARE Classic tags · the RC522 reader on the SPI bus and the `MFRC522` library · a whitelist saved in `Preferences`, one key per UID · MQTT: broker, topics, publish and subscribe · a free MQTT broker in the cloud (CloudAMQP) with TLS on port 8883 · the `PubSubClient` library · reading the UID with the phone's NFC (`MifareInfo` extension) · building and installing an APK |
| **At the end you can** | recognize RFID badges, manage an access list from anywhere, and make an app and a board talk through an MQTT broker on the Internet |

> ⚠️ **Safety**: in the exercises, the relay drives an LED or a low-voltage load. Do not connect it to a real electric lock powered by the mains without the help of someone with experience in electrical systems.

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. The confirmation log

**Goal**: the app receives the ESP32's confirmations on `home/badge/status` (`ADDED:…`, `REMOVED:…`). Show them in a list, with the time at which they arrived, the newest at the top.

**It works if**: after adding and removing a few badges, the list shows every operation with its time.

<details>
<summary>Hint</summary>

You only need to change the app. In the block that receives the MQTT messages, when the topic is `home/badge/status`, add an item at the beginning of a global list (`insert list item` at index 1) with the time from the `Clock` component and the text of the message. Show the list in a `ListView`.
</details>

### 2. Open the door from the app

**Goal**: add an **Open** button to the app. It opens the door (relay for 3 seconds, green LED) even without a badge, from anywhere.

**It works if**: pressing Open, even with the phone on mobile data, the relay clicks for 3 seconds and the LED turns green.

<details>
<summary>Hint</summary>

Choose a new topic, for example `home/door/open`. In the sketch, subscribe to it in the same place where you subscribe to the badge topics, and when a message arrives call the same function that runs for a valid badge. In the app, the button publishes any text on that topic. Confirm the opening on `home/badge/status`, so the log of exercise 1 shows it too.
</details>

### 3. Access log and quick add *(challenge)*

**Goal**: every time a badge is read, the ESP32 tells the app whether access was granted or denied. In the app, touching a denied badge in the list copies its UID into the Tag screen, ready to be added with **Add**.

**It works if**: holding an unknown badge to the reader, it appears in the app as denied; touching it and pressing Add, the next time the same badge opens the door.

<details>
<summary>Hint</summary>

In `pollRfid()` you already have the UID and the result of `isBadgeValid()`: publish them on a new topic, for example `home/badge/access`, as `GRANTED:A35F1208` or `DENIED:A35F1208`. In the app, split the message at the `:` (block `split`), keep the events in a list and, in `AfterPicking` of the `ListView`, copy the UID into the `tbTag` field.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The reader does not read any badge | The RC522 is powered at 5V, or an SPI wire is wrong | Power at **3.3V**; RST to GPIO 22, SDA (CS) to GPIO 21, SCK to GPIO 18, MISO to GPIO 19, MOSI to GPIO 23 |
| The blue LED keeps blinking | The board is not connected to Wi-Fi | Check name and password of the home network; if they are wrong, hold the reset button (GPIO 33) for 5 seconds and repeat the setup with `RFID_Setup` |
| Wi-Fi is fine, but MQTT does not connect | Host, port, user or password do not match the CloudAMQP data | Copy them exactly from **MQTT details**, with port 8883 |
| The app does not read the UID of the badge | The `MifareInfo` extension does not work in the Companion, or NFC is off | Build the APK and install it; turn on NFC in the phone settings; hold the badge to the back of the phone |
| A badge added from the app is still denied | The UID written in the app is different from the one the reader sees | Compare it with the Serial Monitor (*"Badge detected: …"*): the ESP32 uses capital hexadecimal letters without spaces, for example `A35F1208` |
| The app does not receive the confirmations | The app is not connected to the broker, or not subscribed to `home/badge/status` | Check that the app connects after saving the MQTT data and subscribes to the status topic |
| ON and OFF of the relay are inverted | Your relay module is triggered by the opposite level | Swap the levels written on the relay pin in the sketch |
| The settings cannot be sent to the board | The phone is not connected to the `RFID_Setup` network | Connect to `RFID_Setup`, confirm "stay connected", then press Save in the app |
