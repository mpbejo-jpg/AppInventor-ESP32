# Chapter 11 – Workbook

Extra material for Chapter 11 of *App Inventor & ESP32* (**Clock with Weather: ESP32, ILI9341, DS3231 and OpenWeatherMap**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Intermediate |
| **Estimated time** | **The chapter**: about 3–3.5 hours (OpenWeatherMap account 10 min, wiring 20 min, sketch 1.5 hours, app with extension 1 hour)<br>**The exercises below**: about 30–90 minutes each |
| **Do first** | Chapter 10 (same display, same `User_Setup.h` and calibration values) |
| **What you need** | ESP32 board, ILI9341 touch display, DS3231 RTC module with CR1220 battery, push button, breadboard and jumper wires, an Android phone, a free OpenWeatherMap account |
| **New concepts** | Access Point for the first setup, then Station on the home network · settings saved in the ESP32 permanent memory (`Preferences`) · the DS3231 real-time clock and `lostPower()` · the I2C bus moved to free pins (`Wire.begin(32, 33)`) · HTTPS calls to a web API and reading the JSON answer · a weather icon from a code · long press to reset the settings · the `OpenWeatherMapExt` extension |
| **At the end you can** | build a device that is configured from an app, remembers its settings, keeps the time and gets data from the Internet |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. The day of the week

**Goal**: add the name of the day (Monday, Tuesday…) to the clock screen.

**It works if**: the display shows the right day, and it changes at midnight.

<details>
<summary>Hint</summary>

The time read from the DS3231 is a `DateTime` object, which has `dayOfTheWeek()`: it returns a number from 0 (Sunday) to 6 (Saturday). Prepare an array with the seven names and use the number as the index. Draw the text in the same place where the date is drawn, clearing the old one first.
</details>

### 2. Automatic slideshow

**Goal**: the display switches between clock and weather only when you touch it. Make it switch by itself every 10 seconds, while the touch keeps working.

**It works if**: without touching anything, the display alternates clock and weather every 10 seconds; a touch switches immediately.

<details>
<summary>Hint</summary>

Remember when the screen last changed (`millis()`). In `loop()`, if more than 10 seconds have passed, call the same code that the touch uses to switch screen, and update the time. Do it only when the weather is configured, as the touch does.
</details>

### 3. The time comes from the Internet *(challenge)*

**Goal**: in the chapter, the date and time are sent by the app. Since the ESP32 is connected to the Internet, make it set the DS3231 by itself, taking the exact time from a time server (NTP).

**It works if**: after a reset of the settings and a new Wi-Fi setup, the clock shows the right time without using the Clock screen of the app.

<details>
<summary>Hint</summary>

`configTzTime()` (included in the ESP32 board package) connects to an NTP server and also takes care of the time zone and summer time, for example with `"CET-1CEST,M3.5.0,M10.5.0/3"` for Italy and Spain. Once connected, `getLocalTime()` fills a `tm` structure: use it to build a `DateTime` and write it into the DS3231 with `rtc.adjust()`. Do it once after the connection, and then, for example, once a day.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The weather does not arrive for the first hour | The new OpenWeatherMap API key is not active yet | **This is not an error in the code**: after registering, it can take up to an hour; wait and try again |
| Today's "Min" looks too high | The forecasts start from now: the coldest hours of the day may already be over | **This is not a calculation error**, it is a limit of the API |
| After switching off, the time is wrong and starts from a provisional date | The CR1220 battery of the DS3231 is missing or flat | Insert a new CR1220 battery and send the date and time again from the app |
| The RTC does not answer | The DS3231 is on the default I2C pins, which here are busy | SDA of the DS3231 to GPIO 32, SCL to GPIO 33 |
| The touch reacts in the wrong place | The calibration values are not the ones of your display | Copy into `touchCalibration` the same five numbers you used in Chapter 10 |
| The app cannot send the Wi-Fi settings | The phone is not connected to the ESP32's network | Connect to `ESP32_ArtClock_Setup` (password `12345678`) and confirm "stay connected" |
| The app cannot send date, time or weather | The phone is not on the same home network as the ESP32, or the IP address is wrong | Reconnect the phone to the home network and use the IP shown at the top right of the display |
| Touching the display does not show the weather | The weather has not been configured yet | Send city and units from the Weather screen of the app |
| After changing router, the clock no longer connects | The old Wi-Fi credentials are still saved | Hold the reset button (GPIO 27) for 3 seconds and repeat the first setup |
