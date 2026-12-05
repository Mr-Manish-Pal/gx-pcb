<div align="center">

# 🗑️ ESP32 Ultrasonic Board — Rev 2.0

**A professional, compact 2-layer ESP32-based sensor interface PCB designed for IoT Garbage Monitoring Systems.**

[![KiCad](https://img.shields.io/badge/KiCad-7.0+-blue?style=for-the-badge&logo=kicad&logoColor=white)](https://kicad.org/)
[![ESP32](https://img.shields.io/badge/ESP32-WROOM--32E-red?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Status](https://img.shields.io/badge/Status-Simulation%20Tested-success?style=for-the-badge)](#-verification-status)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

*Designed by [Manish Pal](https://www.linkedin.com/in/manish-pal-b34928438/)*

</div>

---

## 📖 Overview

The **ESP32 Ultrasonic Board Rev 2.0** is a custom-designed hardware platform built to serve as the core controller for a **Smart Garbage Monitoring System**. It interfaces an ESP32-WROOM-32E module with an ultrasonic sensor to measure bin fill-levels and transmit data to a Firebase backend via WiFi.

This repository serves as a **hardware portfolio piece**, demonstrating end-to-end PCB design—from schematic capture and component selection to 2-layer routing, 3D modeling, and manufacturing file generation. 

The board features a robust power section, auto-reset circuitry for seamless programming, and a secure locking connector for field deployments.

> ⚠️ **Project Status:** The design has successfully passed **KiCad ERC, DRC, and PCB simulation**. Physical fabrication and field testing are pending. 

---

## 📸 Board Showcase

<div align="center">
  <table>
    <tr>
      <td align="center"><b>Top Layer (PCB)</b></td>
      <td align="center"><b>3D Render (Top)</b></td>
    </tr>
    <tr>
      <td><img src="Board/top_layer.png" width="400" alt="Top PCB Layer"></td>
      <td><img src="3D/3d_top.png" width="400" alt="3D Render Top"></td>
    </tr>
    <tr>
      <td align="center"><b>Bottom Layer (PCB)</b></td>
      <td align="center"><b>3D Render (Bottom)</b></td>
    </tr>
    <tr>
      <td><img src="Board/bottom_layer.png" width="400" alt="Bottom PCB Layer"></td>
      <td><img src="3D/3d_bottom.png" width="400" alt="3D Render Bottom"></td>
    </tr>
  </table>
</div>

---

## ✨ Key Features

- **Microcontroller:** ESP32-WROOM-32E (Bare Module).
- **Power Input:** USB-C connector with a 750mA resettable PTC fuse (F1) for overcurrent protection.
- **Power Regulation:** AMS1117-3.3 LDO regulator for stable 3.3V logic supply.
- **USB-to-UART:** CH340C bridge with an auto-reset/boot circuit (using MMBT3904 transistors) for hassle-free flashing without manual button pressing.
- **Sensor Interface:** Locking JST-XH 2.5mm connector (J2) for secure connections in vibrating/harsh environments.
- **I²C Protocol:** Dedicated SDA (IO19) and SCL (IO21) pins for sensor communication.
- **Debugging:** Dedicated test points for 5V (TP3), 3V3 (TP1), and GND (TP2).
- **Mechanical:** 4x M2 mounting holes, compact 34x50mm footprint, and antenna clearance extending off the top edge.

---

## 📐 Technical Specifications

| Parameter | Details |
| :--- | :--- |
| **Dimensions** | 34 mm × 50 mm |
| **Layers** | 2-Layer (Top & Bottom) |
| **Mounting** | 4 × M2 Holes |
| **Input Power** | USB-C (5V) |
| **Fuse** | 1206 PTC, Hold Current: 750mA, Voltage: ≥6V |
| **Voltage Regulator** | AMS1117-3.3 (SOT-223) |
| **USB-UART Bridge** | CH340C (SOP-16) |
| **Sensor Connector** | JST-XH 2.5mm, 4-pin (B4B-XH-A) |
| **LED Indicators** | Power (Red), Status (Blue) |

---

## 🔌 Connector Pinout (J2 - Sensor)

| Pin | Signal | ESP32 Pin | Description |
|:---:|:---:|:---:|:---|
| 1 | **3.3V** | - | Power supply for sensor |
| 2 | **GND** | - | Ground |
| 3 | **SDA** | IO19 | I²C Data |
| 4 | **SCL** | IO21 | I²C Clock |

> ⚠️ **Important:** Always verify the pinout against your specific sensor's datasheet or silkscreen. Reversing VCC and GND will permanently damage the sensor and the ESP32 module.

---

## 📁 Repository Structure

```bash
gx-pcb/
├── 3D/                  # 3D STEP files, 3D Viewer HTML, and Render Images
├── Board/               # Top and Bottom layer PDFs and Images
├── KiCad/               # ESP32_Ultrasonic_R2.kicad_pro (KiCad 7+) and 3D models
├── Manufacturing/       # Gerbers.zip, BOM.csv, Pick_and_Place.csv
├── Schematic/           # Wired schematic (PDF) and schematic image
└── README.md