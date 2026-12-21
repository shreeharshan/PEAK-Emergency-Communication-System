# PEAK — Portable Emergency Access Kit

**PEAK** is a cellular-independent emergency communication system designed for remote and high-altitude regions where conventional cellular networks are unavailable or unreliable.

It combines a **Kotlin/Jetpack Compose Android application**, **BLE GATT (NimBLE)** communication with an **ESP32-WROOM-32** portable node, **AES-128-CBC** packet security, a **FastAPI/WebSocket** monitoring dashboard, and a proposed **multi-hop LoRa (E22-900M30S) + Artix-7 FPGA** packet-prioritization architecture.

---

## System Status (Implemented vs. Proposed)

| Module | Status | Details |
| :--- | :--- | :--- |
| **Android App** | Implemented & Tested | Kotlin, Jetpack Compose, SOS alerts, custom messaging, GNSS coordinates, JSON packet creation |
| **BLE Link** | Implemented & Tested | Two-way BLE GATT between Android (Client) and ESP32-WROOM-32 (Server / NimBLE) |
| **Packet Security** | Implemented & Tested | AES-128-CBC encryption/decryption with PKCS#7 padding and unique per-message IVs |
| **Backend & Dashboard** | Implemented & Tested | FastAPI/WebSocket live multi-user map and Haversine direct-distance calculation |
| **LoRa Transmitter** | Hardware Prototype | ESP32-WROOM-32 interfaced with LoRa transceiver over SPI (schematic & prototype built) |
| **Multi-Hop LoRa Relay** | Proposed Architecture | Portable Node → Intermediate Relay Node → FPGA Relay Node → Base Station (E22-900M30S) |
| **FPGA Priority Pipeline** | Proposed Architecture | Nexys Video Artix-7 (Verilog HDL) for frame parsing, classification, priority queueing (`Q_Emergency > Q_Normal`), and scheduling |

---

## Key Features

- **Offline GNSS Positioning:** Reads satellite-derived latitude, longitude, and accuracy directly on the smartphone—no cellular or network-assisted positioning required.
- **Structured Emergency Packet:** Compact JSON payload containing `type`, `message`, `latitude`, `longitude`, `batteryLevel`, and `timestamp`.
- **Two-Way BLE GATT:** Android client writes emergency packets to the ESP32 NimBLE server and receives status notifications back.
- **Packet-Level Encryption:** Protects emergency coordinates and message data using AES-128-CBC with PKCS#7 padding and per-message IVs.
- **Real-Time Monitoring Dashboard:** FastAPI backend pushes live alerts over WebSocket to a web dashboard featuring a live multi-user map and Haversine distance calculation.

---

## Repository Structure

```text
PEAK-Emergency-Communication-System/
├── android-app/      # Kotlin & Jetpack Compose Android Studio project source
├── assets/           # Schematics, prototype photos, FPGA diagrams & app screenshots
├── docs/             # Project presentation (PDF)
└── README.md
```

---

## Architecture & Visuals

### Hardware Prototype & Transmitter Schematic
![Transmitter Schematic](assets/Transmitter%20Schematic.png)
![PEAK Prototype](assets/peak_prototype.png)

### Proposed FPGA Packet-Prioritization Pipeline
![FPGA Pipeline](assets/fpga_pipeline.png)

### Mobile App & Monitoring Dashboard
![Mobile App Dashboard](assets/Mobile%20app%20Dashboard.png)
![Live Map Dashboard](assets/Dashboard%20Map.jpg)

## Demo Video
[Nexys Video Artix-7 Bench Test (12s)](https://drive.google.com/file/d/1VsqQ4a6Of8MgliqGHo02t2raxw3xeAwB/view?usp=drive_link) — *Hardware bench setup with external LoRa antenna; LED status during packet testing.*


---

## Tech Stack
- **Mobile App:** Kotlin, Jetpack Compose, Android Studio
- **Embedded & Wireless:** ESP32-WROOM-32, BLE GATT (NimBLE), LoRa (Ebyte E22-900M30S / SPI)
- **Security:** AES-128-CBC, PKCS#7 padding, random per-message IV
- **Backend & Dashboard:** Python, FastAPI, WebSockets, Haversine formula
- **FPGA / Digital Design:** Verilog HDL, AMD/Xilinx Vivado (Nexys Video Artix-7)

---

## Authors
- **Shree Harshan K** — B.E. ECE, KCG College of Technology, Chennai
- **Sharvesh S P**  — B.E. ECE, KCG College of Technology, Chennai
- **Yazh Thilipan N A**  — B.E. ECE, KCG College of Technology, Chennai

*Guided by Dr. E. S. Selva Priya, Department of Electronics and Communication Engineering, KCG College of Technology, Chennai*
