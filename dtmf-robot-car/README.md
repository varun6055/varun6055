# DTMF-Based Control Robot Car

**Robotics · Embedded Systems · Remote Control · Microcontroller**

---

## Overview

A remotely controlled robotic vehicle driven by DTMF (Dual Tone Multi-Frequency) signals sent over a standard mobile phone call. The robot decodes keypad tones and translates them into directional motor commands — enabling long-distance, infrastructure-free control without line-of-sight.

## How It Works

```
User presses key on mobile phone
          ↓
DTMF tone transmitted over cellular call
          ↓
DTMF Decoder IC (MT8870) receives and decodes tone
          ↓
4-bit binary output → Microcontroller
          ↓
Microcontroller maps code → motor command
          ↓
Motor Driver (L293D) drives wheels
          ↓
Robot moves: Forward / Backward / Left / Right
```

## Key Mapping

| Key Pressed | Robot Action |
|---|---|
| `2` | Forward |
| `8` | Backward |
| `4` | Left |
| `6` | Right |
| `5` | Stop |

## Components

| Component | Role |
|---|---|
| Microcontroller (8051/AVR) | Central processing and command execution |
| DTMF Decoder (MT8870) | Decodes incoming tone to 4-bit binary |
| Motor Driver (L293D) | Controls DC motors for movement |
| DC Motors (x2) | Drive the wheels |
| Mobile phone module | Receives the cellular call |
| Chassis | Physical robot frame |

## Advantages over RF/Bluetooth

- No range limitation (works over cellular network — theoretically unlimited distance)
- No line-of-sight requirement
- No dedicated RF module needed
- Uses existing mobile phone infrastructure

## Stack

`C (Embedded)` · `DTMF Decoder IC` · `Microcontroller` · `L293D Motor Driver` · `DC Motors`

---

*Part of [Puralasetti Varun's Portfolio](../README.md)*
