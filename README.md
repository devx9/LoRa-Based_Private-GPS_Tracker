# LoRa-Based Private GPS Tracker

A subscription-free GPS tracker that works **without a SIM card or mobile data**. A battery-friendly **sender unit** reads its location from a GPS module and transmits it every 3 seconds over **LoRa** radio. A **receiver unit** picks up the packets and hosts a **live map dashboard** on your own WiFi network, so you can follow one or more trackers in any browser.

> **Note:** This repository is a project showcase (documentation, photos and videos). The source code is kept in a private repository and is available on request.

---

## Demo

See the [`media/`](media/) folder for photos, screenshots and videos of the working system.

<!-- After adding your files, uncomment and fix the names:
![Sender unit](media/photos/01_sender_unit.jpg)
![Receiver unit](media/photos/02_receiver_unit.jpg)
![Live map dashboard](media/photos/04_dashboard_map.png)
-->

---

## Features

- **No SIM, no monthly fee:** long-range LoRa link between the sender and the receiver
- **GPS tracking:** latitude, longitude, speed and satellite count, with NMEA checksum validation
- **Live web dashboard:** map built with Leaflet.js and OpenStreetMap, hosted on the receiver
- **Multi-device support:** each sender has its own ID, and the receiver tracks up to 10 devices
- **Online / offline status:** a device is marked offline after 15 seconds without a packet, with its last-seen time shown
- **JSON endpoint** (`/data`) with the latest data of every device
- **Smart WiFi provisioning:** SoftAP setup page that lists nearby networks, with optional SmartConfig
- **Saved credentials (NVS):** the receiver reconnects automatically on later boots, with a safe reset after repeated failed boots
- **Over-the-air (OTA) firmware updates** over HTTPS
- **Network time sync (NTP)** for last-seen timestamps
- **Status LED:** blinking = setup mode, solid = connected, off = not connected
- **Hand-soldered on dotted PCB**

---

## System architecture

```mermaid
flowchart LR
    GPS["GPS module<br/>NEO-6M"] -->|UART| S["Sender<br/>ESP32"]
    S -->|UART| L1["LoRa module<br/>EBYTE E32"]
    L1 -. "LoRa radio<br/>every 3 s" .-> L2["LoRa module<br/>EBYTE E32"]
    L2 -->|UART| R["Receiver<br/>ESP32-S3"]
    R -->|WiFi| D["Browser dashboard<br/>Leaflet + OpenStreetMap"]
```

### How it works

1. The **sender** reads NMEA sentences from the GPS module, checks the checksum and extracts position, speed and satellites.
2. Every 3 seconds it sends one text packet through the LoRa module. If there is no GPS fix yet, it still sends an "alive" packet so the receiver knows the device is on.
3. The **receiver** parses each packet, stores the latest data per device ID and marks devices online or offline.
4. The receiver serves the dashboard page and a `/data` JSON endpoint. The page refreshes the markers on the map automatically.

### Packet format

```
<ID>,<latitude>,<longitude>,<speed_kmh>,<satellites>,<fix>
```

`fix` is `1` when the GPS has a valid position and `0` otherwise.

---

## Hardware

| Unit | Part | Role |
|---|---|---|
| Sender | ESP32 (WROOM-32) | Controller |
| Sender | NEO-6M GPS module | Position, speed, satellites |
| Sender | EBYTE E32-900T30D | LoRa transmitter (UART) |
| Receiver | ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM) | Controller, WiFi, web server |
| Receiver | EBYTE E32-900T30D | LoRa receiver (UART) |

### Wiring: sender unit

| Module pin | ESP32 pin |
|---|---|
| GPS TX | GPIO 16 |
| GPS VCC / GND | 3.3 V / GND |
| E32 TX | GPIO 4 |
| E32 RX | GPIO 5 |
| E32 AUX | GPIO 18 |
| E32 M0, M1 | GND |
| E32 VCC / GND | 3.3 V / GND |

### Wiring: receiver unit

| Module pin | ESP32-S3 pin |
|---|---|
| E32 TX | GPIO 4 |
| E32 RX | GPIO 5 |
| E32 AUX | GPIO 6 |
| E32 M0, M1 | GND |
| E32 VCC / GND | 3.3 V / GND |
| Status LED | GPIO 41 |

---

## Tech stack

ESP-IDF · Embedded C · UART · LoRa (EBYTE E32, 865–868 MHz) · NMEA parsing · ESP HTTP server · Leaflet.js · OpenStreetMap · SoftAP / SmartConfig · NVS · HTTPS OTA · SNTP

---

## Source code

The source code is private. For a code walkthrough or access, contact: **devpatel.dnb@gmail.com**

## Author

**Dev Patel** · ECE student, embedded systems and IoT · [LinkedIn](https://www.linkedin.com/in/devpatel-embedded/) · [GitHub](https://github.com/devx9)
