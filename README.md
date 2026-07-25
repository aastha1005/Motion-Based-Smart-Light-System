# Motion-Based Smart Light System

An embedded systems project that uses a **PIR (Passive Infrared) motion sensor** interfaced with a microcontroller to automatically trigger an LED and buzzer alert, with real-time status displayed on a 16x2 LCD. Built to demonstrate core Electronics & Communication concepts: sensor interfacing, digital I/O control, and embedded C programming — the fundamentals behind smart home automation and IoT-based security systems.

## Why this project (EC relevance)

This project isn't a software wrapper — it's a hands-on embedded hardware build covering:

- **Sensor Interfacing** – Reading digital output from a PIR motion sensor (analog-world signal → digital logic).
- **Microcontroller Programming (Embedded C/C++)** – Written and flashed using the Arduino IDE, following standard `setup()`/`loop()` embedded firmware structure.
- **Digital I/O & Actuator Control** – Driving an LED and buzzer via `digitalWrite()` based on real-time sensor state.
- **Display Interfacing** – Communicating with a 16x2 LCD using the `LiquidCrystal` library over parallel GPIO pins.
- **Real-Time Systems Thinking** – Polling-based sensing loop with debounce delay (`delay(500)`), a foundational concept in embedded real-time design.

## System Overview

| Component        | Function                                      |
|-------------------|------------------------------------------------|
| PIR Sensor (Pin 12) | Detects human/object motion via infrared signature |
| LED (Pin 3)       | Visual indicator — turns ON when motion is detected |
| Buzzer (Pin 4)    | Audible alert — activates on motion detection |
| 16x2 LCD          | Displays live status: "Motion Detected" / "No Motion" |
| Microcontroller   | Arduino (or compatible board) — runs the control logic |

## How It Works

1. On boot, the LCD displays `System Ready` for 2 seconds, then clears.
2. The PIR sensor continuously monitors the surrounding area for infrared motion signatures.
3. If motion is detected (`pirPin == HIGH`):
   - LED turns ON
   - Buzzer activates
   - LCD updates to show `Motion Detected`
4. If no motion is detected:
   - LED and buzzer turn OFF
   - LCD updates to show `No Motion`
5. The loop repeats with a 500ms polling interval.

## Hardware Used

- Arduino Uno (or compatible microcontroller board)
- PIR Motion Sensor (HC-SR501 or similar)
- 16x2 LCD Display
- LED
- Buzzer
- Jumper wires, breadboard

## Repository Contents

- `copy_of_iot_project1.ino` — Embedded firmware (Arduino sketch) controlling the sensor, LED, buzzer, and LCD.
- `Motion Based Smart Light System.pdf` — Project report/documentation covering circuit design, working principle, and results.

## Potential Extensions

- Replace fixed LED with PWM-based dimmable smart lighting
- Add a relay module to control an actual AC light fixture
- Integrate an RTC module for time-based automation (e.g., disable during daylight hours)
- Add Wi-Fi (ESP8266/ESP32) for remote monitoring/IoT dashboard integration
- Log motion events with timestamps to an SD card or cloud service

## Skills Demonstrated

`Embedded C` · `Microcontroller Programming` · `Sensor Interfacing` · `Circuit Design` · `Digital Electronics` · `Arduino` · `Real-Time Systems` · `IoT Fundamentals`

---
*This project reflects practical, hardware-first application of Electronics & Communication Engineering concepts — sensor-to-actuator signal chains, embedded firmware logic, and real-time hardware control.*
