# App Inventor \& ESP32 – Book files

This repository contains all the files for the chapters of the book *App Inventor \& ESP32*: Arduino sketches, App Inventor projects, Fritzing diagrams and extra files.

## The book

<a href="https://www.amazon.com/dp/B0HPPDNDVM"><img src="images/cover.jpg" width="220" alt="App Inventor & ESP32"></a>

The book is available on Amazon in paperback and Kindle editions:

* [English version](https://www.amazon.com/dp/B0HPPDNDVM)
* [Italian version](https://www.amazon.com/dp/B0HPP5LMHL)
* [Spanish version](https://www.amazon.com/dp/B0HQ1H3DND)

## Chapters

|No.|Title|Folder|
|-|-|-|
|1|Hello World|[`Chapter01\_HelloWorld`](Chapter01_HelloWorld/)|
|2|Photocell|[`Chapter02\_PhotoCell`](Chapter02_PhotoCell/)|
|3|Traffic Light|[`Chapter03\_TrafficLight`](Chapter03_TrafficLight/)|
|4|RGB LED|[`Chapter04\_LedRGB`](Chapter04_LedRGB/)|
|5|Servo Motor|[`Chapter05\_Servo`](Chapter05_Servo/)|
|6|OLED Display and Temperature|[`Chapter06\_OledTemp`](Chapter06_OledTemp/)|
|7|FM Radio|[`Chapter07\_FMRadio`](Chapter07_FMRadio/)|
|8|Parking Sensor|[`Chapter08\_ParkingSensor`](Chapter08_ParkingSensor/)|
|9|Web Server and Relay|[`Chapter09\_WebServerRelay`](Chapter09_WebServerRelay/)|
|10|Tic Tac Toe|[`Chapter10\_TicTacToe`](Chapter10_TicTacToe/)|
|11|Weather Clock|[`Chapter11\_WeatherClock`](Chapter11_WeatherClock/)|
|12|Air Quality (SDS011 + Google Sheets)|[`Chapter12\_AirQuality`](Chapter12_AirQuality/)|
|13|Water Quality (ThingSpeak)|[`Chapter13\_WaterQuality`](Chapter13_WaterQuality/)|
|14|Thermostat with ESP-NOW|[`Chapter14\_ThermostatESPNow`](Chapter14_ThermostatESPNow/)|
|15|RFID Access Control with MQTT|[`Chapter15\_RFIDMQTT`](Chapter15_RFIDMQTT/)|
|16|RFID Access Control with ESP-NOW|[`Chapter16\_RFIDESPNow`](Chapter16_RFIDESPNow/)|
|17|Heart Rate and SpO2 (MAX30102)|[`Chapter17\_HeartRateSpO2`](Chapter17_HeartRateSpO2/)|
|18|Motion-Triggered Camera with Firebase|[`Chapter18\_RadarCamFirebase`](Chapter18_RadarCamFirebase/)|
|19|Video Doorphone|[`Chapter19\_Videodoorphone`](Chapter19_Videodoorphone/)|
|20|Voice Commands with TinyML|[`Chapter20\_TinyMLVoiceRelay`](Chapter20_TinyMLVoiceRelay/)|

## Chapter structure

```
ChapterNN_Name/
├── README.md        libraries, board and notes for the chapter
├── arduino/         sketches (each sketch in its own folder)
├── app-inventor/    .aia project
├── fritzing/        .fzz diagram and .png image
├── extra/           images, HTML files, scripts
├── video/           short video on how the circuit works: who does what
└── workbook/        exercises and common problems (EN, IT, ES)
```

Each [`workbook/`](Chapter01_HelloWorld/workbook/) folder contains the chapter workbook in English, Italian and Spanish (`WORKBOOK_EN.md`, `WORKBOOK_IT.md`, `WORKBOOK_ES.md`): the chapter at a glance, three "Try it yourself" exercises with hidden hints, and a table of common problems with symptom, cause and fix.

The [`extensions/`](extensions/) folder contains the App Inventor extensions (`.aix`) used in the book.

The [`fritzing-parts/`](fritzing-parts/) folder contains the Fritzing parts (`.fzpz`) used in the diagrams that are not in the standard Fritzing library.

## How to download

* **Latest version**: green **Code** button → **Download ZIP**.
* **Version matching your edition of the book**: **Releases** section (for example, *V1.0* for the first edition) → **Source code (zip)**.

## How to open the files

* **Sketches (`.ino`)**: open the sketch folder with the Arduino IDE. Each `.ino` file is in a folder with the same name, as the IDE requires.
* **App Inventor projects (`.aia`)**: on [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu) choose **Projects → Import project (.aia) from my computer**.
* **Extensions (`.aix`)**: they are usually already included in the `.aia`. If you need one separately, in the Designer use **Extension → Import extension**.
* **Diagrams (`.fzz`)**: open the file with Fritzing. If you don't have Fritzing, look at the `.png` image in the same folder.
* **Fritzing parts (`.fzpz`)**: in Fritzing, Parts panel → menu → **Import...** (see [`fritzing-parts/`](fritzing-parts/)).

## Tested versions

|Software|Version|
|-|-|
|Arduino IDE|2.3.10|
|ESP32 board package (Espressif)|3.3.10|
|Fritzing|1.07|

> **Note:** do not install the ESP32 board package 4.x. Version 4.0 rewrote the BLE library and removed the legacy I2S driver, so the sketches of Chapters 5, 6, 7, 8, 17 (BLE), 19 and 20 (I2S) do not compile. In Boards Manager, select version **3.3.10** from the drop-down list before clicking Install.

## License

© 2026 Marco Perrone
Code (sketches, scripts, App Inventor projects and the author's extensions): MIT License. You can use, modify and reuse it freely, including in your own projects, as long as you keep the copyright notice.
Everything else (Fritzing diagrams, images, documentation): Creative Commons BY-NC 4.0. You can share and adapt it for non-commercial purposes, crediting the author.
Third-party content (Icons8 icons, Edge Impulse SDK, third-party extensions) keeps its own license: see the LICENSE file.

