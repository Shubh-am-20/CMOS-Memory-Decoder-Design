# Static NAND 3-to-8 Decoder | GPDK 180 nm

The first inverter drives four NAND3 inputs. I placed the second inverter at the wordline to restore the active-high output and drive the 16-cell load.

## 1. Design Specifications

| Parameter | Value |
|---|---|
| Technology | GPDK 180 nm CMOS |
| EDA tool | Cadence Virtuoso |
| Decoder | 3 inputs, 8 active-high wordlines |
| Signal path | INV → NAND3 → INV |
| Input capacitance budget | 10 units per address input |
| Load per wordline | 48 units (16 × 3) |

### Circuit Schematic

![Static NAND decoder schematic](Schematic.png)

## 2. Logical Effort & Transistor Sizing

Each address bit occurs in four of the eight minterms for a given polarity. The branch comes **after the input inverter**, so its output sees four NAND3 input capacitances.

$$
F = GBH = \frac{5}{3} \times 4 \times \frac{48}{10} = 32
$$

Equal stage effort gives $\hat{f}=3.175$. Working back from the wordline gives 15.12 units at the final inverter input and 7.94 units per NAND3 input. The first inverter therefore drives about 31.76 units.

[Transistor widths and path delay](../Calculations/Logical_Effort.pdf)

## 3. Physical Layout & Verification

### Layout

![Static NAND decoder layout](Layout.png)

### Verification Results

| Verification | Result |
|---|---|
| [Design Rule Check (DRC)](NoDRC.png) | ✅ Passed |
| [Layout Versus Schematic (LVS)](LVS.png) | ✅ Passed |
| [Parasitic Extraction (PEX)](Post_RC_Extraction.png) | ✅ Completed |

<details>
<summary>DRC and LVS reports</summary>

![Static NAND design rule check](NoDRC.png)

![Static NAND layout versus schematic report](LVS.png)

</details>

## 4. Performance Comparison

The testbench cycles through all eight addresses. R0–R7 in the waveforms correspond to WL0–WL7 below. Each entry is the mean of the rising and falling propagation delays for that row.

| Wordline | Before PEX (ps) | After PEX (ps) |
|---|---:|---:|
| WL0 | 183.05 | 338.80 |
| WL1 | 268.65 | 467.10 |
| WL2 | 215.95 | 394.60 |
| WL3 | 264.60 | 460.25 |
| WL4 | 193.95 | 365.30 |
| WL5 | 268.90 | 473.50 |
| WL6 | 215.00 | 402.85 |
| WL7 | 248.30 | 454.45 |
| **Mean** | **232.30** | **419.61** |

<details>
<summary>Testbench and transient waveforms</summary>

**Testbench**

![Static NAND decoder testbench](TB.png)

**Before PEX**

![Static NAND pre-layout transient response](Pre_RC_Extraction.png)

**After PEX**

![Static NAND post-layout transient response](Post_RC_Extraction.png)

</details>

## 5. Key Observations

WL5 had the largest post-layout delay. Its rising and falling delays were 452.7 ps and 494.3 ps. Their average was 473.50 ps, compared with 338.80 ps on WL0.

---

[All four decoders](../README.md) · [Timing results](../Results/README.md) · [Wordline comparison](../Results/wordline_delays.png)
