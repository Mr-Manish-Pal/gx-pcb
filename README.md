<!-- ============================================================
     ESP32 ULTRASONIC BOARD — REV 2.0
     Garbage Monitoring System · Professional README
     Author: Mr-Manish-Pal
     ============================================================ -->

<div align="center">

<!-- ═══════════════════ HERO BANNER ═══════════════════ -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=ESP32%20Ultrasonic%20Board&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=32&desc=Rev%202.0%20%E2%80%94%20Garbage%20Monitoring%20System%20%C2%B7%20Compact%20%C2%B7%20Production-Ready&descAlignY=55&descSize=18" />

<br/>

<!-- ═══════════════════ TYPING ANIMATION ═══════════════════ -->

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=26&duration=3000&pause=800&color=00D9FF&center=true&vCenter=true&multiline=true&width=950&height=110&lines=%F0%9F%97%91%EF%B8%8F+ESP32+Ultrasonic+Board+Rev+2.0;Garbage+Monitoring+System+%7C+I%C2%B2C+Ultrasonic+Sensor;34+%C3%97+50+mm+%7C+2-Layer+PCB+%7C+USB-C+Power;KiCad+%26+PCB+Simulation+Tested+%E2%9C%85" alt="Typing SVG" />
</a>

<br/>

<!-- ═══════════════════ STATUS BADGES ═══════════════════ -->

<p>
  <img src="https://img.shields.io/badge/STATUS-SIMULATION%20TESTED-brightgreen?style=for-the-badge&logo=statuspage&logoColor=white&labelColor=black" />
  <img src="https://img.shields.io/badge/FABRICATION-NOT%20TESTED-orange?style=for-the-badge&logo=statuspage&logoColor=white&labelColor=black" />
  <img src="https://img.shields.io/badge/KiCad-7%2B-2E9EF7?style=for-the-badge&logo=kicad&logoColor=white&labelColor=black" />
  <img src="https://img.shields.io/badge/PCB-2--LAYER-00C853?style=for-the-badge&logo=pcbway&logoColor=white&labelColor=black" />
</p>

<p>
  <img src="https://img.shields.io/badge/SIZE-34%C3%9750%20MM-9C27B0?style=for-the-badge&logo=protodotio&logoColor=white&labelColor=black" />
  <img src="https://img.shields.io/badge/F1-750mA%20PTC-FF1744?style=for-the-badge&logo=electrical&logoColor=white&labelColor=black" />
  <img src="https://img.shields.io/badge/J2-JST--XH%202.5mm-FFC107?style=for-the-badge&logo=jst&logoColor=black&labelColor=black" />
  <img src="https://img.shields.io/badge/LICENSE-MIT-4CAF50?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=black" />
</p>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

</div>

---

<div align="center">

## 📖 &nbsp; O V E R V I E W

</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png" width="40%" />
</div>

<br/>

<table>
<tr>
<td width="60%" valign="top">

The **ESP32 Ultrasonic Board Rev 2.0** is a **34 × 50 mm, 2-layer PCB** engineered as the core hardware for a **Garbage Monitoring System**. It interfaces an ESP32 module with an **I²C ultrasonic sensor** over a **locking JST-XH 2.5 mm connector**, enabling real-time bin-level monitoring.

The ESP32 antenna extends **outward from the top edge** for improved RF clearance, ensuring reliable WiFi connectivity for IoT cloud dashboards.

Rev 2.0 introduces a **750 mA resettable PTC fuse**, **4 × M2 mounting holes**, dedicated **test points**, and a **locking connector** replacing the Rev 1 pin header.

<br/>

