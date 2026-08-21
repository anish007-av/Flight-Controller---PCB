# Flight Controller PCB

A learning-focused flight controller PCB designed and developed using KiCad, with an STM32 microcontroller as the primary processing unit.

## Overview

This project covers the complete PCB development process, from schematic design and component selection to PCB layout, routing, grounding, design-rule checking, and 3D verification.

## Key Features

- STM32-based flight controller architecture
- ICM-20602 IMU for inertial sensing
- u-blox SAM-M10Q GPS module
- LM2596-based buck converter for power regulation
- AMS1117-3.3V linear regulator
- SWD programming/debugging interface
- Four PWM test points
- 4S LiPo battery input
- Dedicated ground copper zones
- Two-layer PCB design

## Design Workflow

1. Schematic Design
2. Component and Footprint Selection
3. PCB Component Placement
4. Power and Ground Routing
5. Signal Routing
6. Copper Zone Implementation
7. Design Rule Check (DRC)
8. 3D PCB Verification

## Tools Used

- KiCad
- STM32
- ICM-20602
- SAM-M10Q GPS
- LM2596
- AMS1117-3.3V

## PCB Preview

![Flight Controller PCB](FLIGHT_CONTROLLER_PCB.png)

## Project Status

This is an educational prototype developed to gain practical experience in PCB design, embedded systems, and flight-controller hardware architecture.

The PCB has not yet been manufactured or flight-tested. Further electrical, thermal, EMI/EMC, and hardware validation would be required before deployment in an operational flight system.
