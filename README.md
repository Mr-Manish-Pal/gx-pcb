<div align="center">

# 🗑️ ESP32 Ultrasonic Board — Rev 2.0

**A Production-Ready, 2-Layer PCB Hardware Design for Smart Garbage Monitoring Systems**

[![KiCad](https://img.shields.io/badge/KiCad-7.0+-blue?style=for-the-badge&logo=kicad&logoColor=white)](https://kicad.org/)
[![ESP32](https://img.shields.io/badge/ESP32-WROOM--32E-red?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Status](https://img.shields.io/badge/Status-Simulation%20Tested-success?style=for-the-badge)](#-design-verification)
[![Fabrication](https://img.shields.io/badge/Fabrication-Pending-orange?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

*Designed & Engineered by [Manish Pal](https://www.linkedin.com/in/manish-pal-b34928438/)*

</div>

---

## 📖 Project Overview

The **ESP32 Ultrasonic Board Rev 2.0** is a custom-engineered hardware platform designed to serve as the central controller for an **IoT Smart Garbage Monitoring System**. The board utilizes an **ESP32-WROOM-32E** module to interface with ultrasonic/I²C sensors, measure real-time garbage bin fill-levels, and transmit telemetry data to a Firebase cloud backend via WiFi. 

This repository is a comprehensive **Hardware Portfolio Showcase**, meticulously documenting the complete end-to-end PCB design process—from schematic capture, component selection, and DFM (Design for Manufacturing) considerations to 2-layer board routing, 3D mechanical modeling, and manufacturing file generation. 

The design prioritizes **reliability in harsh field environments**, featuring robust power protection, hardware auto-reset circuitry, RF-optimized antenna placement, and a secure locking connector for industrial-grade sensor interfacing.

> ⚠️ **Project Status:** The design has successfully passed **KiCad ERC, DRC, and software simulation**. Physical fabrication, assembly, and field testing are currently pending. This repository demonstrates the engineering rigor applied prior to physical prototyping.

---

## 📸 Board Showcase & Gallery

<div align="center">
  
  <table>
    <tr>
      <td align="center" width="50%">
        <b>3D Render (Isometric View)</b><br/>
        <img src="3D/3D_iso.png" width="450" alt="3D Render Isometric">
      </td>
      <td align="center" width="50%">
        <b>3D Render (Top View)</b><br/>
        <img src="3D/3D_top.png" width="450" alt="3D Render Top">
      </td>
    </tr>
    <tr>
      <td align="center" width="50%">
        <b>PCB Bottom Layer (Routing & Ground Plane)</b><br/>
        <img src="3D/3D_bottom.png" width="450" alt="PCB Bottom Layer">
      </td>
      <td align="center" width="50%">
        <b>USB-C Interface & Power Section</b><br/>
        <img src="3D/3D_usb.png" width="450" alt="USB-C View">
      </td>
    </tr>
  </table>

  <br/>
  
  **🔍 [Click here to view the complete Wired Schematic](Schematic/Schematic_Wired.png)**
  
</div>

---

## 🚀 Deep Dive: Key Hardware Features & Engineering Decisions

### 🔋 Power Delivery, Protection & Filtering
*   **USB-C Input:** Features a standard USB-C receptacle for 5V power delivery, ensuring compatibility with modern chargers, power banks, and industrial 5V supplies.
*   **Overcurrent & Short Protection:** Equipped with a **750mA resettable PTC fuse (F1)** on the 5V rail. This protects the board and downstream components from accidental short circuits and overcurrent faults, making the board safe for field deployments.
*   **LDO Regulation:** An **AMS1117-3.3** Low Dropout (LDO) regulator steps down the 5V input to a stable 3.3V for the ESP32 and sensor logic, providing up to 1A of current.
*   **Bulk Decoupling & Noise Filtering:** Strategically placed **10µF and 100nF capacitors** near the regulator and ESP32 power pins. This prevents voltage dips (brownouts) during high-current WiFi transmission bursts and filters high-frequency switching noise.

### 🧠 Core Processing, Programming & Control
*   **Microcontroller:** The **ESP32-WROOM-32E** bare module is utilized for its dual-core processing, integrated WiFi/Bluetooth, and cost-effectiveness in mass production.
*   **USB-to-UART Bridge:** The **CH340C** IC is integrated for serial communication, eliminating the need for external programming dongles and reducing BOM cost.
*   **Auto-Reset Circuit (Smart Programming):** Instead of manual buttons, the board features a hardware auto-reset and boot circuit using **MMBT3904** transistors. This allows for seamless, one-click firmware flashing directly from Arduino IDE or PlatformIO (DTR/RTS signaling) without manually pressing the EN/BOOT buttons.

### 🔌 Sensor Interfacing & Field Reliability
*   **Locking Connector:** A **JST-XH 2.5mm (B4B-XH-A)** connector is used for the sensor interface. Unlike standard pin headers, this locking mechanism ensures the sensor cable will not disconnect in vibrating or harsh environments (e.g., moving garbage trucks or industrial bins).
*   **I²C Communication:** Dedicated SDA (IO19) and SCL (IO21) lines are broken out. This allows easy integration with I²C ultrasonic sensors (like the RCWL-1601) or standard HC-SR04 using a custom adapter.
*   **Visual Diagnostics:** Onboard Power (Red) and Status (Blue) LEDs are provided for quick visual confirmation of board power and firmware status.

### 📡 RF Design, Mechanical & Signal Integrity
*   **Antenna Clearance Zone:** The ESP32 antenna area extends completely off the top edge of the PCB. A strict keep-out zone is maintained on all layers (Top and Bottom) below and around the antenna. This is critical for maximizing RF signal integrity and preventing WiFi signal degradation caused by copper planes.
*   **Compact Footprint:** Designed to fit within a tight **34 × 50 mm** enclosure profile, making it easy to mount inside small garbage bin lids.
*   **Mounting:** 4x M2 mounting holes are strategically placed for secure enclosure mounting.
*   **Test Points:** Dedicated test points (TP1 for 3V3, TP2 for GND, TP3 for 5V) are routed out for quick multimeter verification during assembly, debugging, and factory testing.

---

## 🛠️ PCB Design & Routing Strategy

Designing a reliable 2-layer board requires careful planning, especially when mixing high-frequency RF (WiFi) with sensitive analog/digital signals. Here is a breakdown of the design decisions:

1.  **Layer Stackup:** Standard 1.6mm FR4 material. Top layer is primarily used for signal routing and component placement, while the Bottom layer is dedicated as a solid **Ground Plane** to minimize EMI and provide a low-impedance return path.
2.  **Trace Widths:** 
    *   **Power Traces (5V/3.3V):** Routed at 0.5mm (approx. 20 mils) to handle the high current spikes during WiFi transmission.
    *   **Signal Traces (I²C, UART):** Routed at 0.25mm (approx. 10 mils) for clean, low-noise data transfer.
3.  **Decoupling Capacitor Placement:** Capacitors are placed as close as possible to the power pins of the ESP32 and CH340C to minimize loop inductance and ensure stable operation.
4.  **Antenna Keep-Out:** No copper pours, traces, or vias are allowed under the ESP32 antenna area. The board edge is cut short on the top to ensure the antenna hangs off the edge, providing maximum free-space radiation.
5.  **Auto-Reset Routing:** The DTR/RTS lines from the CH340C are carefully routed to the MMBT3904 transistor pair to ensure reliable bootloader entry without false resets.

---

## 📐 Technical Specifications

| Parameter | Details |
| :--- | :--- |
| **Board Dimensions** | 34 mm × 50 mm |
| **Layer Count** | 2-Layer (Top & Bottom) |
| **Board Thickness** | 1.6 mm (Standard FR4) |
| **Mounting** | 4 × M2 Holes |
| **Input Power** | USB-C (5V, up to 3A) |
| **Fuse** | 1206 PTC, Hold: 750mA, Trip: 1.5A, Voltage: ≥6V |
| **Voltage Regulator** | AMS1117-3.3 (SOT-223) |
| **USB-UART Bridge** | CH340C (SOP-16) |
| **Sensor Connector** | JST-XH 2.5mm, 4-pin (B4B-XH-A) |
| **LED Indicators** | Power (Red), Status (Blue) |
| **Test Points** | TP1 (3V3), TP2 (GND), TP3 (5V) |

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

```text
gx-pcb/
├── 3D/                  # 3D Render Images, STEP file, and HTML Viewer
├── Board/               # PCB Top/Bottom Layer PDFs
├── KiCad/               # KiCad Project Files (Schematic & PCB Layout)
├── Manufacturing/       # Gerbers.zip, BOM.csv, Pick_and_Place.csv
├── Schematic/           # Wired Schematic (PDF & PNG)
└── README.md