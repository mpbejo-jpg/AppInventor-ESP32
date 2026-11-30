# Chapter 4 – Workbook

Extra material for Chapter 4 of *App Inventor & ESP32* (**Advanced Color Control: RGB LED, Potentiometer and Mobile Sliders**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Beginner |
| **Estimated time** | **The chapter**: about 1.5 hours (wiring 20 min, local sketch 20 min, Bluetooth sketch and app 50 min)<br>**The exercises below**: about 30–45 minutes each |
| **Do first** | Chapters 1 and 2 |
| **What you need** | ESP32 board, common-cathode RGB LED, 10 kΩ linear potentiometer, three push buttons, three 220 Ω resistors, breadboard and jumper wires, an Android phone |
| **New concepts** | PWM and brightness from 0 to 255 (`ledcWrite`, `analogWrite`) · potentiometer and `map()` from 0–4095 to 0–255 · mixing red, green and blue · a tolerance filter so that two controls don't overwrite each other · a text command with several numbers (`C255,128,0`) and `parseInt()` · the `Slider` component |
| **At the end you can** | control the brightness of an LED, mix colors, and let a physical control and the phone work together on the same value |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. A preview of the color

**Goal**: add a colored rectangle to the app that always shows the color you are mixing with the three sliders.

**It works if**: moving the sliders, the rectangle in the app takes on the same color as the LED.

<details>
<summary>Hint</summary>

You only need to change the app. A `HorizontalArrangement` with a fixed height works as a rectangle. The **Colors** drawer has a `make color` block that takes a list of three numbers (red, green, blue): use it with the three global variables of the sliders and set the result as `BackgroundColor`.
</details>

### 2. A fading rainbow

**Goal**: add a **Rainbow** button to the app. When you press it, the LED starts moving slowly and continuously through all the colors; when you move a slider, it stops and shows the chosen color again.

**It works if**: after Rainbow the color changes smoothly by itself, and the first slider movement stops the effect.

<details>
<summary>Hint</summary>

The app already sends commands that start with `C`. Choose a new letter, for example `R`, and remember it in a variable in the sketch. While the effect is on, change the three values a little at every pass of the loop (one goes up while another goes down). When a `C` command arrives, switch the effect off.
</details>

### 3. The sliders follow the potentiometer *(challenge)*

**Goal**: now the app sends colors to the ESP32, but if you turn the potentiometer the sliders don't move. Make the ESP32 send the new color to the app, so that the sliders always show the real color of the LED.

**It works if**: turning the potentiometer, the slider of the selected color moves by itself in the app.

<details>
<summary>Hint</summary>

On the ESP32 side, when the potentiometer really changes a value (inside the tolerance filter), send the three values to the phone with `SerialBT.println()`, for example as `255,128,0`.

On the app side you need what you saw in Chapter 2: a `Clock` that checks `BytesAvailableToReceive` and reads the text with `ReceiveText`. Split the text at the commas (`split` block in the **Text** drawer) and set the `ThumbPosition` of the three sliders. Be careful: moving a slider from the blocks fires `PositionChanged`, which sends the color back to the ESP32.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The colors are swapped (red shows as green, and so on) | Your RGB LED has a different pin order | Check the pins of your LED: the typical order is Red, Cathode, Green, Blue; nothing breaks, just move the wires |
| The LED is on when it should be off, and the colors look inverted | The LED is **common anode**, not common cathode | Use a common-cathode LED, with the longest leg to GND |
| The potentiometer changes nothing | The middle pin is not on GPIO 34, or the outer pins are not on 3.3V and GND | Middle pin (wiper) to GPIO 34, outer pins one to 3.3V and the other to GND |
| The potentiometer changes the wrong color | It changes only the color selected with the buttons; at startup this is red | Press the button of the color you want to adjust: GPIO 4 red, GPIO 2 green, GPIO 15 blue |
| The potentiometer works "backwards" | The two outer pins are swapped | **This is not a fault**; if you prefer the other direction, swap the two outer wires |
| The color chosen in the app comes back by itself after a moment | The electrical noise of the potentiometer is larger than the tolerance of the filter | In the sketch, raise the tolerance from `> 2` to `> 4` or `> 5` |
| `ESP32_RGB_Ctrl` does not appear, or the app closes with an error | The device has not been paired | Pair `ESP32_RGB_Ctrl` in the phone's Bluetooth settings first, then open the app |
| The three sliders don't appear | The sliders are shown only after the connection | Choose `ESP32_RGB_Ctrl` from the list: the sliders appear once the connection succeeds |
