# Chapter 7 – Workbook

Extra material for Chapter 7 of *App Inventor & ESP32* (**FM Radio with TEA5767 and OLED Display: Station Search, Slider and Saving Favorites over BLE**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Intermediate |
| **Estimated time** | **The chapter**: about 2.5–3 hours (wiring 20 min, local sketch 40 min, BLE sketch 40 min, app 1 hour)<br>**The exercises below**: about 45–60 minutes each |
| **Do first** | Chapters 5 and 6 |
| **What you need** | ESP32 board, OLED display 128x64 I2C (SH1106), TEA5767 FM radio module, three push buttons, 100 nF ceramic capacitor (recommended), headphones, breadboard and jumper wires, an Android phone |
| **New concepts** | Two devices on the same I2C bus (`0x3C` and `0x60`) · talking to a module directly with `Wire`, without a dedicated library · frequency, signal level, mute · a bitmap icon made with image2cpp · three BLE characteristics: frequency (notify), direct tuning and commands (write) · `TinyDB` and its `Namespace` · `Notifier` · images used as buttons |
| **At the end you can** | control a module register by register, split the work of a device into several BLE channels, and save data permanently on the phone |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. Is this a favorite?

**Goal**: when the radio is tuned to a station you have already saved, the app shows its name (for example "★ Radio Uno") next to the frequency.

**It works if**: tuning to a saved frequency, with the buttons or the slider, the name appears; on any other frequency, it disappears.

<details>
<summary>Hint</summary>

You only need to change the app. In the block that receives the frequency, go through the saved stations in `TinyDB` and compare their frequency with the received one. Compare them as numbers, or as text with the same number of decimals: `100.3` and `100.30` are not the same text.
</details>

### 2. The radio remembers the last station

**Goal**: when you switch the ESP32 off and on again, the radio starts on the last station you were listening to, instead of the starting frequency of the sketch.

**It works if**: after tuning to a station, switching off and switching on again, the display shows the same frequency.

<details>
<summary>Hint</summary>

Use the `Preferences` library (Chapter 11 explains it in detail): save the frequency every time it changes, and read it in `setup()` before the first `tuneTo()`. If nothing has been saved yet, use the starting frequency. To avoid wearing out the memory, save only when the frequency has stayed the same for a few seconds.
</details>

### 3. Signal bars in the app *(challenge)*

**Goal**: the display already shows how strong the signal is (from 0 to 15). Show the same information in the app, for example as a bar or as a number.

**It works if**: tuning to a strong station and to a weak one, the bar in the app changes like the one on the display.

<details>
<summary>Hint</summary>

The sketch already reads `signalLevel`. You can add it to the text the frequency characteristic sends (for example `100.3;12`), or create a new characteristic with **Notify**. In the app, split the text at `;` and use the number for the width of an arrangement or for a label. If you change the format of the frequency text, update every block that reads it.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The display works, but the radio does not respond | The TEA5767 is not powered at 5V, or its pins are in a different order on your module | VDD of the TEA5767 to 5V, SDA to GPIO 21, SCL to GPIO 22; check the labels on your module |
| The display stopped working after adding the radio | A wire of the shared bus is wrong | Both modules share SDA (GPIO 21) and SCL (GPIO 22): check every connection again |
| You hear only noise, and the search finds no stations | The antenna is missing or too short | Connect the antenna and stretch it out; try near a window |
| You hear hiss or ticking | Electrical noise from the ESP32 reaches the radio module | Check the antenna first, then add the 100 nF capacitor as close as possible to VCC and GND of the TEA5767 |
| No sound at all, but the frequency changes | Mute is on, or the headphones are not connected properly | Press the mute button (GPIO 27) and check the headphone connection |
| After the connection, the app shows no frequency | **This is how the app works**: the frequency arrives only when it changes | Press a button on the breadboard or in the app: from then on the frequency updates by itself |
| The slider tunes only when you lift your finger | **This is how the app works**: it sends the frequency at the end of the movement | Drag the slider and release it on the frequency you want |
| You see saved stations you never saved | With the Companion, the projects share the same `TinyDB` storage | Give the `Namespace` property of `TinyDB` a unique name, for example `FMRadioBLE` |
| `ESP32-Radio` does not appear in the scan | Bluetooth or location is off, or another phone is connected | Turn on Bluetooth and location, allow the permissions, disconnect the other phone |
