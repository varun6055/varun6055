# Puralasetti Varun — Engineering Portfolio

**B.Tech ECE (Data Science) · SRM IST Kattankulathur · CGPA 8.84 · Graduating 2026**

📧 pv8005@srmist.edu.in · 📱 9848270172

---

## About Me

ECE engineer with a Data Science specialization, experienced in **embedded systems**, **edge AI**, **ML-based applications**, and **operational management** of real-world infrastructure projects (solar, telecom, EV battery systems).

I bridge the gap between hardware and software — I've built systems that run ML models on microcontrollers, designed RISC processors in Verilog, and coordinated field operations for multi-site infrastructure projects. I'm drawn to products that operate in demanding physical environments, where both reliability and intelligence matter.

> *Relevant to ATI Robotics: My work spans autonomous sensing systems, embedded deployment, energy infrastructure, and product-level documentation (DPRs, system specs, stakeholder reporting) — all directly applicable to AMR product development.*

---

## Projects

| Project | Domain | Key Tech |
|---|---|---|
| [Smart Vehicle Parking System](#1-real-time-smart-vehicle-parking-system) | Edge AI · Embedded | ESP32-CAM, TinyML, Edge Impulse, CNN |
| [Smart Energy Management System](#2-smart-energy-management-system) | IoT · Embedded | Embedded C, sensors, scheduling logic |
| [Movie Revenue Predictor](#3-movie-box-office-revenue-predictor) | ML · Data Science | Python, Random Forest, Pandas |
| [16-bit RISC Processor](#4-16-bit-risc-processor) | VLSI · Digital Design | Verilog HDL, Xilinx Vivado |
| [DTMF Robot Car](#5-dtmf-based-control-robot-car) | Robotics · Embedded | C, DTMF decoder, microcontroller |
| [Smart Fire Extinguisher](#6-smart-fire-extinguisher) | IoT · Safety Systems | Embedded C, flame/smoke/temp sensors |

---

## 1. Real-Time Smart Vehicle Parking System

**`Edge AI · TinyML · ESP32-CAM · Autonomous Sensing`**

→ [Project Folder](./smart-parking-system/)

### What it does
An on-device autonomous parking detection system. The ESP32-CAM captures images of parking slots; a quantized CNN model runs inference **directly on the microcontroller** — no cloud dependency — classifying each slot as occupied or vacant in real time.

### Why it matters (AMR context)
This is essentially a miniaturized perception system — the same design principle behind robot vision in constrained industrial environments. The focus on edge deployment, low-latency inference, and elimination of cloud dependency mirrors the reliability-first philosophy needed for factory-floor AMRs.

### Technical highlights
- Built custom image dataset of occupied/vacant parking slots
- Trained lightweight CNN on Edge Impulse with **100% validation accuracy**
- Deployed quantized model on ESP32-CAM microcontroller
- **~16 ms inference latency · 4 KB peak RAM usage**
- Handles varying lighting and environmental conditions

### Stack
`ESP32-CAM` · `Edge Impulse` · `TinyML` · `Arduino IDE` · `EasyEDA` · `C`

---

## 2. Smart Energy Management System

**`IoT · Embedded Systems · Renewable Energy Integration`**

→ [Project Folder](./smart-energy-management/)

### What it does
An embedded system that monitors energy consumption in real time, automatically adjusts equipment load, schedules usage during off-peak hours, and integrates renewable energy inputs (solar/wind).

### Why it matters (AMR context)
AMR fleets require intelligent power management — knowing when to charge, how to schedule tasks around battery life, and how to minimize downtime. This project reflects hands-on experience with exactly that class of problem in an industrial energy context.

### Technical highlights
- Real-time sensor data acquisition and processing
- Rule-based automation for load scheduling
- Renewable energy source integration logic
- Carbon emission reduction through intelligent scheduling

### Stack
`Embedded C` · `Microcontroller` · `Energy Sensors` · `Scheduling Logic`

---

## 3. Movie Box Office Revenue Predictor

**`Machine Learning · Data Science · Python`**

→ [Project Folder](./movie-revenue-predictor/) · [Live Notebook](#)

### What it does
ML model predicting box office revenue from input features (budget, popularity, vote count, rating, runtime, release month). Includes an interactive prediction interface that classifies predicted revenue into verdict categories.

### Technical highlights
- Data preprocessing and feature engineering with **Pandas & NumPy**
- Compared Linear Regression (R²: 0.66) vs **Random Forest Regressor (R²: 0.71)**
- Interactive CLI predictor: input parameters → revenue prediction → verdict (Blockbuster / Hit / Decent / Flop Risk)
- Trained on real TMDB movie dataset

### Relevance to product role
Building this project involved the full data-to-insight pipeline: raw data cleaning → feature selection → model training → user-facing interface. The same workflow applies to building data intelligence pipelines from AMR fleet telemetry.

### Stack
`Python` · `scikit-learn` · `Pandas` · `NumPy` · `Matplotlib` · `Jupyter Notebook`

---

## 4. 16-bit RISC Processor

**`VLSI · Digital Design · RTL`**

→ [Project Folder](./16bit-risc-processor/) · [Completion Certificate](#)

### What it does
Designed and simulated a 16-bit RISC processor from scratch in Verilog HDL on Xilinx Vivado. Implements a full instruction pipeline with ALU, control unit, instruction decoder, register file, and program counter.

### Technical highlights
- RTL-level architecture design
- Supports arithmetic, logical, and data transfer instruction sets
- Verified via timing waveform simulation in Vivado
- Confirmed accurate signal propagation and instruction execution across all test cases

### Stack
`Verilog HDL` · `Xilinx Vivado` · `RTL Design` · `Digital Logic`

---

## 5. DTMF-based Control Robot Car

**`Robotics · Embedded · Microcontroller`**

→ [Project Folder](./dtmf-robot-car/)

### What it does
A remotely controlled robotic vehicle driven by DTMF tones sent over a cellular call. The onboard DTMF decoder decodes keypad tones and passes commands to a microcontroller, which drives the motor controller to move the robot in four directions — over long distances, without line-of-sight.

### Why it matters (AMR context)
This is a direct introduction to mobile robotics: motor control, signal decoding, and remote command execution. It's a hardware-level foundation for understanding how AMRs receive and act on instructions.

### Stack
`C` · `DTMF Decoder IC` · `Microcontroller` · `Motor Driver` · `Mobile Network`

---

## 6. Smart Fire Extinguisher

**`IoT · Safety Systems · Embedded`**

→ [Project Folder](./smart-fire-extinguisher/)

### What it does
Autonomous fire detection and suppression system using smoke, temperature, and flame sensors. Continuously monitors the environment and triggers protective actions (alarms, cooling, shutdown) when thresholds are exceeded.

### Stack
`Embedded C` · `Smoke Sensor` · `Temperature Sensor` · `Flame Detector` · `Microcontroller`

---

## Experience

### Operations & Project Coordinator (Part-time)
**Vision Communication Systems** · Family Business — Solar, BSNL & Telecom Infrastructure

- Maintained **Daily Progress Reports (DPR)** tracking project milestones, resource utilization, and task completion across solar installation and BSNL infrastructure projects
- Coordinated field teams, monitored execution timelines, and resolved on-ground blockers to ensure project delivery
- Analyzed operational metrics to identify inefficiencies and surface actionable insights to stakeholders
- Managed vendor communications and client negotiations across multi-site infrastructure projects

> *This maps directly to ATI's product role requirements: DPR writing, data-driven decision-making, stakeholder communication, and field operations insight — at real scale.*

---

## Certifications

- **Virtual Internship – Embedded Systems** · Microchip (AICTE) · Feb 2025
- **Machine Learning Basics** · Udemy
- **Verilog HDL Fundamentals** · Udemy
- **Networking and Communication** · RTTC Hyderabad · Jul 2025

## Publication

- *Automation system using PIR, LDR and Temperature sensors with Arduino* · IJCRT · Jul 2025

---

## Skills

**Programming:** Python, C  
**Hardware:** Verilog HDL, Circuit Design, Digital Electronics, Networking & Communication  
**ML/Data:** scikit-learn, Pandas, NumPy, Edge Impulse, TinyML  
**Tools:** Xilinx Vivado, Arduino IDE, EasyEDA, Jupyter Notebook  
**Languages:** English (Professional), Hindi (Professional), Telugu (Native), Tamil (Limited)

---

*Built with purpose. Designed for reliability.*
