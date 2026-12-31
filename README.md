# STM32 Nucleo-L152RE Modbus Remote I/O PCB (4-Layer)

## Overview

This project is an **industrial-style Remote I/O module** built around an **STM32 Nucleo-L152RE** microcontroller board and **Modbus RTU over RS-485** communication. It is designed to collect field sensor data, control external actuators/loads, and integrate with automation hosts such as PLCs, SCADA/HMI systems, or PC test scripts.

**Purpose:** Developed an initial PCB layout 4 layer intended to follow industrial design practices including creepage/clearance spacing, galvanic isolation zones, ground plane partitioning, and EMC/ESD protection placement for improved noise immunity. The layout is currently a draft and has not undergone formal design review or hardware validation.


## Schematic Architecture

| Page | Sheet Name | Description |
| :--- | :--- | :--- |
| Page 1 | `IO_device` | Top-level block diagram (root sheet) connecting all sub-sheets |
| Page 2 | `AO` | Analog Output stage (**0–20 mA**) |
| Page 3 | `DO` | Digital Output stage (**max 14 V DC**) |
| Page 4 | `AI` | Analog Input stage (**0–20 mA** with **SPI** output to MCU) |
| Page 5 | `DI` | Digital Input stage (**Low: 0 V**, **High: 24 V**) |
| Page 6 | `CPU` | **STM32 Nucleo-L152RE** interface sheet |
| Page 7 | `Power` | **USB Type-C 5 V** input converted to **3.3 V**, **+12 V**, and **-12 V** rails |
| Page 8 | `Communication` | **RS-485** interface for Modbus RTU communication |

**AO**
![AO](./img/2026-12-29_202056.png)

**DO**
![DO](./img/2026-12-29_202642.png)

**AI**
![AI](./img/2026-12-29_202809.png)

**DI**
![DI](./img/2026-12-29_203022.png)

**CPU**
![CPU](./img/2026-12-29_203115.png)

**Power**
![power](./img/2026-12-29_204649.png)

**Communication**
![Communication](./img/2026-12-29_204805.png)

## PCB

![PCB](./img/2026-12-29_211105.png)

**Top view**
![Top](./img/2026-12-29_211210.png)

**Bottom view**
![Bottom](./img/2026-12-29_211308.png)

**Rules Checker**

![Checker](./img/2026-12-29_211646.png)
These errors are clearance violations caused by the Default netclass requiring a 0.2 mm clearance, whereas the actual spacing on the board is 0.15 mm. They are generally not critical, PCB manufacturer supports 0.15 mm spacing and there is no solder-bridge or high-voltage risk.

## Design Notes

- **Power budget:** Generating ±12 V rails from a 5 V USB Type-C input requires careful current budgeting, decoupling, and switching noise control.
- **Signal integrity & protection:** Consider optical isolation, TVS diodes/VDR resistor to avoid ESD.
- **Suggested Repository Structure:**
  - `pcb/` or `kicad/` — Schematic, 4-layer layout, footprints, and symbols
  - `docs/` — Block diagrams, pinouts, Modbus register map, BOM, and test notes
  - `firmware/` — STM32 firmware and Modbus test scripts

## Project Status

- [x] Complete and verify 8-page schematic (ERC/DRC)
- [x] Review power budget for 3.3 V and ±12 V rails
- [x] Complete 4-layer PCB layout, ground planes, and clearances
- [ ] Generate Gerber/BOM files for fabrication
- [ ] Bring-up and test AI/AO/DI/DO and RS-485 Modbus communication
