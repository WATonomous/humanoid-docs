---
title: "Input stage"
description: "Limb PDB input stage: LM5066I hot-swap, precision OV / UV cutoff, input fuse and telemetry."
sidebar_position: 2
---

# Input stage

[Back to overview](../index.md) · [Design inputs](system-requirements.md) · [Test page](../testing/input-stage.md)

The input stage is the front door of every limb board. It fuses the 48 V feed, limits inrush and fault current, cuts the whole board outside a tight voltage window, and reports the board's input voltage, current, power and FET temperature to the hub.

![Input stage schematic (Input.SchDoc)](/img/limb-pdb/input-stage-schematic.png)

## How it works

- **Hot-swap controller (U101, TI LM5066I) and FET (Q101).** U101 drives Q101 as a controlled switch. At start-up it ramps the FET on while holding the FET's power below a set limit. During a fault it holds the current at a limit, runs a timer, and latches the FET off if the fault lasts too long.
- **Precision OV / UV detector (U102 REF3312 + U103 LM393LV).** A 1.25 V reference and two comparators with hysteresis watch the fused input. The OV comparator pulls U101's OVLO pin high. The UV comparator pulls U101's UVLO pin low through a diode.
- **UVLO backstop (R102, R103).** U101's own UVLO divider, set lower than the precision UV trip. It only acts if the precision detector fails.
- **Fail-safe arm (Q102).** Unless the hub holds ARM_IN high, Q102 holds UVLO low and the board stays off.
- **Telemetry.** U101 measures voltage, current, power and the temperature of a diode-connected transistor (Q103) sitting against Q101. It reports these over PMBus at address 40h.

### Why a separate OV / UV detector

U101's own UVLO and OVLO pin thresholds are only accurate to about ±2.8 % (OVLO: 2.39 to 2.53 V around 2.46 V). At 51 V that is roughly ±1.4 V, wider than the whole 50.8 to 52.0 V OV window. A 0.15 % reference and 0.05 % / 0.1 % dividers bring the worst case to about ±1 %, which fits.

### Why the 50 mV current-limit setting (CL = GND)

U101 has a 26 mV and a 50 mV current-limit setting. At 26 mV the sense resistor would have to be about 0.42 mΩ. The smallest power limit U101 can be set to is 4 mV × V<sub>IN</sub> / R<sub>SNS</sub>. With 0.42 mΩ at 51.9 V that is about 494 W, which is more than Q101 can survive for a full fault time. At 50 mV the sense resistor is 0.75 mΩ and the power limit can be set at 278 W.

## Chosen values

| Function | Set by | Result |
|---|---|---|
| Current limit | R101 = 0.75 mΩ, CL = GND (45 / 50 / 55 mV) | 66.7 A typical, 60 to 73 A |
| FET power limit | R106 (R<sub>PWR</sub>) = 23.7 kΩ | 278.5 W |
| Fault time | C109 (C<sub>TIMER</sub>) = 100 nF | 5.2 ms typical, about 3.7 to 7.5 ms |
| Fault behaviour | RETRY tied to VDD | Latch off. Cleared by toggling ARM_IN or a PMBus OPERATION off / on |
| OV cutoff | R109 = 102 kΩ, R110 = 2.55 kΩ (0.05 %), R111 = 1.00 MΩ hysteresis | Off at 51.38 V rising, back on at 50.88 V falling. Trip worst case 50.87 to 51.89 V |
| UV cutoff | R114 = 102 kΩ, R115 = 3.70 kΩ (0.1 %), R116 = 1.00 MΩ hysteresis | Off at 35.34 V falling, back on at 35.84 V rising. Trip worst case 34.99 to 35.69 V |
| UVLO backstop | R102 = 49.9 kΩ, R103 = 4.22 kΩ (1 %) | Off at 31.81 V falling, on at 32.81 V rising (1 % parts: 30.3 to 33.3 V falling) |
| Power good | R104 = 130 kΩ, R105 = 10.7 kΩ | PGD high above 32.35 V rising, low below 29.75 V falling |
| Start-up time | Bulk capacitance on VBUS_48V (2 × 100 µF + 4 × 2.2 µF) | About 0.9 ms at 48 V |
| PMBus address | ADR0, ADR1, ADR2 open | 40h |
| Input fuse | F101 | 40 A slow blow, 60 V DC, breaks 2 kA |
| Input TVS | D101 | 8.0SMDJ58A: 58 V standoff, about 94 V clamp |

