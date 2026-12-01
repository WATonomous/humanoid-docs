---
title: "Input stage: tests"
sidebar_label: "Input stage tests"
description: "Test procedure and sheet for the limb PDB input stage: arming, start-up, OV / UV thresholds, PMBus and fault handling."
sidebar_position: 2
---

# Input stage: tests

[Back to overview](../index.md) · [Design page](../design/input-stage.md)

## 1. Reason for testing

The input stage decides when the whole limb gets power. If its OV trip is high, the motors can see more than their 52 V working maximum. If its UV trip is high, a hard acceleration drops the limb. If the fault timer is short, the board trips on every start-up. These are all set by part values and tolerances, so we measure each one on real hardware before trusting it. We also confirm the telemetry the hub will rely on reads correctly.

## 2. What we need to test

- **Arming.** The board stays off without ARM_IN and turns on with it.
- **Start-up.** A smooth rise, with the fault timer well clear of its trip point.
- **UV and OV thresholds,** rising and falling, against the worst-case windows.
- **PMBus.** The device answers at 40h, and voltage, temperature and status read correctly.
- **Fault handling.** Starting into a short is power-limited, times out and latches, and the latch clears both ways (ARM_IN toggle and PMBus).
- **Current telemetry,** once a channel can carry load.
- **VDD under load.** U101's VDD also powers the reference and comparators, which the datasheet advises against. We check it holds steady while the comparators switch.

**Setup:**
- All F201 blades out, so only the input stage is live.
- Drive ARM_IN (J301 pin 6) from the I2C master's 3.3 V GPIO, or a jumper to its 3.3 V pin.
- GND_HUB (pins 2 and 4) to the master's ground.
- Read input voltage with the DMM at the fuse clip on the VIN_F side, not from the supply's display.
- PGD (TP101) is the easiest on / off indicator. It goes low whenever UV or OV cuts the board.

**PMBus conversions (CL = GND, R<sub>SNS</sub> = 0.75 mΩ).** Y is the raw word read back.

```
READ_VIN (88h), READ_VOUT (8Bh)    V = (Y x 100 + 140) / 4617   (VOUT: (Y x 100 - 500) / 4602)
READ_IIN (89h)                     I = (Y x 100 - 100) / (7645 x 0.75) = (Y x 100 - 100) / 5734
READ_TEMPERATURE_1 (8Dh)           T = Y / 16  (degC)
```

## 3. Possible problems on the first prototype

- **Bench supply sags during start-up.** The hot-swap starts in power limit at about 5.8 A, and current rises toward the end of the ramp. If the supply's current limit is set low, the input sags. If it sags below the 35.3 V UV trip, the board shuts off and retries, which looks like a stuttering start. Set the supply limit to at least 6 A, ideally 10 A.
- **The supply can't reach the OV trip.** A 30 V or 50 V bench supply cannot test a 51.4 V trip. Use a 60 V supply, or two in series with care.
- **Supply display versus the real voltage.** Bench supply readouts are often off by 0.5 % or more, which is the same size as the tolerance we are checking. Use the DMM at the board.
- **Overshoot while stepping.** Turning a coarse knob near a threshold can overshoot by more than the hysteresis. Use the fine adjust, in 0.05 to 0.1 V steps.
- **Gate ringing.** With R108 at 0 Ω, the gate can ring during start-up or current limiting. It shows on the scope as a burst on GATE or VBUS_48V. If it shows, fit 10 Ω in R108.
- **Fault time shorter than expected.** C109 is X7R, not the C0G the design asks for. The timer can trip early. If TIMER climbs past about 3 V during a normal start-up, go to 150 nF.
- **Kelvin traces swapped.** If VIN_K and SENSE end up reversed, READ_IIN reads zero or negative under load, and the current limit doesn't work. This only shows once there is load, so IN-15 must not be skipped.
- **A re-arm that does nothing.** After a latch the TIMER cap has to discharge below 0.3 V through a 2.5 µA sink, which takes about 150 ms. Hold ARM_IN low for at least half a second before re-arming.
- **No PMBus reply.**
  - Check the master supplies pull-ups. The limb board has none.
  - Check it runs at 3.3 V and 100 kHz.
  - Check you are addressing 40h in 7-bit form (0x80 / 0x81 as 8-bit).
