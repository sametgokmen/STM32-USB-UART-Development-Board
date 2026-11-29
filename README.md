# STM32 USB-UART Development Board

Samet Gökmen · Rev A · KiCad 10

A small STM32 board that works with one USB-C cable: power, a serial port (CH340C) and an SWD header for
programming and debugging.

![PCB 3D view](images/pcb_3d_top.png)

## Features

- STM32G030F6P6 (Cortex-M0+, 64 MHz)
- USB-C with ESD protection, fuse and reverse-current diode
- CH340C USB-to-serial, connected to the STM32 UART
- 3.3 V regulator (AP2112K)
- SWD header, reset and boot buttons, power and user LED
- 2 × 8-pin GPIO headers and 8 test points

![Block diagram](docs/block_diagram.svg)

## PCB

55 × 40 mm, 2 layers. The top layer holds all parts and traces, and the bottom layer is a ground plane.

| Top | Bottom |
|---|---|
| ![Top copper](images/pcb_top_copper.png) | ![Bottom copper](images/pcb_bottom_copper.png) |

## Files

- `hardware/`: KiCad project
- `docs/schematic.pdf`, `docs/pcb_layout.pdf`: schematic and layout as PDF
- `production/`: Gerber files, BOM and pick-and-place file for JLCPCB

## Status

The design passes the KiCad checks (ERC and DRC with no errors or warnings, no unconnected pads).
The board has **not** been manufactured or tested yet. The USB impedance is only an estimate.

## License

CERN-OHL-P v2. See [LICENSE](LICENSE).
