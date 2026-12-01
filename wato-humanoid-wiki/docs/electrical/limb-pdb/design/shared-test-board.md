---
title: "Shared test board"
description: "The shared limb PDB test board: input stage, two 48 V channels and the hub interface, layout rules and as-built changes."
sidebar_position: 5
---

# Shared test board

[Back to overview](../index.md) · [Bring-up page](../testing/shared-test-board.md)

The arm and leg boards are built from three shared sheets: the input stage, the 48 V motor channel and the hub interface. Before laying out the full boards, we put one of each (with two channels) on a small board. That lets us check the hot-swap tuning, the OV / UV thresholds, the fail-safe arming and the PMBus telemetry on the bench, and fix anything wrong once instead of on every limb board.

![3D render of the shared test board (Pioneer Limb PDB rev2)](/img/limb-pdb/test-board-3d.png)

## What is on it

| Block | Sheet | Count | Page |
|---|---|---|---|
| Input stage (fuse, hot-swap, OV / UV detector) | Input.SchDoc | 1 | [Input stage](input-stage.md) |
| 48 V motor channel | Ch48.SchDoc | 2 | [48 V motor channel](motor-channel-48v.md) |
| Hub interface | HubIF.SchDoc | 1 | [Hub interface](hub-interface.md) |

The 24 V channels (buck and output switch) for the arm's wrist and gripper are not on this board.

## Board

| Item | Value |
|---|---|
| Size | 120 × 70 mm |
| Layers | 4, 1.6 mm, through vias only |
| Layer use | L1: power islands with GND fill. L2: solid GND. L3: VBUS_48V plane. L4: power islands with GND fill and a GND return path |
| HV clearance | 0.6 mm minimum between the 48 V net class and everything else |
| Power vias | Arrays of about 1 via per 1 to 2 A at every layer change |
| Connectors | XT90 (input) and XT30 (motors) female plugs on short pigtails, soldered to square pads. JST GH 8-pin to the hub |
| Fuses | AXT cartridge in two through-hole clips; one mini blade holder per channel |

## Layout rules we followed

- **Kelvin sense.** VIN_K and SENSE run as their own pair from the inner pads of each 4-terminal sense resistor, never tapped from the power copper.
- **Short gate path.** Each LM5066I GATE pin to its FET gate is as short as the placement allows.
- **Small caps at the pins.** TIMER, VDD and VREF caps sit right at their LM5066I pins.
- **Divider midpoints at the pins.** The high-value divider resistors (UVLO, FB, OV / UV) have their midpoint node next to the pin it feeds. The long run is on the high-voltage side, where a little noise does not matter.
- **Temperature diodes at the FETs.** Q103 and Q203 sit against their FETs so the telemetry reads FET temperature, not board temperature.
- **Exposed pads.** Each LM5066I pad goes to GND with thermal vias.

![Shared test board top copper layer](/img/limb-pdb/test-board-layers.png)

## PMBus addresses

| Device | Address |
|---|---|
| Input stage | 40h |
| Channel slot 1 | 42h |
| Channel slot 2 | 41h |

Slot 1 is strapped to 42h and slot 2 to 41h, the reverse of the limb-board order. The silkscreen shows which is which.

## As-built differences from the limb-board design

| Item | Limb boards | Test board | Why |
|---|---|---|---|
| Channel sense resistor R201 | 1.0 mΩ | 0.75 mΩ | 1.0 mΩ part backordered. Channel current limit rises to 60 to 73 A, irrelevant on a bench supply |
| Timer caps C109, C208 | C0G | X7R | Cost and availability. Fault time can come out shorter; fit 150 nF if start-ups trip |
| Input bulk C101, C102 | Polymer or hybrid, ≥ 1 A ripple | General-purpose electrolytic | Fine for the bench; replaced before motors run from it |
| Input TVS D101 | SMCJ54A or 8.0SMDJ58A | 8.0SMDJ58A | Either is allowed by the design |
| Gate resistors R108, R207 | 0 Ω, 10 Ω if ringing | 0 Ω | Fit 10 Ω only if the bench shows ringing |
| Channel C<sub>TIMER</sub> | Per motor, from the measured capacitance | 100 nF | Motor capacitance not measured yet |

## Fabrication

- Gerbers in inches, 2:5 format. NC drill in 2:5, with separate plated and non-plated files.
- Ordered at the fab's standard copper weight to keep cost down. Bench currents are far below what the limb boards will carry, so the thinner copper is fine for this board.
