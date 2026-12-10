---
title: "Hub interface"
description: "JST GH link between each limb PDB and the hub: PMBus, SMBALERT, fail-safe arm lines, ground PTC and power-up sequence."
sidebar_position: 4
---

# Hub interface

[Back to overview](../index.md) · [Design inputs](system-requirements.md) · [Test page](../testing/hub-interface.md)

Each limb board talks to the hub board over one 8-pin JST GH cable. The cable carries the limb's PMBus (I2C) lines, an alert line, and the two arm lines that turn the board and its channels on. The limb side (HubIF.SchDoc) has no supply and no MCU. It protects the lines, holds the arm lines low when nothing drives them, and keeps motor return current out of the cable.

![Hub interface schematic (HubIF.SchDoc)](/img/limb-pdb/hubif-schematic.png)

## Connector pinout (J301, JST GH 8-pin)

| Pin | Signal | Direction | Limb side |
|---|---|---|---|
| 1 | SDA | Both | 33 Ω series, ESD |
| 2 | GND_HUB | n/a | To board GND through F301 |
| 3 | SCL | Hub to limb | 33 Ω series, ESD |
| 4 | GND_HUB | n/a | To board GND through F301 |
| 5 | SMBALERT_N | Limb to hub | 33 Ω series, ESD |
| 6 | ARM_IN | Hub to limb | 1 kΩ series, 100 kΩ pull-down, ESD |
| 7 | ARM_CH | Hub to limb | 1 kΩ series, 100 kΩ pull-down, ESD |
| 8 | Spare | n/a | Not connected |

## How it works

- **Fail-safe arming.** ARM_IN enables the input stage and ARM_CH enables every 48 V channel. Each line has a 100 kΩ pull-down on the limb side. An unplugged cable, a hub in reset (STM32 pins come up high-Z) or a broken wire all read as low, and low means off.
- **Arm line level.** The hub drives 3.3 V through the 1 kΩ series resistor into the 100 kΩ pull-down, so the fail-safe FET's gate sees 3.3 × 100 / 101 = 3.27 V. The DMN2004DMK's gate threshold is at most 1.0 V.
- **I2C pull-ups live on the hub,** at 3.3 V: 2.2 kΩ on SDA and SCL, 10 kΩ on SMBALERT_N. The limb board adds only series resistors. A limb board on the bench needs a master that supplies these pull-ups.
- **Ground PTC (F301).** GND_HUB reaches board GND only through a resettable PTC. If a limb's XT90 ground connection opens, the board's whole return current would try to flow through the thin GH cable and the hub. The PTC trips and stops that. It has to be rated for the full bus voltage, because in that fault it sees the whole bus.
- **ESD.** Two 4-channel TI TPD4E1U06 arrays at the connector cover all five signal lines.

## Chosen values

| Part | Value | Check |
|---|---|---|
| Hub pull-ups SDA, SCL | 2.2 kΩ to 3.3 V | Allowed range for about 300 pF of bus (8 LM5066I + 0.7 m cable): 967 Ω to 3.9 kΩ |
| Series on SDA, SCL, SMBALERT_N | 33 Ω | Low level at the LM5066I = 0.4 V + 3 mA × 33 Ω = 0.5 V, under its 0.9 V V<sub>IL</sub> |
| Series on ARM_IN, ARM_CH | 1 kΩ | Limits current if the cable is shorted |
| Pull-down on ARM_IN, ARM_CH | 100 kΩ | Gate at 3.27 V when armed, 0 V when floating |
| F301 | Bel Fuse 0ZRC0025FF1E | 90 V, 250 mA hold, 500 mA trip, 1.25 to 2.28 Ω before tripping |
| ESD arrays | TI TPD4E1U06DBVR × 2 | 5.5 V working, 0.8 pF per line |
| Bus speed | 100 kHz (standard mode) | Rise time needed under 1 µs |

```
Pull-up range       R_P,max = t_r / (0.8473 x C_b) = 1 us / (0.8473 x 300 pF) = 3.9 kOhm
                    R_P,min = (V_DD - 0.4 V) / 3 mA = 2.9 / 3 m = 967 Ohm        (NXP UM10204)
Low level at limb   V_low = 0.4 V + 3 mA x 33 Ohm = 0.5 V   (< 0.9 V)
Arm gate voltage    V_G = 3.3 V x 100 k / (1 k + 100 k) = 3.27 V
Ground PTC current  I_GH = I_limb x R_return / R_GH-path < 46.4 A x 2.6 mOhm / 1.25 Ohm = 0.097 A  (normal sharing;
                    the PTC alone is at least 1.25 Ohm, and the cable adds more)
```

## Power-up sequence

Every LM5066I powers up with OPERATION = 80h (on). If ARM_IN and ARM_CH rise together, every channel starts as soon as the bus passes 32.8 V, partway through the input's own ramp. The input would then be charging every motor's input capacitance inside its 5.2 ms fault time, which is sized only for the board's own capacitance. With about 1 mF of motors on an arm board, the input's start-up runs to about 7 ms and latches. The hub firmware brings a limb up in this order:

1. ARM_IN high.
2. Wait for the input stage's power good (read STATUS_WORD on 40h, or wait about 20 ms).
3. Write OPERATION = 00h to every channel.
4. ARM_CH high.
5. Turn the channels on one at a time (OPERATION = 80h), each after the last one's power good.

To turn a limb off, drop ARM_CH and then ARM_IN, or just drop ARM_IN.

## Known risk: lost XT90 ground

F301 keeps motor return current out of the GH ground wire if a limb's XT90 ground opens. It does not protect the signal lines. Once F301 trips, the limb's ground floats up towards +48 V relative to the hub. The limb's ESD diodes and the LM5066I's own pin diodes then conduct from limb ground into SDA, SCL and SMBALERT_N. Only 33 Ω sits between that and the hub's STM32 pins, which allows well over an amp, far past any pin's rating. The ARM lines see about 44 mA through their 1 kΩ.

The fix goes on the hub side, which is not laid out yet: an isolated or ground-offset-tolerant buffer on each limb's GH lines is the real fix; at the very least, series resistance and clamp diodes at the STM32 pins. Until the hub has one of these, a broken limb ground wire can destroy hub pins. The limb-side sheet does not change.

## Parts list (as built)

| Ref | Function | Part |
|---|---|---|
| J301 | Hub cable connector | JST SM08B-GHS-TB (GH, 8-pin, right angle) |
| R301 to R303 | Series on SDA, SCL, SMBALERT_N | 33 Ω, 0805 (RC0805FR-0733RL) |
| R304, R306 | Series on ARM_IN, ARM_CH | 1 kΩ (RK73H1JTTD1001F) |
| R305, R307 | Arm pull-downs | 100 kΩ (ERJ-6ENF1003V) |
| D301, D302 | ESD arrays | TI TPD4E1U06DBVR |
| F301 | GND_HUB to GND | Bel Fuse 0ZRC0025FF1E |

The hub side (the STM32G474 hub board) has its own page.
