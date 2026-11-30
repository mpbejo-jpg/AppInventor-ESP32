# Chapter 20 – Workbook

Extra material for Chapter 20 of *App Inventor & ESP32* (**Voice Commands with TinyML: Edge Impulse, ESP32, MQTT and Gemini**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Advanced |
| **Estimated time** | **The chapter**: about 6–8 hours, better split over several sessions (dataset download and preparation 1 hour, Edge Impulse project and training 1.5 hours, wiring 20 min, two sketches 2 hours, app with Gemini 2 hours)<br>**The exercises below**: about 30–180 minutes each |
| **Do first** | Chapter 15 (MQTT and CloudAMQP), Chapter 17 (OLED and Gemini) and Chapter 19 (INMP441 microphone) |
| **What you need** | ESP32 Dev Module (ESP-WROOM-32), INMP441 I2S microphone, OLED display 1.3" SH1106, 4-channel 5V relay module, push button, breadboard and jumper wires, an Android phone, free accounts on Edge Impulse and CloudAMQP, a Gemini API key |
| **New concepts** | TinyML: training in the cloud, inference on the microcontroller · quantization (int8) · keyword spotting and why it is different from speech recognition · the Google Speech Commands dataset and a balanced subset · an Edge Impulse impulse: audio window, MFCC block, classification · neural network, training cycles, learning rate, data augmentation · accuracy and model testing · exporting an Arduino library and `run_classifier()` · confidence threshold and volume gate · two-word commands with a timeout · a retained MQTT message · free sentences interpreted by Gemini |
| **At the end you can** | train a small neural network, run it on an ESP32 without the Internet, and combine it with a large AI in the cloud |

> ⚠️ **Safety**: as in the previous chapters, during the exercises the relays drive only low-voltage loads.

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketches, model and app, and change them. Open the hints only if you get stuck.

### 1. The voice command log

**Goal**: the ESP32 publishes every voice command it executes on `home/relay/voice`. Show them in the app as a list, with the time, the newest at the top.

**It works if**: after saying a few commands to the microphone, the app shows them all with their time.

<details>
<summary>Hint</summary>

You only need to change the app. In the block that receives the MQTT messages, when the topic is `home/relay/voice`, add an item at the beginning of a global list (`insert list item` at index 1) with the time from the `Clock` and the text of the message, then show the list in a `ListView`. Keep only the last 20 items.
</details>

### 2. How sure is the model?

**Goal**: when the ESP32 recognizes a word, the display also shows the probability, for example *"Heard: three (92%) - on/off?"*. Then try different values of `CONFIDENCE_THRESHOLD`.

**It works if**: the display shows the percentage; with the threshold at 0.70 the ESP32 reacts more easily but makes more mistakes, with 0.90 it makes fewer mistakes but sometimes does not hear you.

<details>
<summary>Hint</summary>

The result of `run_classifier()` contains a score for each label: the sketch already uses the highest one to compare it with `CONFIDENCE_THRESHOLD`. Multiply it by 100, round it and add it to the message passed to `showMessage()`. To try the threshold, test each value with the same 20 commands and count how many are executed correctly and how many are wrong.
</details>

### 3. A new word: "stop" *(challenge)*

**Goal**: teach the model a new word, **stop**, which switches off all four relays with a single word.

**It works if**: saying "stop", all the relays switch off, the display confirms it and the app updates the state.

<details>
<summary>Hint</summary>

"stop" is already in the dataset, but the script uses it among the `unknown` words: move it from `$unknownWords` to `$keywords` and create the dataset folder again. In Edge Impulse delete the old data, upload the new one, generate the features again and train the model: the outputs become nine. Export the library again (it keeps the name `VoiceRelay_inferencing`) and, in the sketch, handle the new label: unlike `on` and `off`, it does not need a number before it.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The sketch does not compile: `VoiceRelay_inferencing` is missing | The library exported from Edge Impulse has not been installed | **Sketch → Include Library → Add .ZIP Library** and choose the exported `.zip` file |
| The upload fails because the sketch is too big | The partition scheme leaves too little space for the program | **Tools → Flash Size → 4MB** and **Partition Scheme → Huge APP** |
| No word is ever recognized | The microphone is not connected as expected, or L/R is not to GND | WS to GPIO 25, SCK to GPIO 26, SD to GPIO 33, L/R and GND to GND, VDD to 3.3V |
| No word is recognized, and the room is noisy or you speak softly | The volume gate does not let the audio through | Set `PRINT_AUDIO_LEVEL` to `true`, read the levels on the Serial Monitor and adapt `VOICE_RMS_THRESHOLD` |
| Two words said quickly are not recognized | The model listens to one second at a time: the two words end up in the same window | Make a short pause between the number and the action |
| "on" or "off" said alone do nothing | **This is how the sketch works**: a number is always needed first; all on/off is done from the app | Say the number, then the action, for example "three", pause, "on" |
| The display shows *"Timeout - say a number"* | After the number, no action arrived within 3 seconds | Say "on" or "off" within 3 seconds of the number |
| The relays switch on when they should switch off | Your module is triggered by a high level, not a low one | Set `RELAY_ACTIVE_LOW` to `false` |
| The display shows *"Setup mode"* | The board has no Wi-Fi or MQTT settings | Connect to `TinyML_VoiceRelay_Setup` and send the settings from the app; to start again, hold the button (GPIO 27) for 5 seconds |
| The app does not understand free sentences | The Gemini key is missing or wrong, the quota is used up, or the language chosen is not the one you speak | Check the key in the settings, choose the right language in Edit Relay, and give each room a name |
| In Edge Impulse the accuracy is well below 80% | The labels are wrong, or the training was done without data augmentation | Check that the labels are the eight expected ones, enable the augmentation and train again |
