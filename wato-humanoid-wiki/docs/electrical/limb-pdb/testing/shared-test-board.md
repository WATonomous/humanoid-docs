---
title: "Shared test board: bring-up"
sidebar_label: "Shared test board bring-up"
description: "Bring-up procedure and test sheet for the first assembled limb PDB test board."
sidebar_position: 1
---

# Shared test board: bring-up

[Back to overview](../index.md) · [Design page](../design/shared-test-board.md)

## 1. Reason for testing

This is the first assembled limb PDB, hand-soldered, and it will sit on a 48 V bus. Most first-board failures are assembly faults: a bridge, a reversed part, a wrong value or a cold joint. Bring-up catches those with a meter and a current-limited supply before full voltage goes on, and confirms the board is safe to leave powered. It then hands over to the block tests in order: [input stage](input-stage.md), [48 V channels](motor-channel-48v.md), [hub interface](hub-interface.md). It finishes with a heat run.

## 2. What we need to test

1. **Inspection.** Solder joints, part orientation and part values against the BOM.
2. **Unpowered resistance.** No shorts on any power net, and both hot-swap FETs not shorted.
3. **First power below the UV trip.** Current draw, the LM5066I VDD rail, the 1.25 V reference.
4. **Full voltage, not armed.** The board stays off at 48 V with the hub cable unplugged.
5. **Block tests,** each on its own page.
6. **Power-up sequence.** The order the hub firmware will use: input first, channels off, then channels on one at a time.
7. **Whole board running.** Idle current and a heat run at the highest current the bench can deliver.

**Equipment:**
- Bench supply, 0 to 60 V, at least 6 A (10 A preferred).
- DMM.
- 2-channel scope.
- DC electronic load rated for 60 V.
- A 3.3 V I2C master that can send PMBus commands: a USB-I2C adapter or a Nucleo, with 2.2 kΩ pull-ups on SDA / SCL and 10 kΩ on SMBALERT_N.
- GH 8-pin cable.
- XT90 and XT30 pigtails.
- IR thermometer.
- A heavy shorting lead and a switch.

**Before you start:**
- Pull all F201 blades out. The channels stay isolated until the input stage has passed.
- Wear safety glasses for every short-circuit test.

## 3. Possible problems on the first prototype

- **Bridges on the LM5066I pins** (HTSSOP-28, 0.65 mm pitch). Usually shows up as a missing VDD (4.9 V), no PMBus reply, or a controller that never turns its FET on.
- **Exposed pad not soldered** under an LM5066I. Hand-soldering needs hot air or solder fed through the thermal vias from the bottom. The part may still work but runs hot, and readings can be noisy.
- **Cold FET tabs.** The D2PAK-7 tabs sit on large copper pours that pull heat away from the iron. A cold tab joint shows up as a FET that runs warm under load or a large voltage drop across it. Preheat the board or use a hot plate.
- **Reversed polarized parts:**
  - Electrolytics C101 and C102 (+ goes to VBUS_48V).
  - TVS D101 and D201 (cathode band to the 48 V side). A reversed TVS conducts like a diode and hits the supply's current limit on first power.
  - BAT54 D102 (cathode toward the comparator).
- **Mixed-up resistor values.** Several near values sit on the same board: 10.7 kΩ / 10.2 kΩ, 4.22 kΩ, and the 0.75 / 1.0 mΩ shunts. A wrong one moves a threshold. The block tests show it as a trip point out of range.
- **Fuse clip spacing.** The AXT is a 1 inch fuse. Clips soldered at the wrong spacing hold it loosely, and it gets warm under load. Solder the clips with the fuse sitting in them.
- **Pigtail polarity.** XT90 and XT30 pigtails soldered to pads are easy to swap. Check them with the meter before any supply goes on.
- **"Off" outputs that read a few volts.** VBUS_48V and the XT30s read about 5 to 6 V at 48 V in with the board off. That is the LM5066I's internal 1 MΩ from SENSE to OUT leaking into the power-good dividers, not a leaking FET. It drops to near zero with a 1 kΩ resistor across it.