## Equations

All labels follow the LM5066I datasheet (TI SNVS950C) and the REF3312 / LM393LV datasheets.

```
Current limit       I_LIM = V_CL / R_SNS = 50 mV / 0.75 mOhm = 66.7 A   (45 to 55 mV -> 60 to 73 A)
Sense resistor      R_SNS <= V_CL,min / (1.2 x I_peak) = 45 mV / (1.2 x 46.4 A) = 0.81 mOhm -> 0.75 mOhm

Power limit         P_LIM = (7 uA x R_PWR + 43 mV) / R_SNS = (0.1659 + 0.043) / 0.75 m = 278.5 W
                    must be >= 4 mV x V_IN,MAX / R_SNS = 4 m x 51.9 / 0.75 m = 276.8 W

Fault time          t_FLT = C_TIMER x 3.9 V / 75 uA = 100 nF x 3.9 / 75 uA = 5.2 ms
Start-up time       t_START = (C_OUT / 2) x (V_IN^2 / P_LIM + P_LIM / I_LIM^2)
                    = (208.8 uF / 2) x (48^2 / 278.5 + 278.5 / 66.7^2) = 0.87 ms at 48 V

OV / UV detector    Rp = R_bottom || R_hyst
(comparator output  V_rise = V_REF x (R_top + Rp) / Rp
 low below trip)    V_fall = R_top x (V_REF / R_bottom + (V_REF - V_OH) / R_hyst + V_REF / R_top)
                    V_REF = 1.25 V, V_OH = 4.9 V (10 kOhm pull-up to U101 VDD)

  OV:  Rp = 2.55 k || 1 M = 2.5435 k   V_rise = 1.25 x 104.5435 / 2.5435 = 51.38 V   V_fall = 50.88 V
  UV:  Rp = 3.70 k || 1 M = 3.6864 k   V_rise = 1.25 x 105.6864 / 3.6864 = 35.84 V   V_fall = 35.34 V

UVLO backstop       V_off = 2.48 V x (R102 + R103) / R103 = 2.48 x 54.12 / 4.22 = 31.81 V
                    V_on  = 2.48 V + R102 x (2.48 V / R103 + 20 uA) = 32.81 V

Power good          V_PG,rise = 2.46 V x (R104 + R105) / R105 = 2.46 x 140.7 / 10.7 = 32.35 V
                    V_PG,fall = V_PG,rise - 20 uA x R104 = 29.75 V
```

The ±1 % worst case on the OV / UV trips adds the reference tolerance and drift, the divider ratio and the comparator offset. The full stack-up is in the calculation document.

## FET safe operating area

Q101 is an Infineon IPB017N10N5LF: 100 V, 1.7 mΩ, D2PAK-7. It is an OptiMOS Linear FET, made for the wide linear-mode SOA a hot-swap FET needs during start-up and faults. In a fault, Q101 holds the power limit for the whole fault time. Our worst case is about 431 W for the longest fault time, against about 471 W allowed by the SOA curve at a 75 °C case. That margin is thin, so the SOA curve will be re-read before the limb boards are released.

## Fuse and TVS

- **F101: Conquer AXT 40A 60V (PF)**, a ceramic 8AG (1/4 × 1 in) slow-blow cartridge, in two Littelfuse 01240061H clips. It is rated 60 V DC and breaks 2 kA. Common 58 V blade fuses only break 1 kA. 2 kA covers a pack short as long as the loop resistance is at least 51 V / 2 kA = 25.5 mΩ.
- **D101: 8.0SMDJ58A.** Its 58 V standoff stays above 51.9 V, and it clamps near 94 V, under U101's and Q101's 100 V ratings. The reference design also allows the SMCJ54A (about 87 V clamp).

## Parts list (as built on the shared test board)

