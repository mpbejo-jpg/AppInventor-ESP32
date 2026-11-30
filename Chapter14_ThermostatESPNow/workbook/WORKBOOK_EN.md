# Chapter 14 – Workbook

Extra material for Chapter 14 of *App Inventor & ESP32* (**ESP-NOW Home Automation: Thermostat and Window Sensor**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Advanced |
| **Estimated time** | **The chapter**: about 4–5 hours (wiring of the two boards 45 min, thermostat sketch 1.5 hours, window sensor sketch 45 min, pairing and tests 30 min, app 1 hour)<br>**The exercises below**: about 30–120 minutes each |
| **Do first** | Chapter 6 (DS18B20), Chapters 10–11 (touch display) and Chapter 12 (Wi-Fi setup from the app) |
| **What you need** | Two ESP32 boards, ILI9341 touch display, DS18B20 probe, 4.7 kΩ resistor, 4-channel relay module, reed switch with magnet, LED with a 220–330 Ω resistor, three push buttons, breadboard and jumper wires, an Android phone |
| **New concepts** | ESP-NOW: two boards that talk without a router · broadcast and unicast · Wi-Fi channel and why the sensor must find it · automatic pairing saved with `Preferences` · Deep Sleep and wake-up from a pin (`ext0`) on an RTC-capable GPIO · reed switch · fan stages with hysteresis · Wi-Fi and ESP-NOW on the same board · a web server with JSON state and POST for the credentials |
| **At the end you can** | make two ESP32 boards work together without a network, build a battery-powered sensor that sleeps, and control a heating/cooling system from a touch display and an app |

> ⚠️ **Safety**: the relays drive a fan and a valve. During the exercises, connect only low-voltage loads (LEDs, small fans powered by a battery), never the mains.

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketches and app, and change them. Open the hints only if you get stuck.

### 1. Comfort and Eco

**Goal**: add two buttons to the app: **Comfort** sets 21 °C, **Eco** sets 18 °C, with a single touch.

**It works if**: pressing Comfort or Eco, the temperature set on the display changes immediately to 21 or 18 °C.

<details>
<summary>Hint</summary>

You only need to change the app. The thermostat already has `/settemp?value=22.5`: the two buttons call the same address used by + and −, with a fixed value. Since all the answers arrive in `Web1.GotText` with the same JSON, the screen updates by itself.
</details>

### 2. How long has the window been open?

**Goal**: when the window is open, the display shows not only *WINDOW OPEN* but also for how many minutes it has been open.

**It works if**: opening the window and waiting, the number of minutes on the display grows; closing it, the message disappears.

<details>
<summary>Hint</summary>

On the thermostat, store `millis()` at the moment the "window open" message arrives via ESP-NOW. While the window stays open, recalculate the minutes once per second and redraw only that part of the screen, to avoid flickering.
</details>

### 3. Two windows *(challenge)*

**Goal**: the thermostat accepts a single window sensor. Make it accept two (or more), and block the system if **at least one** window is open.

**It works if**: opening either of the two windows blocks the thermostat; the thermostat starts again only when both are closed.

<details>
<summary>Hint</summary>

The thermostat must remember each sensor separately: the ESP-NOW callback receives the MAC address of the sender, so you can keep an array with the MAC addresses and the state of each window. `windowOpen` then becomes "at least one open". Chapter 16 shows how the thermostat handles several paired nodes: look at it before starting.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The window sensor LED blinks 3 times at every send | The sensor cannot reach the thermostat, often because the router changed Wi-Fi channel | Repeat the pairing: open pairing mode on the thermostat, then hold the sensor's reset button while pressing its EN/RESET |
| The sensor tries all the channels and then gives up | Pairing mode was not active on the thermostat | Press the thermostat's pairing button (*PAIRING MODE ACTIVE*) **before** switching on or resetting the sensor |
| The window looks always open | The magnet is too far from the reed switch, or the reed switch is not between GPIO 33 and GND | Bring the magnet close to the reed switch and check the two wires |
| The window sensor never wakes up | The reed switch was moved to a pin that cannot wake the ESP32 from Deep Sleep | Use GPIO 33, or another RTC-capable pin (0, 2, 4, 12–15, 25–27, 32–39) |
| The thermostat does not connect to Wi-Fi on the first attempt | Some boards fail the first attempt after switching on | **This is expected**: the sketch tries again by itself; wait a few seconds |
| The app does not connect to the thermostat | The IP address is wrong, or the phone is not on the home network | Use the IP address shown on the display after the setup, with the phone on the same network |
| The relays stay off even though the room is far from the set temperature | The window is open, the difference is below 0.5 °C, or the season is wrong | Close the window; check summer/winter: in summer the thermostat cools, in winter it heats |
| The temperature is missing or wrong | The DS18B20 has no pull-up resistor, or it is not on GPIO 26 | DATA to GPIO 26, with the 4.7 kΩ resistor towards 3.3V |
| The display or the touch do not work properly | `User_Setup.h` or the calibration values are not the ones of your display | Use the same `User_Setup.h` and the same calibration values as Chapter 10 |
