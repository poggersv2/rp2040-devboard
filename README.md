# RP2040 Devboard
A raspberry pi pico inspired devboard built around the RP2040 and designed in KiCad.
Made as part of Hack Club Fabricate!
 
![Front 3D view of the board](docs/readme/imgs/front-3d-view.png)
![Back 3D view of the board](docs/readme/imgs/back-3d-view.png)
 
## **For the final, consolidated BOM, refer to BOM.csv!!**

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

**STEP file of the PCB can be found at [`production/3d/rp2040.step`](production/3d/rp2040.step)**
 
## File structure
 
| Path | Contents |
|---|---|
| `rp2040.kicad_pro` | KiCad project (open this) |
| `rp2040.kicad_sch` | Schematic |
| `rp2040.kicad_pcb` | PCB |
| `rp2040.kicad_dru` | Custom design rules |
| `rp2040.pretty/`, `EasyEDA.pretty/` | Footprint libraries |
| `Castellated_Pico_Pinout.kicad_sym` | Custom castellated edge pinout symbol |
| `EasyEDA.kicad_sym` | Symbols from EasyEDA |
| `EasyEDA.3dshapes/` | 3D models from EasyEDA |
| `bom/BOM.csv` | Final bill of materials, including everything |
| `bom/PARTS_BOM.csv` | Component parts list |
| `bom/LCSC_CART.csv` | LCSC shopping cart list |
| `production/` | Final manufacturing files for production |
| `docs/` | Images, .md assets and references |
| `JOURNAL.md` | Fabricate build journal |