# Dissolved Oxygen Sensor (AQDO)

AQDO reads a dissolved-oxygen probe for aquaculture and water-quality
experiments. The probe plugs into a BNC jack (J2) and works into R1
(7.5k). IC1, a TP5551 op-amp on its own +3V0 rail from U2 (XC6206P302MR),
amplifies the probe voltage by 1 + R4/R3 (300k / 8.2k, about 37.6). The
result reaches the Nano's A0 through R5 (220 Ω).

**Board:** S, 70 × 100 mm · **MCU:** Arduino Nano, socketed ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_AQDO/)

## Connections

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| J2 | DO PROBE (BNC jack) | DO probe: centre pin to R1 and the amplifier input, shell to GND |

**Only a galvanic oxygen probe goes in this jack.** The other water slices use the same
BNC, and an ORP probe here can read as a normal oxygen value.

**Probes in one tank.** The probe input is not isolated, and the BNC shell is the
board's ground. Do not share a tank with an earthed pump or heater unless the
Loaf's supply floats and no USB cable is connected: a current through the water
upsets the reading and can damage the probe. If AQEC
must share the water, power it off while you read oxygen.

Put at most one sensor without isolation in a tank. AQPH, AQOR, AQEC, AQDO and any
grounded-junction thermocouple share the Loaf's ground. For the others use
Slice_ACAR_S2L, Slice_ACAR_L2L or Slice_AOEM, which isolate each probe, and
thermocouples with insulated junctions.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | ESTOP | E-stop input, LOW = stop: bus pin 6, R6 (1k), R7 (100k) to GND, through the buffer U3 |
| D3 | INT | slot bus INT |
| D4 | SYNC | slot bus SYNC |
| D5 | LED | status LED D1 (WS2812B-4020) |
| A0 | DO_out | DO amplifier output |
| A4 / A5 | I2C_DAT / I2C_CLK | slot bus I2C |

## Status

- Built: not yet built. The silkscreen title reads
  "BREAD Slice / Dissolved / Oxygen / SLC_AQDO / G3 r1 12-2026".
- Soldered by hand: A1, D1, IC1, J1 and J2. The dot beside IC1 marks pin 1.
- Assembly: solder D1 after the JLC panel's rails are off and the edge is
  sanded; a break-off tab sits partly in front of it.
- Tested: no bench records. The front end is checked in simulation (see
  [Use](#use)).
- Known issues: none open.

## Use

Firmware: only a bench test sketch, a PlatformIO project in `firmware/`. Once a
second it prints the raw A0 counts and the e-stop input on serial, for the steps of
[`docs/testing.md`](docs/testing.md). It computes no oxygen value and has not run on hardware.

**D2 is the stack's e-stop.** Never make it an output and never switch its pull-up on:
U3 keeps such a sketch from holding the other Slices at run, but this Slice would no
longer see a stop. Do not run example sketches that use pins 2 to 5: D3, D4 and D5 are
INT, SYNC and the status LED.
([Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input))

**Calibration.** On the supply you will measure on:

1. Hold the probe in air-saturated water, stirred, until A0 is steady. Note A0 as A0sat,
   and the water's temperature and the air pressure.
2. Look up the oxygen saturation at that temperature and pressure (8.26 mg/L in fresh water at 25 °C and
   1013 hPa).
3. Oxygen = saturation × A0 / A0sat, for water at the same temperature. At another
   temperature the probe needs its maker's correction too.
4. Check the zero in a sodium sulfite solution: A0 falls below about 30 mV.

**A0 below about 30 mV: check the probe and the water.** No probe, a broken wire, a
short and reversed polarity all read like this, because R1 pulls an open input to 0 V.
So does water with almost no oxygen (below about 0.15 mg/L with the example probe
below). The board cannot tell them apart: raise an alarm that names both.

A0 = 37.6 × the probe voltage, from 10 mV up to 2.99 V, where IC1 reaches
its 3.0 V rail. So the probe can give up to 79 mV, and A0 uses 60 % of the
Nano's 5 V ADC range (count 612 of 1023, 0.13 mV of probe a count). 2.99 V is
typical; the 3.0 V regulator's tolerance can bring it down to about 2.9 V. There is
no low-pass filter ahead of the ADC (-3 dB at 52 kHz): average over whole mains
periods.

This board does not measure temperature, and the probe's output and the
oxygen saturation both depend on it: take it from another sensor.

**Supply.** The Nano's ADC measures against its 5 V rail. On USB alone that rail is
near 4.7 V and every count reads about 6 % high. Calibrate and measure on the
same supply.

**USB.** The 5 V buck starts at about 7.6 V on the bus (8.1 V at most) and stops at
about 6.7 V (7.4 V at most), so it stays off while only USB feeds the Slice. USB still puts
about 4 V on the bus of an unpowered Loaf: do not plug USB into a Slice there. Unplug it
before you switch the Loaf off: other Slices may lack this protection.

The circuit is the one DFRobot uses with its galvanic probe (SEN0237). With
that maker's example calibration, 1.6 V at the output in air-saturated
water at 25 °C, A0 reaches its ceiling near 15 mg/L, or 1.9 times
saturation. A galvanic probe that gives more than 79 mV clips: Atlas
Scientific's lab-grade probe is listed at up to 100-200 mV or more.

These figures come from the SPICE check in `hardware/sim/`
(`expect.toml`); run `python3 hardware/sim/check.py` from the repo root
with `kicad-cli` and `ngspice` on PATH.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
