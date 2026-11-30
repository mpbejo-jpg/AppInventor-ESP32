# Chapter 10 – Workbook

Extra material for Chapter 10 of *App Inventor & ESP32* (**Tic-Tac-Toe on the ILI9341 Touch Display: Local and Networked over Wi-Fi**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Intermediate |
| **Estimated time** | **The chapter**: about 3 hours (User_Setup.h and touch calibration 30 min, wiring 20 min, local game 45 min, network game and app 1.5 hours)<br>**The exercises below**: about 30–90 minutes each |
| **Do first** | Chapter 9 |
| **What you need** | ESP32 board, 2.8" SPI TFT display with ILI9341 and XPT2046 touch, breadboard and jumper wires, an Android phone |
| **New concepts** | Color TFT display on the SPI bus · the `TFT_eSPI` library and its `User_Setup.h` file · touch calibration (`calData`) · drawing shapes and text · a 3×3 grid in a two-dimensional array · checking rows, columns and diagonals · a web server with several addresses and JSON answers · a single function that decides every move (`makeMove`) · the `Canvas` component and polling with a `Clock` |
| **At the end you can** | draw an interface on a touch display, write the rules of a game, and keep two devices in sync through a single "referee" |

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketch and app, and change them. Open the hints only if you get stuck.

### 1. New game from the phone

**Goal**: at the end of a game, only a touch on the display starts a new one. Add a **New game** button to the app that does the same thing.

**It works if**: after a win or a draw, pressing New game in the app clears the grid on both screens.

<details>
<summary>Hint</summary>

The sketch already has the `/reset` address: you only need to change the app. The button calls `Web1.Get` on `http://` + IP + `/reset`. Remember that `GotText` receives all the answers: check the `url` to handle this one too.
</details>

### 2. The score

**Goal**: the ESP32 counts the wins of X, the wins of O and the draws. The score appears on the display and in the app.

**It works if**: after a few games, the display and the app show the same three numbers.

<details>
<summary>Hint</summary>

Add three counters to the sketch and increase the right one where the result of the game is decided. Add them to the JSON built by `buildStateJson()`, for example `"xWins":2`. In the app, the `/state` answer is already decoded: read the new keys and show them in a label.
</details>

### 3. Play against the ESP32 *(challenge)*

**Goal**: in the local version, make the ESP32 play O by itself: after each move of X, it chooses a cell and plays.

**It works if**: you can play a whole game alone against the display, and the ESP32 never plays in an occupied cell.

<details>
<summary>Hint</summary>

Start simple: choose a random free cell. Then make it smarter, in this order: if O can win with one move, play there; otherwise, if X is about to win, block it; otherwise take the center, then a corner. To test "if I play here, do I win?", put the symbol in the cell, call `checkWinner()`, then empty the cell again.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| The sketch does not compile, or the display stays white | `User_Setup.h` of `TFT_eSPI` has not been configured | Enable `ILI9341_DRIVER`, comment out the ESP8266 pins and set the ESP32 pins as shown at the start of the chapter |
| The display stays white even after the configuration | A control wire is wrong | CS to GPIO 5, RESET to GPIO 4, DC to GPIO 2, SDI to GPIO 23, SCK to GPIO 18, SDO to GPIO 19 |
| The touch puts the symbol in the wrong cell, or mirrored | The calibration values are not the ones of your display | Run the `Touch_calibrate` example of `TFT_eSPI` once and copy its five numbers into `calData` |
| The touch does not respond at all | T_CS is not on GPIO 21, or `TOUCH_CS` is not set in `User_Setup.h` | T_CS to GPIO 21 and `#define TOUCH_CS 21` in `User_Setup.h` |
| In Part 2 the display stays dark | The backlight is still on 3.3V instead of GPIO 15 | In Part 2 connect the LED pin of the display to GPIO 15 |
| The app shows *"Invalid Ip Address!"* | The IP address box is empty | Write `192.168.4.1` and press Start |
| The app shows an error at every request | The phone is not on the ESP32 network | Connect to `TicTacToe_ESP32` (password `tictactoe123`) and confirm "stay connected" when Android warns you |
| The app refuses your move | **This is how the game works**: X always starts and plays on the display, O plays in the app, and occupied cells cannot be used | Wait for your turn and choose a free cell |
| The moves of the display appear in the app with a short delay | **This is how the app works**: it asks for the state every half second | No action needed |
