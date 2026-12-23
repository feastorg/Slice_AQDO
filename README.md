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
| J2 | none (BNC jack) | DO probe: centre pin to R1 and the amplifier input, shell to GND |

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | ESTOP | E-stop input, LOW = stop: bus pin 6 through R6 (1k), R7 (100k) to GND |
| D3 | INT | slot bus INT |
| D4 | SYNC | slot bus SYNC |
| D5 | LED | status LED D1 (WS2812B-4020) |
| A0 | DO_out | DO amplifier output |
| A4 / A5 | I2C_DAT / I2C_CLK | slot bus I2C |

## Status

- Built: not yet built. The silkscreen title reads "G3 r1 12-2026".
- Assembly: solder D1 after the JLC panel's rails are off and the edge is
  sanded; a break-off tab sits partly in front of it.
- Tested: no bench records. The front end is checked in simulation (see
  [Use](#use)).
- Known issues: none open.

## Use

Firmware: none yet. Firmware for this board must read the e-stop (D2)
with no internal pull-up, as [Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-polarity)
requires of a G3 board.

A0 = 37.6 × the probe voltage, from 10 mV up to 2.99 V, where IC1 reaches
its 3.0 V rail. So the probe can give up to 79 mV, and A0 uses 60 % of the
Nano's 5 V ADC range (count 612 of 1023, 0.13 mV of probe a count).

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
