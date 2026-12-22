# I2C Spoof Board

A compact KiCad board designed to replace an IQS231A sensor module with a PIC16F18325 microcontroller for changing the default behavior of the entire device.

[**View the schematic (PDF)**](docs/schematics.pdf) · [Open the KiCad project](TheProject.kicad_pro)

![Top-side 3D render of the single PCB](docs/images/pcb_top.png)

## Hardware

- 16 × 11.5 mm four-layer PCB powered by a nominal 3.3 V supply from the mainboard.
- Microchip PIC16F18325-I/JQ with hardware I2C target support
- SCL and SDA pads and an in-circuit serial programming (ICSP) interface

## Design decisions

- **Microcontroller.** The PIC16F18325 was selected for its hardware I2C target support, compact 4 × 4 mm UQFN package, cost, and availability. Its MSSP peripheral handles address matching and acknowledgements, leaving firmware to implement the IQS231A register and event responses.
- **Board size and stackup.** The 16 × 11.5 mm outline fits the available space above the mainboard inside the enclosure. Four layers simplified routing with a small increase in estimated fabrication cost.
- **Adjustable pull-ups.** SCL and SDA each have two parallel resistor positions, both left unpopulated by default. This allows the host’s pull-ups to be used where suitable and provides a way to tune the effective resistance with readily available resistor values.
- **Continuous operation.** The initial firmware plan keeps the MCU running because the expected power draw is acceptable for the application. Sleep and wake-on-I2C support are planned for a future firmware revision to reduce idle power consumption.
- **Exposed-pad routing.** Microchip’s recommended UQFN land pattern shows an optional center pad and specifies no vias within it. This board retains the center pad and connects it to ground. The via inside the pad was removed to avoid the cost and complexity of filled and capped via-in-pad fabrication..

## Panelization

The KiKit panel arranges 25 boards in a 5 × 5 grid with V-scoring, fiducials, and tooling holes. The [extended preset](panel/v5_extended_kikit_conf.json) enlarges the panel to 122 × 102 mm, leaving a 2 mm margin in each dimension over PCBWay’s recommended 120 × 100 mm assembly panel size.

![Top-side 3D render of the V5 panel with V-score lines](docs/images/v5_panel_top.png)

<details>
<summary>View the underside of the panel</summary>

![Bottom-side 3D render of the V5 panel](docs/images/v5_panel_bot.png)

</details>

## Status

PCB Rev. A - First prototype fabrication
Panel: v5_extended_lowermargs
Submitted to PCBWay for fabrication on 2026-12-22.
