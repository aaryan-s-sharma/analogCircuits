# Analog Circuits (LTspice)

These are basic op-amp circuits simulated in LTspice with the LM741 model (±12 V supplies, 1 kHz sine inputs).

| Circuit | Configuration | Expected behaviour |
|---|---|---|
| [Inverting amplifier](inverting-amplifier) | R_f = 10 kΩ, R_in = 1 kΩ | Gain −R_f/R_in = −10: 1 V peak in, 10 V peak out, inverted |
| [Non-inverting amplifier](non-inverting-amplifier) | R_f = 10 kΩ, R_g = 1 kΩ | Gain 1 + R_f/R_g = 11. The output clips near the ±12 V rails. |
| [Voltage follower](voltage-follower) | Unity feedback | Gain 1, high input impedance buffer |
| [Zero-reference comparator](zero-reference-comparator) | Open loop, threshold 0 V | 5 V sine in, rail-to-rail square wave out |
| [Schmitt trigger](inverting-schmitt-trigger) | 10 kΩ / 20 kΩ positive feedback | 6 V sine in, square wave out with hysteresis (two switching thresholds) |

Each folder contains the `.asc` schematic and a screenshot of the schematic and waveforms.

![Inverting amplifier](inverting-amplifier/invertingStage.png)

## Running

The schematics use `.include LM741.lib`. Put the LM741 model (TI / ON Semi SPICE model) in LTspice's `lib/sub` folder, then open any `.asc` and run it.
