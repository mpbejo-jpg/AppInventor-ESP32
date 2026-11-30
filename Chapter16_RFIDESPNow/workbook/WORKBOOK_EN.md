# Chapter 16 – Workbook

Extra material for Chapter 16 of *App Inventor & ESP32* (**Home Automation: RFID, MQTT and Firebase Realtime Database**): a quick overview of the chapter, some exercises to try on your own, and a table to solve the most common problems.

---

## Chapter at a glance

| | |
|---|---|
| **Level** | Advanced |
| **Estimated time** | **The chapter**: about 6–8 hours, better split over several sessions (Firebase project 30 min, wiring of the three nodes 1 hour, three sketches 3 hours, app 2 hours, pairing and tests 1 hour)<br>**The exercises below**: about 45–120 minutes each |
| **Do first** | Chapters 14 and 15 |
| **What you need** | Three ESP32 boards, the material of Chapter 14 (thermostat and window sensor) and of Chapter 15 (RFID node), an Android phone with NFC, a free Firebase account and the CloudAMQP instance of Chapter 15 |
| **New concepts** | A system of three nodes with one central node · one ESP-NOW message format for all the nodes, with a message type · a single pairing window for several nodes, and a long press to erase them · forwarding commands from MQTT to ESP-NOW · Firebase Realtime Database: a JSON tree, rules based on `$uid`, Email/password authentication · the `FirebaseManager` extension · one Screen with many arrangements and a `Position` variable |
| **At the end you can** | design a small home automation system where each node has its own task, and keep the shared data in a cloud database protected by a login |

> ⚠️ **Safety**: as in Chapters 14 and 15, in the exercises the relays drive only low-voltage loads.

---

## Try it yourself

Three variations on the chapter project, from easiest to hardest. There are no step-by-step instructions: start from the chapter sketches and app, and change them. Open the hints only if you get stuck.

### 1. Search a badge

**Goal**: with many badges, the list becomes long. Add a `TextBox` above the list: while you type, the list shows only the badges whose name contains the typed text.

**It works if**: typing a few letters of a name, only the matching badges remain; clearing the box, they all come back.

<details>
<summary>Hint</summary>

You only need to change the app. Keep the full list downloaded from Firebase in a global variable, and build a second list with only the items whose name `contains` the text (convert both to lower case with `downcase`). Show the second list in the `ListView`, and use the `TextChanged` event of the `TextBox`. When you touch an item, remember that its position refers to the filtered list.
</details>

### 2. Badges with an expiry date

**Goal**: when adding a badge, you can also give it an expiry date (for example for a guest). In the list, expired badges appear in red, and the app offers to delete them.

**It works if**: adding a badge with yesterday's date, it appears in red in the list, and confirming the deletion it disappears from Firebase and from the RFID node.

<details>
<summary>Hint</summary>

Firebase has no fixed schema: next to the name of the badge you can save a new field, for example `expires`, as text `yyyy/MM/dd`. In the app use a `DatePicker` to choose it, and compare it with today's date with the `Clock` component. To delete, reuse the procedure of the **Delete** button, which removes the badge from Firebase and sends the command over MQTT.
</details>

### 3. Who came in? *(challenge)*

**Goal**: every time a badge is held to the reader, the app shows who it was (the name saved in Firebase) and whether access was granted, even when you are away from home.

**It works if**: holding a badge to the reader, within a few seconds the app shows the name of the badge and the result.

<details>
<summary>Hint</summary>

The RFID node does not talk to MQTT: it talks only to the thermostat. Add a new message type (for example `MSG_BADGE_ACCESS = 6`) that the RFID node sends to the thermostat after each reading, with the UID and the result. The thermostat publishes it on a new topic, for example `home/badge/access`. In the app, look up the UID in the list downloaded from Firebase to find the name. Remember to update the message format in **all three** sketches.
</details>

---

## Common problems

For problems with uploading the sketch or with the Serial Monitor, see also the Chapter 1 workbook. For the window sensor and the thermostat, see also the Chapter 14 workbook.

| Symptom | Likely cause | What to do |
|---|---|---|
| Sign In fails even with the right password | The email address has not been confirmed, or Email/password is not enabled | Open the link received by email; in Firebase, **Authentication → Login method**, enable Email/password |
| The app cannot read or write the badges | The rule based on `$uid` has not been published, or `databaseURL` and `apiKey` are wrong | Publish the rule in the **Rules** tab, and copy the two values again from the web app settings |
| The RFID node does not pair: its blue LED does not blink 4 times | The pairing window of the thermostat is closed | Press the thermostat's pairing button (*PAIRING MODE ACTIVE*), then briefly press the RFID node's button |
| A badge is added in the app but the RFID node still denies it | The RFID node is not paired, or the thermostat is not connected to the broker | Check the pairing; check on the thermostat's Serial Monitor that MQTT is connected and that the command arrives |
| The thermostat state does not appear in the app | The MQTT data has not been sent to the thermostat, or the app is not connected to the broker | Repeat the setup from the `Thermostat_Setup` network with broker, port 8883, user and password |
| After a long press on the pairing button, the window sensor and the RFID node no longer work | **This is how the thermostat works**: 5 seconds on the pairing button erase all the paired nodes | Pair the two nodes again, as in the first setup |
| The app does not read the UID with NFC | The extension does not work in the Companion, or NFC is off | Build the APK and install it, and turn on NFC |
| The RFID node lost its pairing but you do not want to lose the badges | — | Hold the RFID node's button for 5 seconds: it erases only the pairing, not the badge list |
