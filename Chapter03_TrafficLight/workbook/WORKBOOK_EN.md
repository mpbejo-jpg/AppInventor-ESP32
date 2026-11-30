# Chapter 3 – Workbook

Extra material for Chapter 3 of *App Inventor & ESP32* (**Smart Traffic Light: Automatic Cycle and Pedestrian Call over Bluetooth**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Beginner |
| **Estimated time** | **The chapter**: about 1.5 hours (wiring 20 min, local sketch 20 min, Bluetooth sketch and app 50 min)<br>**The exercises below**: about 30–45 minutes each |
| **Do first** | Chapters 1 and 2 |
| **What you need** | ESP32 board, red, yellow and green LEDs, three 220 Ω resistors, push button, breadboard and jumper wires, an Android phone |
| **New concepts** | A cycle of phases with fixed timings · `for` loops that check the inputs during a pause · a request remembered in a variable (`pedestrianCallActive`) · two-way Bluetooth: the app sends `P`, the ESP32 sends `G`, `Y` or `R` at every phase change · three color indicators in the app |
| **At the end you can** | build a program that runs through phases by itself and reacts to requests from a button or from the phone |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. "Request received"

**Goal**: after you press the crossing request button in the app, nothing tells you that the request was accepted. Make the button turn grey and stay disabled until the red light comes, then enable it again.

**It works if**: the button is disabled from the moment you press it until the app's red indicator lights up.

<details>
<summary>Hint</summary>

You only need to change the app. In the button's `Click` block, after sending `P`, set its `Enabled` property to false. In the block that receives the letters from the ESP32, when the letter is `R`, set it back to true.
</details>

### 2. Night mode

**Goal**: add a **Night** button and a **Day** button to the app. In night mode the traffic light only blinks yellow; in day mode it goes back to the normal cycle.

**It works if**: after Night only the yellow LED blinks, the app shows the yellow indicator, and after Day the green–yellow–red cycle starts again.

<details>
<summary>Hint</summary>

Choose two new letters, for example `N` and `D`. In `checkInputs()` they change a `bool` variable, just as `P` changes `pedestrianCallActive`. At the start of `loop()`, if night mode is on, blink the yellow LED and skip the normal cycle. Keep calling `checkInputs()` during the blinking, otherwise the ESP32 will never hear `D`.
</details>

### 3. A traffic light without `delay()` *(challenge)*

**Goal**: in the chapter sketch, the 3 or 5 seconds of red are a single `delay()`: during the red light the ESP32 does not check the button or Bluetooth. Rewrite the cycle so that the inputs are **always** checked, even during the red light.

**It works if**: a request made during the red light is not lost, and it extends the **next** red light.

<details>
<summary>Hint</summary>

Instead of waiting, remember which phase you are in and when it started (`millis()`). At every pass of `loop()`, check the inputs and then check whether the time of the current phase is over: only then move on to the next phase. This way of writing programs is called a **state machine**, and you will find it again in the later chapters.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The colors light up in the wrong order | Two LEDs are on swapped pins | Red on GPIO 4, yellow on GPIO 2, green on GPIO 15 |
| One LED never lights up | LED inserted the wrong way round, missing resistor or wrong pin | Long leg towards the GPIO through the 220 Ω resistor, short leg to GND |
| A small blue LED on the board blinks together with the yellow light | On many ESP32 boards GPIO 2 also drives a built-in LED | **This is not a fault**: you can ignore it |
| Pressing the button during the red light does nothing | **This is how the sketch works**: the inputs are checked only during green and yellow | Press during green or yellow; exercise 3 shows how to change this |
| The red light is not longer after the request | The request is used at the **next** red light, not the current one | Press during green or yellow and wait for the red light: it lasts 5 seconds instead of 3 |
| `ESP32_HelloWorld` does not appear in the app list | The device has not been paired | Pair `ESP32_HelloWorld` in the phone's Bluetooth settings first, then open the app |
| The phone shows two `ESP32_HelloWorld` devices | Chapter 1 used the same name: if you used a different board, the old pairing is still there | Remove the old pairing from the phone's Bluetooth settings, or choose the right device |
| Connected, but the three indicators never change | The `Clock` is not running, or the app does not recognize the letters | Check that the Clock is enabled after the connection, and that the blocks compare the text with `R`, `Y` and `G` |
