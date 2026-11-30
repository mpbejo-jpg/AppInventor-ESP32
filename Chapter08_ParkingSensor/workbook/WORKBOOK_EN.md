# Chapter 8 – Workbook

Extra material for Chapter 8 of *App Inventor & ESP32* (**Parking Sensor: Laser Distance Measurement, RGB LED and Audible Signal over BLE**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Intermediate |
| **Estimated time** | **The chapter**: about 2 hours (wiring 15 min, local sketch 30 min, BLE sketch 30 min, app 45 min)<br>**The exercises below**: about 30–60 minutes each |
| **Do first** | Chapter 4 (RGB LED) and Chapters 5–6 (BLE) |
| **What you need** | ESP32 board, VL53L1X distance sensor, common-cathode RGB LED, three 220 Ω resistors, breadboard and jumper wires, an Android phone |
| **New concepts** | Time-of-flight laser sensor and the `SparkFun_VL53L1X` library · a gradual color from green to red with `map()` · a characteristic with **Notify** that sends every new measurement · the `Sound` component and an audio file in Media · a `Clock` whose interval changes with the distance (`UpdateBeepInterval`) |
| **At the end you can** | measure a distance precisely, turn a number into a gradual color and sound, and change the timing of an app while it runs |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. A colored distance

**Goal**: in the app, show the distance in centimeters instead of millimeters, and color the label: green beyond 50 cm, yellow between 20 and 50 cm, red below 20 cm.

**It works if**: moving your hand towards the sensor, the number decreases and the color of the label goes from green to yellow to red.

<details>
<summary>Hint</summary>

You only need to change the app. In the block that receives the distance, divide by 10 and round the result. Then use an `if … else if … else` to choose the `TextColor` of the label.
</details>

### 2. Stop!

**Goal**: below 10 cm, the LED on the breadboard should not just be red: it should **blink** red quickly, like a real warning.

**It works if**: below 10 cm the LED blinks red; above 10 cm it goes back to the normal gradual color.

<details>
<summary>Hint</summary>

The sketch already has `DIST_NEAR = 100` (10 cm). When the distance is below this value, turn the red on and off using `millis()` instead of `delay()`, so that the measurements and the BLE notifications keep going.
</details>

### 3. Choose the warning distance *(challenge)*

**Goal**: the beep starts within 1 meter, and the LED is fully green at 1 meter. Let the user choose this distance from the app (for example 50 cm for a small garage), and send it to the ESP32 too.

**It works if**: after setting 50 cm, the beep starts only within 50 cm and the LED is fully green from 50 cm onwards.

<details>
<summary>Hint</summary>

The far limit is written twice: `DIST_FAR = 1000` in the sketch and the same value in the app, used by `UpdateBeepInterval`. In the app, replace it with a global variable taken from a `TextBox` or a `Slider`. In the sketch, add a characteristic with the **Write** property that receives the new value and stores it in a variable instead of the `const`.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The sketch does not compile: the sensor library is missing | The SparkFun library is not installed | In the Library Manager install **SparkFun VL53L1X** by SparkFun Electronics |
| The Serial Monitor shows *"Error: VL53L1X not detected"* and nothing else happens | The sensor does not answer on the I2C bus | VIN to 3.3V, GND to GND, SCL to GPIO 22, SDA to GPIO 21; check the labels on your module, because the pin order changes between makers |
| The distance is strange or always the same | The sensor window is covered (for example by the protective film) or dirty | Remove the protective film, if there is one, and clean the window |
| The distance jumps on some objects | Very dark or shiny surfaces, or strong sunlight, disturb the laser | Test with a light-colored, matte object, away from direct sunlight |
| The LED colors are swapped | The colors of the LED are on the wrong pins, or your LED has a different pin order | Red on GPIO 25, green on GPIO 26, blue on GPIO 27, longest leg (cathode) to GND |
| The phone never beeps | **This is how the app works** beyond 1 meter, or the phone volume is down | Move your hand within 1 meter and turn up the media volume of the phone |
| The beep is not heard at all | The file `beep.wav` is not in Media, or it is not set as `Source` of `Sound1` | Upload `beep.wav` to Media and choose it in the `Source` property |
| `ESP32_ParkingSensor` does not appear in the scan | Bluetooth or location is off, or another phone is connected | Turn on Bluetooth and location, allow the permissions, disconnect the other phone |
