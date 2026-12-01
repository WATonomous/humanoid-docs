---
title: "48 V motor channel: tests"
sidebar_label: "48 V motor channel tests"
description: "Test procedure and sheet for the 48 V motor channels: control, load, start-up into capacitance, faults and the regen rule."
sidebar_position: 3
---

# 48 V motor channel: tests

[Back to overview](../index.md) · [Design page](../design/motor-channel-48v.md)

## 1. Reason for testing

Every 48 V motor on the robot sits behind one of these channels. Each one has to switch on and off when told, carry its motor's current, report it correctly, start into the motor's input capacitance without tripping, and shut itself off on a short without blowing its fuse or disturbing the rest of the board. The arm and leg boards repeat this sheet 11 times each side, so a mistake caught here is fixed once instead of 22 times.

## 2. What we need to test

- **Control.** Each channel answers at its address, follows ARM_CH and its own PMBus OPERATION command, and turns off when its fuse is pulled.
- **Load.** It carries current, and its current and temperature telemetry agree with the meters.
- **Start-up into capacitance.** We find out how much margin the 100 nF timer has, and measure a real motor's input capacitance to size the final C<sub>TIMER</sub>.
- **Fault handling.** Starting into a short is power-limited, times out and latches without blowing the blade. A short while running latches the channel without taking down the input or the other channel.
- **The regen rule.** Nothing on a channel cuts before the input stage does.

**Setup:**
- The input stage has passed its tests. Input at 48 V, ARM_IN high.
- Fit 10 A blades (0891010) for these tests.
- Each channel's output is its XT30 pigtail.
- PGD for each slot is TP201.

**Current conversion (CL = GND).** Y is the raw word read back.

```
READ_IIN (89h)    I = (Y x 100 - 100) / (7645 x R_SNS in mOhm)
                  test board, 0.75 mOhm: I = (Y x 100 - 100) / 5734
                  limb boards, 1.0 mOhm: I = (Y x 100 - 100) / 7645
```

## 3. Possible problems on the first prototype

- **Channels switch on by themselves.** The LM5066I powers up with OPERATION = 80h, so both channels come on the moment ARM_CH goes high. This is expected. Firmware that wants a channel off has to write 00h before raising ARM_CH.
- **Swapped addresses.** Slot 1 is strapped to 42h and slot 2 to 41h on this board. A misplaced strap can swap them or put two channels on the same address, which shows up as garbled replies. Fitting one blade at a time (CH-01) tells you which address belongs to which slot.
- **Current scaling in firmware.** The test board uses 0.75 mΩ sense resistors, and the limb boards will use 1.0 mΩ. Code written with the wrong value reads 33 % high or low.
- **Start-up trips on a real motor.** If a motor has more input capacitance than the 100 nF timer can cover (about 350 µF at 1.0 mΩ or 460 µF at the test board's 0.75 mΩ, worst case with 1.2× margin), the channel latches on every power-up. The fix is a bigger C<sub>TIMER</sub>, from the table on the design page.
- **The other channel, or the input, blinks during a hard short.** When one output is shorted while running, VBUS_48V can dip for a few microseconds before the faulted channel's circuit breaker acts. If it dips below about 31.8 V, the other channel's UVLO can turn it off and back on. On this test board the input stage may also trip: it uses the same 0.75 mΩ sense resistor as the channels, so its circuit breaker trips at the same current. That is acceptable here only. The limb boards' 1.0 mΩ channels trip at a lower current than the 0.75 mΩ input, which gives them margin.
- **OUT driven negative when a channel opens.** The cable's inductance pulls the output below ground until D201 conducts. The LM5066I's OUT pin is only rated to −0.3 V, and the TVS's forward drop is more than that at high current. The test board has no Schottky, so CH-11 and CH-13 measure how far negative OUT goes.
- **Low or noisy current readings at light load.** At 1 A the sense resistor drops under a millivolt, so ADC offset dominates. Judge accuracy at 5 A and above.
- **Output TVS reversed.** D201 reversed puts a forward diode across the output. The channel goes straight into a fault the first time it turns on.
- **Gate ringing.** Same as the input stage. R207 is 0 Ω; fit 10 Ω if GATE rings on the scope during start-up or a fault.

## 4. Test sheet

Do every test on both slots unless it says otherwise.

| ID | Test | How | Pass if | Measured | Result |
|---|---|---|---|---|---|
| CH-01 | Address per slot | Fit slot 1's blade only, scan. Then slot 2's only, scan | Slot 1 adds 42h, slot 2 adds 41h. Matches the silkscreen | | |
| CH-02 | On with ARM_CH | Both blades in. ARM_CH to 3.3 V, no PMBus writes | Both outputs within 0.1 V of VBUS_48V. Both PGD high | | |
| CH-03 | Off with ARM_CH | ARM_CH to GND | Both GATEs drop within 1 ms. PGD low. XT30 reads about 5 V open circuit, under 0.1 V with 1 kΩ across it | | |
| CH-04 | PMBus on / off | ARM_CH high. OPERATION (01h) = 00h, then 80h, on one slot at a time | That slot turns off, then back on. The other slot never changes | | |
| CH-05 | Fuse pulled | Pull one blade while running | That slot's output off and its address gone from a scan. Other slot unaffected | | |
| CH-06 | Gate drive | DMM, GATE to the XT30 + | 11 to 15 V | | |
| CH-07 | Load and current telemetry | Electronic load at 1, 5 and 10 A | Output stays on. READ_IIN within 5 % of the load at 5 A and 10 A. Input (40h) READ_IIN about equal to the channel's | | |
| CH-08 | Temperature telemetry | After 10 minutes at 10 A, READ_TEMPERATURE_1 against IR on Q201 | Within 10 °C | | |
| CH-09 | Start into capacitance | OPERATION = 00h. Put a 470 µF, 100 V electrolytic on the XT30. Scope output and TIMER (C208). OPERATION = 80h | Output comes up, no latch. TIMER peak about 1.5 V (0.75 mΩ). Above 3 V means C<sub>TIMER</sub> must grow before motors. Discharge the cap afterwards | | |
| CH-10 | Motor input capacitance | Motor unpowered and disconnected. DMM capacitance range across its power leads. One of each motor type | Record the value. It sets C<sub>TIMER</sub> for that motor | | |
| CH-11 | Start into a short | OPERATION = 00h. Short the XT30 with a heavy lead. OPERATION = 80h. Scope TIMER and GATE | TIMER reaches 3.9 V in about 5.2 ms (3.7 to 7.5 ms), then latched off. Blade intact. Input and other slot stay on. SMBALERT_N low. STATUS_WORD shows a fault. Record the most negative OUT voltage when the gate shuts (scope on the channel's OUT pin) | | |
| CH-12 | Latch recovery | Remove the short. (a) OPERATION 00h, then 80h, then CLEAR_FAULTS. (b) Repeat CH-11, then ARM_CH low for 0.5 s, then high | Channel back on both times (b restarts both slots). SMBALERT_N back high | | |
| CH-13 | Short while running (do last) | Channel on with a 1 A load. Close a switch that shorts the XT30. Do not touch the wire across by hand | Channel latches off. Blade intact. Note whether the other slot or the input blinks (acceptable on this board). Record the most negative OUT voltage. CH-06 and TB-07 still pass afterwards | | |
| CH-14 | Regen rule | Both channels on. Raise the input from 50 V towards the OV trip | Both channels stay on until the input stage cuts the whole board (IN-07). No channel turns off first | | |
| CH-15 | Real motor start (one per motor type) | Connect the motor via its pigtail. Channel off, then OPERATION = 80h | No latch. Record the TIMER peak | | |
