# Chapter 2 – Workbook

Extra material for Chapter 2 of *App Inventor & ESP32* (**Monitoring Ambient Light: Light Sensor and Bluetooth Queries**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Beginner |
| **Estimated time** | **The chapter**: about 1–1.5 hours (wiring 15 min, local sketch 20 min, Bluetooth sketch and app 45 min)<br>**The exercises below**: about 30 minutes each |
| **Do first** | Chapter 1 |
| **What you need** | ESP32 board, photoresistor (LDR), 10 kΩ resistor, 220 Ω resistor, red LED, breadboard and jumper wires, an Android phone |
| **New concepts** | Analog input and `analogRead` · voltage divider · pull-down resistor · threshold · question-and-answer communication (the phone asks with `?`, the ESP32 answers) · `Clock` component · `ReceiveText` · `HorizontalArrangement` used as a colored "pseudo-LED" |
| **At the end you can** | read an analog sensor, react to a threshold, and ask the ESP32 for a value from the phone at regular intervals |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. Show the number

**Goal**: the pseudo-LED only says "dark" or "light". Add a label to the app that also shows the **value** the ESP32 sends back.

**It works if**: the number in the app changes when you cover and uncover the photoresistor, and matches the value on the Serial Monitor.

<details>
<summary>Hint</summary>

The app already receives the value with `ReceiveText` to decide the color of the pseudo-LED. You only need a new `Label` and one more block that writes the received text into it.
</details>

### 2. Change the threshold from the phone

**Goal**: in the chapter the threshold is fixed in the sketch (`LIGHT_THRESHOLD`). Add a `TextBox` and a **Set** button to the app, so you can send a new threshold to the ESP32 without uploading the sketch again.

**It works if**: after sending a higher or lower threshold, the LED turns on with more or less light, and the Serial Monitor shows the new value.

<details>
<summary>Hint</summary>

The ESP32 already listens for `?`. Choose another message for the new command, for example a `T` followed by the number (`T1500`). In the sketch, when the first character is `T`, read the rest of the text with `toInt()` and store it in a variable that replaces the fixed threshold (`LIGHT_THRESHOLD` is a `const`, so it cannot change).

Remember that the app compares the value with the same threshold, 1500, to color the pseudo-LED: replace that number in the blocks with a global variable, updated when you press **Set**.
</details>

### 3. No more flickering *(challenge)*

**Goal**: when the light is right at the threshold, the LED can flicker on and off. Make the switch clean: the LED turns on below one value and turns off only above a **higher** value.

**It works if**: moving your hand slowly over the photoresistor, the LED changes state only once, without flickering.

<details>
<summary>Hint</summary>

Use two thresholds instead of one, a few hundred points apart, and a variable that remembers whether the LED is on. If the LED is off, check only the lower threshold; if it is on, check only the higher one. This technique is called **hysteresis**: thermostats use it too.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The Serial Monitor always shows 0 | The photoresistor is not connected to 3.3V, or the reading point is not on GPIO 4 | One leg of the photoresistor goes to 3.3V, the other one to GPIO 4 together with the 10 kΩ resistor |
| The values jump around randomly | The 10 kΩ resistor is missing or not connected to GND, so the pin is "floating" | Check that the other end of the 10 kΩ resistor goes to GND |
| The logic is reversed: the LED turns on with light and off in the dark | The photoresistor and the 10 kΩ resistor have swapped places | The photoresistor goes to 3.3V, the 10 kΩ resistor to GND |
| The LED never turns on, even in the dark | The threshold does not suit the light in your room | Read the real values on the Serial Monitor, covering and uncovering the sensor, and adjust `LIGHT_THRESHOLD` (and the 1500 in the app blocks) |
| The LED does not light up but the values are correct | LED inserted the wrong way round, or the LED is not on GPIO 2 | Long leg towards GPIO 2 through the 220 Ω resistor, short leg to GND |
| `ESP32_Light_Sensor` does not appear in the app list | The device has not been paired | Pair `ESP32_Light_Sensor` in the phone's Bluetooth settings first, then open the app |
| Connected, but the pseudo-LED never changes color | The `Clock` is not running, so the app never sends `?` | Check that the Clock is enabled after the connection; on the Serial Monitor you should see the requests arriving |
| After changing `LIGHT_THRESHOLD`, the pseudo-LED and the real LED disagree | The app compares the value with its own threshold, 1500, written in the blocks | Change the number in the `Clock1.Timer` block too, so that it matches the sketch |
