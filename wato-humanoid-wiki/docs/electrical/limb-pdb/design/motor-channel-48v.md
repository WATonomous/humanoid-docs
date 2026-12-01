---
title: "48 V motor channel"
description: "Per-motor 48 V channel: hot-swap, blade fuse, output TVS, regen rule, C_TIMER sizing and PMBus addresses."
sidebar_position: 3
---

# 48 V motor channel

[Back to overview](../index.md) · [Design inputs](system-requirements.md) · [Test page](../testing/motor-channel-48v.md)

Each 48 V motor gets its own channel: a blade fuse, a hot-swap controller with its own FET, and a TVS and capacitors at the motor connector. A fault on one joint latches off that joint only, and the hub can read and switch every channel on its own. The same sheet (Ch48.SchDoc) is repeated 5 times on the arm board, 6 times on the leg board, and twice on the shared test board.

![48 V motor channel schematic (Ch48.SchDoc)](/img/limb-pdb/ch48-schematic.png)

## How it works

- **Fuse (F201).** A Littelfuse 01000063Z holder takes an 891 LP MINI 58 V DC blade sized to the motor. The controller is powered from after the fuse, so a blown fuse leaves the channel unpowered and off.
- **Hot-swap (U201 LM5066I, Q201).** Same controller and FET as the input stage. It limits inrush into the motor's input capacitors, limits fault current, and latches off after the fault time.
- **No overvoltage cutoff.** OVLO is tied to GND. If a channel cut on overvoltage, its motor would lose power mid-motion, and the regen current would still flow back to the bus through Q201's body diode at about 0.9 V (roughly 45 W at 50 A in the FET). Joints would also drop out one by one. Kept closed, regen flows back through the fully-on FET to the bus, where the brake chopper absorbs it. Only the input stage cuts on OV, so a limb cuts all at once.
- **Output protection (D201, C201, C202).** A TVS and two 2.2 µF caps sit at the XT30. When the channel opens under load, the cable's inductance drives the output negative and D201 catches it in its forward direction. The LM5066I's OUT pin is only rated to −0.3 V, and a TVS's forward drop at high current is more than that, so the limb boards add a Schottky from OUT to GND at each channel. The test board doesn't have it; CH-11 and CH-13 watch OUT on the scope.
- **Fail-safe (Q202).** ARM_CH from the hub must be high, or Q202 holds UVLO low and the channel stays off. ARM_CH is shared by every channel on a board.
- **Telemetry.** Each channel reports its current, voltage, power and FET temperature (Q203) over PMBus at its own address.

## Chosen values

| Function | Set by | Limb boards (design) | Shared test board (as built) |
|---|---|---|---|
| Current limit | R201, CL = GND | 1.0 mΩ: 50 A typical, 45 to 55 A | 0.75 mΩ (temporary): 66.7 A typical, 60 to 73 A |
| FET power limit | R203 = 23.7 kΩ | 208.9 W | 278.5 W |
| Fault time | C208 (C<sub>TIMER</sub>) | From the table below, per motor | 100 nF: 5.2 ms typical |
| Fault behaviour | RETRY tied to VDD_OUT | Latch off | Same |
| Overvoltage | OVLO to GND | Never opens on OV | Same |
| UVLO | R202A = 49.9 kΩ, R202B = 4.22 kΩ (1 %) | Off at 31.81 V falling, on at 32.81 V rising. Always below the input UV trip, so the input cuts first | Same |
| Power good | R204 = 115 kΩ, R205 = 10.2 kΩ | PGD high above 30.20 V rising, low below 27.90 V falling | Same |
| Output TVS | D201 | SMCJ54A: 54 V standoff, about 87 V clamp | Same |
| Output caps | C201, C202 | 2 × 2.2 µF, 100 V X7R | Same |
| Gate series | R207 | 0 Ω (10 Ω if the gate rings) | 0 Ω |
| Motor connector | J201 | XT30 female, wired to PCB pads | Same |

The test board uses 0.75 mΩ because the 1.0 mΩ part (Stackpole CSSK3637FT1L00) is backordered. At 0.75 mΩ with the same R<sub>PWR</sub> and C<sub>TIMER</sub>, each channel is identical to the input stage, which already passes its FET SOA check. Only the current limit is higher, which never comes into play on a bench supply. The limb boards go back to 1.0 mΩ.

## Equations

```
Sense resistor      R_SNS <= V_CL,min / (1.2 x I_peak) = 45 mV / (1.2 x 31.9 A) = 1.18 mOhm -> 1.0 mOhm
                    (AK10-9 has the highest peak, 31.9 A)
Current limit       I_LIM = 50 mV / 1.0 mOhm = 50 A   (45 to 55 A)
Sense dissipation   P = I^2 x R = 31.9^2 x 1.0 m = 1.0 W at motor peak; 3.0 W at 55 A for one fault time

Power limit         P_LIM = (7 uA x 23.7 k + 43 mV) / 1.0 mOhm = 208.9 W
Fault time          t_FLT = C_TIMER x 3.9 V / 75 uA
Start-up time       t_START = (C_motor / 2) x (V_IN^2 / P_LIM + P_LIM / I_LIM^2)
                    = 6.49 s/F x C_motor at 51.9 V (1.0 mOhm)

C_TIMER sizing      C_TIMER >= 1.2 x (1.54 x t_START) x 90 uA / 3.74 V
                    (1.54 = worst-case start time / typical, 90 uA and 3.74 V = worst timer current and threshold)

UVLO                V_off = 2.48 x (49.9 k + 4.22 k) / 4.22 k = 31.81 V
                    V_on  = 2.48 + 49.9 k x (2.48 / 4.22 k + 20 uA) = 32.81 V
Power good          V_PG,rise = 2.46 x (115 k + 10.2 k) / 10.2 k = 30.20 V
                    V_PG,fall = 30.20 - 20 uA x 115 k = 27.90 V
```

