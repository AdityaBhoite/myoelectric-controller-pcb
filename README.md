# Board A: myoelectric prosthesis controller PCB

A 6-layer mixed-signal control and limb-health board for an upper-limb myoelectric prosthesis, designed in Altium
Designer 24.

> **Status: design study.** I took this board from requirements and schematics through layout to checked fabrication
> outputs. It has not been manufactured or tested, and the firmware is not written.

![3D view of the top side](docs/images/3d_iso.png)

## What it does

- Records 8 channels of surface EMG (TI ADS1299) for grip classification on the board (STM32U575).
- Measures perfusion (MAX86141 PPG front end), skin temperature (TMP117) and motion (ICM-42688-P).
- Talks to a phone over BLE (Raytac MDBT50Q, nRF52840) and to a separate motor-drive board over CAN-FD (TCAN3413).
- Runs from one Li-ion cell with USB-C charging (BQ25185) and a fuel gauge (MAX17048). There are no motors on this board.

![Block diagram](docs/images/block_diagram.png)

## Key figures

| | |
|---|---|
| Board | 65 x 45 mm, 6 layers, 1.6 mm, JLCPCB stack-up JLC06161H-3313F |
| Parts | 212, on both sides |
| Routing | 138 nets, 576 of 576 connections; GND planes on L2 and L5, split power on L3 |
| Vias | 425, including 12 filled and capped via-in-pad under a 0.4 mm pitch WLP |
| Finest features | 0.123 mm track, 0.127 mm space, 0.15 mm hole |
| Controlled impedance | 50 ohm single-ended and 90 ohm USB differential, +/-10 %, on L1 and L6 |
| Checks | DRC 0; Gerbers and drill files re-checked outside Altium; online DFM check 0 issues |

| Top (from the Gerbers) | Bottom (seen from below) |
|---|---|
| ![Top](docs/images/board_top.png) | ![Bottom](docs/images/board_bottom.png) |

## Repository layout

```
docs/                     design summary (PDF) and images
hardware/altium/          Altium project: schematics (7 sheets), PCB, schematic and PCB libraries
hardware/fabrication/     Gerber RS-274X (13 layers), Excellon drill (3 files), fabrication notes
hardware/assembly/        assembly drawing (all 212 designators), BOM, pick-and-place
```

Open `hardware/altium/Myoelectric.PrjPcb` in Altium Designer 24 (made in 24.5.2). The design summary is
[`docs/BoardA_Summary.pdf`](docs/BoardA_Summary.pdf).

## Design notes

- **Quiet analogue supply.** The ADS1299 has its own chain: boost to 5.5 V, ultra-low-noise LDO to 5.0 V, then an LDO to
  3.3 V for its digital side, which also gives the AVDD-before-DVDD power-up order. The digital rail is a separate
  buck-boost because the cell crosses 3.3 V as it discharges.
- **Frequency plan.** Both switching regulators are synchronised to odd multiples of 128 kHz (one eighth of the ADS1299's
  1.024 MHz modulator clock): 640 kHz and 2432 kHz.
- **Stack-up and impedance.** Thin prepreg under the outer layers keeps a 50 ohm track at 0.151 mm, narrow enough for
  0.5 mm pitch fan-out. Widths come from the fab's impedance calculator.
- **Fine-pitch escape.** The MAX86141 (0.4 mm pitch WLP) uses 0.15/0.25 mm via-in-pad, filled and capped (IPC-4761
  Type VII).
- **Rules with sources.** Every design rule value comes from the fab's capability page, a datasheet or a stated
  electrical need. Special cases have narrowly scoped rules.

## Verification

- DRC: 0 violations on the full rule set, 576 of 576 connections routed.
- Copper connectivity checked outside Altium from a binary copy of the PCB.
- Gerbers and drill files checked by script: drill-to-pad alignment on all six layers, minimum track and spacing, and
  every paste opening against its footprint rule.
- Independent DFM check (NextPCB online viewer): 0 issues, each count checked against JLCPCB's limits.

## Open items and assumptions

- Not built or tested; no firmware yet.
- The battery cell is not selected (1500 mAh assumed). Enclosure, mounting and height limits are assumptions.
- Some passives have no voltage or dielectric specified yet (flagged in the BOM), and a short list of datasheet
  cross-checks is open. Both would be closed before any build.

## Licence

All rights reserved. You are welcome to look through the design; please ask before reusing any part of it.

Aditya Bhoite
