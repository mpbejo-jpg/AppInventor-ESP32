# Chapter 5 – Workbook

Extra material for Chapter 5 of *App Inventor & ESP32* (**Controlling a Servo Motor: Local Command and Control over BLE with Gyroscope**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Beginner / Intermediate |
| **Estimated time** | **The chapter**: about 1.5–2 hours (wiring 15 min, local sketch 20 min, BLE sketch 30 min, app with extension 45 min)<br>**The exercises below**: about 30–60 minutes each |
| **Do first** | Chapters 1–4 |
| **What you need** | ESP32 board, SG90 micro servo, two push buttons, breadboard and jumper wires, an Android phone with an accelerometer |
| **New concepts** | Servo motor and the `ESP32Servo` library · `millis()` to move in small steps · Bluetooth Low Energy: server, service, characteristic, UUID · advertising, and why it must be restarted after a disconnection · App Inventor extensions (`.aix`) · the `BluetoothLE` extension and `WriteStrings` · the accelerometer and a "dead zone" |
| **At the end you can** | move a servo to a precise angle, create a BLE device on the ESP32, and send it values from a sensor of the phone |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. Freeze the position

**Goal**: add a **Hold** switch to the app. When it is on, the servo stays where it is even if you tilt the phone; when it is off, it follows the phone again.

**It works if**: with Hold on you can tilt the phone freely and the servo does not move.

<details>
<summary>Hint</summary>

You only need to change the app. The value is sent by the `Clock1.Timer` block, every 100 ms. When the switch changes, turn the Clock's `TimerEnabled` off or on. Be careful not to turn it on while the app is disconnected.
</details>

### 2. Slider or tilt

**Goal**: add a `Slider` from -90 to 90 and a switch that chooses the source: either the accelerometer, as in the chapter, or the slider.

**It works if**: in slider mode the servo follows the slider and ignores the tilt of the phone; in tilt mode it works as before.

<details>
<summary>Hint</summary>

The sketch does not need to change: it already accepts values from -90 to 90. In the app, inside `Clock1.Timer`, choose which value to send with an `if` that looks at the switch. The rest of the block (rounding, `make a list`, `WriteStrings`) stays the same.
</details>

### 3. The app sees the real angle *(challenge)*

**Goal**: when you move the servo with the buttons on the breadboard, the app knows nothing about it. Make the ESP32 tell the app the real angle of the servo, and show it in a label.

**It works if**: holding down a physical button, the label in the app follows the angle, from 0 to 180.

<details>
<summary>Hint</summary>

The chapter uses a single characteristic, which the phone writes to. Add a second one with the **Notify** property (with a new UUID), and every time the angle changes call `setValue()` and `notify()` on it. In the app, after the connection, register for that characteristic with `RegisterForStrings` and show the value in the `StringsReceived` event. Chapter 6 explains this pattern in detail.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The sketch does not compile: the servo library is missing | The `ESP32Servo` library is not installed | In the Library Manager install **ESP32Servo** by Kevin Harrington / John K. Bennett |
| The servo does not move at all | The signal wire is not on GPIO 18, or the red wire is not on 5V | Yellow (or orange) wire to GPIO 18, red to the V5 pin, brown to GND |
| The servo jerks, or the ESP32 restarts by itself | The servo draws more current than the computer's USB port can give | Power the servo from an external 5V supply, with its GND also connected to a GND pin of the ESP32 |
| The servo trembles even with the phone lying flat | The tilt readings are never exactly zero | The app has a dead zone from -1 to 1: widen it a little, for example from -1.5 to 1.5 |
| The servo turns the opposite way to the phone | It depends on how you hold the phone and on how the servo is mounted | **This is not a fault**; if you prefer the other direction, change the sign of the value in the app |
| `ESP32-Servo` does not appear when you press Scan | Bluetooth or location is off on the phone, the app was not given permission, or another phone is already connected | Turn on Bluetooth and location, allow the permissions, disconnect the other phone; with BLE you do **not** pair in the phone settings |
| After Disconnect, the ESP32 can no longer be found | Advertising was not restarted | Keep the `BLEDevice::startAdvertising()` call in `onDisconnect`; meanwhile, press the EN/RESET button of the board |
| Connected, but the servo does not follow the phone | The Clock is not enabled, or the block uses `WriteString` instead of `WriteStrings`, or the UUIDs do not match | Enable the Clock in `Connected`, use `WriteStrings` with `make a list`, copy the UUIDs from the sketch |
