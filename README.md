# 3-to-8 CMOS Memory Address Decoder | GPDK 180 nm

This project compares four transistor-level implementations of an active-high 3-to-8 memory address decoder in Cadence Virtuoso using GPDK 180 nm CMOS. Each decoder selects one of eight 16-bit words and drives the same load on every wordline.

The comparison covers static and dynamic NAND and NOR circuits, from transistor sizing and schematic simulation through layout verification and RC extraction. **The mean delay difference between the two static designs grew from 14.85 ps before extraction to 222.16 ps after extraction.**

[Project report](Documentation/Assignment_VLSID.pdf) · [Timing results](Results/README.md) · [Wordline data](Results/wordline_delays.csv)

## 1. Design Specifications

| Parameter | Value |
|---|---|
| Technology | GPDK 180 nm CMOS |
| EDA tool | Cadence Virtuoso |
| Supply voltage (V<sub>DD</sub>) | 1.8 V |
| Address inputs | A2, A1, A0 |
| Wordlines | WL0–WL7, active high |
| Input capacitance budget | 10 units per address input |
| Load per wordline | 16 cells × 3 units = 48 units |
| Static CMOS sizing | Logical effort with a 2:1 reference inverter |

## 2. Decoder Implementations

Select a circuit to view its schematic, layout, verification results and transient waveforms.

| Design | How the selected wordline goes high |
|---|---|
| [Static NAND](01_Static_NAND/) | The matching NAND3 output goes low and the final inverter drives the row high. |
| [Static NOR](02_Static_NOR/) | All three NOR3 inputs are low. Two inverters buffer the output. |
| [Dynamic NAND](03_Dynamic_NAND/) | The matching row discharges its internal node during evaluation. An inverter drives the wordline. |
| [Dynamic NOR](04_Dynamic_NOR/) | The matching row retains its charge while the other seven rows discharge. |

[Static transistor sizing](Calculations/Logical_Effort.pdf) · [Dynamic operation and timing](Calculations/Dynamic_Decoders.pdf)

## 3. Circuit Schematics

The static designs differ in where the address signal branches. In the NAND decoder, an input inverter drives four NAND3 gates. In the NOR decoder, the address rail drives four NOR3 inputs directly. The dynamic designs use clocked precharge and evaluation.

| Static NAND | Static NOR |
|:---:|:---:|
| [![Static NAND schematic](01_Static_NAND/Schematic.png)](01_Static_NAND/) | [![Static NOR schematic](02_Static_NOR/Schematic.png)](02_Static_NOR/) |
| **Dynamic NAND** | **Dynamic NOR** |
| [![Dynamic NAND schematic](03_Dynamic_NAND/Schematic.png)](03_Dynamic_NAND/) | [![Dynamic NOR schematic](04_Dynamic_NOR/Schematic.png)](04_Dynamic_NOR/) |

## 4. Physical Layout & Verification

All four layouts passed design rule checks (DRC) and matched their schematics (LVS). After parasitic extraction (PEX), I repeated the transient simulations with the same wordline load.

| Static NAND | Static NOR |
|:---:|:---:|
| [![Static NAND layout](01_Static_NAND/Layout.png)](01_Static_NAND/) | [![Static NOR layout](02_Static_NOR/Layout.png)](02_Static_NOR/) |
| **Dynamic NAND** | **Dynamic NOR** |
| [![Dynamic NAND layout](03_Dynamic_NAND/Layout.png)](03_Dynamic_NAND/) | [![Dynamic NOR layout](04_Dynamic_NOR/Layout.png)](04_Dynamic_NOR/) |

## 5. Performance Comparison

![Mean propagation delay before and after extraction](Results/delay_comparison.png)

| Decoder | Before PEX (ps) | After PEX (ps) | Slowest row after PEX |
|---|---:|---:|---:|
| Static NAND | 232.30 | 419.61 | WL5 · 473.50 ps |
| Static NOR | 247.15 | 641.76 | WL3 · 818.90 ps |
| Dynamic NAND | 179.16 | 345.23 | WL2 · 394.05 ps |
| Dynamic NOR | 40.07 | 204.78 | WL1 · 265.30 ps |

Each row delay is the average of its rising and falling propagation delays. The table reports the mean across all eight wordlines and identifies the slowest row in the simulated sequence. The means were recalculated from the individual measurements on pages 24–25 of the [project report](Documentation/Assignment_VLSID.pdf) and differ slightly from its printed averages.

<details>
<summary>Compare individual wordlines and the percentage increase after extraction</summary>

![Pre-layout and post-layout delays for all eight rows](Results/wordline_delays.png)

![Percentage increase in mean delay following RC extraction](Results/parasitic_impact.png)

</details>

## 6. Key Observations

- **Static CMOS.** WL3 had the largest extracted delay in the NOR design. Its rising transition took 1127.4 ps, more than twice its falling delay of 510.4 ps.
- **Effect of extraction.** The mean delay increased by 166.07 ps for dynamic NAND and 164.71 ps for dynamic NOR. The similar absolute increases correspond to 92.69% and 411.06%, respectively, because dynamic NOR started at just 40.07 ps.
- **Timing reference.** Dynamic NOR had the lowest measured mean at 204.78 ps. Its rising edge includes precharge, whereas the dynamic NAND wordline rises during evaluation. To compare memory access times, both circuits would need a common starting edge and a check for when only the selected wordline is high.

---

**Shubham Kumar** · Electronics and VLSI Engineering · SVNIT Surat
