# I2C Spoof Board

A compact KiCad hardware design for replacing an existing I²C peripheral with a programmable PIC16LF18325 module.

![PCB overview of the I2C Spoof Board](docs/images/pcb-overview.png)

## Hardware

- 16 × 11.5 mm, four-layer PCB designed for a 3.3 V supply
- I²C target interface and ICSP programming pads
- Low-power operation with planned wake-up on I²C activity

Open [`TheProject.kicad_pro`](TheProject.kicad_pro) in KiCad 10 to inspect the schematic and PCB. The project includes its custom symbol library.

## Status

Prototype design. The board has not been fabricated or tested, and firmware is pending.
