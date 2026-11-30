# Chapter 6 – Workbook

Extra material for Chapter 6 of *App Inventor & ESP32* (**Thermometer with OLED Display and BLE Transmission: Dynamic Discovery of Services and Characteristics**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Intermediate |
| **Estimated time** | **The chapter**: about 2 hours (wiring 20 min, local sketch 30 min, BLE sketch 30 min, app 45 min)<br>**The exercises below**: about 30–60 minutes each |
| **Do first** | Chapter 5 |
| **What you need** | ESP32 board, OLED display 128x64 I2C (SH1106), DS18B20 temperature sensor, 4.7 kΩ resistor, push button, breadboard and jumper wires, an Android phone |
| **New concepts** | I2C bus and device addresses (`0x3C`) · the `U8g2` library · OneWire, `OneWire` and `DallasTemperature` libraries · pull-up resistor on the data line · two characteristics: one that **notifies** the phone, one that the phone **writes** · discovering services and characteristics from the app, without UUIDs fixed in the blocks |
| **At the end you can** | show data on a display, read a digital sensor, and build a BLE app you can reuse to explore other devices |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. Minimum and maximum

**Goal**: add a second line to the display with the lowest and the highest temperature measured since the ESP32 was switched on.

**It works if**: warming the sensor with your fingers raises the maximum, and the two values stay there when the temperature goes back to normal.

<details>
<summary>Hint</summary>

You need two `float` variables: start the minimum very high and the maximum very low, so that the first valid reading replaces both. Update them only when the reading is valid (not `DEVICE_DISCONNECTED_C`), then draw them in `updateDisplay()`.
</details>

### 2. Heat alarm in the app

**Goal**: add a `TextBox` for an alarm temperature to the app. When the received temperature is higher, the background of the screen turns red and the phone vibrates once.

**It works if**: setting the alarm a little above the room temperature and warming the sensor with your fingers, the screen turns red; when it cools down, it goes back to normal.

<details>
<summary>Hint</summary>

The ESP32 sends a text like `23.5 C`. In the block that receives the notifications, split the text at the space (`split` block in the **Text** drawer) and take the first item: that is the number. Compare it with the `TextBox`. For the vibration use the `Sound` component (**Media** drawer) and its `Vibrate` block, and vibrate only when the alarm **starts**, not at every reading.
</details>

### 3. Choose the reading interval *(challenge)*

**Goal**: the temperature is read every second. Add a **third characteristic** to the sketch, where the phone can write the interval in seconds (from 1 to 10), and use it from the app.

**It works if**: after writing `5`, the label in the app updates every 5 seconds.

<details>
<summary>Hint</summary>

Copy how the unit characteristic is created: a new UUID (for example ending with `…90ae`), the **Write** property, and an `onWrite` that converts the text into a number with `toInt()` and checks that it is between 1 and 10. In the app, thanks to dynamic discovery, the new characteristic appears in the list after **Get Services** without changing a single UUID in the blocks: you only need a `TextBox`, a button and a `WriteStrings` towards the characteristic you choose.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The display stays black | SDA and SCL are swapped, or VDD is not connected | SDA to GPIO 21, SCK/SCL to GPIO 22, VDD to 3.3V, GND to GND |
| The display shows snow or the image is shifted | Your display uses a different controller (for example SSD1306 instead of SH1106) | Check the model of your display and choose the matching `U8G2_…` constructor in the sketch |
| The Serial Monitor shows *"Error: sensor not responding."* | The 4.7 kΩ resistor is missing, or the data pin is not on GPIO 4 | Middle pin of the DS18B20 to GPIO 4, with the 4.7 kΩ resistor between this pin and 3.3V |
| The DS18B20 gets hot a few seconds after switching on | The sensor is inserted the wrong way round | **Switch off immediately** and check: flat face towards you, pins down, from left: GND, DATA, 3.3V |
| The temperature stays at 85.0 °C | 85 °C is the value the DS18B20 shows before its first real measurement: it often means the sensor is not powered properly | Check that the right pin of the DS18B20 is on 3.3V |
| The physical button does not change the unit | The button is not between GPIO 25 and GND | One leg to GPIO 25, the opposite leg to GND |
| After Get Services, the list is empty or very short | The services are read too early, or the connection is not complete | Wait for the connection, then press Get Services again |
| The temperature label never updates | In **Temperature** you chose the wrong characteristic | Temperature: the characteristic ending with `…90ac`; Change: the one ending with `…90ad` |
| The app's unit button does nothing | The characteristic for **Change** was not selected | Press Change and choose the characteristic ending with `…90ad` |
