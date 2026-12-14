# ESP32 MQTT | IoT Project

An embedded systems project demonstrating sensor telemetry using Wi-Fi and MQTT.

## Overview

An ESP32 reads a potentiometer and publishes measurements to an MQTT broker. Subscribers such as Node-RED can process and visualize the readings.

## Technology stack

| Component | Role |
| --- | --- |
| ESP32 | Embedded controller |
| Potentiometer | Analog input |
| WiFi.h | Network connectivity |
| PubSubClient | MQTT client |
| HiveMQ | MQTT broker |
| Node-RED | Data processing and visualization |

## Architecture

```mermaid
flowchart LR
    P[Potentiometer] --> E[ESP32]
    E -->|MQTT publish| B[HiveMQ]
    B -->|MQTT subscribe| N[Node-RED]
```

## Project structure

The firmware is located in the `projeto-iot-esp32-mqtt/` directory.

## Getting started

Open the firmware in an ESP32-compatible Arduino development environment, install the required libraries and review the pin definitions and MQTT configuration before running the project.

## Security notes

Do not commit Wi-Fi passwords or broker credentials. Public MQTT brokers are intended for non-sensitive demonstration data. Use unique topic names to avoid collisions.

## Author

[Arthur Miguel Schlichting](https://github.com/arthurSchgg)
