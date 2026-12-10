<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:03234B,100:E7352C&height=200&section=header&text=Joel%20Jo&fontSize=72&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Embedded%20Systems%20Engineer%20%7C%20ECE%204th%20Year&descAlignY=58&descAlign=50" width="100%"/>

</div>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=800&color=00D4FF&center=true&vCenter=true&multiline=true&width=700&height=80&lines=Building+Intelligent+Hardware+Systems;Embedded+C+%7C+RTOS+%7C+ARM+%7C+FPGA+%7C+Edge+AI)](https://git.io/typing-svg)

</div>

---

## ⚡ About Me

> I engineer the invisible — the firmware, the real-time logic, the silicon-level thinking that makes hardware come alive.

I'm a **4th-year Electronics & Communication Engineering student** with a razor-sharp focus on embedded systems. I don't just write code — I design systems that operate under real-world constraints: tight timing budgets, limited memory, and zero tolerance for failure.

My work lives at the intersection of **bare-metal programming**, **RTOS-based architectures**, and **AI at the edge** — building things that are not just functional, but robust, deterministic, and efficient.

---

## 🧰 Tech Arsenal

<div align="center">

### ⚙️ Languages

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Embedded C](https://img.shields.io/badge/Embedded_C-004482?style=for-the-badge)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

### 🔌 Embedded Platforms

![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge)
![Raspberry Pi Pico](https://img.shields.io/badge/Raspberry_Pi_Pico-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)

### 🛠️ Tools & Environments

![FreeRTOS](https://img.shields.io/badge/FreeRTOS-green?style=for-the-badge)
![MATLAB](https://img.shields.io/badge/MATLAB-FF6B00?style=for-the-badge)
![Simulink](https://img.shields.io/badge/Simulink-FF6B00?style=for-the-badge)
![STM32CubeIDE](https://img.shields.io/badge/STM32CubeIDE-03234B?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🔋 Intelligent Battery Management System (BMS)
> **STM32 G474RE · BQ76920 · CAN · ESP32 · ML** · 2025–2026

<img src="assets/proj-bms.svg" alt="Intelligent BMS Block Diagram" width="100%"/>

An EV battery management system for a 4S1P LiFePO4 pack combining deterministic local protection on STM32 with ML-assisted fault diagnosis over CAN and Wi-Fi.

- **Sensing & SOC:** Cell voltages, pack current, and NTC temps via BQ76920 & INA226; Coulomb-counting SOC
- **Fault & Safety:** Local OV/UV/OC/OT MOSFET disconnect + range, rate-of-change, stuck-value & cross-validation checks
- **Telemetry & ML:** CAN (`SN65HVD230`) to ESP32, live SSD1306 OLED, and Wi-Fi link to laptop ML fault classifier

</td>
<td width="50%" valign="top">

### 🩺 Robotic Hand Vitals Monitor & Control System
> **ESP32 · MAX30102 · Servo Kinematics · WebSerial · MQTT**

<img src="assets/proj-v2v.svg" alt="LoRa V2V Collision Avoidance Block Diagram" width="100%"/>

A vehicle-to-vehicle prototype where each vehicle shares its GPS position over a LoRa wireless link, computes inter-vehicle distance, and raises a collision alert.

- **Wireless Link:** Real-time GPS position exchange over LoRa RF
- **Proximity Logic:** Inter-vehicle distance calculation and threshold alerts
- **Dual-Core RTOS:** Concurrent communication, distance, and alert tasks on ESP32

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🚦 Priority Traffic Light System
> **Raspberry Pi Pico · HC-12 RF · Embedded C**

<img src="assets/proj-airbag.svg" alt="Airbag Management System Block Diagram" width="100%"/>

A FreeRTOS-based airbag controller prototype that handles crash events quickly and reliably in a safety-critical scenario.

- **Fast Response:** Interrupt-priority management for deterministic crash detection
- **Task Sync:** IPC queues and semaphores for reliable event handling
- **Timing:** Validated against strict real-time deadline constraints

</td>
<td width="50%" valign="top">

### 🫁 Asthma Guard: Wearable Respiratory Monitor
> **Resp-Rate · SpO₂ · Acoustic Sensors** · 2025–2026

<img src="assets/proj-asthma.svg" alt="Asthma Guard Block Diagram" width="100%"/>

A wearable prototype combining respiratory-rate, SpO₂, and acoustic sensing to analyze breathing signals in real time and alert on anomalies.

- **Sensor Fusion:** Multi-sensor respiratory signal analysis
- **Early Warning:** Real-time abnormal-breathing detection and alerts
- **Award:** 🏆 **1st Runner-Up**, CMTI Design and Innovation Clinic 2026

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 Parkinson's Disease Monitoring System
> **EMG · MPU6050 · Signal Processing**

<img src="assets/proj-parkinsons.svg" alt="Parkinson's Monitoring Block Diagram" width="100%"/>

A non-invasive diagnostic aid that analyzes EMG signals and IMU tremor data to monitor Parkinson's symptoms. Designed for real-time acquisition and medical-grade signal processing.

- **Biomedical Sensing:** Dual-modality EMG + 6-axis IMU acquisition
- **Signal Processing:** Digital filtering to suppress motion artifacts
- **Award:** 🏆 **1st Place**, State-Level Hackathon, Karnataka

</td>
<td width="50%" valign="top">

### 🤖 PID Line Following Robot
> **PID Controller · IR Sensor Array · Motor Driver**

<img src="assets/proj-inverter.svg" alt="Square Wave Inverter Block Diagram" width="100%"/>

A closed-loop autonomous robot that tracks a line path with precision using a tuned PID controller and IR sensor array — achieving smooth, responsive trajectory correction at variable speeds.

- **Power Stage:** MOSFET-based DC–AC switching topology
- **Verification:** Simulation-validated output waveform stability

</td>
</tr>
</table>

---

## 📡 Current Focus

```
┌─────────────────────────────────────────────────────┐
│  🔧  Advanced STM32 (Timers, DMA, Communication)    │
│  🚗  Automotive Embedded — CAN, LIN, Diagnostics    │
│  🐧  Embedded Linux & Custom Device Drivers         │
│  🧠  Edge AI / TinyML on Microcontrollers           │
│  🔷  FPGA-based Signal Processing & AI Accelerators │
└─────────────────────────────────────────────────────┘
```

---

## 📊 GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=joeljo777&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" height="165"/>
&nbsp;
<img src="https://streak-stats.demolab.com?user=joeljo777&theme=tokyonight&hide_border=true&timezone=Asia/Kolkata&v=20260810" height="165"/>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=joeljo777&theme=tokyo-night&hide_border=true&area=true" width="100%"/>

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=joeljo777&color=00D4FF&style=for-the-badge&label=PROFILE+VIEWS)

</div>

---

## 🤝 Open to Collaborate

I'm actively looking to collaborate on:

- 🔩 **Embedded Systems** — bare-metal or RTOS-based projects
- 🚗 **Automotive Embedded** — CAN, LIN, diagnostics
- 🤖 **Robotics** — control systems, sensor fusion, autonomy
- 🧠 **Edge AI / TinyML** — inference on constrained hardware
- 🔷 **FPGA Development** — digital design, hardware acceleration
- 🌐 **Open Source Embedded** — firmware libraries & drivers

If you're building something in the embedded space and need a hardware-minded collaborator — let's talk.

---

## 📫 Connect With Me

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your@email.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-joeljo777.vercel.app/)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:E7352C,100:03234B&height=120&section=footer" width="100%"/>

*"The best embedded systems are the ones nobody notices — because they just work."* ⚡

</div>


# **The CHASE Continues**   
