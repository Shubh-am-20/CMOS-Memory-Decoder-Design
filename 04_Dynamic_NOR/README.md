# Dynamic NOR 3-to-8 Decoder | GPDK 180 nm

The dynamic NOR decoder uses parallel NMOS paths to discharge unselected wordlines. The selected row connects directly to the dynamic node and retains its charge during evaluation.

## 1. Design Specifications

| Parameter | Value |
|---|---|
| Technology | GPDK 180 nm CMOS |
| EDA tool | Cadence Virtuoso |
| Decoder | 3 inputs, 8 active-high wordlines |
| Signal path | Parallel NMOS network → wordline |
| Clock period | 10 ns |
| Load per wordline | 48 units (16 × 3) |

### Circuit Schematic

![Dynamic NOR decoder schematic](Schematic.png)

## 2. Precharge & Evaluation

During precharge the wordlines charge high. During evaluation, a single mismatching address bit can discharge a row. For the selected row all three discharge paths remain off.

The pre-layout R0 trace rises at 75.0706 ns against a 75.0250 ns reference. This gives **45.6 ps** for the rising transition. That edge includes charging. To check row selection, inspect the interval after the seven unselected rows have discharged.

[Clock references and timing calculations](../Calculations/Dynamic_Decoders.pdf)

## 3. Physical Layout & Verification

### Layout

![Dynamic NOR decoder layout](Layout.png)

### Verification Results

| Verification | Result |
|---|---|
| [Design Rule Check (DRC)](NoDRC.png) | ✅ Passed |
| [Layout Versus Schematic (LVS)](LVS.png) | ✅ Passed |
| [Parasitic Extraction (PEX)](Post_RC_Extraction.png) | ✅ Completed |

<details>
<summary>DRC and LVS reports</summary>

![Dynamic NOR design rule check](NoDRC.png)

![Dynamic NOR layout versus schematic report](LVS.png)

</details>

## 4. Performance Comparison

The testbench cycles through all eight addresses. R0–R7 in the waveforms correspond to WL0–WL7 below. Each entry is the mean of the rising and falling propagation delays for that row.

| Wordline | Before PEX (ps) | After PEX (ps) |
|---|---:|---:|
| WL0 | 26.45 | 157.75 |
| WL1 | 50.95 | 265.30 |
| WL2 | 30.90 | 185.00 |
| WL3 | 51.45 | 256.50 |
| WL4 | 27.20 | 135.20 |
| WL5 | 50.95 | 248.75 |
| WL6 | 30.90 | 158.00 |
| WL7 | 51.75 | 231.70 |
| **Mean** | **40.07** | **204.78** |

<details>
<summary>Testbench and transient waveforms</summary>

**Testbench**

![Dynamic NOR decoder testbench](TB.png)

**Before PEX**

![Dynamic NOR pre-layout transient response](Pre_RC_Extraction.png)

**After PEX**

![Dynamic NOR post-layout transient response](Post_RC_Extraction.png)

</details>

## 5. Key Observations

WL1 and WL5 both measured 50.95 ps before extraction. After extraction they measured 265.30 ps and 248.75 ps respectively. WL1 became the slowest row, while WL4 had the shortest delay at 135.20 ps.

---

[All four decoders](../README.md) · [Timing results](../Results/README.md) · [Wordline comparison](../Results/wordline_delays.png)
