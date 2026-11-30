# Chapter 12 – Workbook

Extra material for Chapter 12 of *App Inventor & ESP32* (**Air Quality Monitoring (SDS011 + Google Sheets)**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Intermediate |
| **Estimated time** | **The chapter**: about 3–3.5 hours (Google Sheet and Apps Script 45 min, wiring 20 min, sketch 1 hour, app 1 hour)<br>**The exercises below**: about 30–90 minutes each |
| **Do first** | Chapters 9 and 11 (web server, Access Point setup, `Preferences`) |
| **What you need** | ESP32 board, SDS011 particulate sensor, push button, LED with a 220–330 Ω resistor, breadboard and jumper wires, an Android phone, a Google account |
| **New concepts** | PM2.5 and PM10 · serial communication (UART) with crossed TX and RX, and a second hardware serial port · reading a data frame and checking its checksum · a Google Sheet as a database · an Apps Script Web App (`doGet`) that writes rows, sends emails and returns JSON · publishing and re-publishing a Web App · the `Chart` component · history between two dates |
| **At the end you can** | log sensor data online for free, receive an email alarm, and look at the history in a chart on the phone, even away from home |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch, script and app, and change them. Open the hints only if you get stuck.

### 1. The average of the period

**Goal**: in the Charts screen, after a search, show the average PM2.5 and PM10 of the chosen period in a label.

**It works if**: searching a period with data, the label shows two plausible averages, and they change if you change the dates.

<details>
<summary>Hint</summary>

You only need to change the app. The answer of `mode=history` is already decoded into a list of records, each with `pm25` and `pm10`. Go through the list with a `for each item` block, add up the values in two local variables, and divide by the length of the list. Watch out for the empty list: do not divide by zero.
</details>

### 2. The last reading on the main screen

**Goal**: when the app opens, the main screen shows the last PM2.5 and PM10 recorded, with the time of the reading.

**It works if**: opening the app, the values match the last row of the sheet.

<details>
<summary>Hint</summary>

Add a new `mode` to the script, for example `mode=last`, which reads the last row of the sheet and returns it as JSON, like `getHistory()` does for many rows. Remember to publish a **new version** of the deployment, otherwise the change has no effect. In the app, call this address in `Screen1.Initialize`.
</details>

### 3. Let the sensor rest *(challenge)*

**Goal**: the fan and laser of the SDS011 work all the time, even if a reading is taken every 5 minutes. Put the sensor to sleep between readings, and wake it up about 30 seconds before each reading.

**It works if**: between readings the fan of the SDS011 stops, and the values sent to the sheet are still valid.

<details>
<summary>Hint</summary>

The SDS011 accepts commands on its RX line: one puts it to sleep, another one wakes it up (look for "SDS011 sleep command" in the sensor datasheet). They are frames of 19 bytes that start with `0xAA 0xB4` and end with a checksum and `0xAB`. Send them with `sdsSerial.write()`. After waking up, the sensor needs some time before the measurement is reliable: wait about 30 seconds before reading.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The Serial Monitor shows *"SDS011: no valid frame received within timeout."* | TX and RX are not crossed, or the sensor is not powered | TXD of the sensor to GPIO 16, RXD to GPIO 17, 5V to 5V, GND to GND |
| The fan of the SDS011 does not spin | The sensor is powered at 3.3V instead of 5V | Connect the 5V pin of the sensor to the 5V of the ESP32 |
| No rows are added to the sheet | The Web App address is wrong, or access is not set to "Anyone" | Copy the address again from **Deploy → Manage deployments**; check that access is "Anyone" |
| You changed the script, but nothing changes | The script has not been published again | **Deploy → Manage deployments**, pencil, **New version**: so the address stays the same |
| The alarm email does not arrive | The permission to send emails was not granted, or the threshold is higher than the reading | Authorize the script again; set a lower threshold to test; also check the spam folder |
| You receive only one email even if the air stays bad | **This is how the sketch works**: one email per exceedance, and at most one per hour | No action needed |
| The times in the sheet are wrong by one or more hours | The time zone of the script is not yours | In Apps Script, **Project settings**, choose your time zone |
| The Parameters screen does not save | The phone is not on the same network as the ESP32 | Reconnect the phone to the home network; the IP is read from cell E1 of the sheet |
| The chart is empty | There are no readings in the chosen dates, or the first row of the sheet is not the header row | Choose dates with data; the first row must contain `Timestamp`, `PM2_5`, `PM10` |
| After changing router, the ESP32 no longer connects | The old Wi-Fi credentials are still saved | Hold the reset button (GPIO 27) for 5 seconds and repeat the first setup with the `AirQuality_Setup` network |
