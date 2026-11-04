# Fritzing parts

The Fritzing diagrams of the book use some parts that are not included in the standard Fritzing library. This folder contains all of them, one `.fzpz` file per part.

You don't need these files to **open** the diagrams: every `.fzz` file already contains the parts it uses. You need them if you want to **build your own circuits** with the same components.

## How to import a part

1. Open Fritzing.
2. In the **Parts** panel, click the small menu (☰) and choose **Import...**
3. Select the `.fzpz` file.

The part appears in the **MINE** bin and stays available for your next projects.

## Parts

| Part | File | Chapters | Author |
|---|---|---|---|
| ESP32 DevKit, 38 pins | [`ESP32_DevKit_38pin.fzpz`](ESP32_DevKit_38pin.fzpz) | 1–17, 20 | Thomas Plunkett |
| Freenove ESP32-S3 CAM | [`Freenove_ESP32-S3_CAM.fzpz`](Freenove_ESP32-S3_CAM.fzpz) | 18, 19 | Marco Perrone (made for this book) |
| OLED display 128x64 I2C (SH1106) | [`OLED_128x64_I2C_SH1106.fzpz`](OLED_128x64_I2C_SH1106.fzpz) | 6, 7, 9, 17, 20 | Metod Sem |
| TFT display 2.8" ILI9341 with touch | [`TFT_2.8in_ILI9341_Touch.fzpz`](TFT_2.8in_ILI9341_Touch.fzpz) | 10, 11, 14, 16 | revolt_randy |
| TEA5767 FM radio | [`TEA5767_FM_Radio.fzpz`](TEA5767_FM_Radio.fzpz) | 7 | Peter Van Epp (vanepp) |
| VL53L1X laser distance sensor | [`VL53L1X_Laser_Distance.fzpz`](VL53L1X_Laser_Distance.fzpz) | 8 | kattni, Adafruit |
| Relay module, 1 channel 5V | [`Relay_1ch_5V.fzpz`](Relay_1ch_5V.fzpz) | 9, 15, 16, 19 | Peter Van Epp (vanepp) |
| Relay module, 4 channels 5V | [`Relay_4ch_5V.fzpz`](Relay_4ch_5V.fzpz) | 14, 16, 20 | Daniel.DCS |
| DS3231 real-time clock | [`DS3231_RTC.fzpz`](DS3231_RTC.fzpz) | 11 | Adafruit |
| SDS011 dust sensor | [`SDS011_Dust_Sensor.fzpz`](SDS011_Dust_Sensor.fzpz) | 12 | Tony Vanpoucke, modified by Peter Van Epp |
| TDS Meter V1.0 | [`TDS_Meter_V1.0.fzpz`](TDS_Meter_V1.0.fzpz) | 13 | Peter Van Epp (vanepp) |
| Turbidity sensor (SEN0189 type) | [`Turbidity_Sensor_SEN0189.fzpz`](Turbidity_Sensor_SEN0189.fzpz) | 13 | Tomasz Bartuś |
| DS18B20 waterproof temperature probe | [`DS18B20_Waterproof_Probe.fzpz`](DS18B20_Waterproof_Probe.fzpz) | 13 | John De Cristofaro for Adafruit, arnab.blue |
| RFID RC522 reader | [`RFID_RC522.fzpz`](RFID_RC522.fzpz) | 15, 16 | Peremptor, MDXS |
| MAX30102 pulse oximeter | [`MAX30102_Pulse_Oximeter.fzpz`](MAX30102_Pulse_Oximeter.fzpz) | 17 | Peter Van Epp (vanepp) |
| HC-SR501 PIR motion sensor | [`HC-SR501_PIR.fzpz`](HC-SR501_PIR.fzpz) | 18 | minibots.wordpress.com |
| INMP441 I2S microphone | [`INMP441_I2S_Microphone.fzpz`](INMP441_I2S_Microphone.fzpz) | 19, 20 | Graham Coulby |
| MAX98357A I2S amplifier | [`MAX98357A_I2S_Amplifier.fzpz`](MAX98357A_I2S_Amplifier.fzpz) | 19 | ladyada, Adafruit |

## License

These parts were created by the authors listed in the table and keep their own licenses. The author's name is taken from the information stored inside each part file; the files do not state a license. They are collected here only to make it easier to rebuild the circuits of the book.

The Freenove ESP32-S3 CAM part was made for this book.