## 4. Test sheet

Fill in Measured and Result (Pass / Fail / Retest) as you go.

| ID | Test | How | Pass if | Measured | Result |
|---|---|---|---|---|---|
| TB-01 | Solder inspection | Loupe on U101 and both U201s (pins and exposed pad edge), U103, Q101 and both Q201 tabs, all SOT-23 / SOT-23-6 parts | No bridges, every joint wetted, FET tabs flowed onto the pad | | |
| TB-02 | Polarity | C101, C102, D101, both D201, D102, Q102 / Q202 pin 1, U101 / U201 / U103 pin 1 | All match the assembly drawing | | |
| TB-03 | Values | Check R105 (10.7 kΩ), both R205 (10.2 kΩ), R110 (2.55 kΩ), R115 (3.70 kΩ), R101 and R201 markings (0.75 mΩ) | All match the BOM | | |
| TB-04 | Input to GND | Blades out, DMM ohms across the XT90 pigtail | Settles around 25 kΩ (the three dividers in parallel are 27 kΩ). Under 1 kΩ is a short | | |
| TB-05 | Q101 not shorted | DMM diode mode, red on VBUS_48V, black on VIN_F (fuse clip side); then swap leads | About 0.3 to 0.7 V one way (body diode), open or slowly climbing the other. 0 V both ways = shorted FET | | |
| TB-06 | VBUS_48V to GND | DMM ohms | Climbs as C101 / C102 charge, settles above 10 kΩ | | |
| TB-07 | Q201 not shorted (each slot) | Diode mode, red on the XT30 +, black on the holder's R201 side | About 0.3 to 0.7 V one way, open the other | | |
| TB-08 | Motor outputs to GND (each slot) | DMM ohms across each XT30 pigtail | Above 10 kΩ | | |
| TB-09 | Logic nets to GND | DMM ohms: each LM5066I VDD, U102 output (1V25) | Above 1 kΩ | | |
| TB-10 | First power | Supply 30 V, current limit 0.1 A, hub cable unplugged. 30 V is below every turn-on threshold | Input current under 15 mA. Nothing warm after 1 minute | | |
| TB-11 | U101 VDD | DMM, VDD (C107) to GND | 4.60 to 5.15 V | | |
| TB-12 | Reference | DMM on U102 output | 1.2481 to 1.2519 V | | |
| TB-13 | Full voltage, not armed | Raise to 48 V, hub cable still unplugged | Input current under 15 mA. PGD (TP101) low. VBUS_48V about 6 V, dropping below 0.5 V with 1 kΩ across it | | |
| TB-14 | Block tests | Run the input stage page, then the 48 V channel page, then the hub interface page | All pass or are signed off | | |
| TB-15 | Power-up sequence | 48 V in, 470 µF 100 V on each XT30. ARM_IN high; wait for input power good; OPERATION = 00h to 41h and 42h; ARM_CH high; then OPERATION = 80h to one slot, wait for its PGD, then the other. Scope VBUS_48V and the input's TIMER (C109) | Input comes up with no channel load and TIMER peak under 2.5 V. Each channel starts on its own with no latch. The input never latches and its TIMER does not move while the channels start | | |
| TB-16 | Idle current, running | 48 V, armed, both blades in, both channels on, no load | About 20 to 30 mA. Investigate above 50 mA | | |
| TB-17 | Heat run | One channel loaded at the most the supply can hold (10 A or more) for 15 minutes. IR on Q101, R101, F101 clips, Q201, R201, F201 holder, XT90 and XT30 | Nothing above 60 °C | | |
| TB-18 | Temperature telemetry after the heat run | READ_TEMPERATURE_1 (8Dh) on 40h and the loaded slot, against the IR reading on each FET | Within 10 °C | | |