| Ref | Function | Part | Value / rating |
|---|---|---|---|
| J101 | Board power in | XT90 female, wired to PCB pads | 40 A |
| F101 + clips | Input fuse | Conquer AXT 40A 60V (PF) in 2 × Littelfuse 01240061H | 40 A slow blow, 60 V DC |
| D101 | Input TVS | 8.0SMDJ58A | 58 V standoff |
| R101 | Current sense | Stackpole CSSK3637FTL750 | 0.75 mΩ, 1 %, 4-terminal |
| Q101 | Hot-swap FET | Infineon IPB017N10N5LFATMA1 | 100 V, D2PAK-7 |
| R108 | Gate series | RC0603JR-070RL | 0 Ω (10 Ω if the gate rings) |
| C101, C102 | Bulk | Panasonic ECA-2AM101 | 100 µF, 100 V electrolytic |
| C103 to C106 | Bulk ceramic | 1210 X7R | 2.2 µF, 100 V |
| U101 | Hot-swap controller | TI LM5066IPMHE/NOPB | HTSSOP-28 |
| C107, C108 | VDD, VREF bypass | 0805 X7R | 1 µF |
| C109 | Fault timer | Samsung CL21B104KBCNNNC | 100 nF X7R |
| R106 | Power limit | RT0805BRD0723K7L | 23.7 kΩ, 0.1 % |
| R102, R103 | UVLO backstop | RMCF0805FT49K9, RMCF0603FT4K22 | 49.9 kΩ, 4.22 kΩ, 1 % |
| R104, R105 | Power good | RC0805FR-07130KL, RC0805FR-0710K7L | 130 kΩ, 10.7 kΩ, 1 % |
| R107 | PGD pull-up to VDD | RK73H1JTTD1003F | 100 kΩ |
| Q103, C113 | FET temperature | MMBT3904LT1G, 1 nF C0G | Diode-connected, at Q101 |
| U102 | Reference | TI REF3312AIDBZT | 1.25 V, ±0.15 % |
| C110, C111 | Reference in / out | 0805 X7R | 1 µF |
| U103 | Comparators | TI LM393LVDR | Open drain, SOIC-8 |
| C112 | U103 bypass | 0805 X7R | 100 nF |
| R109, R114 | OV, UV top | Vishay TNPU0805102KAYEA00 | 102 kΩ thin film |
| R110 | OV bottom | Panasonic ERA-8ARW2551V | 2.55 kΩ, 0.05 % |
| R115 | UV bottom | KOA RN73R1JTTD3701B25 | 3.70 kΩ, 0.1 % |
| C114, C115 | Divider noise filter | 0805 X7R | 10 nF |
| R111, R116 | Hysteresis | Vishay CRCW08051M00FKEA | 1.00 MΩ |
| R112, R117 | Comparator pull-ups | CRCW080510K0FKEA | 10 kΩ |
| R113 | Series to OVLO | RC0805FR-071KL | 1 kΩ |
| D102 | UV to UVLO | BAT54LT1G | Cathode to the comparator output |
| Q102 | Fail-safe | Diodes DMN2004DMK-7 | Dual N-FET, V<sub>GS(th)</sub> ≤ 1.0 V |
| R118 | Q102A gate pull-up | ERJ-6ENF1003V | 100 kΩ |

## Known deviation: loads on VDD

U101's VDD (its internal 4.9 V regulator) also powers the REF3312, the LM393LV, the comparator pull-ups and Q102A's gate pull-up. The LM5066I datasheet says VDD may pull up its own logic pins but "should not be loaded with other integrated circuits". The total load is about 1 mA, far inside the 10 mA that VDD is specified at, so it works. It is still outside the datasheet's guidance, so the test board checks VDD while the comparators switch (IN-16). For the limb boards we either keep it after that check or give the reference and comparator their own small regulator from the 48 V bus.

## Changes on the test board

- **C109 is X7R, not C0G.** X7R drifts more with temperature and voltage, so the fault time can come out shorter than 5.2 ms. If start-ups trip, fit 150 nF.
- **C101 and C102 are general-purpose electrolytics.** The design calls for polymer or hybrid caps with at least 1 A ripple rating each. These are fine for the bench but get replaced before motors run from the board.
- **R108 is 0 Ω.** It becomes 10 Ω if the gate rings during start-up or current limiting.

## Open items

- Fuse curves against real peak durations, once actuator current profiles are in.
- Measure pack DCIR to confirm the loop resistance is at least 25.5 mΩ, so F101's 2 kA breaking rating holds. The pack alone is about 25 mΩ, right at the line, but the BMS, contactor, Class T fuse and wiring add to it. The 300 A Class T main fuse also clears a 2 kA fault on its own, so it backs F101 up.
- Decide on VDD loading for the limb boards (keep, or add a separate regulator) after IN-16.
- Re-read the IPB017N10N5LF SOA curve before release.
