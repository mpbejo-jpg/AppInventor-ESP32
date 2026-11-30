# Chapter 13 – Workbook

Extra material for Chapter 13 of *App Inventor & ESP32* (**Water Quality Monitoring (TDS, Turbidity, Temperature + ThingSpeak)**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Intermediate |
| **Estimated time** | **The chapter**: about 3.5–4 hours (calibration samples and calibration sketch 1 hour, ThingSpeak channel 20 min, wiring 20 min, main sketch 45 min, app 1 hour)<br>**The exercises below**: about 30–90 minutes each |
| **Do first** | Chapter 6 (DS18B20) and Chapter 12 (Access Point setup, sending data online, charts) |
| **What you need** | ESP32 board, TDS sensor ("TDS Meter Analog Sensor V1.0"), JD23-2 turbidity sensor (SEN0189 type), waterproof DS18B20 probe, push button, LED with a 220 Ω resistor, breadboard and jumper wires, distilled water, kitchen salt, flour or milk, a scale, an Android phone, a free ThingSpeak account |
| **New concepts** | TDS and turbidity · calibrating analog sensors with homemade reference samples · temperature compensation of the TDS · an interactive calibration sketch driven from the Serial Monitor · ThingSpeak channels, fields and Write/Read API keys · reading the last entry to find the IP address of the board · three charts at the same time · time zone and maximum number of results |
| **At the end you can** | turn a voltage into a real measurement through calibration, and log and view several quantities on an IoT platform |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. The last reading at a glance

**Goal**: when the app opens, the main screen shows the last TDS, turbidity and temperature values, and colors the TDS value: green below 300 ppm, orange from 300 to 600 ppm, red above.

**It works if**: opening the app, the values match the last entry of the ThingSpeak channel, with the right color.

<details>
<summary>Hint</summary>

You only need to change the app. At startup the app already reads the last entry of the channel to find the IP address (`field4`): the same answer also contains `field1`, `field2` and `field3`. Show them in three labels and choose the `TextColor` of the TDS label with an `if … else if … else`. The color bands are only an example: adapt them to your use.
</details>

### 2. More stable readings

**Goal**: each value comes from a single `analogRead()`, so it can jump a little from one reading to the next. Make the analog readings more stable.

**It works if**: with the probes still in the same water, the values sent to ThingSpeak change much less from one reading to the next.

<details>
<summary>Hint</summary>

Instead of a single reading, take for example 21 readings a few milliseconds apart, put them in an array, sort them and use the middle one (the **median**): a single wrong reading no longer affects the result. Do it for both analog sensors, before converting to volts.
</details>

### 3. No readings lost without Wi-Fi *(challenge)*

**Goal**: if the Wi-Fi drops, the readings of that period are lost. Keep them in the ESP32 memory, and send them all to ThingSpeak when the connection comes back, each with its own time.

**It works if**: switching the router off for a few minutes and then on again, the channel also shows the readings of the minutes without Wi-Fi.

<details>
<summary>Hint</summary>

Keep the readings in an array used as a circular buffer, each with the time it was taken (to have the real time, look at exercise 3 of Chapter 11 on NTP). When the connection returns, send them with the **bulk write** function of ThingSpeak, which accepts many entries in a single JSON request, each with its `created_at`. Read the ThingSpeak documentation for the exact format and its limits.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The Serial Monitor reports a DS18B20 error and the temperature is missing | The probe does not answer on GPIO 4 | DATA of the probe adapter to GPIO 4, VCC to 3.3V, GND to GND; the TDS is still compensated using 25 °C |
| The TDS is always 0 | The probe is not plugged into the board, it is not in the water, or AOUT is not on GPIO 35 | Plug the probe into the jack of the board, put it in the water, and check AOUT on GPIO 35 |
| The TDS or turbidity values make no sense | The three constants of the calibration sketch were not copied into `WaterQuality.ino` | Run the calibration sketch again (commands `T`, `A`, `D`) and copy the three constants it prints |
| The turbidity changes when you move the probe or turn on the light | The sensor measures light: ambient light disturbs it | Take the measurements in a dark container, or cover the sensor |
| On the Serial Monitor the ThingSpeak answer is not 200, or the entry number is 0 | The Write API Key is wrong, or the data is sent too often | Copy the Write API Key again; with the free account do not send more often than every 15 seconds |
| The app does not find the IP address of the board | The channel does not have the fourth field, or Channel ID and Read API Key are wrong | Create the channel with four fields (TDS, Turbidity, Temperature, Ip Address) and check the settings in the app |
| The Parameters screen does not save the interval | The phone is not on the same network as the ESP32 | Reconnect the phone to the home network and open the app again |
| The times in the charts are wrong | The time zone in the Parameters screen is not yours | Choose your time zone in Parameters |
| The charts show only part of the period | The maximum number of results is too low | Raise the number of results in Parameters, or choose a shorter period |
| After changing router, the ESP32 no longer connects | The old Wi-Fi credentials are still saved | Hold the reset button (GPIO 27) for 5 seconds and repeat the setup with the `WaterQuality_Setup` network |