> [!WARNING]
> **Prototype status:** This board has passed **KiCad ERC/DRC and PCB simulation testing**. It has **not yet been fabricated or physically tested**. EMI/WiFi certification has **not** been performed. Review the [Pre-Order Checklist](#-pre-order-checklist) before sending to fab.

</td>
<td width="40%" align="center" valign="top">

<br/>

<img src="https://img.shields.io/badge/🗑️-GARBAGE%20MONITORING-4CAF50?style=for-the-badge&labelColor=black" />
<br/><br/>
<img src="https://img.shields.io/badge/📡-ULTRASONIC%20SENSOR-00BCD4?style=for-the-badge&labelColor=black" />
<br/><br/>
<img src="https://img.shields.io/badge/🛡️-750mA%20PTC%20FUSE-FF1744?style=for-the-badge&labelColor=black" />
<br/><br/>
<img src="https://img.shields.io/badge/🔌-JST--XH%20LOCKING-FFC107?style=for-the-badge&labelColor=black" />

</td>
</tr>
</table>

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />
</div>

---

<div align="center">

## 🗑️ &nbsp; U S E &nbsp; C A S E &nbsp; : &nbsp; G A R B A G E &nbsp; M O N I T O R I N G &nbsp; S Y S T E M

</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png" width="40%" />
</div>

<br/>

<div align="center">

| 🎯 **Application** | 📝 **Description** |
|:---|:---|
| **Smart City Bins** | Real-time fill-level monitoring of public dustbins |
| **Waste Collection Optimization** | Route planning based on actual bin fill levels |
| **IoT Cloud Dashboard** | ESP32 sends sensor data over WiFi to cloud |
| **Low-Power Operation** | ESP32 deep-sleep compatible for battery/solar setups |

</div>

<br/>

<table>
<tr>
<td width="50%" valign="top">

### 🔄 &nbsp; How It Works

1. **I²C ultrasonic sensor** measures garbage fill level
2. **ESP32 module** reads sensor data via I²C (SDA/SCL)
3. **WiFi** transmits data to cloud/dashboard
4. **USB-C** powers the board (5 V input via PTC fuse)
5. **JST-XH** locking connector ensures secure sensor wiring

</td>
<td width="50%" valign="top">

### 🎯 &nbsp; Key Advantages

- 🔒 **Locking connector** — no loose wires in field
- 🛡️ **PTC fuse** — protects against short circuits
- 📡 **Antenna clearance** — reliable WiFi signal
- 🔩 **M2 mounting** — easy enclosure integration
- 🔍 **Test points** — fast debugging in production

</td>
</tr>
</table>

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />
</div>

---

<div align="center">

## 📑 &nbsp; T A B L E &nbsp; O F &nbsp; C O N T E N T S

</div>

<div align="center">

| 🚀 **Getting Started** | 📐 **Specs** | 🔧 **Reference** |
|:---:|:---:|:---:|
| [✨ Features](#-features) | [📐 Board Specifications](#-board-specifications) | [🔌 J2 Pinout](#-j2-pinout) |
| [📁 Repository Structure](#-repository-structure) | [🔄 Changes from Rev 1](#-changes-from-rev-1) | [✅ Verification Status](#-design-verification-status) |
| [⚡ Test Procedure](#-test-procedure) | [📋 Pre-Order Checklist](#-pre-order-checklist) | [🧊 3D Model Notes](#-3d-model-notes) |

</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />
</div>

---

<div align="center">

## ✨ &nbsp; F E A T U R E S

</div>

<table>
<tr>
<td width="50%" valign="top">

### 🔋 &nbsp; Power & Safety

<br/>

<img src="https://img.shields.io/badge/⚡-USB--C%20INPUT-00BCD4?style=flat-square&labelColor=black" />

**USB-C input** with **750 mA resettable PTC fuse** (F1, 1206)

<br/>

<img src="https://img.shields.io/badge/🔍-TEST%20POINTS-FFC107?style=flat-square&labelColor=black" />

On-board **3 test points**: TP1 (3V3), TP2 (GND), TP3 (5V)

<br/>

<img src="https://img.shields.io/badge/🔒-LOCKING%20CONNECTOR-FF1744?style=flat-square&labelColor=black" />

Locking **JST-XH 2.5 mm connector** (J2) for secure sensor wiring

</td>
<td width="50%" valign="top">

### 📡 &nbsp; RF & Mechanical

<br/>

<img src="https://img.shields.io/badge/📶-ANTENNA%20CLEARANCE-9C27B0?style=flat-square&labelColor=black" />

**ESP32 module** with antenna extending off-board (top edge)

<br/>

<img src="https://img.shields.io/badge/🔩-MOUNTING-00C853?style=flat-square&labelColor=black" />

**4 × M2 mounting holes** for enclosure mounting

<br/>

<img src="https://img.shields.io/badge/📐-COMPACT-2E9EF7?style=flat-square&labelColor=black" />

Compact **34 × 50 mm, 2-layer PCB** footprint

</td>
</tr>
</table>

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png" width="40%" />
</div>

---

<div align="center">

## 📐 &nbsp; B O A R D &nbsp; S P E C I F I C A T I O N S

</div>

<div align="center">

| 🔧 Parameter | 📊 Value |
|:---|:---|
| **📏 Dimensions** | `34 × 50 mm` |
| **🗂️ Layers** | `2` |
| **🔩 Mounting Holes** | `4 × M2` |
| **⚡ Input** | `USB-C (5 V)` |
| **🛡️ Fuse** | `750 mA resettable PTC (1206, ≥ 6 V)` |
| **🔌 Sensor Connector** | `JST-XH 2.5 mm, 4-pin` |
| **🔍 Test Points** | `TP1 = 3V3 · TP2 = GND · TP3 = 5V` |
| **📡 Antenna** | `ESP32 module antenna extends off-board (top edge)` |
| **🗑️ Application** | `Garbage Monitoring System` |

</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />
</div>

---

<div align="center">

## 📁 &nbsp; R E P O S I T O R Y &nbsp; S T R U C T U R E

</div>

```bash
📦 gx-pcb/
│
├── 📂 3D/                  # 🧊 STEP file, 3D_Viewer.html, images
├── 📂 Board/               # 🖼️ Top and bottom layer PDFs
├── 📂 KiCad/               # ⚙️ ESP32_Ultrasonic_R2.kicad_pro (KiCad 7+), 3D models
├── 📂 Manufacturing/       # 🏭 Gerbers.zip, BOM.csv, Pick_and_Place.csv
├── 📂 Schematic/           # 📐 Wired schematic (PDF, PNG)
└── 📄 README.md