---
title: "Design inputs"
description: "Battery bus voltages, board limits, motor ratings and part rating rules every limb PDB sheet is designed against."
sidebar_position: 1
---

# Design inputs

[Back to overview](../index.md)

Every limb PDB sheet is designed against the numbers on this page. They come from the battery pack design and the motor datasheets. If one of them changes, the sheets that use it have to be re-checked.

## Battery bus

| Quantity | Value | Source |
|---|---|---|
| Pack | 12S7P EVE 40PL (21700), JK BMS on the negative leg, 300 A Class T main fuse, contactor with mechanical e-stop | Pack design |
| Full / nominal / practical empty / hard cutoff | 50.4 / 43.2 / 36.0 / 30.0 V | Pack design |
| Worst-case sag (249 A draw) | 37.0 V from a nominal pack: 43.2 V − 249 A × 25 mΩ. From a 40 V pack the same draw lands at about 33.8 V | Pack design |
| BMS cell overvoltage trip | 4.25 ± 0.05 V per cell, so 50.4 to 51.6 V on the bus | Pack design |
| BMS undervoltage trip | 33.8 V | Pack design |
| Brake chopper | On at 50.0 V, off at 49.5 V | Brake chopper design |
| Highest bus voltage used for sizing (V<sub>IN,MAX</sub>) | 51.9 V, the top of the OV trip window | Design decision |

## What the boards must enforce

| Requirement | Value | Why |
|---|---|---|
| Board OV cutoff | Trip between 50.8 V and 52.0 V | Above full charge plus 0.4 V margin, at or below the 52 V motor working maximum |
| Board UV cutoff | Trip between 33.8 V and 37.0 V | Above the BMS trip, so the board cuts first. A 249 A peak only stays above the 35.3 V trip while the pack rests at about 41.6 V or more; below that, a hard acceleration can drop a limb |
| Motor voltage limit | 52.0 V working maximum for the 48 V motors | Confirmed by CubeMars. Their absolute maximum is still waiting on a reply |
| Regen rule | No 48 V motor channel cuts on overvoltage. Only the board input cuts on OV | Cutting one channel stops its motor mid-motion, and its regen then flows back through the FET's body diode (about 0.9 V, roughly 45 W at 50 A). Joints would also drop out one at a time instead of the whole limb at once |
| Fail-safe | Every board and every channel is off unless the hub drives ARM_IN and ARM_CH high | An unplugged cable or a hub reset must leave everything off |
| E-stop | The contactor removes power from the limb boards, the motors and the hub together | One action stops the robot |
| Coincident peak current | 0.3 × the sum of motor peaks: arm 46.4 A, leg 33.6 A | Placeholder until simulation data replaces it |
| Hub link | 3.3 V logic, PMBus (I2C) at 100 kHz, one bus per limb | Two arms and two legs reuse the same addresses |
| Power-up order | ARM_IN, wait for input power good, OPERATION = 00h to every channel, ARM_CH, then channels on one at a time | The input's fault timer only covers the board's own capacitance, not every motor charging at once. See [Hub interface](hub-interface.md#power-up-sequence) |

## Motors

| Motor | Supply | Rated (A) | Peak (A) | Channel fuse | Where |
|---|---|---|---|---|---|
| AK10-9 V3.0 | 48 V | 10.7 | 31.9 | 15 A | Arm (shoulder) |
| AK80-9 V3.0 | 48 V | 12 | 28 | 15 A (check derating, may become 20 A) | Arm (elbow) |
| AK45-10 V3.0 | 24 V | 2.1 | 5 (3.5 A from the 48 V bus) | 5 A, 48 V side | Arm (wrist, gripper) |
| AKH70-48 | 48 V | 6 | 21 | 10 A | Leg (knee, hip pitch) |
| AK60-39 V3.0 | 48 V | 4.5 | 17 | 7.5 A | Leg (ankle pitch, ankle roll, hip yaw) |
| AK80-64 | 48 V | 7 | 19 | 10 A | Leg (hip roll) |

## Rating rules used on every sheet

| Part | Rule |
|---|---|
| Resistors | Worst-case dissipation at most 50 % of the rating. Anything with more than 40 V across it is 0805 or larger and rated 75 V or more |
| Precision resistors | 0.1 % and 0.05 % parts are thin film, 25 ppm/°C or better |
| Ceramic capacitors | X7R rated about twice the working voltage on the 48 V side (100 V), because X7R loses capacitance under DC bias. C0G where the value sets a time |
| Electrolytic capacitors | At least 1.25 × the highest working voltage |
| Current-sense resistors | 4-terminal metal strip with Kelvin traces, power rated from I²R at the current limit |
| Fuses | 58 V DC rated or higher (32 V automotive blades can keep arcing on a 50 V DC fault). Value at least 1.25 × the motor's rated current |
