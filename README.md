# Isolated Half-Bridge Motor Driver

An isolated, high-current half-bridge motor driver designed in **KiCad 10** (`44.1 mm × 62.65 mm`, 2-layer PCB) featuring optical isolation, bootstrapped high/low-side MOSFET gate drive, and bidirectional shunt current sensing.

<p align="center">
  <img src="Docs/images/pcb-iso.png" alt="3D Isometric View" width="85%" />
  <br />
  <em>Isometric 3D view of the assembled 2-layer PCB</em>
</p>

| Top 3D View | Bottom 3D View |
| :---: | :---: |
| ![Top 3D View](Docs/images/pcb-top.png) | ![Bottom 3D View](Docs/images/pcb-bottom.png) |
| *Top side (`F.Cu` / `F.SilkS`)* | *Bottom side (`B.Cu` / `B.SilkS`: "Designed by SAIESH")* |

---

## Key Features

- **Half-Bridge Power Stage**: Dual **IRFZ44N** (55 V, 49 A) N-channel MOSFETs (`Q1`, `Q2`) with `22 Ω` gate resistors (`R13`, `R14`) and `1000 µF` bulk DC-link capacitance (`C10`).
- **Gate Driver & Bootstrap**: **IR2101** high/low-side gate driver (`U8`) with **1N5819** Schottky bootstrap diode (`D3`) and `1 µF` / `0.1 µF` bootstrap/supply decoupling (`C3`, `C4`, `C7`).
- **Optical Isolation**: Dual **6N137** high-speed 10 MBd logic optocouplers (`U4`, `U11`) isolating the `3.3 V` logic inputs (`J3`) from the power stage.
- **Bidirectional Current Sensing**: `2 mΩ` (`R002`, 4020 shunt `R19`) low-side current sense resistor paired with an **AD8418** (20 V/V, `U1`) current sense amplifier and **LMH6611** (`U2`) `1.65 V` mid-rail reference buffer, output on `J4`.
- **On-Board Power Regulation**: **AMS1117-5.0** (`U6`) and **AMS1117-3.3** (`U5`) LDO regulators powered from `+BATT` (`J1`).

---

## Repository Structure

```text
├── motor driver.kicad_pro          # KiCad 10 project file
├── motor driver.kicad_sch          # Schematic (MPN, Manufacturer, LCSC, Datasheet fields populated)
├── motor driver.kicad_pcb          # 2-layer PCB (44.1 x 62.65 mm, B.SilkS: "Designed by SAIESH")
├── sym-lib-table                   # Project-local symbol library table
├── fp-lib-table                    # Project-local footprint library table
├── libs/
│   ├── symbols/                    # Local KiCad symbol libraries (motor_driver.kicad_sym, IRFZ44N.kicad_sym)
│   ├── footprints/                 # Local KiCad footprint library (motor_driver.pretty/)
│   └── 3dmodels/                   # Local STEP 3D models linked via ${KIPRJMOD}/libs/3dmodels/
├── datasheets/                     # Datasheets for all 25 BOM line items (15 PDFs)
├── manufacturing/
│   ├── gerbers/                    # Gerber X2 fabrication files
│   ├── drill/                      # Excellon drill & map files
│   ├── cpl/                        # Pick-and-place CPL (motor_driver-pos.csv)
│   ├── bom/                        # Grouped BOM with MPN/LCSC fields (motor_driver-bom.csv)
│   └── motor_driver-gerbers.zip    # Ready-to-upload Gerber + drill archive
└── Docs/
    ├── images/                     # 3D PCB renders (pcb-top.png, pcb-bottom.png, pcb-iso.png)
    └── Readme.md                   # Detailed architecture & BOM notes
```

---

## Verification Summary

- **ERC**: `0` errors, `1` pre-existing warning (`multiple_net_names` on `GND` / `p-`).
- **DRC**: `0` unconnected items (`100%` routed); `7` pre-existing `schematic_parity` errors from 4 unannotated `REF**` M3 mounting holes; `28` pre-existing warnings preserved without altering original routing or placement.
- **3D Models**: `43 / 46` components linked to local STEP models (`J1`, `J2`, `J3` terminal block STEP models not included in KiCad 10 stock libraries).

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the full text.

*Designed by SAIESH*
