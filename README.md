# 28T CMOS Full Adder

A full-custom 1-bit Static CMOS Full Adder implemented using a 28-transistor (28T) topology in a 90nm CMOS process.

The project covers the complete custom IC design flow:

- Transistor-level schematic design
- Full-custom layout implementation
- DRC verification
- LVS verification
- Post-layout parasitic extraction
- Post-layout simulation and performance analysis

---

## Project Overview

| Item | Description |
|--------|------------|
| Circuit | 1-bit Full Adder |
| Topology | Static CMOS (28T) |
| Technology | 90nm CMOS |
| Design Style | Full-Custom |
| Verification | DRC + LVS |
| Simulation | Pre-layout & Post-layout |

---

## Design Flow

### 1. Schematic Design

- Designed transistor-level 28T Full Adder
- Balanced pull-up and pull-down network sizing
- Functional verification through transient simulation

![Schematic](Schematic/schematic.png)

---

### 2. Layout Design

- Full-custom manual layout
- Proper transistor matching
- Well taps and routing optimization

![Layout](Layout/layout.png)

---

### 3. Physical Verification

#### DRC

- Passed all design-rule checks

![DRC](Layout/drc.png)

#### LVS

- Layout matched schematic successfully

![LVS](Layout/lvs.png)

---

### 4. Post-Layout Simulation

Parasitic RC extraction was performed and the extracted view was simulated to evaluate realistic circuit performance.

![Waveform](Simulation/waveform.png)

---

## Results

| Metric | Value |
|----------|----------|
| DRC | Clean |
| LVS | Clean |
| Supply Voltage | X V |
| Load Capacitance | X fF |
| Propagation Delay | X ps |
| Dynamic Power | X μW |

---

## Repository Structure

```text
Full-Adder-28T-CMOS/
│
├── README.md
├── Report/
│   └── Report.pdf
├── Layout/
│   ├── layout.png
│   ├── drc.png
│   └── lvs.png
├── Schematic/
│   └── schematic.png
├── Simulation/
│   ├── waveform.png
│   └── delay.png
└── Cadence/
```

---

## Tools Used

- Synopsys Custom Compiler
- Synopsys PrimeWave
- IC Validator (DRC/LVS)
- 90nm CMOS PDK

---

## Author

Khánh Duy

Electronics & Telecommunications Engineering  
University of Science - VNUHCM

Interested in:
- Analog IC Design
- Mixed-Signal IC Design
- Full-Custom Layout
