@'
# LED Indicator PCB

A simple 5V DC LED indicator circuit designed using KiCad.

## Project Overview

This PCB contains three LED indicator branches connected in parallel. Each LED has its own 330Ω current-limiting resistor.

## PCB Specifications

| Specification | Details |
|---|---|
| Input Voltage | 5V DC |
| PCB Dimensions | 40mm × 35mm |
| Number of LEDs | 3 |
| Resistors | 3 × 330Ω |
| Input Connector | 2-pin terminal block |
| Design Software | KiCad |

## Components Used

- 1 × 2-pin terminal block
- 3 × 330Ω resistors
- 1 × Red LED
- 1 × Yellow LED
- 1 × Green LED

## PCB Design Preview

### 3D View
![PCB 3D View](Images/PCB_3D.png)

### PCB Layout
![PCB Layout](Images/PCB_Layout.png)

### Gerber Preview
![Gerber Preview](Images/Gerber_Preview.png)

## Design Validation

- PCB Design Rule Check (DRC): 0 violations
- Unconnected pads: 0
- Footprint errors: 0
- 3D PCB inspection completed
- Gerber and drill files generated and viewed

## Manufacturing Files

The `Gerber` folder contains the generated Gerber, drill, and job files for PCB manufacturing.

## Project Status

PCB design and manufacturing files are prepared. The physical PCB has not yet been manufactured or electrically tested.

## Software

- KiCad
'@ | Set-Content -Path README.md -Encoding UTF8
