# 77 GHz Rectangular Microstrip Patch Antenna Design Using CST Studio Suite

## Overview

This repository contains the design and simulation of a **77 GHz rectangular microstrip patch antenna** using **CST Studio Suite 2025**.

The objective of this project is to investigate the effect of **substrate thickness** on the antenna's impedance matching and overall response. Three different substrate thicknesses were simulated while keeping the dielectric material and operating frequency fixed.

---

## Software Used

- CST Studio Suite 2025
- Time Domain Solver
- Waveguide Port Excitation

---

## Antenna Specifications

| Parameter | Value |
|-----------|---------|
| Operating Frequency | 77 GHz |
| Antenna Type | Rectangular Microstrip Patch |
| Feeding Technique | Microstrip Line Feed |
| Excitation | Waveguide Port |
| Dielectric Material | Rogers RT/Duroid 5880 |
| Relative Permittivity (εr) | 2.2 |
| Loss Tangent | 0.0009 |

---

## Objective

The purpose of this work is to study how substrate thickness influences:

- Return Loss (S11)
- Resonant Frequency
- Impedance Matching
- Radiation Characteristics

---

## Simulated Cases

The following substrate thicknesses were analyzed:

- 0.254 mm
- 0.508 mm
- 0.787 mm

For each design, the following results are included:

- 3D Geometry
- Far-Field Setup
- S11 (Return Loss)

---

## Results

### Substrate Thickness = 0.254 mm

**Included Files**

- Component 3D View
- Farfield Setup
- S11 Return Loss

---

### Substrate Thickness = 0.508 mm

**Included Files**

- Component 3D View
- Farfield Setup
- S11 Return Loss

---

### Substrate Thickness = 0.787 mm

**Included Files**

- Component 3D View
- Farfield Setup
- S11 Return Loss

---

## Project Structure

```
77GHz-Patch-Antenna
│
├── README.md
│
├── 0.254 mm
│   ├── Component_3D_View.png
│   ├── Farfield_Setup.png
│   └── S11_Return_Loss.png
│
├── 0.508 mm
│   ├── Component_3D_View.png
│   ├── Farfield_Setup.png
│   └── S11_Return_Loss.png
│
└── 0.787 mm
    ├── Component_3D_View.png
    ├── Farfield_Setup.png
    └── S11_Return_Loss.png
```

---

## Notes

- Patch dimensions were calculated using standard microstrip antenna design equations for 77 GHz.
- The antenna geometry was modeled in CST Studio Suite.
- Waveguide port excitation was used for simulation.
- Rogers RT/Duroid 5880 was selected due to its low dielectric loss at millimeter-wave frequencies.

---

## Future Work

Possible improvements include:

- Feed optimization for improved impedance matching.
- Bandwidth enhancement techniques.
- Parametric optimization.
- Gain and efficiency optimization.
- Fabrication and experimental validation.

---

## Author

**Ritesh Pahari**

Electrical Engineering Undergraduate

IIT Ropar
