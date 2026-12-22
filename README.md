# Single Axis Stepper Motor Driver Board

A compact 2-layer KiCad board that drives one stepper motor from a **12 V** supply using a plug-in **DRV8825** module, controlled by an **ESP32-WROOM-32E**. Built for Fablab-style prototyping: limit-switch inputs, microstepping jumpers, UART, and an expansion header are all broken out.

| Top | Bottom |
| --- | --- |
| ![Top](docs/psadithyan_top.png) | ![Bottom](docs/psadithyan_bottom.png) |

## Features

- ESP32-WROOM-32E controller with RESET and BOOT buttons and a UART programming header
- DRV8825 stepper driver on 2 x 8-pin sockets (swap or replace the module easily)
- 12 V input through a JST-XH connector, with 3 A fuse (F1), SMBJ15A TVS diode (D1) and a P-MOSFET (Q1) in the input path
- On-board 3.3 V buck regulator (AP63203, U1) for the ESP32
- Microstep selection via M0/M1/M2 jumpers (JP1-JP3)
- Two limit-switch inputs (LIM1/LIM2), 6-pin expansion header, status LED
- Test points for +12V, +3V3, GND, STEP, DIR
- Logic ground and power ground joined at a single point (net tie NT1)
- 42.4 x 77.1 mm, 2 layers, 4 mounting holes

## Repository layout

| Folder | Contents |
| --- | --- |
| `kicad/` | KiCad 9 project: schematic, PCB, project file |
| `fabrication/` | Gerbers (`gerbers/` and `psadithyan_gerbers.zip`), BOM (`psadithyan_bom.csv`) |
| `docs/` | Schematic and PCB PDFs, top/bottom renders |
| `reports/` | ERC and DRC reports |

## Connectors

| Ref | Function |
| --- | --- |
| J1 | 12 V input (JST XH, 2-pin, + / -) |
| J2 | UART: GND / TX / RX |
| J3, J4 | DRV8825 module sockets (2 x 8 pin) |
| J5 | Motor: A1, A2, B1, B2 |
| J6, J7 | Limit switches 1 and 2 |
| J8 | Expansion (6-pin) |
| JP1-JP3 | Microstep M0 / M1 / M2 |

Pin-by-pin ESP32 assignments are in `docs/psadithyan_schematic.pdf` (nets `DRV_STEP`, `DRV_DIR`, `DRV_EN`, `DRV_FAULT`, `LIM1`, `LIM2`, `SDA`, `SCL`, `UART_TX/RX`).

## Hardware stack

| Part | Role |
| --- | --- |
| ESP32-WROOM-32E | Controller (Wi-Fi/BT) |
| DRV8825 module | Stepper driver |
| AP63203WU-7 + 4.7 uH | 12 V to 3.3 V buck |
| SMBJ15A, 3 A fuse, DMP3056L | Input protection |

Full list: [`fabrication/psadithyan_bom.csv`](fabrication/psadithyan_bom.csv).

## Before you power it

1. **Set the DRV8825 current limit (Vref) before connecting the motor.** Wrong Vref can overheat the driver or motor.
2. Limit switches are wired normally-closed to GND (pin low = closed).
3. A jumper on M0/M1/M2 sets that pin high; no jumpers = full step.
4. Add a heatsink to the DRV8825 for currents above about 1 A.
5. Do not exceed the DRV8825 ratings (8.2-45 V, 2.5 A peak with cooling) or the 15 V TVS clamp on this board's input.

## Fabrication

Upload `fabrication/psadithyan_gerbers.zip` to your PCB fab (2-layer, 1.6 mm). The drill map is `fabrication/gerbers/psadithyan-drl_map.pdf`.

## Design status

- ERC: 0 errors, 0 warnings
- DRC: 0 errors; 1 warning (ESP32 footprint is a local copy that differs from the KiCad library)
- Hardware: not yet tested on a physical board

## License

MIT. See [LICENSE](LICENSE).
