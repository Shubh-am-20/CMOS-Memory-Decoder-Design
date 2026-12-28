# Dynamic NAND 3-to-8 Decoder | GPDK 180 nm

Each row has a series NMOS evaluation path and an output inverter. The inverter keeps the wordline low during precharge and asserts it when the selected internal node discharges.

## 1. Design Specifications

| Parameter | Value |
|---|---|
| Technology | GPDK 180 nm CMOS |
| EDA tool | Cadence Virtuoso |
| Decoder | 3 inputs, 8 active-high wordlines |
| Signal path | Series NMOS network → INV |
| Clock period | 10 ns |
| Load per wordline | 48 units (16 × 3) |

### Circuit Schematic

![Dynamic NAND decoder schematic](Schematic.png)

## 2. Precharge & Evaluation

With CLK low, the precharge device charges the internal node. When CLK goes high, all three address conditions must hold for the selected path to conduct. A single open device breaks the path on an unselected row.

In the pre-layout trace, R0 rises at 70.2634 ns against a 70.0250 ns reference. The difference gives a rising delay of **238.4 ps**. The following falling delay is 108.6 ps, giving a mean of 173.50 ps for R0.

[Clock references and timing calculations](../Calculations/Dynamic_Decoders.pdf)

## 3. Physical Layout & Verification

### Layout

![Dynamic NAND decoder layout](Layout.png)

### Verification Results

| Verification | Result |
|---|---|
| [Design Rule Check (DRC)](NoDRC.png) | ✅ Passed |
| [Layout Versus Schematic (LVS)](LVS.png) | ✅ Passed |
| [Parasitic Extraction (PEX)](Post_RC_Extraction.png) | ✅ Completed |

<details>
<summary>DRC and LVS reports</summary>

![Dynamic NAND design rule check](NoDRC.png)

![Dynamic NAND layout versus schematic report](LVS.png)

</details>

## 4. Performance Comparison

The testbench cycles through all eight addresses. R0–R7 in the waveforms correspond to WL0–WL7 below. Each entry is the mean of the rising and falling propagation delays for that row.

| Wordline | Before PEX (ps) | After PEX (ps) |
|---|---:|---:|
| WL0 | 173.50 | 333.00 |
| WL1 | 180.30 | 347.75 |
| WL2 | 203.50 | 394.05 |
| WL3 | 184.80 | 356.20 |
| WL4 | 191.00 | 368.75 |
| WL5 | 164.60 | 316.40 |
| WL6 | 173.40 | 333.90 |
| WL7 | 162.20 | 311.80 |
| **Mean** | **179.16** | **345.23** |

<details>
<summary>Testbench and transient waveforms</summary>

**Testbench**

![Dynamic NAND decoder testbench](TB.png)

**Before PEX**

![Dynamic NAND pre-layout transient response](Pre_RC_Extraction.png)

**After PEX**

![Dynamic NAND post-layout transient response](Post_RC_Extraction.png)

</details>

## 5. Key Observations

WL2 was the slowest row both before and after extraction. Its delay rose from 203.50 ps to 394.05 ps. The extracted mean across all eight rows was 345.23 ps.

---

[All four decoders](../README.md) · [Timing results](../Results/README.md) · [Wordline comparison](../Results/wordline_delays.png)
