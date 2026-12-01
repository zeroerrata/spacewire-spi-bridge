<p align="center">
  <a href="https://zeroerrata.eu"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/zeroerrata-logo-dark.png">
    <img src="images/zeroerrata-logo.png" alt="ZeroErrata" height="56">
  </picture></a>
</p>

<h1 align="center">SpaceWire to SPI bridge with SDRAM FIFO</h1>

<p align="center"><b>A stand-alone adapter between a SpaceWire link and a host MCU on SPI, with 32 MB of SDRAM buffering in a Lattice MachXO2.</b></p>

<p align="center">
  <img alt="rev 5" src="https://img.shields.io/badge/release-rev%205-1f6feb">
  <img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10-314cb6">
  <img alt="CERN-OHL-P-2.0" src="https://img.shields.io/badge/licence-CERN--OHL--P--2.0-2ea44f">
  <img alt="4 layers" src="https://img.shields.io/badge/layers-4-555">
</p>

<p align="center">
  <a href="images/renders/hero_iso.png"><img src="images/renders/hero_iso_1200.webp" alt="SpaceWire to SPI bridge with SDRAM FIFO: 3D render of the board, isometric view" width="820"></a>
</p>

<p align="center">
  <a href="images/renders/top.png"><img src="images/renders/top_1200.webp" alt="SpaceWire to SPI bridge with SDRAM FIFO: 3D render of the board, top side" width="400"></a>
  <a href="images/renders/bottom.png"><img src="images/renders/bottom_1200.webp" alt="SpaceWire to SPI bridge with SDRAM FIFO: 3D render of the board, bottom side" width="400"></a>
</p>

## About

A stand-alone bridge between one SpaceWire link (ECSS-E-ST-50-12C, 100 Mbit/s, LVDS) and a host microcontroller on SPI (slave, up to 80 MHz, with an interrupt line). A Lattice MachXO2-7000HC FPGA in TQFP-144 runs the SpaceWire codec and two packet FIFOs in a 32 MB SDRAM at 100 MHz, so neither side has to keep up with the other in real time.

Revision 2 places a dedicated 100 nF decoupling capacitor on the bottom side right under every FPGA and SDRAM supply pin. 5 V comes from USB-C, one 3.3 V buck rail feeds the board; the 4-layer board has controlled impedance for the single-ended and LVDS lines.

## Features

- Lattice LCMXO2-7000HC-4TG144C (non-BGA, internal flash, single 3.3 V)
- Alliance AS4C16M16SA 32 MB SDRAM (rev 3; Winbond W9825G6KH before) at 100 MHz CL2 as packet FIFO in each direction
- SpaceWire port with a TI SN65LVDS049 LVDS PHY: micro-D 9S on flying leads or a 1 x 10 lab header
- SPI slave mode 0 up to 80 MHz with IRQ, IRQ2 and RESET on a Pmod Type 2A header
- USB-C 5 V (power only) to a TLV62569 3.3 V / 2 A buck
- Reset and PROG buttons, power and 6 status LEDs, JTAG header for the Lattice cable, debug header

## Specifications

| | |
|---|---|
| Board | 78.0 x 66.0 mm, 4 copper layers, 1.6 mm |
| Finish | ENIG |
| Parts | 118 |
| Release | rev 5, 2026-12-01 |
| SpaceWire | 1 port, 100 Mbit/s, LVDS 100 ohm |
| Host interface | SPI slave, mode 0, up to 80 MHz, IRQ |
| Buffer | 32 MB SDRAM, 16 bit, 100 MHz |
| Supply | USB-C 5 V, about 0.3 A at 3.3 V |
| Stackup | 4 layers, 1.6 mm, controlled impedance (50 ohm single-ended, 100 ohm LVDS) |

## Performance (simulated)

Predictions from the design data, not measurements.

- Controlled impedance from a field solver on the real stackup: single-ended 50.1 ohm, LVDS pair 100.0 ohm.
- Thermal: 0.73 W in total, board maximum 34.1 C at 25 C ambient, still air, horizontal board.

