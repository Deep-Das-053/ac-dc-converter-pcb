# AC-DC Converter PCB (Rev 1.0)

A compact, through-hole full-wave bridge rectifier and capacitive filter PCB designed to convert **9–12 V AC** from a step-down transformer into an unregulated **~11–16 V DC** output rated up to **1 A**.

> **⚠️ Safety Warning:** This board is designed **strictly for low-voltage AC input (9–12 V AC)** from a galvanically isolated step-down transformer. **Never** connect 230 V AC mains directly to `J1`. Always use a properly fused (250–500 mA, 250 V AC) and earth-bonded primary side on your transformer.

---

## Specifications

| Parameter | Specification |
| :--- | :--- |
| **Input Voltage** | 9–12 V AC (50 Hz, via isolated step-down transformer) |
| **Output Voltage** | ~11.3–15.6 V DC nominal (unregulated; up to ~18 V DC no-load at 12 V AC) |
| **Max Output Current** | 1 A (limited by `1N4007` bridge diodes) |
| **PCB Dimensions** | 95.0 × 39.0 mm |
| **Layer Stackup** | 2-Layer FR-4, 1.6 mm thickness, 1 oz copper |
| **Assembly Type** | 100% Through-Hole (THT) |

---

## Bill of Materials (PCB Only)

The full sourcing CSV is available in [`AC-DC Converter/Manufacturing/BOM/AC-DC Converter.csv`](AC-DC%20Converter/Manufacturing/BOM/AC-DC%20Converter.csv).

| Reference | Qty | Value / Part | Package / Footprint | Function |
| :--- | :---: | :--- | :--- | :--- |
| `C1` | 1 | 1000 µF, 25 V Electrolytic Capacitor | Radial, Ø10×16 mm, 5.0 mm pitch | DC smoothing / ripple filter |
| `D1–D4` | 4 | 1N4007 Rectifier Diode (1000 V, 1 A) | DO-41 Axial, 10.16 mm pitch | Full-wave bridge rectifier |
| `D5` | 1 | 5 mm Red LED | THT 5 mm, 2.54 mm pitch | DC power indicator |
| `J1, J2` | 2 | 2-Pin Screw Terminal Block | 5.0 / 5.08 mm pitch | AC Input (`J1`) & DC Output (`J2`) |
| `R1` | 1 | 10 kΩ, 1/4 W Resistor | Axial, 7.62 mm pitch | Capacitor bleeder resistor |
| `R2` | 1 | 2.2 kΩ, 1/4 W Resistor | Axial, 7.62 mm pitch | LED current-limiting resistor |

### Required Off-Board Hardware
* **Step-Down Transformer:** 230 V AC (50 Hz) to 0–12 V AC (or 12-0-12 V AC using one 12 V lead + 0 V center tap), 1 A, copper-wound.
* **Mains Protection:** ISI-marked 3-pin 6 A mains cord (≥ 0.75 mm²), 5×20 mm inline fuse holder, and 250–500 mA 250 V AC glass cartridge fuse on the Live primary wire.
* **Bench Testing Loads:** 100 Ω 5 W ceramic wirewound dummy-load resistors / 12 V brushed DC motor.

---
## Design Visuals

### 3D Model
![3D Render of AC-DC Converter PCB](AC-DC%20Converter/Images/AC-DC%20Converter.png)

### Schematic
![AC-DC Converter Schematic](AC-DC%20Converter/Images/Schematic.jpg)

### 2D PCB Layout
![AC-DC Converter 2D PCB Layout](AC-DC%20Converter/Images/PCB.png)

## Repository Structure

```text
├── AC-DC Converter/
│   ├── Images/                    # 3D render, schematic, and 2D PCB layout
│   ├── KiCad/                     # Schematic, project, and 2-layer PCB layout
│   └── Manufacturing/
│       ├── BOM/                   # PCB Bill of Materials (CSV)
│       └── Gerber and Drill Files/ # Verified fabrication archive (ZIP)
├── .gitignore
└── README.md
