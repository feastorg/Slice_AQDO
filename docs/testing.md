---
title: "Testing"
description: "First power-up and results."
---

# Testing

The board is not built, so nothing has been measured. Values marked "calculated" are mine. If a step
fails, switch off, do what it says, and repeat it before you go on. The simulation of the front end:
[README](../README.md#use).

- **You need** a Nano with the test sketch; a bench supply for 12 V with a current limit and an output
  switch; a meter; an oscilloscope; three plug wires for the bus socket J1; 1 kΩ on two clip leads, the
  **stop lead**; a BNC lead with two clips; a 1.5 V AA cell with 33 kΩ, 10 kΩ and another 1 kΩ, the **test
  cell**; and for the last section a galvanic oxygen probe with a BNC plug, two beakers, water, sodium
  sulfite, a thermometer, gloves and safety glasses.
- **The test sketch** is in `firmware/`. Load it with the Nano on the desk, from the repo's root:
  `pio run -d firmware -t upload`, then `pio device monitor -d firmware`, 115200 baud. It takes no
  commands. Once a second it prints a line such as `A0:308 D2:0`: one raw reading of A0 in ADC counts, not
  averaged, and the Nano's D2, where 0 is stop. On the desk both inputs are open, so any values are right
  there. On the board D1 is blue for a second after a reset, then red while the Nano's D2 is 0 and green
  while it is 1. **Without the stop lead `D2:0` and red are right.** Opening the monitor usually resets
  the Nano. It has not run on a board.
- **What can hurt.** This board has no dangerous voltage and no hot part. The board itself can be destroyed:
  nothing protects U1 against reversed polarity, and 12 V on a signal pin destroys the Nano. Plug wires into
  J1 only with everything off. **The probe's filling solution can be caustic** (some makers use sodium
  hydroxide). Read its label first. Wear gloves and safety glasses when you fill the probe, and rinse spills
  with plenty of water. Sodium sulfite: keep it off skin and eyes, and never mix it with acid, which sets a
  harmful gas free.
- **The probe goes on last,** in a beaker. No step here puts it in a tank, least of all in one with fish:
  the input is not isolated, and one side of the probe is this board's ground. Sodium sulfite takes the
  oxygen out of water: it never goes near a tank.
- **"Switch off"** means: take the USB cable out, switch the 12 V off, and wait until +5V reads under 0.5
  V. **If something smokes or gets hot: the 12 V first, at the supply's output switch, then USB.**
- **Where to clip.** Ground is J2's shell. Oscilloscope ground only there, never on J2's centre: an
  earthed oscilloscope or a PC earths the board, which is harmless until a probe stands in earthed water.
  "+12V" is the bare pad of D2, which is not fitted, nearer the bus socket J1, "+5V" the Nano's 5V pin
  (with the Nano out: the 4th hole from the end away from "USB", on the side away from the bus socket),
  "+3V0" the end of C6 nearer R5, "A0" the end of R5 nearer the board's LED edge.

## Before power

1. **Look.** Lay the board on something that does not conduct, with the Nano out and J2 empty. D2, C10 and
   C11 stay empty. IC1: its pin 1 is at the dot on the board.
2. **Measure,** meter on ohms. A climbing reading can take a minute.

   | Red lead | Black lead | Good | If not |
   | --- | --- | --- | --- |
   | +12V | GND | climbs above 10 kΩ | near 0: a short, or C1 |
   | +5V (socket, 5V) | GND | climbs above 1 kΩ | near 0: a short near U1, L1 or D1 |
   | +3V0 | GND | climbs above 1 kΩ | near 0: a short near U2, IC1, C5 or C6 |
   | U1 pin 1 (back, at `*`), on the pin itself | +5V | under 1 Ω | open: solder it. Without it +5V follows the 12 V and destroys D1 and U2 |
   | J2's centre | J2's shell | 7.3 to 7.7 kΩ | open: R1 or J2's joints. Near 0: a short at J2 |

## First power

A plug wire from the supply's minus in J1 pin 1 ("GND", at the end toward the gear logo), one from its
plus in J1 pin 2 ("12V"), **limit 0.2 A**. Check the polarity at the wire ends with the meter first. Pin
3, beside the plus, is the bus clock SCL: 12 V must not touch it. Use the output switch, not a live plug.
J2 empty.

3. Nano out. Set 6 V and switch on: +5V stays near 0 V. Raise it slowly to 12 V: +5V comes at 7.1 to 8.1 V
   and reads 4.95 to 5.10 V, +3V0 reads 2.9 to 3.1 V, and under 0.05 A flows. Lower the supply: +5V goes
   at 6.1 to 7.4 V.
   - +5V above 5.2 V: the 12 V off at once, then check U1's pin 1. From 5.1 to 5.2 V: write it down and go
     on. Supply at its limit: back to step 2.
   - +5V missing, or at other voltages: check R8, R9, U1 and L1. +3V0 wrong: U2 and C9.

## USB and 12 V together

4. Switch off and put the Nano in, its USB socket over the word "USB". No Loaf, limit 0.3 A. USB in, 12 V
   off: +5V reads 4.3 to 4.9 V (calculated), and +12V about 4 V, or less with the supply connected. D1 is
   blue for a second, then red: the stop line is open.
   - +5V outside 4 to 5.3 V: USB out, back to step 2. D1 dark: check D1, and that the sketch runs.
5. Oscilloscope on +5V, single shot, trigger at 5.3 V. Switch the 12 V on with USB in: the peak stays
   under 5.5 V, and +5V then reads 4.95 to 5.10 V. This once: normally the 12 V comes first. Switch the 12
   V off, wait 10 s, and repeat with the trigger halfway between the two readings of +5V: it must fire, or
   the first result proves nothing.
   - Above 5.5 V: check R8 and R9, and until then never have USB and 12 V on together.

