<div align="center">

# 🔧 ESP32 Ultrasonic Board — Rev 2.0

**A compact, production-ready 2-layer ESP32 ultrasonic sensor interface board with USB-C power, I²C sensor connectivity, and locking JST-XH output.**

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=2E9EF7&center=true&vCenter=true&width=600&lines=ESP32+Ultrasonic+Board+Rev+2.0;34+%C3%97+50+mm+%7C+2-Layer+PCB;USB-C+Power+%7C+I%C2%B2C+Sensor+Interface;Prototype+%E2%80%94+Not+Yet+Fabrication-Tested" alt="Typing SVG" />

<br/>

![Status](https://img.shields.io/badge/status-prototype-orange?style=for-the-badge&logo=statuspage&logoColor=white)
![KiCad](https://img.shields.io/badge/KiCad-7%2B-blue?style=for-the-badge&logo=kicad&logoColor=white)
![PCB](https://img.shields.io/badge/PCB-2--layer-green?style=for-the-badge&logo=pcbway&logoColor=white)
![Size](https://img.shields.io/badge/size-34%C3%9750%20mm-lightgrey?style=for-the-badge&logo=protodotio&logoColor=white)

![Fuse](https://img.shields.io/badge/F1-750mA%20PTC-red?style=for-the-badge&logo=electrical&logoColor=white)
![Connector](https://img.shields.io/badge/J2-JST--XH%202.5mm-yellow?style=for-the-badge&logo=jst&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-brightgreen?style=for-the-badge&logo=opensourceinitiative&logoColor=white)

<br/>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

</div>

---

<div align="center">

## 📖 Overview

</div>

The **ESP32 Ultrasonic Board Rev 2.0** is a **34 × 50 mm, 2-layer PCB** engineered to interface an ESP32 module with an ultrasonic/I²C sensor over a **locking JST-XH 2.5 mm connector**. The ESP32 antenna extends **outward from the top edge** for improved RF clearance.

Rev 2.0 introduces a **750 mA resettable PTC fuse**, **4 × M2 mounting holes**, dedicated **test points**, and a **locking connector** replacing the Rev 1 pin header.

> [!WARNING]
> **Prototype status:** This board has **not yet been fabricated or tested**. EMI/WiFi certification has **not** been performed. Review the [Pre-Order Checklist](#-pre-order-checklist) before sending to fab.

<div align="center">
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />
</div>

---

## 📑 Table of Contents

<div align="center">

| Section | Section | Section |
|:---:|:---:|:---:|
| [✨ Features](#-features) | [📐 Specifications](#-board-specifications) | [📁 Repository Structure](#-repository-structure) |
| [🔄 Changes from Rev 1](#-changes-from-rev-1) | [🔌 J2 Pinout](#-j2-pinout) | [✅ Verification Status](#-design-verification-status) |
| [📋 Pre-Order Checklist](#-pre-order-checklist) | [🧊 3D Model Notes](#-3d-model-notes) | [⚡ Test Procedure](#-test-procedure) |

</div>

---

<div align="center">

## ✨ Features

</div>

<table>
<tr>
<td width="50%">

### 🔋 Power & Safety
- **USB-C input** with **750 mA resettable PTC fuse** (F1, 1206)
- On-board **3 test points**: TP1 (3V3), TP2 (GND), TP3 (5V)
- Locking **JST-XH 2.5 mm connector** (J2) for secure sensor wiring

</td>
<td width="50%">

### 📡 RF & Mechanical
- **ESP32 module** with antenna extending off-board (top edge)
- **4 × M2 mounting holes** for enclosure mounting
- Compact **34 × 50 mm, 2-layer PCB** footprint
- **Fully wired schematic** — PCB linked to schematic

</td>
</tr>
</table>

<div align="center">
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />
</div>

---

<div align="center">

## 📐 Board Specifications

</div>

<div align="center">

| Parameter | Value |
|:---|:---|
| **Dimensions** | 34 × 50 mm |
| **Layers** | 2 |
| **Mounting holes** | 4 × M2 |
| **Input** | USB-C (5 V) |
| **Fuse** | 750 mA resettable PTC (1206, ≥ 6 V) |
| **Sensor connector** | JST-XH 2.5 mm, 4-pin |
| **Test points** | TP1 = 3V3, TP2 = GND, TP3 = 5V |
| **Antenna** | ESP32 module antenna extends off-board (top edge) |

</div>

---

<div align="center">

## 📁 Repository Structure

</div>
