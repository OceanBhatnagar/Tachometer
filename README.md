<div align="center">

# ESP32 IR Motor Wheel Tachometer

**Non-contact optical RPM counter using an ESP32, IR reflective sensor, and 16×2 I2C LCD**

[![Platform](https://img.shields.io/badge/Platform-ESP32-00979D?style=for-the-badge&logo=espressif&logoColor=white)](#hardware--pinout)
[![Framework](https://img.shields.io/badge/Firmware-Arduino%20C%2B%2B-00979D?style=for-the-badge&logo=arduino&logoColor=white)](#build--flash)
[![Display](https://img.shields.io/badge/Display-16x2%20I2C%20LCD%20(0x27)-2E8B57?style=for-the-badge)](#hardware--pinout)
[![Sensor](https://img.shields.io/badge/Sensor-IR%20Optical%20(GPIO%2013)-D9534F?style=for-the-badge)](#hardware--pinout)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[Overview](#overview) • [Hardware & Pinout](#hardware--pinout) • [Architecture & Firmware](#architecture--firmware) • [Build & Flash](#build--flash) • [Repository Structure](#repository-structure) • [Roadmap](#roadmap)

</div>

---

## Overview

This repository contains an **ESP32-based digital tachometer** designed to measure the rotational speed (**RPM**) of a motor wheel without physical contact. An infrared (IR) reflective sensor detects a high-contrast white strip attached to the wheel rim on every revolution. The ESP32 counts incoming active-`LOW` pulses over a 1-second (`1000 ms`) timing window, computes RPM, and reports the reading simultaneously on a **16×2 I2C LCD** (`0x27`) and the **USB Serial Monitor** (`9600` baud).

Developed as part of **Team i5 – IoT and Embedded Systems** under the **Intel OneAPI Student Club at USAR, GGSIPU**.

<div align="center">

| Benchtop Prototype Setup | 16×2 I2C LCD Readout |
| :---: | :---: |
| ![ESP32 IR Tachometer Breadboard Setup](PROJECT%20PHOTOGRAPH/TACHOMETER.jpg) | ![16x2 I2C LCD displaying RPM Counter](PROJECT%20PHOTOGRAPH/TACHOMETER%20DISPLAY.jpg) |

</div>

### At-a-Glance Specifications

| Parameter | Value / Configuration | Source in Firmware |
| :--- | :--- | :--- |
| **Microcontroller** | ESP32 Development Board | [TACHOMETER_FINAL.ino](FIRMWARE%20CODE/TACHOMETER_FINAL.ino) |
| **IR Sensor Input** | `GPIO 13` (`INPUT_PULLUP`, active-`LOW`) | `int irSensor = 13;` |
| **Display Interface** | 16×2 Character LCD via I2C (`Wire.h`) | `LiquidCrystal_I2C lcd(0x27, 16, 2);` |
| **I2C Address** | `0x27` | `LiquidCrystal_I2C` constructor |
| **Sampling Window** | `1000 ms` (`1 s`) via `millis()` | `currentMillis - lastMillis >= 1000` |
| **Debounce Delay** | `10 ms` blocking delay per detected `LOW` state | `delay(10);` |
| **RPM Formula** | `rpm = (pulseCount * 60);` (1 pulse/rev) | [TACHOMETER_FINAL.ino](FIRMWARE%20CODE/TACHOMETER_FINAL.ino#L29) |
| **Serial Telemetry** | `9600` baud (`RPM: <value>`) | `Serial.begin(9600);` |

---

## Hardware & Pinout

### Bill of Materials

- **ESP32 Development Board** (USB-powered)
- **IR Reflective Sensor Module** (digital output pulled `LOW` when the white strip reflects IR light)
- **16×2 Character LCD with I2C Backpack** (configured at address `0x27`)
- **DC Gear Motor with Wheel** (fitted with a white reflective strip on the tire/rim)
- **Solderless Breadboard & Jumper Wires**

### Firmware Pin & Interface Mapping

| Peripheral | Signal / Role | ESP32 Interface | Notes |
| :--- | :--- | :--- | :--- |
| **IR Sensor Module** | `OUT` (Pulse Signal) | `GPIO 13` | Configured as `INPUT_PULLUP`; triggered on `LOW` |
| **16×2 I2C LCD (`0x27`)** | `SDA` / `SCL` | Default `Wire` I2C Bus | Uses standard Arduino-ESP32 `Wire` pins (`lcd.init()`) |
| **USB Serial Monitor** | UART TX / RX | `Serial` (`9600` baud) | Prints `RPM: <value>` every `1000 ms` |
| **Power Rails** | `VCC` / `GND` | Breadboard Power Bus | Shared common ground between ESP32, IR sensor, and LCD |

> [!NOTE]
> The firmware uses `Wire.h` via `lcd.init()` with default board I2C pins rather than passing custom `Wire.begin(sda, scl)` arguments. Verify your ESP32 board variant's default `SDA`/`SCL` pins (commonly `GPIO 21` and `GPIO 22` on standard ESP32 DevKit boards) when wiring the LCD backpack.

---

## Architecture & Firmware

### System Data Flow

```mermaid
flowchart LR
    Wheel["Motor Wheel (White Strip)"] -->|"IR Reflection"| IRSensor["IR Sensor Module"]
    IRSensor -->|"Active-LOW Pulse on GPIO 13"| ESP32["ESP32 MCU (INPUT_PULLUP)"]
    ESP32 -->|"Count Pulses over 1000 ms Window"| Calc["RPM = pulseCount * 60"]
    Calc -->|"I2C Address 0x27 (Wire.h)"| LCD["16x2 I2C LCD (RPM Counter)"]
    Calc -->|"UART 9600 Baud"| SerialMon["USB Serial Monitor"]
```

### Firmware Execution Loop

```mermaid
flowchart TD
    Start(["setup()"]) --> Init["Serial 9600, GPIO 13 INPUT_PULLUP, lcd.init() & backlight"]
    Init --> ReadTime["Read currentMillis = millis()"]
    ReadTime --> CheckIR{"digitalRead(13) == LOW?"}
    CheckIR -->|"Yes"| Count["pulseCount++ and delay(10)"]
    CheckIR -->|"No"| CheckWindow
    Count --> CheckWindow{"currentMillis - lastMillis >= 1000?"}
    CheckWindow -->|"No"| ReadTime
    CheckWindow -->|"Yes"| Compute["rpm = pulseCount * 60; reset pulseCount = 0"]
    Compute --> Output["Print to Serial and update LCD rows 0 & 1"]
    Output --> ReadTime
```

### Measurement & Calibration Details

1. **Pulse Detection:** `irSensor` (`GPIO 13`) is initialized with `INPUT_PULLUP`. When the white strip passes in front of the IR emitter/receiver pair, the module pulls the output `LOW`, incrementing `pulseCount` and waiting `10 ms` (`delay(10)`) to avoid multiple counts on a single edge bounce.
2. **1-Second Gating Window:** Every `1000 ms`, `rpm` is computed as `pulseCount * 60`, assuming **1 reflective strip per revolution** (`1 pulse = 1 revolution`).
3. **Display Formatting:** The LCD clears and prints `"RPM Counter"` on line 0 and `"RPM: <rpm>"` on line 1, matching the output visible in [TACHOMETER DISPLAY.jpg](PROJECT%20PHOTOGRAPH/TACHOMETER%20DISPLAY.jpg).

---

## Build & Flash

### Prerequisites

- **Arduino IDE** (1.8.x or 2.x)
- **ESP32 Board Package** installed via Arduino Boards Manager (*esp32 by Espressif Systems*)
- **Libraries:**
  - `Wire` (bundled with Arduino-ESP32 core)
  - `LiquidCrystal_I2C` (install via Arduino Library Manager)

### Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/OceanBhatnagar/Tachometer.git
   ```
2. **Open the sketch:**
   Open [FIRMWARE CODE/TACHOMETER_FINAL.ino](FIRMWARE%20CODE/TACHOMETER_FINAL.ino) in Arduino IDE.
3. **Configure target board & port:**
   - Select your ESP32 board under **Tools → Board** (e.g., *ESP32 Dev Module*).
   - Select the connected COM/USB serial port under **Tools → Port**.
4. **Verify I2C LCD address (if needed):**
   The sketch targets `0x27` (`LiquidCrystal_I2C lcd(0x27, 16, 2);`). If your I2C backpack uses `0x3F`, update that address before uploading.
5. **Compile & Upload:**
   Click **Upload** in Arduino IDE.
6. **Test & Monitor:**
   - Open **Tools → Serial Monitor** at **`9600` baud**.
   - Position the IR sensor facing the motor wheel's white strip at a short sensing distance and adjust the sensor module's onboard potentiometer until the indicator LED triggers cleanly only over the white strip.

---

## Repository Structure

```text
Tachometer/
├── FIRMWARE CODE/
│   └── TACHOMETER_FINAL.ino       # ESP32 Arduino sketch (IR pulse counter, LCD & Serial output)
├── PROJECT PHOTOGRAPH/
│   ├── TACHOMETER.jpg             # Breadboard, ESP32, IR sensor, and motor wheel setup
│   └── TACHOMETER DISPLAY.jpg     # Close-up of 16x2 I2C LCD showing "RPM Counter / RPM: 0"
├── .gitignore                     # Build artifact, IDE, and OS file exclusions
├── LICENSE                        # MIT License
└── README.md                      # Project documentation
```

---

## Engineering Highlights & Roadmap

### Highlights
- **Zero-Contact Optical Sensing:** Eliminates mechanical drag on small DC gear motors by sensing a single high-contrast reflective marker.
- **Dual Telemetry Output:** Simultaneous local readout on a 16×2 I2C LCD and live host logging over UART (`9600` baud).
- **Minimal Wiring Footprint:** Uses internal pull-up (`INPUT_PULLUP`) on `GPIO 13` and two-wire I2C communication for the LCD.

### Planned Enhancements
- [ ] Replace polling + `delay(10)` with a hardware **GPIO interrupt** (`attachInterrupt`) and `micros()` period measurement for higher-RPM precision and non-blocking debouncing.
- [ ] Add a configurable **pulses-per-revolution (PPR)** constant so multi-strip wheels or slotted encoder discs can be calibrated without rewriting the RPM formula.
- [ ] Avoid full `lcd.clear()` flicker by overwriting padded fields in place on row 1.
- [ ] Expose live RPM telemetry over ESP32 **Wi-Fi / BLE** for wireless dashboard plotting.

---

<div align="center">

Built by **Ocean Bhatnagar** • **Team i5 – IoT and Embedded Systems** (Intel OneAPI Student Club, USAR, GGSIPU)

Released under the [MIT License](LICENSE)

</div>
