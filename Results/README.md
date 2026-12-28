# 3-to-8 decoder timing results

The [wordline data](wordline_delays.csv) cover all eight outputs of the four GPDK 180 nm decoders. Each wordline drives a nominal 48-unit load.

| Architecture | Pre-layout (ps) | Post-layout (ps) | Increase (%) | Slowest post-layout row (ps) |
|---|---:|---:|---:|---:|
| Static NAND | 232.30 | 419.61 | 80.63 | WL5 (473.50) |
| Static NOR | 247.15 | 641.76 | 159.67 | WL3 (818.90) |
| Dynamic NAND | 179.16 | 345.23 | 92.69 | WL2 (394.05) |
| Dynamic NOR | 40.07 | 204.78 | 411.06 | WL1 (265.30) |

![Mean delay before and after extraction](delay_comparison.png)

Static NAND averaged 419.61 ps after extraction, compared with 641.76 ps for static NOR. The largest individual post-layout delay was 818.90 ps on static NOR wordline WL3.

![Percentage increase in average delay](parasitic_impact.png)

Dynamic NOR had the lowest measured mean after extraction (204.78 ps) and the largest percentage increase. Its pre-layout mean was only 40.07 ps. Extraction added about 165 ps to each dynamic design.

## Pre-layout delay (ps)

| Wordline | Static NAND | Static NOR | Dynamic NAND | Dynamic NOR |
|:---|---:|---:|---:|---:|
| WL0 | 183.05 | 220.25 | 173.50 | 26.45 |
| WL1 | 268.65 | 279.80 | 180.30 | 50.95 |
| WL2 | 215.95 | 195.95 | 203.50 | 30.90 |
| WL3 | 264.60 | 275.80 | 184.80 | 51.45 |
| WL4 | 193.95 | 223.75 | 191.00 | 27.20 |
| WL5 | 268.90 | 279.80 | 164.60 | 50.95 |
| WL6 | 215.00 | 227.45 | 173.40 | 30.90 |
| WL7 | 248.30 | 274.40 | 162.20 | 51.75 |
| **Mean** | **232.30** | **247.15** | **179.16** | **40.07** |

## Post-layout delay (ps)

| Wordline | Static NAND | Static NOR | Dynamic NAND | Dynamic NOR |
|:---|---:|---:|---:|---:|
| WL0 | 338.80 | 649.05 | 333.00 | 157.75 |
| WL1 | 467.10 | 624.00 | 347.75 | 265.30 |
| WL2 | 394.60 | 519.35 | 394.05 | 185.00 |
| WL3 | 460.25 | 818.90 | 356.20 | 256.50 |
| WL4 | 365.30 | 530.10 | 368.75 | 135.20 |
| WL5 | 473.50 | 712.90 | 316.40 | 248.75 |
| WL6 | 402.85 | 668.55 | 333.90 | 158.00 |
| WL7 | 454.45 | 611.25 | 311.80 | 231.70 |
| **Mean** | **419.61** | **641.76** | **345.23** | **204.78** |

## Measurement notes

- The source is the final comparison on pages 24–25 of the VLSI Design assignment. WL0–WL7 correspond to R0–R7 in the extracted table.
- Each value represents the average of the rising and falling propagation delays. The table above uses the arithmetic mean of the eight rows. The printed summary averages differ from these recalculated means.
- Percentage increase is 100 × (post-layout mean − pre-layout mean) / pre-layout mean. Rounding occurs after calculation.
- The dynamic NAND and NOR testbenches use different reference edges for R0. The NOR rising edge includes charging. A comparison of address access time would require a common reference and a check that only the selected wordline is high.
