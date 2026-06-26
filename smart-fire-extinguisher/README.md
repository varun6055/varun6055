# Smart Fire Extinguisher

**IoT · Safety Systems · Autonomous Detection · Embedded C**

---

## Overview

An autonomous fire detection and suppression system using multi-sensor fusion (smoke, temperature, flame). Continuously monitors the environment and triggers protective actions automatically when hazard thresholds are exceeded.

## Sensor Fusion Logic

```
Smoke Sensor ──┐
               ├──→ Microcontroller → Decision Logic
Temp Sensor  ──┤         ↓
               │   Threshold Check
Flame Sensor ──┘         ↓
                   ┌─────────────┐
                   │  Alarm ON   │
                   │  Cooling ON │
                   │  Shutdown   │
                   └─────────────┘
```

## Detection Thresholds

| Sensor | Trigger Condition |
|---|---|
| Smoke sensor | Particle density > threshold (ppm) |
| Temperature sensor | Temperature > safe limit (°C) |
| Flame sensor | IR radiation detected in flame spectrum |

All three sensors contribute to the decision — reducing false positives by requiring corroborating signals.

## Protective Actions

1. **Alarm activation** — audible/visual alert
2. **Cooling system trigger** — suppression mechanism activated
3. **Equipment shutdown** — prevents damage escalation
4. **Status display** — real-time temperature and system state on display/serial output

## Components

| Component | Role |
|---|---|
| Microcontroller | Central controller |
| MQ-2 Smoke Sensor | Detects smoke/gas |
| LM35 Temperature Sensor | Measures ambient temperature |
| Flame Sensor Module | Detects open flame via IR |
| Relay Module | Switches suppression system |
| LCD/Display | Status readout |
| Buzzer + LED | Alert output |

## Stack

`Embedded C` · `MQ-2 Smoke Sensor` · `LM35 Temp Sensor` · `Flame Sensor` · `Relay Module` · `Microcontroller`

---

*Part of [Puralasetti Varun's Portfolio](../README.md)*
