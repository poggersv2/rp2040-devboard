---
title: "rp2040 devboard"
github: "https://github.com/poggersv2/rp2040-devboard"
description: "rp2040 devboard"
created_at: "2026-12-23"
total_time: "20h"
---

# December 23, 2026: Research and planning

I did some research on the RP2040 vs the RP2350, and chose the RP2040 because it was easier to design. I found a lot of reference documentation, including an official minimal design guide by Raspberry Pi that explained the design choices.

Then I got started with the schematic by placing the required parts like the USB C and rp2040, along with the LDO. 

![Power circuit](docs/journal/imgs/power.png)


**Total time spent: 3h 0m**

# December 24, 2026: Power, USB and the schematic

The documentation used 8 decoupling caps for 3v3 and 3 for 1v1. Apparently USB needs a 27 ohm termination resistor to be impedance matched. I got started with the power circuitry, which was just a polyfuse, Schottky diode and a linear regulator (and a USBLC6-2SC6 for ESD protection). I also added BOOTSEL and reset buttons, and a WS2812B with a 3v3 to 5V level shifter, because the NeoPixel needed a 5V signal instead of the RP2040's 3v3 one.

![Crystal circuit](docs/journal/imgs/crystal.png)

![Flash storage](docs/journal/imgs/flash%20storage.png)

![Decoupling capacitors](docs/journal/imgs/decoupling%20caps.png)

![Partially finished schematic](docs/journal/imgs/finished%20schematic.png)

**Total time spent: 4h 0m**

# December 25, 2026: Symbols and footprints

I made a raspberry pico styled castellated edge footprint and a matching symbol to learn how to use the symbol and footprint editor. I learnt about pad numbering and **most** importantly I think I discovered the most practical function of KiCad while making this, which was the array feature which duplicates pads for you. It sped up this process by alot. When

Here's the footprint

![Castellated edge footprint](docs/journal/imgs/castellated%20edge%20footprint.png)

And here's the 3D view of the board and the castellated edges.

![Board outline](docs/journal/imgs/edge%20cut.png)

**Total time spent: 3h 30m**

# December 26, 2026: Layout and routing

I placed the components, keeping the decoupling caps close to their pins, then started routing. One of the references I used was the Orpheus Pico, which used 3V3 and 1V1 copper pours underneath the RP2040, which was pretty smart and saved me from routing the 3V3 decoupling caps manually. Same with the 1V1 caps

I also poured ground on both sides and added vias from all ground pads.

Here's all the components places (nothing routed yet)

![Placed but unrouted PCB](docs/journal/imgs/unrouted%20%3A%20placed%20pcb.png)

**Total time spent: 4h 0m**

# December 27, 2026: DRC and silkscreen

I worked through ALOT of the DRC errors, although most of them where pad / via to edge clearance errors caused by the castellated edges. I added a custom rule for the castellated pads and removed all of the footprint reference text. I also added some very very cool silkscreen graphics.

Here's the finished PCB:

![Finished PCB](docs/journal/imgs/finished%20PCB.png)

**Total time spent: 3h 30m**

# December 28, 2026: BOM and production

I filled in the LCSC part numbers in my BOM. There was a neopixel that was unavailable, so I had to search for an alernative. This took me a little too long as I was confused with the thermal ratings of capcitors. I ended up choosing a mix of X5R and X7R caps.

Here's the finished 3D view! it looks awesome

![Finished 3D view](docs/journal/imgs/finished%203d%20view.png)
![Back of Finished 3D view](docs/journal/imgs/back%20finished%20pcb.png)

Here's the final, finished schematic (I kindda forgot to add this to my previous journal entry):
![Finished Schematic](docs/journal/imgs/finished%20schematic.png)

**Total time spent: 2h 0m**

## Challenges
The hardest parts were making the castellated footprint, fitting everything into a small board and finding parts that were in stock. sourcing parts for the BOM took WAAAYYY too long. 

## References
- [Raspberry Pi Pico documentation](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html)
- [RP2040 datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf)
- [Orpheus Pico](https://github.com/hackclub/orpheus-pico)
- [Silkscreen Assets](https://github.com/hackclub/dinosaurs)
- Claude for explanations of stuff I didn't know, such as what protection I atcually needed for the power protection, how to do actions such as the array function and recommending plugins to help with my silkscreen (Kobee Studio).