## Renders

<p align="center"><img src="images/renders/low_1200.webp" alt="SpaceWire to SPI bridge with SDRAM FIFO: 3D render of the board, low-angle view" width="600"></p>

Full resolution: [isometric view](images/renders/hero_iso.png), [top side](images/renders/top.png), [bottom side](images/renders/bottom.png), [low-angle view](images/renders/low.png).

## Files

| Folder | Contents |
|---|---|
| [`kicad/`](kicad) | KiCad 10 project: schematic, board, design rules, project libraries |
| [`docs/`](docs) | [schematic.pdf](docs/schematic.pdf), [board_layers.pdf](docs/board_layers.pdf) |
| [`fabrication/`](fabrication) | Gerber and drill files (zip), bill of materials, pick-and-place |
| [`images/`](images) | renders and copper layer pictures |
| [`analysis/`](analysis) | simulation and analysis results: bringup, dfm, eye, hotplug, retpath, thermal |

## Verification

- Impedance of the single-ended (50.1 ohm) and LVDS (100.0 ohm) lines from a field solver
- Thermal map: 0.73 W, board maximum 34 C at 25 C still air: see analysis/thermal
- Every result is a prediction from design data; the board has not been measured unless stated.

## How to order

1. Upload `fabrication/gerbers_drill.zip` to your PCB fab; the stackup and finish are in the specifications above.
2. For assembly, use `fabrication/bom_jlcpcb.csv` and `fabrication/cpl_jlcpcb.csv` (JLCPCB format) or the KiCad-format `bom.csv` / `pos.csv`.
3. Check part stock and the footprints against the current data sheets before you order.

## Changes from rev 4

- USB input protection: a TI TPS259474L eFuse between the input filter and the 3.3 V buck soft-starts the input in about 10 ms, switches off above 5.7 V and trips at about 1 A. The buck now starts on the eFuse's power-good signal. The plug-in overshoot that could exceed the TLV62569's 6 V absolute maximum is gone, and the inrush drops from about 130 uC to about 18 uC (USB limit 50 uC).
- C1 is 1 uF ahead of the eFuse, a new 10 uF 25 V capacitor sits at the buck input; three fiducials on the bottom side for the new fine-pitch part.
- ZeroErrata logo on both sides, plus copper logos etched into the ground pours away from the SDRAM, LVDS and 50-ohm nets.

## Known issues

Found by the design review of this release; boards built from these files carry them:

- Rev 3 orders the SpaceWire micro-D by the maker's correct code (Glenair MWDM2L-9S-6E5-18B); rev 1-2 BOMs carry a mixed code that cannot be ordered.
- Reflow balance: from rev 3 the small ground pads connect through thermal reliefs; use a profile with a 60-90 s soak at 150-180 C and inspect the small parts.
- SDRAM (rev 3): the Alliance part needs tRCD / tRP of at least 18 ns (2 cycles at 100 MHz) and its power-up sequence in the FPGA design; the Winbond -6 grade of earlier revisions is not recommended for new designs.
- After a short the eFuse latches off (latching variant): unplug and re-plug USB to restart.
- Bring-up: check the eFuse start-up and a +3.3 V load step (50 mA to 0.6 A) on the first board; the output capacitance of the buck is above the maker's checked range (low risk, peak-current-mode part).

## Notes

- The renders show the ZeroErrata house look; from rev 3 the fabrication package specifies it too: matte black solder mask, white silkscreen, ENIG.
- The FPGA design (SpaceWire codec, FIFOs, SPI slave) is not part of this repository; check the pin map in Lattice Diamond before you order.

## Licence

Released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0): use, modify, make and sell it, also commercially. Provided as is, without warranty.

---

<p align="center">
  Designed by <a href="https://zeroerrata.eu"><b>ZeroErrata</b></a>: PCB design, verified before it is ordered.<br>
  <a href="https://zeroerrata.eu">zeroerrata.eu</a> · <a href="mailto:hello@zeroerrata.eu">hello@zeroerrata.eu</a>
</p>
