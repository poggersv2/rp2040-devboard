# RP2040 Devboard
A raspberry pi pico inspired devboard built around the RP2040 and designed in KiCad.
Made as part of Hack Club Fabricate!
 
![Front 3D view of the board](docs/readme/imgs/front-3d-view.png)
![Back 3D view of the board](docs/readme/imgs/back-3d-view.png)
 
## Features
- 2 MB QSPI flash (W25Q16JV) (couldn't fit the 16MB version 😭)
- USB-C (micro usb is bad)
- Full power protection: AP2112K 3.3 V regulator, polyfuse and Schottky diode, ESD protection (USBLC6-2SC6)
- WS2812B RGB LED with a 5 V level shifter
- BOOTSEL and reset buttons
 
## Schematic
 
![Schematic](docs/readme/imgs/schematic.png)
 
## PCB
 
![PCB layout](docs/readme/imgs/pcb.png)
 
## File structure
 
| Path | Contents |
|---|---|
| `rp2040.kicad_pro` | KiCad project (open this) |
| `rp2040.kicad_sch` | Schematic |
| `rp2040.kicad_pcb` | PCB |
| `rp2040.kicad_dru` | Custom design rules |
| `rp2040.pretty/`, `EasyEDA.pretty/` | Footprints |
| `*.kicad_sym` | Schematic symbols |
| `EasyEDA.3dshapes/` | 3D models |
| `production/` | Manufacturing files |
| `BOM.csv` | Bill of materials |
| `LCSC_CART.csv` | LCSC shopping list |
| `JOURNAL.md` | Fabricate journal |
| `docs/` | Docs, .md assets and references |
 