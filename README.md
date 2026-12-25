# Portable Weather Data Logger

> **In development (2026 - present).** Two-board portable weather station: STM32, SX1262 868 MHz radio, CAN, USB-C and solar charging. Schematics and 4-layer PCB layouts of both boards are finished (DRC: 0 violations) and the manufacturing package is ready. The boards have not been built or tested yet.

Two-board portable weather station designed in Altium Designer.

| Board | Role | MCU | Main parts | Link |
|---|---|---|---|---|
| A | Control node | STM32F105R8T6 | Header for an Olimex MOD-LCD2.8RTP touchscreen, microSD logging, CAN | SX1262 868 MHz radio + CAN |
| B | Sensor node | STM32G474RET6 | SHT40, BME280, SCD41, Si1133, LSM6DSOX, SM351LT, 8 MB flash, aspiration fan output | SX1262 868 MHz radio + CAN |

Both boards: USB-C + solar charging (MCP73831, BQ24210), BQ29700 battery protection, TPS63021 3.3 V buck-boost. Board B also has a TPS61023 5 V boost and a CR2032 RTC backup.

## PCB

**Board A** (top, bottom)

![Board A, top and bottom](docs/img/A_board_render.png)

**Board B** (top, bottom)

![Board B, top and bottom](docs/img/B_board_render.png)

| | Board A | Board B |
|---|---|---|
| Size | 80.14 × 60 mm | 80 × 60 mm |
| Components on the PCB | 144 | 183 |
| Stack-up | 4 layers, 1.6 mm, JLC04161H-7628 | 4 layers, 1.6 mm, JLC04161H-7628 |
| RF line | 50 Ω, 0.347 mm | 50 Ω, 0.35 mm |
| USB pair | 90 Ω, 0.23 / 0.15 mm | 95 Ω, 0.20 / 0.15 mm |
| CAN pair | 116 Ω, 0.20 / 0.38 mm | 112 Ω, 0.25 / 0.65 mm |
| Altium DRC (2026-12-23) | 0 violations, 0 warnings | 0 violations, 0 warnings |
| JLCDFM "Danger" items | 0 | 4 (0.6 mm USB-C slots, [justified](dr2/B/S17_B_JLCDFM_slot_pagrindimas.pdf)) |

## Highlights

- Two separate, complete Altium Designer projects, one per board
- Offline-first design: data is collected in the field, stored on microSD and exported over USB, with no network required
- Long-range 868 MHz radio link (SX1262) between the boards, with a calculated matching network and controlled-impedance RF line; RF tuning planned with a NanoVNA
- Battery-powered field units: USB-C and solar charging, battery protection, 3.3 V buck-boost rail
- Fan output on the sensor node for adaptive aspiration, meant to run only when solar irradiance and wind make temperature readings unreliable
- Documented design process: calculations, schematic PDFs, impedance reports, DRC and DFM reports, change logs

## Documentation

- [Board A schematics (PDF)](docs/A%20board%20PDF.pdf) - exported 2026-12-12; C51-C53 (100 nF) were added later and are only in the Altium files
- [Board B schematics (PDF)](docs/B%20board%20PDF.pdf)
- [DR1 calculations (EN)](dr1/DR1_Calculations_EN.pdf), [DR2 calculations (LT)](dr2/S17_skaiciavimai.pdf)
- [Manufacturing package: Gerber, drill, BOM, pick and place, DRC, DFM](dr2/README.md)
- BOM: [board A](dr2/A/BOM_A_DR2.xlsx), [board B](dr2/B/BOM_B_DR2.xlsx)

## Project status

| Stage | Status | Date |
|---|---|---|
| Block diagrams (A, B) | ✅ Done | 2026-11-02 |
| Schematics (A, B) | ✅ Done | 2026-12-12 |
| DR1 - schematic review | ✅ Package updated after the review remarks | 2026-12-12 |
| PCB layout - board A | ✅ Done (DRC 0/0) | 2026-12-23 |
| PCB layout - board B | ✅ Done (DRC 0/0) | 2026-12-23 |
| DR2 - manufacturing package: Gerber X2, drill, CPL, BOM, DFM | ✅ Ready, final review pending | 2026-12-23 |
| Fabrication + assembly (JLCPCB) | ⬜ Not started | |
| Bring-up, RF tuning (NanoVNA), firmware | ⬜ Not started | |

Legend: ✅ done · ⏳ in progress · ⬜ not started

## Open items

- [ ] Order with "Epoxy filled & capped" vias (there are vias in SMD pads) and impedance control
- [ ] Do not assemble the RF tuning positions: A C31, C33; B C34, C37
- [ ] Hand-solder BT1 (Keystone 3034) on the bottom of board B
- [ ] Solar module: 5 V class, V<sub>oc</sub> ≤ 6.2 V (proposed WSL Solar 5V 1W)
- [ ] Measure the leakage of the VBAT TVS (SMAJ5.0CA: A D8, B D7) at 4.2 V

## Repository structure

```
A_board/   Altium project - control node
B_board/   Altium project - sensor node
docs/      Schematic PDFs, board images
bom/       Early BOM draft (superseded, see dr2/)
dr1/       Design Review 1 - calculations
dr2/       Design Review 2 - fabrication package (A, B)
```

## License

Copyright (c) 2026 Rafdigo. All rights reserved. See [LICENSE](LICENSE).
