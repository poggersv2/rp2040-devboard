---
title: "rp2040 devboard"
github: "https://github.com/poggersv2/rp2040-devboard"
description: "rp2040 devboard"
created_at: "2026-12-25"
total_time: "20h"
---

# December 23, 2026: Research and planning
 
I did some reserach on the RP2040 vs the RP2350, and chose the RP2040 because it was easier to design. I found alot of documentation, including an offical minimalistic guide by raspberry pi that explained design choice.

Then I got started with the schematic.
 
**Total time spent: 3h 0m**
 
# December 24, 2026: Power, USB and the schematic
 
The documentation used 8 decoupling caps for 3v3 and 3 for 1v1. Apparently USB needs a 27 ohm termination resistor to be impedance matched. I got started with the power circuitry which was just a polyfuse, Schottky diode and a linear regulator (and USBLC6-2SC6 for ESD protection). I aalso dded BOOTSEL and reset buttons, and a WS2812B with a 3v3 tp 5V level shifter because the neopixel required a 5V signal instead of the RP2040's 3v3 one.

**Total time spent: 4h 0m**