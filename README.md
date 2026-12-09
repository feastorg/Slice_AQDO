# Dissolved Oxygen Sensor (AQDO)

AQDO reads a dissolved-oxygen probe for aquaculture and water-quality
experiments. The probe plugs into a BNC jack (J2) and works into R1
(7.5k). IC1, a TP5551 op-amp on its own +3V0 rail from U2 (XC6206),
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

- Built: not yet built. The silkscreen title reads "R1 11-2026".
- Tested: no bench records.
- Known issues: [#8](https://github.com/feastorg/Slice_AQDO/issues/8)
  (buck values, part numbers, the BNC exception and the silk title, left
  after core v1) and [#4](https://github.com/feastorg/Slice_AQDO/issues/4)
  (no SPICE bench of the DO front end yet).

## Use

Firmware: none yet. Firmware for this board must read the e-stop (D2)
with no internal pull-up, as [Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-polarity)
requires of a G3 board.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
