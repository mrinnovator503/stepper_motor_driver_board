# psadithyan — Single Axis Stepper Motor Driver Board

Single-axis stepper motor driver board built around the **DRV8825** driver, designed in KiCad.

## Repository layout

| Folder | Contents |
|---|---|
| `kicad/` | KiCad project — schematic (`.kicad_sch`), PCB (`.kicad_pcb`), project file (`.kicad_pro`) |
| `fabrication/` | Gerber files (individual + `psadithyan_gerbers.zip`) and BOM (`psadithyan_bom.csv`) |
| `reports/` | ERC / DRC reports — **0 errors, 0 warnings** |
| `docs/` | Schematic & PCB PDFs, top/bottom board renders |

## Board overview

- **J1** — 12 V input (JST XH, 2-pin)
- **J2** — UART header (3-pin, 2.54 mm)
- **J3 / J4** — DRV8825 carrier sockets (2 × 8-pin)
- **J5** — Motor output (4-pin, 2.54 mm)
- Protection: 3 A fuse (F1) + SMBJ15A TVS (D1), status LED (D2)
- Bulk/decoupling: 47 µF/35 V input cap, 10 µF/35 V, 22 µF/16 V rails, 100 nF ceramics

## Fabrication

Send `fabrication/psadithyan_gerbers.zip` to your PCB fab. Drill map: `fabrication/gerbers/psadithyan-drl_map.pdf`.