## Timer capacitor per motor (1.0 mΩ channel)

The timer has to outlast the start-up into the motor's input capacitance, so its value depends on that capacitance. We have not measured it yet.

| Motor input capacitance | C<sub>TIMER</sub> |
|---|---|
| 100 µF | 33 nF |
| 220 µF | 68 nF |
| 470 µF | 150 nF |
| 1 mF | 330 nF (the most the FET SOA allows) |

On the same basis as the table (51.9 V, worst-case start time, 1.2× margin), 100 nF covers about 350 µF of motor capacitance at 1.0 mΩ, and about 460 µF at the test board's 0.75 mΩ.

## Fuses

Each fuse is at least 1.25 × the motor's rated current, and is a 58 V DC rated blade.

| Motor | Rated (A) | 1.25 × rated (A) | Fuse |
|---|---|---|---|
| AK10-9 | 10.7 | 13.4 | 15 A (0891015) |
| AK80-9 | 12 | 15 | 15 A (0891015), check derating |
| AKH70-48 | 6 | 7.5 | 10 A (0891010) |
| AK60-39 | 4.5 | 5.6 | 7.5 A (089107.5) |
| AK80-64 | 7 | 8.75 | 10 A (0891010) |

The AK80-9's 15 A fuse is exactly 1.25 × its 12 A rating, which is 80 % of the fuse rating. Blade fuses are usually derated for continuous current, more so when warm. If the 891 series derating curve puts 12 A continuous over the line, the AK80-9 channels go to 20 A.

## PMBus addresses

| Board | Channel slots | Addresses |
|---|---|---|
| Arm | 1 to 5 | 41h, 42h, 43h, 44h, 45h |
| Leg | 1 to 6 | 41h to 46h |
| Shared test board | 1, 2 | Slot 1 = 42h (ADR0 to VDD_OUT), slot 2 = 41h (ADR0 to GND). Marked on the silkscreen |

ADR1 and ADR2 are left open. VDD_OUT is each channel's own LM5066I regulator, so it is a per-slot net, never a global power net.

## Parts list (one channel, as built)

| Ref | Function | Part | Value / rating |
|---|---|---|---|
| F201 | Fuse holder + blade | Littelfuse 01000063Z + 891 LP MINI blade | 58 V DC blade, value per motor |
| R201 | Current sense | Stackpole CSSK3637FT1L00 (test board: CSSK3637FTL750) | 1.0 mΩ (0.75 mΩ), 1 %, 4-terminal |
| Q201 | Channel FET | Infineon IPB017N10N5LFATMA1 | 100 V, D2PAK-7 |
| R207 | Gate series | RC0603JR-070RL | 0 Ω |
| U201 | Hot-swap controller | TI LM5066IPMHE/NOPB | HTSSOP-28 |
| C206, C207 | VDD, VREF bypass | 0805 X7R | 1 µF |
| C208 | Fault timer | Samsung CL21B104KBCNNNC | 100 nF X7R |
| R203 | Power limit | RT0805BRD0723K7L | 23.7 kΩ, 0.1 % |
| R202A, R202B | UVLO | RMCF0805FT49K9, RMCF0603FT4K22 | 49.9 kΩ, 4.22 kΩ, 1 % |
| R204, R205 | Power good | CRCW0805115KFKEA, CRCW060310K2FKEA | 115 kΩ, 10.2 kΩ, 1 % |
| R206 | PGD pull-up to VDD_OUT | RK73H1JTTD1003F | 100 kΩ |
| Q203, C209 | FET temperature | MMBT3904LT1G, 1 nF C0G | Diode-connected, at Q201 |
| Q202 | Fail-safe | DMN2004DMK-7 | Dual N-FET |
| R208 | Q202A gate pull-up | ERJ-6ENF1003V | 100 kΩ |
| C201, C202 | Output caps | 1210 X7R | 2.2 µF, 100 V |
| D201 | Output TVS | SMCJ54A | 54 V standoff, cathode on M48_OUT |
| J201 | Motor connector | XT30 female, wired to PCB pads | 30 A |

## Things to know

- **The output is not at 0 V when the channel is off.** The LM5066I has an internal 1 MΩ from SENSE to OUT. With nothing connected, that leaks into the 125 kΩ power-good divider and the XT30 sits at about 5 V. It collapses under any real load.
- **Channels come on by themselves.** The LM5066I powers up with OPERATION = 80h (on), so a channel turns on as soon as ARM_CH goes high. Firmware that wants a channel to stay off must write OPERATION = 00h before raising ARM_CH.
- **Power-up order matters.** If ARM_IN and ARM_CH rise together, every channel starts once VBUS passes 32.8 V, while the input stage is still ramping. The input then charges every motor's capacitance inside its own fault time, which it was not sized for. The hub follows the order on the [Hub interface](hub-interface.md#power-up-sequence) page.
- **Clearing a latched fault.** Either write OPERATION 00h then 80h, or toggle ARM_CH. After a latch the timer capacitor discharges at 2.5 µA, which takes about 150 ms with 100 nF. A re-arm sooner than that does nothing.

## Open items

- Measure each motor's input capacitance and set C<sub>TIMER</sub> from the table.
- Choose the OUT-to-GND Schottky for the limb boards (at least 100 V, sized for the cable current pulse when a channel opens).
- Check the 891 series derating curve for the AK80-9's 15 A fuse.
- Restock the 1.0 mΩ CSSK3637FT1L00 for the limb boards.
- Check the blade fuse curves against real peak durations.
