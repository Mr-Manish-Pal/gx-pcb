<div align="center">

# 🗑️ ESP32 Ultrasonic Board — Rev 2.0

**A Professional 2-Layer PCB Hardware Design for Smart Garbage Monitoring Systems**

[![KiCad](https://img.shields.io/badge/KiCad-7.0+-blue?style=for-the-badge&logo=kicad&logoColor=white)](https://kicad.org/)
[![ESP32](https://img.shields.io/badge/ESP32-WROOM--32E-red?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Status](https://img.shields.io/badge/Status-Simulation%20Tested-success?style=for-the-badge)](#-design-verification)
[![Fabrication](https://img.shields.io/badge/Fabrication-Pending-orange?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

*Designed & Engineered by [Manish Pal](https://www.linkedin.com/in/manish-pal-b34928438/)*

</div>

---

## 📖 Overview

The **ESP32 Ultrasonic Board Rev 2.0** is a custom-designed hardware platform built to serve as the core controller for a **Smart Garbage Monitoring System**. It interfaces an ESP32-WROOM-32E module with an ultrasonic sensor to measure bin fill-levels and transmit data to a Firebase backend via WiFi.

This repository is a **hardware portfolio showcase**, demonstrating end-to-end PCB design capabilities—from schematic capture and component selection to 2-layer routing, 3D modeling, and manufacturing file generation. 

The board features a robust power section (USB-C + PTC fuse), auto-reset circuitry for seamless programming, and a secure locking connector for field deployments.

> ⚠️ **Project Status:** The design has successfully passed **KiCad ERC, DRC, and PCB simulation**. Physical fabrication and field testing are currently pending.

---

## 📸 Board Showcase & Gallery

<div align="center">
  
  <!-- Top Row -->
  <table>
    <tr>
      <td align="center" width="50%">
        <b>3D Render (Isometric View)</b><br/>
        <img src="3D/3D_iso.png" width="400" alt="3D Render Isometric">
      </td>
      <td align="center" width="50%">
        <b>3D Render (Top View)</b><br/>
        <img src="3D/3D_top.png" width="400" alt="3D Render Top">
      </td>
    </tr>
    <!-- Bottom Row -->
    <tr>
      <td align="center" width="50%">
        <b>PCB Bottom Layer</b><br/>
        <img src="3D/3D_bottom.png" width="400" alt="PCB Bottom Layer">
      </td>
      <td align="center" width="50%">
        <b>USB-C Interface (Side View)</b><br/>
        <img src="3D/3D_usb.png" width="400" alt="USB-C View">
      </td>
    </tr>
  </table>

  <br/>
  
  **🔍 [Click here to view the complete Wired Schematic](Schematic/Schematic_Wired.png)**
  
</div>

---

## ✨ Key Hardware Features

- **Microcontroller:** ESP32-WROOM-32E (Bare Module).
- **Power Input:** USB-C connector with a 750mA resettable PTC fuse (F1) for overcurrent protection.
- **Power Regulation:** AMS1117-3.3 LDO regulator for stable 3.3V logic supply.
- **USB-to-UART:** CH340C bridge with an auto-reset/boot circuit (using MMBT3904 transistors) for hassle-free flashing.
- **Sensor Interface:** Locking JST-XH 2.5mm connector (J2) for secure connections in vibrating environments.
- **I²C Protocol:** Dedicated SDA (IO19) and SCL (IO21) pins for sensor communication.
- **Debugging:** Dedicated test points for 5V (TP3), 3V3 (TP1), and GND (TP2).
- **Mechanical:** 4x M2 mounting holes, compact 34x50mm footprint, with antenna clearance extending off the board edge.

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

## 🔌 Connector Pinout (J2 - Ultrasonic Sensor)

| Pin | Signal | ESP32 Pin | Description |
|:---:|:---:|:---:|:---|
| 1 | **3.3V** | - | Power supply for sensor |
| 2 | **GND** | - | Ground |
| 3 | **SDA** | IO19 | I²C Data |
| 4 | **SCL** | IO21 | I²C Clock |

> ⚠️ **Crucial Note:** Always verify the pinout against your specific sensor's datasheet. Reversing VCC and GND will permanently damage the sensor and the ESP32 module.

---

## 📁 Repository Structure

```bash
gx-pcb/
├── 3D/                  # 3D Render Images, STEP file, and HTML Viewer
├── Board/               # PCB Top/Bottom Layer PDFs
├── KiCad/               # KiCad Project Files (Schematic & PCB Layout)
├── Manufacturing/       # Gerbers.zip, BOM.csv, Pick_and_Place.csv
├── Schematic/           # Wired Schematic (PDF & PNG)
└── README.md