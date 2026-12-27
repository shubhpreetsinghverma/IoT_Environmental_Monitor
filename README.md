# IoT Environmental Monitor

An ESP32 that watches soil, water, rain, temperature and humidity, warns you with lights and a buzzer, and lets you switch an irrigation pump on from your phone.

## How it works

Every two seconds it reads the sensors, sends the values to the Blynk app and sets a warning level. The worst reading decides the light.

| Reading | Yellow: warning | Red: danger, with a beep |
|---|---|---|
| Temperature | 30 °C or more | 35 °C or more |
| Water level (raw) | above 700 | above 1500 |
| Soil dryness (raw) | 2000 or more | above 3500 |
| Rain | detected | never |

Green means everything is normal. The raw limits suit our own sensors, so check yours first.

If Wi-Fi drops, the sensors and lights keep working while it reconnects. The pump then returns to the last setting chosen in the app.

## Wiring

| Part | ESP32 pin |
|---|---|
| DHT22 | 15 |
| Water level sensor | 34 |
| Soil moisture sensor (FC-28) | 35 |
| Rain sensor (digital) | 27 |
| Red, yellow, green LEDs | 25, 26, 33 |
| Buzzer | 32 |
| Pump relay (active low) | 13 |

## Blynk setup

| Virtual pin | Value |
|---|---|
| V0, V1 | Temperature, humidity |
| V2, V3, V4 | Water, soil, rain |
| V5 | Pump switch |

## Build it

1. Copy `include/secrets.example.h` to `include/secrets.h`.
2. Add your Blynk token and Wi-Fi details. Git ignores this file.
3. Build and upload with PlatformIO.

The full report and slides are in [`docs/`](docs).

Built by Shubhpreet Singh Verma, Anvi Jain and Eshita Agicha for the IoT and Applications course at NMIMS.