## The front end, without a probe

From here on: 12 V on first, then USB. Meter on A0 and J2's shell.

6. **J2 empty.** A0 reads under 30 mV, and the sketch prints `A0:0` to `A0:6`.
   - Higher: check R1, R2 and IC1. A0 at +3V0: IC1 is turned round, or R4 is open.
7. **Test cell.** 33 kΩ and 1 kΩ in series across the AA cell. Clips across the 1 kΩ, the centre's clip on
   the side of the cell's plus, the BNC lead in J2. Measure **V** on the 1 kΩ in millivolts, about 40 mV.
   A0 / V lies between 36.5 and 38.7 (37.6 nominal), A0 about 1.5 V. The sketch prints 1023 × A0 / (+5V)
   after `A0:`, within 5 counts, with A0 and +5V as the meter reads them.
   - No change on A0: check R2 and IC1. Another ratio: check R3 and R4. Right at A0 but the counts are
     wrong: the Nano's seat, or its A0.
8. **The top and the wrong way round.** 10 kΩ in place of the 33 kΩ, so V is about 125 mV: A0 stops within
   30 mV of +3V0, and never above it. Swap the clips: A0 falls under 30 mV. A probe with its wires changed
   over looks like this, and like water without oxygen. Put the 33 kΩ and the clips back.
   - A0 above +3V0: check IC1 and U2.

## E-stop

This Slice drives nothing, so a stop has nothing to switch off here. It must read the line.

9. Nothing in J1 pin 6 ("ESTOP"): the sketch prints `D2:0`, which is stop, and D1 is red. Switch off, put
   the third plug wire in pin 6, clip the stop lead's 1 kΩ from it to the Nano's 5V pin, and check that it
   touches nothing else. Never leave the 1 kΩ out. Switch on: the wire reads about 4.9 V, the sketch
   prints `D2:1`, and D1 is green.
   - Always `D2:0`: check R6, R10 and U3. Always `D2:1`: check R7 and U3. In both cases switch off and
     take the stop lead and its wire off before you go on.
10. **On a Loaf** with its e-stop wired and no other Slice in it. Switch off and take the supply's wires
    out of J1. The test cell stays on J2. Seat the Slice with the Loaf off. Loaf on, then USB: A0 / V is
    as before, within 2 %. Stop released: `D2:1`, green. Pressed: `D2:0`, red. Released: `D2:1`, green.
    Then USB out **first**, and the Loaf off.
    - Wrong only here: check the Slice's seat and the Loaf's e-stop.

## An hour in the case

11. Back on the bench supply: everything off, plug wires as under First power, polarity checked with the
    meter again, limit 0.3 A. The test cell with 33 kΩ on J2, the case closed as far as the leads allow.
    Note V, A0 and +3V0 at the start and after one hour. Read them with the case open, then close it. A0 /
    V has moved by less than 2 % (my own limit), and nothing on the board is too hot to touch.
    - If it moved more: note +3V0, then check IC1's joints, R3 and R4. In both cases switch off, and take
      the test cell apart, or it runs down.

## Probe

Only a galvanic oxygen probe that gives at most 79 mV, filled as its maker says. Never a pH, ORP or
conductivity probe: they fit J2 and can read as a normal oxygen value. The beakers stand on wood or
plastic, with no earthed heater, stirrer or thermocouple in them.

12. Switch off, put the probe in, its tip in the air just above water. Switch on and wait until A0 moves
    by less than 5 mV in 10 s. It stands between 0.1 and 2.9 V; one maker's example is 1.6 V, in water
    full of air at 25 °C. Write A0 and the temperature down: this is your probe's figure.
    - Under 30 mV: the probe is reversed, shorted, open or not filled. At +3V0: this probe gives more than
      79 mV and does not fit this board.
13. Stir about 2 g of sodium sulfite into 100 ml of water, far more than the oxygen in it needs
    (calculated), and put the tip in: A0 falls below 30 mV, in some minutes. Rinse it. In the air again it
    comes back to within 10 % of the first figure (my own limit).
    - It does not fall: old solution, or not an oxygen probe. It does not come back: rinse it longer, then
      look up what its maker says about the membrane.
14. The tip in plain water. Stir gently until A0 is steady, keep stirring, and pull the USB cable out: A0
    moves by less than 20 mV (my own limit). If it jumps, a current flows through the probe to earth: find
    what earths the beaker. In both cases switch off, take the probe out, and store it as its maker says.

**A board that passes this page is still not ready for** a tank: read "Probes in one tank" in the README
first. The test sketch has no calibration, no temperature correction and no alarm for a dead probe, and
the bus lines SDA, SCL, INT and SYNC have not been tested.

## Results

| What | Expected | Read | Date |
| --- | --- | --- | --- |
| Board number, sketch, instruments, probe | | | |
| 3: +5V comes, reads, goes | 7.1 to 8.1 V, 4.95 to 5.10 V, 6.1 to 7.4 V | | |
| 3: +3V0 | 2.9 to 3.1 V | | |
| 5: peak on +5V | under 5.5 V | | |
| 6: A0, J2 empty | under 30 mV | | |
| 7: A0 / V | 36.5 to 38.7 | | |
| 11: A0 / V after an hour | within 2 % | | |
| 12 and 13: A0 in air, without oxygen, in air | 0.1 to 2.9 V, under 30 mV, within 10 % | | |
| 8, 9, 10 and 14: as written | yes | | |
