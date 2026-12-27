<div align="center">

<img src="assets/banner.svg" alt="Joel Jo — Embedded Systems Engineer" width="100%"/>

</div>

<div align="center"><img src="assets/h-about.svg" alt="About Me" width="100%"/></div>

I'm **Joel Jo**, from India 🇮🇳. I'm a 4th-year Electronics & Communication Engineering student, and I love engineering the invisible: firmware, real-time logic and silicon-level thinking that make hardware come alive.

- 🚀 **Building now:** Intelligent BMS, LoRa V2V collision avoidance & Asthma Guard
- 🎯 **Goal:** to work in **Automotive Embedded**, Edge AI and FPGA
- 🤝 **Open to:** internships, collaborations and open-source embedded work
- 💬 **Any questions?** Feel free to reach out!

<div align="center"><img src="assets/h-tech-arsenal.svg" alt="Tech Arsenal" width="100%"/></div>

<div align="center">

<p><sub><b>Languages</b></sub><br/>
<img src="https://img.shields.io/badge/C-0d1117?style=for-the-badge&logo=c&logoColor=2de2b0&labelColor=0d1117&color=0d1117" alt="C"/>
<img src="https://img.shields.io/badge/Embedded_C-0d1117?style=for-the-badge&labelColor=0d1117&color=0d1117" alt="Embedded C"/>
<img src="https://img.shields.io/badge/C++-0d1117?style=for-the-badge&logo=cplusplus&logoColor=2de2b0&labelColor=0d1117&color=0d1117" alt="C++"/>
<img src="https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=2de2b0&labelColor=0d1117&color=0d1117" alt="Python"/>
</p>

<p><sub><b>Embedded Platforms</b></sub><br/>
<img src="https://img.shields.io/badge/STM32-0d1117?style=for-the-badge&logo=stmicroelectronics&logoColor=2de2b0&labelColor=0d1117&color=0d1117" alt="STM32"/>
<img src="https://img.shields.io/badge/ESP32-0d1117?style=for-the-badge&logo=espressif&logoColor=2de2b0&labelColor=0d1117&color=0d1117" alt="ESP32"/>
<img src="https://img.shields.io/badge/Raspberry_Pi_Pico-0d1117?style=for-the-badge&logo=raspberrypi&logoColor=2de2b0&labelColor=0d1117&color=0d1117" alt="Raspberry Pi Pico"/>
<img src="https://img.shields.io/badge/Arduino-0d1117?style=for-the-badge&logo=arduino&logoColor=2de2b0&labelColor=0d1117&color=0d1117" alt="Arduino"/>
</p>

<p><sub><b>Tools</b></sub><br/>
<img src="https://img.shields.io/badge/FreeRTOS-0d1117?style=for-the-badge&labelColor=0d1117&color=0d1117" alt="FreeRTOS"/>
<img src="https://img.shields.io/badge/MATLAB-0d1117?style=for-the-badge&labelColor=0d1117&color=0d1117" alt="MATLAB"/>
<img src="https://img.shields.io/badge/Simulink-0d1117?style=for-the-badge&labelColor=0d1117&color=0d1117" alt="Simulink"/>
<img src="https://img.shields.io/badge/STM32CubeIDE-0d1117?style=for-the-badge&labelColor=0d1117&color=0d1117" alt="STM32CubeIDE"/>
<img src="https://img.shields.io/badge/Git-0d1117?style=for-the-badge&logo=git&logoColor=2de2b0&labelColor=0d1117&color=0d1117" alt="Git"/>
<img src="https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=2de2b0&labelColor=0d1117&color=0d1117" alt="GitHub"/>
</p>

</div>

<div align="center"><img src="assets/h-projects.svg" alt="Featured Projects" width="100%"/></div>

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

### 📡 LoRa-Based V2V Collision Avoidance System
> **ESP32 · LoRa · GPS** · 2025–2026

<img src="assets/proj-v2v.svg" alt="LoRa V2V Collision Avoidance Block Diagram" width="100%"/>

A vehicle-to-vehicle prototype where each vehicle shares its GPS position over a LoRa wireless link, computes inter-vehicle distance, and raises a collision alert.

- **Wireless Link:** Real-time GPS position exchange over LoRa RF
- **Proximity Logic:** Inter-vehicle distance calculation and threshold alerts
- **Dual-Core RTOS:** Concurrent communication, distance, and alert tasks on ESP32

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💥 Airbag Management System
> **Embedded C · FreeRTOS · Interrupts · IPC** · 2025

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

