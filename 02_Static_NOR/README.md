# Static NOR 3-to-8 Decoder | GPDK 180 nm

I used a three-input NOR gate followed by two inverters on each row. The selected gate sees three low inputs. Both buffer stages together preserve the output polarity while driving the wordline.

## 1. Design Specifications

| Parameter | Value |
|---|---|
| Technology | GPDK 180 nm CMOS |
| EDA tool | Cadence Virtuoso |
| Decoder | 3 inputs, 8 active-high wordlines |
| Signal path | NOR3 → INV → INV |
| Input capacitance budget | 10 units per address input |
| Load per wordline | 48 units (16 × 3) |

### Circuit Schematic

![Static NOR decoder schematic](Schematic.png)

## 2. Logical Effort & Transistor Sizing

The address rail branches **before the NOR3 gates**. Four pins share the 10-unit input budget, leaving 2.5 units per pin. Counting the split once gives

$$
F = GBH = \frac{7}{3} \times 4 \times \frac{48}{10} = 44.8
$$

The optimum stage effort is 3.552. The three series PMOS devices give the NOR3 a higher logical effort than the NAND3. The ideal NOR3 NMOS width works out to 0.143 µm. The design table records 0.400 µm, so the ideal delay estimate applies only to the calculated sizes.

[Transistor widths and path delay](../Calculations/Logical_Effort.pdf)

## 3. Physical Layout & Verification

### Layout

![Static NOR decoder layout](Layout.png)

### Verification Results

| Verification | Result |
|---|---|
| [Design Rule Check (DRC)](NoDRC.png) | ✅ Passed |
| [Layout Versus Schematic (LVS)](LVS.png) | ✅ Passed |
| [Parasitic Extraction (PEX)](Post_RC_Extraction.png) | ✅ Completed |

<details>
<summary>DRC and LVS reports</summary>

![Static NOR design rule check](NoDRC.png)

![Static NOR layout versus schematic report](LVS.png)

</details>

## 4. Performance Comparison

The testbench cycles through all eight addresses. R0–R7 in the waveforms correspond to WL0–WL7 below. Each entry is the mean of the rising and falling propagation delays for that row.

| Wordline | Before PEX (ps) | After PEX (ps) |
|---|---:|---:|
| WL0 | 220.25 | 649.05 |
| WL1 | 279.80 | 624.00 |
| WL2 | 195.95 | 519.35 |
| WL3 | 275.80 | 818.90 |
| WL4 | 223.75 | 530.10 |
| WL5 | 279.80 | 712.90 |
| WL6 | 227.45 | 668.55 |
| WL7 | 274.40 | 611.25 |
| **Mean** | **247.15** | **641.76** |

<details>
<summary>Testbench and transient waveforms</summary>

**Testbench**

![Static NOR decoder testbench](TB.png)

**Before PEX**

![Static NOR pre-layout transient response](Pre_RC_Extraction.png)

**After PEX**

![Static NOR post-layout transient response](Post_RC_Extraction.png)

</details>

## 5. Key Observations

WL3 rose in 361.8 ps before extraction and 1127.4 ps after extraction. Its falling delay increased from 189.8 ps to 510.4 ps. The rising transition accounts for most of the increase on this row.

---

[All four decoders](../README.md) · [Timing results](../Results/README.md) · [Wordline comparison](../Results/wordline_delays.png)
