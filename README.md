# Embedded-Systems-Bluetooth-Project

## NavalStrike

**Real Time Bluetooth Battleship - M5Stack vs Flutter**

## Project Summary

NavalStrike is a two player Battleship game played over Bluetooth Low Energy between an M5Stack Core2 device and a Flutter Android app.

Players secretly place their fleets, connect wirelessly, and take turns firing at each other's hidden ships in real time. The game features a proximity triggered fan that physically reacts to near misses and a cloud leaderboard that saves every match result to Google Cloud Firestore.

## How It Works

* **Ship Placement:** Both players deploy 3 destroyers (2 cells each) on a 6×6 grid before connecting. The M5 player uses the built in A, B, and C buttons. The Flutter player taps the touchscreen.

* **Connecting:** Once the M5 finishes placement, it starts broadcasting a BLE signal. Flutter scans, finds it, and connects. The M5 always goes first.

* **Battle:** Players alternate turns firing at each other's grid. Every shot is serialized as a JSON packet and sent over BLE. Hits, misses, and sunk ships update instantly on both screens.

* **Fan Feedback:** When Flutter fires and misses near an M5 ship, a DC motor fan physically spins as a proximity hint. The closer the miss, the longer it runs.

* **Game Over:** The first player to sink all 6 enemy ship cells wins. The result is posted to Google Cloud and a quote is returned based on how close the battle was. Scores persist across rounds on both devices.

## BLE Protocol

Two BLE characteristics handle all communication between devices:

* **`MOVE_CHAR`** - Carries shot coordinates such as `{"r": row, "c": col}`, game over signals, and proximity hints.
* **`STATE_CHAR`** - Broadcasts the game phase, whose turn it is, and ship counts after every event.

## Features

* Real time bidirectional BLE communication
* Interactive ship placement on both devices
* Hit/miss detection with visual feedback on both screens
* Proximity triggered fan feedback (N20 DC Motor, Port B)
* Persistent round scoreboard - `YOU | ENEMY`
* Google Cloud Firestore match history with post game quotes
* Game over screen with winner, score, and match summary

## Tools & Tech

* **M5Stack Core2** - Arduino / PlatformIO / NimBLE-Arduino
* **Flutter Android** - Dart / `flutter_blue_plus` / `provider`
* **Google Cloud** - Cloud Run + Firestore
* **Fan Unit** - M5 Fan Unit, N20 DC Motor on Port B (GPIO 26)

## Team

* Arturo G. Valle
* James Furdui

