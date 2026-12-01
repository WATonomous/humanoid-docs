---
title: "Hub interface: tests"
sidebar_label: "Hub interface tests"
description: "Test procedure and sheet for the limb PDB hub interface: fail-safe arming, I2C signal quality, SMBALERT and ground."
sidebar_position: 4
---

# Hub interface: tests

[Back to overview](../index.md) · [Design page](../design/hub-interface.md)

## 1. Reason for testing

The hub interface is the only thing that lets the robot's brain turn a limb on, and the only thing that keeps the limb off when the brain isn't there. The cable is the most handled part of the system: plugged and unplugged, bent, made up by hand. We check the fail-safe holds for every way the link can fail (unplugged, hub in reset, broken wire). We also check the I2C signals are clean over the real cable, and that a lost XT90 ground can't push motor current through the hub.

## 2. What we need to test

- **Unpowered.** Series resistors, pull-downs, the ground PTC and the ESD arrays all measure right.
- **The cable.** It is wired pin-for-pin to our pinout.
- **Fail-safe.** The board stays off with the cable unplugged and with the master's arm pins floating, and the arm line reaches the right gate level.
- **I2C signal quality** over the real cable.
- **SMBALERT.** Asserts and clears.
- **Ground.** Hub ground carries no meaningful current in normal running, and the PTC trips if the XT90 ground opens (optional).

**Setup:** as for the input and channel tests. Use the GH cable that will be used on the robot, not a short bench lead.

## 3. Possible problems on the first prototype

- **No pull-ups on the bench.** The limb board has no I2C pull-ups by design. A bare USB-I2C adapter or Nucleo without them sees no ACKs. Add 2.2 kΩ to 3.3 V on SDA and SCL and 10 kΩ on SMBALERT_N at the master.
- **Reversed GH cables.** Pre-made GH cables come both straight and reversed (pin 1 to pin 8). A reversed cable puts SDA on the spare pin and ARM_CH on GND_HUB, so nothing answers and nothing arms. Ring out every cable before use.
- **5 V masters.** Some adapters default to 5 V logic. The design is 3.3 V, and the ESD arrays are rated 5.5 V working. Set the adapter to 3.3 V.
- **A bridged or rotated ESD array.** The TPD4E1U06 is a small SOT-23-6. If it is rotated or bridged, a line reads near 0 Ω to ground and the bus or an arm line is stuck low.
- **Header fit.** If J301 is fitted with the vertical GH header (BM08B-GHS-TBT) instead of the right-angle one, its pads don't fully match the footprint. Check every pin has continuity from the header to its series resistor.
- **Warnings are masked by default.** The LM5066I powers up with every warning (and the VIN UV fault) masked from SMBALERT_N; only real faults (current / power, circuit breaker, OV, over-temperature, FET shorted) pull it low. Firmware has to set ALERT_MASK (D8h) for the warnings it wants.
- **Misreading HI-11.** On the bench, the master's ground often ties in at the supply terminals, so the hub ground path is in parallel with the XT90 pigtail and the supply lead. The PTC then carries more current than it would on the robot. Tie the master's ground at the XT90 connector for HI-11.
- **Slow edges on a long cable.** Rise time grows with cable capacitance. If SCL or SDA edges approach 1 µs on the scope, the pull-ups on the hub side need to come down (not below about 1 kΩ).

## 4. Test sheet

| ID | Test | How | Pass if | Measured | Result |
|---|---|---|---|---|---|
| HI-01 | Ground PTC | Unpowered. DMM ohms from J301 pin 2 (GND_HUB) to board GND, then pin 4 | 1.25 to 2.28 Ω both (higher for about an hour after a trip) | | |
| HI-02 | Arm pull-downs | Unpowered. Pin 6 to GND_HUB, pin 7 to GND_HUB | About 101 kΩ each (1 kΩ + 100 kΩ), minus the PTC's few ohms | | |
| HI-03 | Bus lines not shorted | Unpowered. Pins 1, 3, 5 to GND_HUB | Above 100 kΩ (often open). Near 0 Ω = ESD array problem | | |
| HI-04 | Series resistors | Unpowered. Pin 1 to U101 SDA, pin 3 to U101 SCL, pin 5 to U101 SMBA. Pin 6 to Q102B gate, pin 7 to a Q202B gate | About 33 Ω for pins 1, 3, 5. About 1 kΩ for pins 6, 7 | | |
| HI-05 | Cable pinout | Ring out the robot cable end to end | Pin n to pin n on all 8 pins, matching the hub board's pinout | | |
| HI-06 | Arm gate level | 48 V, ARM_IN driven at 3.3 V. DMM on Q102B gate | 3.2 to 3.3 V | | |
| HI-07 | Unplugged | Board running, both channels on. Unplug the GH cable | Input GATE and both channel GATEs drop within 1 ms. PGDs low. Plugging back in and re-arming starts normally | | |
| HI-08 | Hub in reset | Cable plugged in. Set the master's ARM pins to high-Z input (or hold the master in reset) | Board stays off | | |
| HI-09 | I2C signal quality | Board running. Scope SDA and SCL at J301 during a scan, on the robot cable | Rise time (30 to 70 %) under 1 µs. Low level under 0.5 V. No ringing that crosses 0.9 V or 2.1 V | | |
| HI-10 | SMBALERT | 48 V in. On 40h: write ALERT_MASK (D8h) = 0xED04 (unmasks VIN OV warn, which is masked by default). Write VIN_OV_WARN_LIMIT (57h) = 0x081C (45 V). Then restore 57h = 0x0FFF and D8h = 0xFD04, and send CLEAR_FAULTS (03h) | SMBALERT_N goes low after the warn limit is written, and back high after the restore and clear | | |
| HI-11 | Hub ground current | Tie the master's ground to the XT90 negative at the connector, as on the robot. Run a 10 A channel load. DMM in mV from J301 pin 2 to board GND, divided by the HI-01 resistance | Under 50 mA in the hub ground. Record the voltage and the current. The voltage alone is not the pass limit: the PTC sits in parallel with the XT90 return, so it sees most of that path's drop | | |
| HI-12 | Lost XT90 ground (optional, do last) | Only with the master and hub disconnected: their signal pins would be damaged, see below. Replace the master's ground with a plain wire from GND_HUB to the supply negative, and clip no scope ground to the board. Run a 1 A load, then open the XT90 negative | F301 trips within seconds and the board drops out. Nothing else damaged. After reconnecting and an hour to cool, HI-01 passes again | | |

HI-12 only checks that F301 trips. It cannot check the signal lines: once F301 trips, the limb's ground floats towards +48 V and drives current into SDA, SCL, SMBALERT_N and the ARM lines through the ESD and LM5066I pin diodes. The hub board needs its own protection for this (see the [design page](../design/hub-interface.md#known-risk-lost-xt90-ground)) before this case can be tested with a hub connected.
