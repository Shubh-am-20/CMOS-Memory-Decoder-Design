# 3-to-8 CMOS Memory Address Decoder | GPDK 180 nm

I designed and laid out four versions of a 3-to-8 memory address decoder in Cadence Virtuoso. Each circuit selects one of eight 16-bit words. I kept the wordline load fixed and repeated the transient simulations after extracting the layout resistance and capacitance.

The two static designs were close at the schematic level. **The gap between static NAND and static NOR grew from 14.85 ps to 222.16 ps after extraction.** For the dynamic designs, extraction added roughly 165 ps to each, despite their very different starting delays.

[Project report](Documentation/Assignment_VLSID.pdf) · [Timing results](Results/README.md) · [Wordline data](Results/wordline_delays.csv)

## 1. Design Specifications

| Parameter | Value |
|---|---|
| Technology | GPDK 180 nm CMOS |
| EDA tool | Cadence Virtuoso |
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

## 3. Physical Layout & Verification

All four layouts passed design rule checks (DRC) and matched their schematics (LVS). I used the extracted views to compare the delay of each wordline with its schematic simulation.

| Static NAND | Static NOR |
|:---:|:---:|
| [![Static NAND layout](01_Static_NAND/Layout.png)](01_Static_NAND/) | [![Static NOR layout](02_Static_NOR/Layout.png)](02_Static_NOR/) |
| **Dynamic NAND** | **Dynamic NOR** |
| [![Dynamic NAND layout](03_Dynamic_NAND/Layout.png)](03_Dynamic_NAND/) | [![Dynamic NOR layout](04_Dynamic_NOR/Layout.png)](04_Dynamic_NOR/) |

## 4. Performance Comparison

![Mean propagation delay before and after extraction](Results/delay_comparison.png)

| Decoder | Before PEX (ps) | After PEX (ps) | Slowest row after PEX |
|---|---:|---:|---:|
| Static NAND | 232.30 | 419.61 | WL5 · 473.50 ps |
| Static NOR | 247.15 | 641.76 | WL3 · 818.90 ps |
| Dynamic NAND | 179.16 | 345.23 | WL2 · 394.05 ps |
| Dynamic NOR | 40.07 | 204.78 | WL1 · 265.30 ps |

For each wordline I averaged the rising and falling propagation delays. The before and after columns give the mean of those eight values. The last column identifies the slowest row in the simulated sequence. I recalculated the means from the individual rows on pages 24–25 of the report, which gives slightly different values from the printed averages.

<details>
<summary>Compare individual wordlines and the percentage increase after extraction</summary>

![Pre-layout and post-layout delays for all eight rows](Results/wordline_delays.png)

![Percentage increase in mean delay following RC extraction](Results/parasitic_impact.png)

</details>

## 5. Key Observations

- **Static CMOS.** WL3 had the largest extracted delay in the NOR design. Its rising transition took 1127.4 ps, more than twice its falling delay of 510.4 ps.
- **Dynamic CMOS.** Dynamic NOR had the lowest measured mean at 204.78 ps. Its rising edge includes precharge, whereas the dynamic NAND wordline rises during evaluation. To compare memory access times, both circuits would need a common starting edge and a check for when only the selected wordline is high.

---

**Shubham Kumar** · Electronics and VLSI Engineering · SVNIT Surat
