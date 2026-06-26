# Real-Time Smart Vehicle Parking System

**Edge AI · TinyML · ESP32-CAM · On-Device Inference**

---

## Problem Statement

Traditional parking management relies on cloud connectivity or manual monitoring. In environments with unreliable networks or latency-sensitive requirements, cloud-dependent systems fail. This project eliminates that dependency entirely by pushing inference to the edge.

## Solution

A standalone embedded vision system that classifies parking slot occupancy in real time using a CNN model running **directly on the ESP32-CAM microcontroller** — no cloud, no server, no external dependencies.

## Architecture

```
Camera (ESP32-CAM)
       ↓
Image Capture (JPEG)
       ↓
Quantized CNN Model (on-device)
       ↓
Inference: Occupied / Vacant
       ↓
Output (Serial / LED / Dashboard)
```

## Technical Specs

| Parameter | Value |
|---|---|
| Inference latency | ~16 ms |
| Peak RAM usage | 4 KB |
| Model accuracy | 100% (validation) |
| Deployment | On-device (no cloud) |
| Framework | Edge Impulse + TinyML |

## Dataset

- Custom image dataset of parking slots
- Classes: `occupied`, `vacant`
- Captured under varying lighting and environmental conditions
- Trained and optimized on Edge Impulse platform

## Key Design Decisions

**Why ESP32-CAM?** Low cost, integrated camera, sufficient compute for quantized models, and Wi-Fi capability for optional dashboard output.

**Why Edge Impulse?** Provides the full MLOps pipeline — data labeling, model training, quantization, and embedded SDK export — without needing manual TensorFlow Lite integration.

**Why on-device?** Reliability. A parking system in a basement or factory has no guarantee of network access. On-device inference means zero dependency on external infrastructure.

## Stack

- **Hardware:** ESP32-CAM
- **ML Platform:** Edge Impulse
- **Model Type:** Quantized CNN (TinyML)
- **IDE:** Arduino IDE
- **PCB Design:** EasyEDA
- **Language:** C (Arduino framework)

## Results

- 100% validation accuracy on test dataset
- Robust performance under varying lighting conditions
- ~16 ms latency enables near-real-time slot monitoring
- 4 KB RAM footprint — fits comfortably within ESP32's constraints

## Files

```
smart-parking-system/
├── README.md
├── src/
│   └── parking_inference.ino      # Main Arduino sketch
├── model/
│   └── ei-model/                  # Edge Impulse exported library
├── dataset/
│   └── sample_images/             # Sample labeled images
└── docs/
    └── system_diagram.png
```

## How to Run

1. Clone this repository
2. Open `src/parking_inference.ino` in Arduino IDE
3. Import the Edge Impulse library from `model/ei-model/`
4. Select board: `AI Thinker ESP32-CAM`
5. Flash and open Serial Monitor at 115200 baud

---

*Part of [Puralasetti Varun's Portfolio](../README.md)*
