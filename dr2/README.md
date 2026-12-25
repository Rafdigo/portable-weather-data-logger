# Design Review 2 (DR2) - Fabrication Package

Manufacturing files of both boards, state of 2026-12-23. Documents are in Lithuanian.

| File (in `A/` and `B/`) | Contents |
|---|---|
| `x_Gerber_JLC.zip` | Gerber X2 and NC Drill (plated and non-plated holes in separate files) |
| `BOM_x_DR2.xlsx` | BOM with MPN and LCSC numbers; the `JLC x` sheet is the JLCPCB upload format |
| `x_PickPlace_DR2.csv` | Pick and place (mm) |
| `x_Gamybos_pastabos_DR2.pdf` | Manufacturing notes and order parameters |
| `x_DRC_ataskaita_DR2.html` | Altium DRC report |
| `x_JLCDFM.pdf` | JLCDFM report |
| `x_PCB_sluoksniai_DR2.pdf` | Layer prints, 2:1 |
| `x_Komponentu_isdestymas_DR2.pdf`, `S17_x_surinkimo_brezinys.pdf` | Placement and assembly drawings |
| `S17_x_testpoint_ataskaita.pdf` | Test points |
| `x_Board_Stack_Report_DR2.pdf`, `x_Impedansas_DR2.pdf` | Layer stack and impedance |
| `pakeitimu_zurnalas.xlsx` | Change log |

Common to both boards: `S17_skaiciavimai.pdf` / `.json` (calculations), `S17_RF_siauros_atkarpos.pdf` (impedance of the narrow RF sections at U3).

Board B only: `S17_B_JLCDFM_slot_pagrindimas.pdf` (why the 0.6 mm USB-C slots stay).
