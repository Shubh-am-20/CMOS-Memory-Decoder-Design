# 3-to-8 CMOS Memory Address Decoder

This academic project compares four active-high memory address decoders designed in Cadence Virtuoso using GPDK 180 nm. Each output drives a 16-bit wordline with three load units per cell, for 48 units total. Each address input has a capacitance budget of 10 units.

The static NAND and NOR designs use logical effort with a 2:1 reference inverter. The dynamic variants use clocked precharge and evaluation. The study compares transient simulations before and after RC extraction.

## Average propagation delay

| Architecture | Pre-layout (ps) | Post-layout (ps) |
|---|---:|---:|
| Static NAND | 232.30 | 419.61 |
| Static NOR | 247.15 | 641.76 |
| Dynamic NAND | 179.16 | 345.23 |
| Dynamic NOR | 40.07 | 204.78 |

Dynamic NOR had the lowest mean delay in these simulations. Its delay increased by a factor of about 5.11 after extraction, the largest relative change among the four designs.

[Wordline measurements](Results/wordline_delays.csv) come from the comparison tables on pages 24-25 of the course report. The means above use all eight wordlines and differ from the printed averages. They remain provisional pending a check against the original waveforms and timing references.

## Repository contents

The current commit includes the results and a documentation outline. Design files, screenshots and the full report are pending.