### 🧠 Parkinson's Disease Patient Monitoring System
> **EMG · 6-Axis IMU · Digital Filtering** · 2024–2025

<img src="assets/proj-parkinsons.svg" alt="Parkinson's Monitoring Block Diagram" width="100%"/>

A wearable monitoring prototype that reads muscle (EMG) and motion (IMU) signals, filters out motion artifacts, and classifies symptoms in real time.

- **Biomedical Sensing:** Dual-modality EMG + 6-axis IMU acquisition
- **Signal Processing:** Digital filtering to suppress motion artifacts
- **Award:** 🏆 **1st Place**, State-Level Hackathon, Karnataka

</td>
<td width="50%" valign="top">

### 🔌 Square Wave Inverter Using MOSFET
> **MOSFET · DC–AC Conversion · TINA-TI** · 2024

<img src="assets/proj-inverter.svg" alt="Square Wave Inverter Block Diagram" width="100%"/>

A MOSFET-based DC–AC inverter, developed and simulated in TINA-TI, with the output waveform checked for stability.

- **Power Stage:** MOSFET-based DC–AC switching topology
- **Verification:** Simulation-validated output waveform stability

</td>
</tr>
</table>

<div align="center"><img src="assets/h-current-focus.svg" alt="Current Focus" width="100%"/></div>

- 🔧 Advanced STM32 (Timers, DMA, Communication)
- 🚗 Automotive Embedded: CAN, LIN, Diagnostics
- 🐧 Embedded Linux & Custom Device Drivers
- 🧠 Edge AI / TinyML on Microcontrollers
- 🔷 FPGA-based Signal Processing & AI Accelerators

<div align="center"><img src="assets/h-stats.svg" alt="Languages and activity" width="100%"/></div>

<div align="center">

<img src="assets/languages.svg" alt="Languages and activity" width="100%"/>

<br/>

<img src="https://github-readme-stats.vercel.app/api?username=joeljo777&show_icons=true&hide_border=false&count_private=true&include_all_commits=true&bg_color=0b0f15&title_color=2de2b0&icon_color=2de2b0&text_color=c9d1d9&border_color=e6edf3" height="165"/>
&nbsp;
<img src="https://streak-stats.demolab.com?user=joeljo777&hide_border=false&timezone=Asia/Kolkata&background=0b0f15&border=e6edf3&stroke=30363d&ring=2de2b0&fire=2de2b0&currStreakNum=2de2b0&sideNums=c9d1d9&currStreakLabel=2de2b0&sideLabels=8b949e&dates=8b949e&v=20261227" height="165"/>

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=joeljo777&bg_color=0b0f15&color=2de2b0&line=2de2b0&point=ffffff&area_color=2de2b0&area=true&hide_border=true" width="100%"/>

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=joeljo777&color=0e8a8a&style=flat-square&label=PROFILE+VIEWS)

</div>

<div align="center"><img src="assets/h-collaborate.svg" alt="Open to Collaborate" width="100%"/></div>

- 🔩 **Embedded Systems**: bare-metal or RTOS-based projects
- 🚗 **Automotive Embedded**: CAN, LIN, diagnostics
- 🤖 **Robotics**: control systems, sensor fusion, autonomy
- 🧠 **Edge AI / TinyML**: inference on constrained hardware
- 🔷 **FPGA Development**: digital design, hardware acceleration
- 🌐 **Open Source Embedded**: firmware libraries & drivers

<div align="center"><img src="assets/h-connect.svg" alt="Contacts" width="100%"/></div>

<div align="center">

<a href="https://linkedin.com/"><img src="https://img.shields.io/badge/LINKEDIN-0e8a8a?style=flat-square&logo=linkedin&logoColor=white" alt="LINKEDIN"/></a>
<a href="mailto:your@email.com"><img src="https://img.shields.io/badge/GMAIL-0e8a8a?style=flat-square&logo=gmail&logoColor=white" alt="GMAIL"/></a>
<a href="https://portfolio-joeljo777.vercel.app/"><img src="https://img.shields.io/badge/PORTFOLIO-0e8a8a?style=flat-square&logo=vercel&logoColor=white" alt="PORTFOLIO"/></a>
<a href="https://github.com/joeljo777"><img src="https://img.shields.io/badge/GITHUB-0e8a8a?style=flat-square&logo=github&logoColor=white" alt="GITHUB"/></a>

<br/><br/>

<img src="assets/footer.svg" alt="$ exit 0" width="100%"/>

</div>
