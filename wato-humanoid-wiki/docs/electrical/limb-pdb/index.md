---
title: "Limb PDB"
description: "Limb power distribution boards: per-motor protection, switching and telemetry for every arm and leg actuator on the 48 V bus."
---

# Limb Power Distribution Boards

The humanoid's actuators run straight off a 48 V battery bus. The limb power distribution boards (PDBs) carry that bus into each arm and leg, and protect, switch and monitor every motor on its own channel. A fault in one joint trips only that joint.

## System overview

```mermaid
flowchart LR
    BAT["12S7P battery<br/>36 to 50.4 V<br/>BMS + main fuse"] --> CON["Contactor<br/>+ e-stop"]
    CON --> STAR(("48 V<br/>star point"))

    STAR -->|XT90| ARM["Arm PDB x2<br/>5 x 48 V ch + 2 x 24 V ch"]
    STAR -->|XT90| LEG["Leg PDB x2<br/>6 x 48 V ch"]
    STAR -->|XT30| HUB["Hub board<br/>STM32G474 + IMUs"]

    ARM -->|XT30 per motor| AM["Arm motors"]
    LEG -->|XT30 per motor| LM["Leg motors"]

    HUB <-.->|"JST GH: I2C / PMBus,<br/>alert, arm lines"| ARM
    HUB <-.->|"JST GH: I2C / PMBus,<br/>alert, arm lines"| LEG
```

Each limb board is built from the same three blocks:

```mermaid
flowchart LR
    IN["48 V in"] --> INPUT["Input stage<br/>fuse, hot-swap,<br/>OV / UV cutoff"]
    INPUT --> BUS(("Board bus"))
    BUS --> CH1["Motor channel 1<br/>fuse, hot-swap, TVS"]
    BUS --> CHN["Motor channel N"]
    HUBIF["Hub interface<br/>ESD, PTC, fail-safe arm"] -.-> INPUT
    HUBIF -.-> CH1
    HUBIF -.-> CHN
```

## Design idea

- **Per-motor protection.** Every motor has its own fuse and hot-swap controller (TI LM5066I). That gives inrush control, a current limit and a timed fault trip on each joint.
- **Telemetry on every channel.** Each LM5066I reports voltage, current, power and temperature to the hub over PMBus. Each limb has its own bus.
- **Fail-safe by default.** Nothing turns on unless the hub actively drives the arm lines high. An unplugged cable, a hub reset or the e-stop leaves every channel off.
- **Regen-safe.** Motor channels never cut on overvoltage; only the board input does. A limb cuts all at once instead of joint by joint mid-motion, and braking current returns to the bus through a fully-on FET instead of its body diode. The brake chopper on the bus absorbs the regen.
- **One design, many boards.** The Input, motor-channel and hub-interface sheets are shared across the arm and leg boards. Only the top level and the channel count change.

## Key specs

| | |
|---|---|
| Bus voltage | 36 to 50.4 V (12S Li-ion) |
| Input cutoff | OV 51.4 V rising, UV 35.3 V falling (precision comparator, hysteresis) |
| Input protection | 40 A slow-blow cartridge fuse (2 kA breaking), LM5066I hot-swap |
| Motor channel | LM5066I hot-swap, 58 V DC blade fuse (7.5 to 15 A per motor), TVS clamp |
| Connectors | XT90 board input, XT30 per motor, JST GH 8-pin to hub |
| Hub link | I2C / PMBus at 100 kHz, SMBALERT interrupt, ARM_IN and ARM_CH enables |
| Channels | Arm: 5 x 48 V + 2 x 24 V. Leg: 6 x 48 V |

## Initial implementation: shared test board

Before the full arm and leg boards, we built a **shared test board** that carries the three common blocks: the input stage, two motor channels and the hub interface. It lets us validate the hot-swap tuning, the OV/UV thresholds, the fail-safe arming and the PMBus telemetry on the bench before committing to the full boards.

- 120 x 70 mm, 4 layers, 1.6 mm
- Solid ground plane, a dedicated 48 V plane, Kelvin-routed current sense
- 0.6 mm minimum clearance on all 48 V nets

**Status (Nov 2026):** layout complete, Gerbers out, parts being ordered. Bench bring-up is next.

## Next steps

1. Bring up the test board and validate it on the bench
2. Arm and leg PDB schematics and layout
3. 24 V channels (buck + output switch) for the wrist and gripper
4. Hub board integration

## Technical pages

**Design**
- [Design inputs](design/system-requirements.md): bus voltages, limits, motors, rating rules
- [Input stage](design/input-stage.md): hot-swap, OV / UV cutoff, input fuse
- [48 V motor channel](design/motor-channel-48v.md): per-motor hot-swap, fusing, regen rule
- [Hub interface](design/hub-interface.md): PMBus link and fail-safe arming
- [Shared test board](design/shared-test-board.md): what is on it, layout, as-built changes
- [Arm and leg PDBs](design/arm-and-leg-pdbs.md): channel counts, fuses, addresses

**Testing**
- [Shared test board bring-up](testing/shared-test-board.md)
- [Input stage tests](testing/input-stage.md)
- [48 V motor channel tests](testing/motor-channel-48v.md)
- [Hub interface tests](testing/hub-interface.md)
