# 16-bit RISC Processor

**Verilog HDL · Digital Design · RTL · Xilinx Vivado**

---

## Overview

A fully functional 16-bit Reduced Instruction Set Computer (RISC) processor designed and simulated from scratch using Verilog HDL. Verified through timing waveform simulation in Xilinx Vivado.

## Processor Architecture

```
          ┌─────────────┐
          │  Instruction │
          │    Memory    │
          └──────┬───────┘
                 ↓
         ┌───────────────┐
         │    Program    │
         │    Counter    │
         └──────┬────────┘
                ↓
        ┌────────────────┐
        │   Instruction  │
        │    Decoder     │
        └──┬──────────┬──┘
           ↓          ↓
    ┌──────────┐  ┌──────────┐
    │ Register │  │ Control  │
    │   File   │  │  Unit    │
    └────┬─────┘  └────┬─────┘
         ↓             ↓
         └──────┬───────┘
                ↓
         ┌──────────────┐
         │     ALU      │
         └──────────────┘
```

## Components Implemented

| Module | Description |
|---|---|
| `ALU` | Arithmetic and logical operations (ADD, SUB, AND, OR, XOR, SHL, SHR) |
| `Control Unit` | Decodes opcodes and generates control signals |
| `Instruction Decoder` | Parses 16-bit instruction words |
| `Register File` | 8 general-purpose 16-bit registers |
| `Program Counter` | Sequential and branch-controlled PC |
| `Data Memory` | Read/write memory interface |

## Instruction Set

Supports three instruction categories:
- **Arithmetic:** ADD, SUB, MUL
- **Logical:** AND, OR, XOR, NOT, SHL, SHR
- **Data Transfer:** LOAD, STORE, MOV

## Instruction Format (16-bit)

```
[15:12] Opcode (4 bits)
[11:8]  Destination Register (4 bits)
[7:4]   Source Register 1 (4 bits)
[3:0]   Source Register 2 / Immediate (4 bits)
```

## Verification

- Timing waveform simulation in Xilinx Vivado
- Test bench covers all instruction types
- Verified signal propagation and instruction execution across all test cases

## Files

```
16bit-risc-processor/
├── README.md
├── src/
│   ├── alu.v                  # Arithmetic Logic Unit
│   ├── control_unit.v         # Control Unit
│   ├── instruction_decoder.v  # Instruction Decoder
│   ├── register_file.v        # Register File
│   ├── program_counter.v      # Program Counter
│   └── risc_top.v             # Top-level module
├── testbench/
│   └── risc_tb.v              # Testbench
└── docs/
    └── waveform_screenshot.png
```

## How to Simulate

1. Open Xilinx Vivado
2. Create a new project and add all `.v` files from `src/`
3. Add `testbench/risc_tb.v` as the simulation source
4. Run Behavioral Simulation
5. Inspect timing waveforms

## Stack

`Verilog HDL` · `Xilinx Vivado` · `RTL Design` · `Digital Logic`

---

*Part of [Puralasetti Varun's Portfolio](../README.md)*
