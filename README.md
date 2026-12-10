# Smart Irrigation System

An **Arduino-Based Smart Irrigation System** designed and simulated in **Tinkercad Circuits**. The system reads soil moisture levels and automatically switches a water pump on or off via a relay module to conserve water while keeping soil hydration consistent.

## Overview

Traditional manual watering can waste water or leave crops under-watered. This project automates irrigation using:
- Continuous **soil moisture sensing**
- Threshold-based decision logic on an **Arduino Uno**
- **Relay-controlled pump switching** (plus optional status LEDs, a buzzer, or an LCD display)

## Components Used

- **Microcontroller:** Arduino Uno R3
- **Sensor:** Soil Moisture Sensor (analog output)
- **Actuator / Switching:** 5V Relay Module + DC Water Pump (or indicator LED/motor in Tinkercad)
- **Power & Wiring:** Breadboard, jumper wires, external power supply for the pump/load
- **Optional Peripherals:** 16x2 LCD (I2C or parallel), status LEDs (dry/wet), buzzer

## Circuit & Tinkercad Simulation

1. Connect the **Soil Moisture Sensor** `VCC` to `5V`, `GND` to `GND`, and `A0` (analog out) to Arduino pin `A0`.
2. Connect the **Relay Module** `VCC` to `5V`, `GND` to `GND`, and `IN` to Arduino digital pin `7` (adjust to match your sketch).
3. Wire the pump/load through the relay's `COM` and `NO` (Normally Open) terminals, keeping high-current or external pump power isolated appropriately.
4. Open the circuit in **Tinkercad Circuits**, start the simulation, and adjust the soil moisture probe slider to observe pump activation and serial output.

## How It Works

1. The Arduino reads the analog moisture value from pin `A0` at a set interval.
2. If the reading indicates **dry soil** (below/above your calibrated threshold, depending on sensor orientation), the Arduino energizes the relay to turn the pump **ON**.
3. Once moisture reaches the target level, the Arduino switches the relay **OFF**.
4. Sensor readings and pump states can be monitored in the **Serial Monitor**.

## Getting Started

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/purnesh027/Smart-Irrigation-System.git](https://github.com/purnesh027/Smart-Irrigation-System.git)
