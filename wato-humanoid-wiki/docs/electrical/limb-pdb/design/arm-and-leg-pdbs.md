---
title: "Arm and leg PDBs"
description: "Arm and leg PDB channel counts, fuses, PMBus addresses and changes from the shared test board."
sidebar_position: 6
---

# Arm and leg PDBs

[Back to overview](../index.md) · [Design inputs](system-requirements.md)

The arm and leg boards reuse the sheets proven on the [shared test board](shared-test-board.md). The number of channels, the fuse values and the address straps change, plus the fixes listed under "What changes from the test board". Schematics and layout start once the test board has passed bring-up.

## Board contents

| Board | Qty | Input stage | 48 V channels | 24 V channels | Hub interface |
|---|---|---|---|---|---|
| Arm PDB | 2 | 1 | 5 | 2 (in design) | 1 |
| Leg PDB | 2 | 1 | 6 | none | 1 |

## Arm PDB channels

| Channel | Motor | Count | Joint | Fuse | Addresses |
|---|---|---|---|---|---|
| Input | | 1 | | 40 A AXT cartridge | 40h |
| Ch48 | AK10-9 | 2 | Shoulder | 15 A | 41h to 45h across the five Ch48 slots |
| Ch48 | AK80-9 | 3 | Elbow | 15 A | (see above) |
| Ch24 | AK45-10 | 2 | Wrist, gripper | 5 A (48 V side) | 47h, 50h |

## Leg PDB channels

| Channel | Motor | Count | Joint | Fuse | Addresses |
|---|---|---|---|---|---|
| Input | | 1 | | 40 A AXT cartridge | 40h |
| Ch48 | AKH70-48 | 2 | Knee, hip pitch | 10 A | 41h to 46h across the six Ch48 slots |
| Ch48 | AK60-39 | 3 | Ankle pitch, ankle roll, hip yaw | 7.5 A | (see above) |
| Ch48 | AK80-64 | 1 | Hip roll | 10 A | (see above) |

Which motor goes on which slot is set at layout, and the silkscreen marks the motor and address for each slot.

## What changes from the test board

- **Channel sense resistors** go back to 1.0 mΩ (45 to 55 A limit).
- **C<sub>TIMER</sub>** on each channel is set from the measured motor capacitance (table on the [48 V motor channel](motor-channel-48v.md) page).
- **Timer caps** go back to C0G, and the input bulk caps to polymer or hybrid.
- **Copper** is ordered at 2 oz outer layers. The arm input can carry up to about 46 A.
- **A Schottky from OUT to GND** is added at every channel output, next to the TVS, to keep the LM5066I's OUT pin above −0.3 V when a channel opens under load.
- **VDD loading** on the input stage is kept or moved to its own regulator, depending on the test board's IN-16 result.
- **AK80-9 fuses** may go from 15 A to 20 A after checking the blade derating curve.

## 24 V channels (arm only)

The AK45-10 wrist and gripper motors run from 24 V. Each Ch24 slot is a 48 V to 24 V buck (TI LM5145) followed by an LM5066I output switch with its own OV and UV cutoff. This sheet is still in design and gets its own page once it is drawn.