- **VDD sagging when the comparators switch.** VDD feeds the REF3312, the LM393LV and their pull-ups as well as U101 itself. If it dips when a comparator output changes state, thresholds move and U101 can glitch. IN-16 looks for this.
- **Over-temperature limits are off by default.** OT_FAULT_LIMIT and OT_WARN_LIMIT reset to 256 °C, so the controller will never trip on FET temperature until firmware sets them.

## 4. Test sheet

| ID | Test | How | Pass if | Measured | Result |
|---|---|---|---|---|---|
| IN-01 | Held off | 48 V in, ARM_IN floating | PGD low. GATE within 0.5 V of VBUS_48V or below it. VBUS_48V about 6 V (leakage), under 0.5 V with 1 kΩ across it | | |
| IN-02 | Armed | 48 V, ARM_IN to 3.3 V | VBUS_48V within 0.1 V of VIN_F. PGD high. GATE minus VBUS_48V = 11 to 15 V | | |
| IN-03 | Start-up waveform | Supply limit 10 A. Scope ch1 VBUS_48V, ch2 TIMER (C109), trigger on ARM_IN rising | Smooth rise in about 0.9 ms (under 2 ms). TIMER peak under 2.5 V. No latch | | |
| IN-04 | Disarm | Running, ARM_IN to GND. Scope GATE and VBUS_48V | GATE drops to VBUS_48V or below within 1 ms. PGD low. VBUS_48V then bleeds down slowly (bulk caps, no load) | | |
| IN-05 | UV turn-on (rising) | Armed. Step up from 33 V in 0.1 V steps, DMM at VIN_F | Turns on between 35.49 and 36.19 V (typical 35.84 V) | | |
| IN-06 | UV turn-off (falling) | Step down from 38 V in 0.1 V steps | Turns off between 34.99 and 35.69 V (typical 35.34 V). About 0.5 V below IN-05 | | |
| IN-07 | OV trip (rising) | Step up from 49 V in 0.05 V steps | Turns off between 50.87 and 51.89 V (typical 51.38 V). Stop at 52.0 V: not tripped = FAIL | | |
| IN-08 | OV reset (falling) | Step down from 52 V in 0.05 V steps | Back on between 50.38 and 51.38 V (typical 50.88 V). About 0.5 V below IN-07 | | |
| IN-09 | PMBus present | Scan the bus. Read MFR_ID (99h) on 40h | 40h answers. MFR_ID reads "TI" | | |
| IN-10 | Voltage telemetry | READ_VIN and READ_VOUT at 40 V and 48 V, against the DMM | Within 2 % of the DMM | | |
| IN-11 | Temperature telemetry | READ_TEMPERATURE_1 at room temperature | Within 10 °C of room temperature | | |
| IN-12 | Clean status | CLEAR_FAULTS (03h), then read STATUS_WORD (79h) | No fault bits set. Record the value | | |
| IN-13 | Start into a short | Supply off. Short VBUS_48V to GND at C101 with a heavy lead. Supply on at 48 V, limit 10 A, then arm. Scope TIMER and GATE | TIMER ramps to 3.9 V in about 5.2 ms (3.7 to 7.5 ms), then GATE stays low (latched). SMBALERT_N low. STATUS_WORD shows a fault. Q101 not warm | | |
| IN-14 | Latch recovery | Remove the short. (a) ARM_IN low for 0.5 s, then high. (b) Repeat IN-13, then OPERATION (01h) = 00h, then 80h, then CLEAR_FAULTS | Starts normally both times. SMBALERT_N back high | | |
| IN-15 | Current telemetry | After a channel passes CH-07: load it at 5 A and 10 A, read READ_IIN on 40h | Positive, within 5 % of the load current (plus about 0.02 A idle) | | |
| IN-16 | VDD under comparator load | Scope U101 VDD (C107), AC-coupled, while stepping through the UV and OV trips (IN-05 to IN-08). Also DMM on VDD with the board on | DMM reads 4.60 to 5.15 V. No dip on the scope bigger than about 0.1 V when a comparator switches. PMBus settings survive (read back a limit written earlier) | | |
