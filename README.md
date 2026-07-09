# Smart Vehicle-to-Vehicle Accident Prevention & Safety Alert System

A real-time V2V safety alert system built on ESP32, GPS, and MPU6050 — detects vehicle tilt/crash events and instantly communicates distance-based collision warnings to nearby vehicles via ESP-NOW, with a live web dashboard.

## Motivation

On 26 July 2025, a truck lost control on the Mumbai–Pune Expressway, causing a 25-vehicle pile-up — one fatality, multiple injuries. The main cause: no early warning reached the vehicles behind. This project is a direct response to that failure mode — instant vehicle-to-vehicle alerts so drivers can react before a chain-collision happens.

## Problem Statement

- Increasing road accidents due to poor distance awareness
- Lack of real-time communication between nearby vehicles
- Need for a low-cost, fast alert system to prevent collisions

## Objective

- Detect vehicle distance & speed
- Send instant alerts to nearby vehicles
- Provide early warning to avoid accidents

## System Components

| Component | Role |
|---|---|
| ESP32 | Controller + WiFi/Bluetooth |
| GPS NEO 6M | Real-time location & distance tracking |
| MPU6050 | Tilt and crash detection |
| Buzzer / LED | Alert notification |

## Architecture

The system runs two circuits communicating over ESP-NOW:

- **Transmitter circuit**: ESP32 + MPU6050 (crash/tilt detection) + GPS NEO 6M — detects an event, reads GPS lat/lon, and sends the packet via ESP-NOW
- **Receiver circuit**: ESP32 + GPS NEO 6M + Buzzer + Red LED — receives the ESP-NOW packet, triggers LED + buzzer alert, calculates distance via the Haversine formula, and updates a live web dashboard

### Combined Process Flow

1. System initialization
2. **TX**: read sensors & GPS → detect crash/tilt event → read GPS lat/lon → send via ESP-NOW → loop (continuous monitoring)
3. **RX**: receive ESP-NOW packet → trigger LED + buzzer (or no alert) → read receiver GPS → calculate distance (Haversine) → update web dashboard

## Alert States

3-state system reflected on both the physical LED/buzzer and the web dashboard:

| State | Indicator |
|---|---|
| Normal | Green — no alert |
| Tilt | Yellow — warning |
| Crash | Red — critical alert |

## Web Dashboard

The receiver hosts a live dashboard (`192.168.4.1`) showing:
- Current status (Normal / Tilt / Crash)
- Live distance between vehicles (Haversine-calculated, in meters)
- Transmitter GPS coordinates
- Receiver GPS coordinates

Runs over ESP-NOW + local web server (Channel 1).

## Features

- Real-time safety alerts
- Long-range wireless communication
- Low power consumption
- Modular & scalable design

## Results

- Successful vehicle-to-vehicle alerts demonstrated
- Distance-based warnings validated
- Fast response system confirmed in testing

## Applications

- Smart vehicles
- Emergency vehicle alerts
- Fleet management
- Intelligent traffic systems

## Tech Stack

- **Hardware**: ESP32, GPS NEO 6M, MPU6050, Buzzer, LED
- **Communication**: ESP-NOW protocol
- **Distance calculation**: Haversine formula
- **Interface**: Local web dashboard

## Repository Structure
```
smart-v2v-safety-alert-system/
├── transmitter/
│   └── (TX firmware — to be added)
├── receiver/
│   └── (RX firmware — to be added)
├── docs/
│   └── (circuit diagrams, presentation)
└── README.md
```

## Status

Fully functional prototype — successfully demonstrated distance-based collision warnings with fast response time.

## Author

**Kavya Sikri**
[LinkedIn](https://www.linkedin.com/in/kavya-sikri) | [GitHub](https://github.com/KVSIKRI)
