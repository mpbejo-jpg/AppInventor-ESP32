# Chapter 1 – Workbook

Extra material for Chapter 1 of *App Inventor & ESP32* (**My First Project: LED, Button and Control from the Phone**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Beginner |
| **Estimated time** | **The chapter**: about 1–1.5 hours (wiring 15 min, local sketch 15 min, Bluetooth sketch and app 45 min)<br>**The exercises below**: about 30 minutes each |
| **Do first** | Chapter 0: Arduino IDE with the ESP32 board package, an App Inventor account and the Companion app on the phone |
| **What you need** | ESP32 board, red LED, 220 Ω resistor, push button, breadboard and jumper wires, an Android phone |
| **New concepts** | GPIO as input and output · `INPUT_PULLUP` · `digitalRead` / `digitalWrite` · Serial Monitor · Bluetooth Classic (`BluetoothSerial`) · pairing a device · `ListPicker`, `BluetoothClient`, `SendText` · the `if…then…else` block · the OR operator (`\|\|`) |
| **At the end you can** | read a button, drive an LED, and control the ESP32 from an app you built yourself |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. A button that switches

**Goal**: in Part 1, the LED stays on only while you hold the button down. Change the sketch so that **each press switches the LED**: press once and it turns on, press again and it turns off.

**It works if**: the LED stays in its new state after you release the button, and one press always changes the state exactly once.

<details>
<summary>Hint</summary>

You need a variable that remembers the LED state, and a way to notice the **moment** the button goes from released (`HIGH`) to pressed (`LOW`), not just that it is pressed. Keep the previous reading in another variable and compare it with the new one.

If one press sometimes switches the LED twice, the button contacts are "bouncing": a short pause after each detected press solves it.
</details>

### 2. A third command: blink

**Goal**: add a **Blink** button to the app. When you press it, the LED starts blinking (on for half a second, off for half a second) and keeps going until you press **On** or **Off**.

**It works if**: the LED blinks after Blink, stays steady on after On, turns off after Off, and the physical button still works the whole time.

<details>
<summary>Hint</summary>

In the app, the new button sends a new character, for example `"2"`. In the sketch, the command is no longer just on/off: a variable with three possible values (off, on, blink) works better than a `bool`.

To make the LED blink without stopping the rest of the loop, don't use a long `delay()`: use `millis()` to check how much time has passed since the last change.
</details>

### 3. The ESP32 answers the app *(challenge)*

**Goal**: so far the phone talks and the ESP32 listens. Now make the ESP32 talk too: when you press the **physical button**, the app label shows `"Button pressed"`, and when you release it, `"Button released"`.

**It works if**: the label changes within a fraction of a second when you press and release the button on the breadboard.

<details>
<summary>Hint</summary>

On the ESP32 side, `SerialBT.println()` sends text to the phone. Send a message only when the button state **changes**, not at every pass of the loop, or you will flood the app.

On the app side, the phone has to check regularly whether something has arrived: you need a `Clock` component, `BluetoothClient1.BytesAvailableToReceive` and `ReceiveText`. This is exactly what Chapter 2 explains, so this challenge is a good preview of it.
</details>

---

## Common problems

| Symptom | Likely cause | What to do |
|---|---|---|
| Upload fails with *"Failed to connect to ESP32"* | The board does not enter upload mode, the USB cable is charge-only, or the wrong port is selected | Hold the **BOOT** button while the IDE shows *Connecting…*; try another USB cable; check **Tools → Port** |
| The Serial Monitor shows strange symbols | The speed of the Serial Monitor does not match the sketch | Set the Serial Monitor to **115200 baud** |
| The LED never turns on | LED inserted the wrong way round, or a missing GND connection | The long leg (anode) goes towards GPIO 4 through the resistor, the short leg (cathode) to GND; check the GND wire first |
| The LED is always on, even without pressing (Part 1) | The two button wires are on legs of the same internal pair, so the circuit is always closed | Use two **diagonally opposite** legs of the button |
| Pressing the button does nothing, the Serial Monitor always shows `1` | The button is not connected to GPIO 5 or to GND | Check that one leg goes to GPIO 5 and the opposite leg to GND |
| Sketch 2 does not compile: *"Bluetooth is not enabled!"* | A board without Bluetooth Classic is selected (for example ESP32-S3) | Select **ESP32 Dev Module** in **Tools → Board** |
| `ESP32_HelloWorld` does not appear in the app list | The device has not been paired, or Bluetooth is off on the phone | Pair `ESP32_HelloWorld` in the phone's Bluetooth settings first, then open the app |
| The device appears, but the label shows *"Disconnected!"* | Sketch 1 is uploaded instead of Sketch 2, the ESP32 is not powered, or another phone is already connected | Upload Sketch 2, check the power, disconnect the other phone |
| *"Connected!"*, but On and Off do nothing | The app sends different characters from the ones the sketch expects | The buttons must send exactly `"1"` and `"0"`; check the Serial Monitor: every character received is printed there |
| After On, the physical button no longer turns the LED off | **This is not a fault**: the LED is on when the button is pressed **or** the app asked for it | Press **Off** in the app; then the button works as in Part 1 |
