[README (1).md](https://github.com/user-attachments/files/36621993/README.1.md)
# Power Management Board

This is about power, boards, and the management within.

# Power Management Module (PMM)

**A custom four-layer PCB power-supply prototype with adjustable and fixed buck converters, a 3.3 V LDO, output protection, analog sensing, and ESP32-based monitoring.**

The purpose of this project was to build a reusable DC power module for electronics prototyping—and, equally importantly, to work through the complete engineering process: interpreting regulator datasheets, selecting and checking components, designing for low-noise switching, assembling the hardware, and using oscilloscope measurements to investigate unexpected behavior.

<p align="center">
  <img src="media/photos/assembled-board.webp" alt="Assembled PMM four-layer PCB during bench testing" width="590">
</p>

## Demonstration

https://github.com/user-attachments/assets/1ee7c7f8-ac37-4b38-817d-eb70dc5585e7

<!-- To show a full inline video player on GitHub (as in the Audio Amplifier repository), upload the MP4 in GitHub's README web editor and replace this link with the resulting GitHub user-attachments URL on its own line. A repository-relative MP4 link may open in a player or download, depending on the browser. -->

> **Project status:** Built and experimentally tested prototype. Several design goals are supported by calculations, but continuous full-load operation, overall efficiency, current-measurement accuracy, and some protection/thermal behaviors have **not** been fully validated. See [Results and known limitations](#results-and-known-limitations).

## Contents

- [Features and design specifications](#features-and-design-specifications)
- [Power architecture](#power-architecture)
- [Component selection and calculations](#component-selection-and-calculations)
- [Schematic and protection design](#schematic-and-protection-design)
- [Four-layer PCB design and EMI considerations](#four-layer-pcb-design-and-emi-considerations)
- [Voltage and current monitoring](#voltage-and-current-monitoring)
- [Testing and experimental findings](#testing-and-experimental-findings)
- [Results and known limitations](#results-and-known-limitations)
- [Future revisions](#future-revisions)
- [Repository contents and tools](#repository-contents-and-tools)
- [Technical references](#technical-references)

## Features and design specifications

| Item | Implementation / target |
|---|---|
| Original DC input design | **12–15 V** |
| Adjustable output | **LM2596T-ADJ**; original intended range ~5–9 V; feedback network later modified |
| Fixed output | **LM2596T-5.0**, nominal 5 V |
| Low-voltage output | **NCP1117ST33T3G**, nominal 3.3 V from the fixed 5 V rail |
| Switching frequency | **150 kHz**, set internally by the LM2596 |
| Original buck design load | Approximately **1.5 A per buck**, used for original component selection |
| Later design evaluation | **2 A load target** assessed by calculation; **not a verified continuous rating** |
| Inductors | Two **Bourns SRR1210-680M**, shielded, 68 µH |
| Main buck capacitors | Four **Panasonic EEUTP1E471L**, 470 µF / 25 V |
| Current sensing | Two 0.1 Ω shunts + **INA180A1** gain-20 amplifiers |
| Voltage sensing | Resistive dividers with RC filtering |
| Protection | Input polarity/TVS provision; output TVS diodes and resettable PTC fuses |
| PCB | Four layers: **Signal / GND / GND / Signal** |
| Monitoring | External **ESP32 DevKit V1**, SSD1306 OLED, Wi-Fi dashboard |

The *intended* adjustable voltage range is not the same as an experimentally verified range. The original schematic used a 5 kΩ potentiometer; subsequent experiments used a 50 kΩ potentiometer and different parallel resistors. The latest proposed 6.8 kΩ shunt across the 50 kΩ potentiometer gives a theoretical setpoint range of approximately **4.92–12.28 V**, but the upper end depends on available input headroom and is close to the adjustable rail's TVS standoff voltage.

## Power architecture

```mermaid
flowchart TD
  IN[12–15 V DC input] --> PROT[Input polarity / transient protection]
  PROT --> ADJ[LM2596 adjustable buck]
  PROT --> FIX[LM2596 fixed 5 V buck]
  ADJ --> SA[0.1 Ω shunt + output PTC / TVS]
  FIX --> SF[0.1 Ω shunt + output PTC / TVS]
  SA --> AO[Adjustable output]
  SF --> FO[5 V output and USB-A]
  SF --> LDO[NCP1117 3.3 V LDO]
  LDO --> OO[3.3 V output + protection]
  AO -. analog sensing .-> MCU[ESP32 monitoring]
  FO -. analog sensing .-> MCU
  OO -. voltage sense .-> MCU
  MCU --> OLED[SSD1306 OLED]
  MCU --> WEB[Wi-Fi web dashboard]
```

### Why the LDO is fed from 5 V instead of the main input

An LDO regulates by dropping the excess voltage across its pass element. The approximate power dissipated as heat is:

$$P_{\mathrm{LDO}} \approx (V_{\mathrm{IN}}-V_{\mathrm{OUT}})I_{\mathrm{LOAD}}$$

At a hypothetical 500 mA load, regulating **5 V → 3.3 V** dissipates **0.85 W**. Regulating directly from **12 V → 3.3 V** would dissipate **4.35 W**, or **5.85 W** from 15 V. Supplying the NCP1117 from the buck-regulated 5 V rail therefore dramatically reduces dissipation. However, **0.85 W may still be thermally significant** for the LDO package and available PCB copper, and the 3.3 V output depends on the 5 V rail staying in regulation.

## Component selection and calculations

My selection process began with the **Texas Instruments LM2596 datasheet**, rather than choosing components from isolated textbook equations. I used the regulator-specific design procedures to identify suitable values, selected real parts, and then checked electrical stresses against the Bourns, Panasonic, and STMicroelectronics specifications. The detailed original procedure is preserved in [the component-selection handoff](docs/LM2596_Buck_Design_Handoff.pdf).

### Original requirements versus later 2 A evaluation

The initial power-stage design was based on **12–15 V input, ~5–9 V adjustable output, fixed 5 V output, and ~1.5 A per buck**. After the PCB was designed, I reassessed the component margins at an intended **2 A load**. These are **two stages of the project**, not two conflicting claims about the original selection. The reassessment did not certify the whole PCB for continuous 2 A operation.

### 68 µH shielded inductors (L1, L2)

For the adjustable LM2596, TI's procedure first calculates the inductor volt-time product, then uses its **E×T versus maximum load current** nomograph (Figure 9-8) to choose the inductance region:

$$E T=(V_{\mathrm{IN}}-V_{\mathrm{OUT}}-V_{\mathrm{SAT}})\cdot
\frac{V_{\mathrm{OUT}}+V_D}{V_{\mathrm{IN}}-V_{\mathrm{SAT}}+V_D}\cdot\frac{1}{f_s}$$

Using the datasheet's selection assumptions ($V_{\mathrm{SAT}}=1.16\ \mathrm V$, $V_D=0.5\ \mathrm V$, $f_s=150\ \mathrm{kHz}$), the critical original **15 V → 5 V** point gave **E×T ≈ 22.60 V·µs**. At **1.5 A**, TI's chart led to **68 µH**. The fixed 5 V stage was assessed using its corresponding fixed-output selection guidance (Figure 9-6); using the same 68 µH part for both stages also reduced BOM variety.

For the actual **Bourns SRR1210-680M**, the recorded ratings are **68 µH ±20%**, **2.7 A saturation current**, **3.0 A RMS current rating**, and **102 mΩ maximum DCR**. At the original 15 V → 5 V design corner:

$$\Delta I_L \approx 0.332\ \mathrm{A}_{p-p}$$
$$I_{L,\mathrm{peak}}\approx1.5+\frac{0.332}{2}=1.67\ \mathrm A$$

For the subsequent **2 A** assessment, nominal peak inductor currents were approximately **2.17 A for the fixed 5 V stage** and **2.18–2.2 A for the adjustable stage** across the modeled operating points. These remain below the nominal **2.7 A** saturation specification, although tolerance, temperature, transient current, and thermal behavior also matter.

**EMI was a second selection criterion:** I specifically chose **shielded inductors** to reduce stray magnetic-field coupling into nearby feedback and measurement circuitry. Shielding reduces emissions but does not eliminate the need for proper switch-node and current-loop layout.

### 470 µF / 25 V electrolytic capacitors (C2–C5)

The bulk capacitor selection was also **datasheet-led**. TI's adjustable-output recommendations include **470 µF / 25 V around 6 V** and **330 µF / 25 V around 9 V**. I standardized on **470 µF / 25 V** for both buck stages to support the low-voltage end of the adjustable range, provide bulk filtering, and simplify purchasing and assembly.

The selected **Panasonic EEUTP1E471L** is rated **25 V** and **1.06 A RMS ripple current at 100 kHz**, with a **67 mΩ maximum impedance at 100 kHz** (impedance, **not** a separately specified ESR value).

- **Voltage headroom:** TI's approximate 1.5× input-voltage recommendation gives $1.5\times15=22.5\ \mathrm V$, suggesting a standard **25 V** input capacitor.
- **Output ripple-current stress:** For triangular CCM inductor ripple, $I_{COUT,\mathrm{RMS}}\approx\Delta I_L/(2\sqrt3)$. At $\Delta I_L=0.332\ \mathrm{A}$, this is only **~0.096 A RMS**.
- **Input ripple-current stress:** $I_{CIN,\mathrm{RMS}}\approx I_{\mathrm{OUT}}\sqrt{D(1-D)}$ in an ideal buck. Its maximum is approximately **0.75 A RMS at 1.5 A load**, but **1.00 A RMS at 2 A load**, close to the selected capacitor's 1.06 A RMS rating.
- **Output-voltage ripple:** Using the part's 67 mΩ high-frequency impedance as a rough estimate gives $0.332\times0.067\approx$ **22 mV peak-to-peak** for the impedance-related term at the original design corner. This is a **calculation, not a measured ripple result**; actual ESR and switching spikes can change the waveform.

The input-capacitor margin at 2 A is noticeably tighter than at the original 1.5 A target. Also, the two buck stages share an input network, so the ideal single-stage calculations do not establish how ripple current divides among the actual capacitors when both run together.

### Schottky catch diodes (D1, D2)

Each buck uses an **STPS340U, 3 A / 40 V Schottky diode**. In the original datasheet-based selection, TI's rules of thumb required:

$$I_{F,\mathrm{rated}}\ge1.3(1.5\ \mathrm A)=1.95\ \mathrm A$$
$$V_{R,\mathrm{rated}}\ge1.25(15\ \mathrm V)=18.75\ \mathrm V$$

The 3 A / 40 V device satisfies those original selection checks. A Schottky diode was preferred for its relatively low forward drop and suitability for the LM2596's freewheeling path. Thermal dissipation and overload behavior still require verification.

### Adjustable feedback network and feedforward capacitor

The LM2596-ADJ regulates its FB pin to approximately **1.23 V**:

$$V_{\mathrm{OUT}}=1.23\left(1+\frac{R_{\mathrm{upper}}}{R_{\mathrm{lower}}}\right)$$

The original circuit used a **1 kΩ lower resistor** and **3 kΩ fixed upper resistor**, with a potentiometer providing additional upper resistance. With the original **5 kΩ pot**, the mathematical setpoint range was approximately **4.92–11.07 V**, despite an initially narrower **5–9 V intended range**. Later potentiometer modifications were troubleshooting and range-adjustment experiments, not the original selection basis.

The adjustable schematic also includes a **4.7 nF feedforward capacitor (C1)** across the upper feedback network. Its purpose is related to feedback frequency response, so it should be revisited when finalizing a significantly expanded output-voltage range. The **DC setpoint calculation alone does not establish loop stability**.

### Current-shunt and amplifier selection

Both monitored buck outputs include a **0.1 Ω, 1 W shunt** and **INA180A1 current-sense amplifier (gain 20)**:

$$V_{\mathrm{SHUNT}}=0.1I,\qquad P_{\mathrm{SHUNT}}=I^2(0.1),\qquad V_{\mathrm{INA}}\approx2I$$

At 2 A, the shunt would dissipate **0.4 W**, below its nominal 1 W rating, but the amplifier would ideally need to produce **4 V**. Since the INA180s are supplied from **3.3 V**, **our existing measurement path cannot linearly report the full 2 A range**. This is a design limitation of the complete sensing chain, not merely an ESP32 software-calibration issue.

## Schematic and protection design

<p align="center">
  <img src="media/schematics/main-power.webp" alt="Main Altium schematic containing the adjustable and fixed LM2596 buck stages and the 3.3 V LDO" width="850">
</p>

The PCB design incorporates protection against input polarity mistakes, transient overvoltage, and persistent overcurrent conditions:

| Designator | Component | Intended function |
|---|---|---|
| D3 | **SB540** Schottky | Series reverse-polarity protection **provision** at the DC input |
| D4 | **P6KE20A** TVS | Input transient-voltage suppression |
| D5 | **SMBJ12A** TVS | Adjustable-output transient protection |
| D6, D7 | **SMBJ6.0A** TVS | Fixed 5 V and 3.3 V output transient protection |
| F1, F2 | **MF-R250** resettable PTC | Adjustable and fixed 5 V output overcurrent protection |
| F3 | **1206L150THWR** resettable PTC | 3.3 V output overcurrent protection |

**Protection is not a hard 2 A cutoff:** PTC fuses have time- and temperature-dependent hold/trip characteristics, while TVS diodes clamp voltage transients rather than regulate load current. The **schematic/BOM define intended devices**, but the actual populated and modified board can differ after debugging.

There are also important coordination checks for a future revision: the **12 V standoff** of D5 is close to the later proposed **12.28 V adjustable setpoint**, and the input TVS's transient clamping voltage must be evaluated relative to the **25 V** capacitor ratings. Neither protection performance nor continuous operation at the expanded adjustable range has been fully verified.

<details>
<summary>Input protection circuit</summary>

![Input polarity and TVS protection schematic](media/schematics/input-protection.webp)

</details>

## Four-layer PCB design and EMI considerations

<p align="center">
  <img src="media/pcb/layout.webp" alt="PMM PCB layout with top red and bottom blue routes" width="620">
</p>

### PCB stackup

The design uses **top signal / internal ground / internal ground / bottom signal**, with **1 oz copper specified on each copper layer** in the Altium stack manager.

![Altium stackup view showing top signal, two ground planes and bottom signal](media/pcb/stackup.webp)

### Placement and routing were driven by switching behavior

The LM2596 stages operate at 150 kHz. Their switching waveforms contain rapid **voltage transitions ($dv/dt$)** and **current transitions ($di/dt$)**, which create different coupling mechanisms:

- **High $dv/dt$ → capacitive coupling:** parasitic current can be approximated by $i=C_{\mathrm{parasitic}}\,dv/dt$. A large switch-node copper area increases its opportunity to couple noise into nearby traces.
- **High $di/dt$ → inductive coupling and voltage spikes:** parasitic inductance generates $v=L_{\mathrm{parasitic}}\,di/dt$. Large fast-current loops can increase conducted/radiated EMI and switch-node overshoot.

I therefore tried to **keep the switch-node copper compact**, place the **LM2596, catch diode, input capacitor and inductor** close together, and minimize the critical **high-$di/dt$ loop areas**. Low-impedance/wide power connections still matter; minimizing switch-node area does **not** mean using arbitrarily thin high-current traces.

The **feedback signal was routed on the bottom signal layer**, deliberately separated from the switching components on the top layer by the internal ground planes. This reduced the opportunity for direct capacitive coupling from the high-$dv/dt$ region into the sensitive FB trace, provided the trace remains referenced to a continuous ground plane. The INA180 stages were placed near their shunts, with short sensing connections as a layout objective.

Finally, the **shielded 68 µH inductors** were a deliberate EMI-conscious component choice, reducing stray magnetic flux near sensing and feedback circuits. These were **design measures to reduce noise**, not a claim of experimentally certified EMI performance.

## Voltage and current monitoring

### Analog front end

<p align="center">
  <img src="media/schematics/voltage-sensing.webp" alt="Voltage sensing resistive dividers with low-pass filters" width="760">
</p>

The PCB uses resistor dividers to bring buck-output voltages into the ESP32's ADC input range. Each channel includes a **100 nF** low-pass filter capacitor.

| Signal | Divider | ADC-to-output factor | Approx. RC cutoff |
|---|---|---|---|
| Adjustable output | 30 kΩ / 10 kΩ | ×4.0 | 212 Hz |
| Fixed 5 V output | 12 kΩ / 10 kΩ | ×2.2 | 292 Hz |

For example, $V_{\mathrm{ADC,ADJ}}=V_{\mathrm{ADJ}}/4$. A **15 V** adjustable output would produce **3.75 V** at this divider, **unsafe for the ESP32 ADC**. The sensing network must be redesigned before extending measurement to that level. An additional **external 3.3 V divider** was used in the development monitoring setup; it was not part of the two-channel PCB voltage-sense schematic.

<p align="center">
  <img src="media/schematics/current-sensing.webp" alt="INA180A1 current sensing schematic with supply decoupling and output RC filter" width="760">
</p>

Each INA180 uses **100 nF supply decoupling** and a **1 kΩ / 100 nF** low-pass filter at its output, with a nominal cutoff of **~1.59 kHz**. The shunts provide analog current measurements independent of the ESP32; digital accuracy depends on the entire analog-to-digital chain.

### ESP32, OLED and Wi-Fi interface

An external **ESP32 DevKit V1** monitors the power rails and displays readings on an **SSD1306 OLED** and a Wi-Fi web dashboard. The ESP32 was powered separately over USB during development, with a common measurement ground.

| ESP32 signal | GPIO |
|---|---:|
| Adjustable voltage | 34 |
| Fixed 5 V voltage | 35 |
| External 3.3 V voltage divider | 32 |
| Adjustable current (INA180 OUT) | 33 |
| Fixed 5 V current (INA180 OUT) | 39 / VN |
| OLED SDA | 26 |
| OLED SCL | 27 |

The video near the top of this README includes the monitoring dashboard.

### Current-measurement accuracy: what I investigated

The **voltage-divider measurements appeared reasonably consistent** in ordinary testing, although their accuracy still depends on resistor tolerance and ADC calibration. The current channels were harder: low INA180 output voltages were significantly underestimated when read by the ESP32.

During one approximately 47 Ω test load, an external instrument measured **~200 mV at GPIO39**, while the ESP32's millivolt conversion returned **~80 mV**. A separate reference-voltage test measured **~690 mV externally versus ~579 mV reported** by the ESP32. These measurements pointed to a problem in the ADC measurement/configuration/calibration chain; they do not, by themselves, isolate a single root cause.

I experimented with **ADC attenuation settings, averaging, raw ADC counts, calibrated millivolt readings, zero offsets, empirical low-current calibration, and a hybrid low-/higher-current algorithm**. Extrapolating a calibration built around ~100 mA to motor loads produced implausible values (such as a displayed **6 A**), highlighting why calibration must be validated across its intended operating range.

The original ESP32's ADC nonlinearity/noise is a known design consideration, but my measured discrepancies should **not** be attributed entirely to silicon limitations without ruling out software and test-setup effects. The INA180 analog outputs responded to load changes; **accurate full-range digital current monitoring remains unresolved**.

## Testing and experimental findings

<p align="center">
  <img src="media/photos/bench-testing.webp" alt="PMM assembled PCB connected to test leads during bench experiments" width="500">
</p>

### Load testing and output-voltage sag

I tested the outputs with **resistive loads**, and later used **motor- and speaker-based loads** to observe behavior under greater and changing current demand. **Noticeable output-voltage sag** occurred, particularly with the motor. In earlier tests the fixed 5 V rail fell to approximately **4.2 V**, the adjustable rail to about **4 V**, and the 3.3 V rail toward **3.0 V** under demanding conditions; these were exploratory observations, **not standardized tests at a documented constant load**.

Motor startup/inrush current can be much larger than running current, so sag is understandable under such tests—but it should **not** automatically be dismissed as acceptable regulation. Possible contributors include limited source capacity, input-path voltage drop, protection resistance, converter loading, and unresolved board faults. A controlled load-regulation test is needed to establish a meaningful continuous-current specification.

### DCM ringing: investigating the waveform before changing the hardware

During oscilloscope testing I observed substantial **damped ringing** associated with the inductor/switching-node voltage waveform. I initially questioned whether it indicated unwanted parasitic behavior or unstable regulation, then consulted the **LM2596 datasheet**, which explicitly illustrates ringing during **discontinuous conduction mode (DCM)**.

| Continuous conduction mode (CCM) | Discontinuous conduction mode (DCM) |
|---|---|
| Inductor current remains above zero | Inductor current falls to zero for part of each cycle |
| Two principal switching intervals | A third, zero-current interval is present |
| Ideal fixed-duty buck: $V_{OUT}/V_{IN}=D$ | At fixed duty, the conversion ratio additionally depends on load, inductance and switching frequency |

In DCM, after the inductor current reaches zero, neither the switch nor the catch diode is conducting. The floating switch node can **resonate with switch/diode parasitic capacitances**. Therefore the ringing is **parasitic resonance enabled by the normal DCM zero-current interval**—not, by itself, evidence of feedback-loop instability. In closed-loop operation the LM2596 adjusts switching behavior to regulate the average output within its operating limits.

I then installed an **experimental series RC snubber across the inductor** to damp this high-frequency ringing. I compared the waveforms before and after the change:

![Before and after oscilloscope captures showing reduced ringing after an RC snubber across the inductor](media/tests/dcm-snubber-comparison.webp)

**Observed result:** the repeated oscillations were substantially damped in the after-snubber capture. The snubber did **not** convert DCM into CCM; it reduced resonance at the cost of possible added dissipation. The exact as-built RC values are not documented here and are not necessary for interpreting the experimental comparison.

<details>
<summary>LM2596 datasheet DCM reference used during troubleshooting</summary>

![Excerpt of the LM2596 datasheet's discontinuous switching waveforms and ringing discussion](media/tests/dcm-datasheet-reference.webp)

</details>

### Other debugging findings

| Observation | Investigation / response | Current assessment |
|---|---|---|
| Adjustable output initially followed input rather than regulating | Inspected the feedback network and changed/shorted pot connections; observed about 1.23 V at FB in a regulating test | Regulation was demonstrated in a test condition; full intended adjustment range still needs verification |
| Fixed 5 V converter and inductor overheated when directly supplied | Compared operation with and without a temporary **1 Ω series input resistor** | The resistor prevented overheating during some tests; **root cause remains unresolved** |
| Voltage sag under motor load | Measured rail voltages under changing external loads | More controlled power-delivery tests required |
| ESP32 current readings disagreed with external instruments | Tested INA180 outputs directly, changed ADC configurations, and experimented with calibration | Digital current readings are not yet reliable across full range |

The temporary **1 Ω input resistor was a troubleshooting measure, not an intended permanent protection mechanism or a complete fix**. The assembled board should not be treated as a fully qualified supply while the overheating fault remains unresolved.

## Results and known limitations

**Demonstrated / observed:**

- Designed and assembled a **four-layer PCB** with two LM2596 buck stages, a downstream 3.3 V LDO, sensing circuits, and protection components.
- Implemented **OLED and Wi-Fi monitoring** using an external ESP32.
- Observed expected switching activity and **DCM-related ringing** during oscilloscope tests.
- Demonstrated a visible **reduction in ringing** after installing a series RC snubber.
- Verified that the **INA180 analog outputs change with load**, although ESP32 current readings remain problematic.
- Observed **voltage sag under demanding loads** and an unresolved fixed-buck overheating condition.

**Not yet demonstrated:** reliable **2 A continuous output operation**, a complete measured efficiency curve, validated output ripple across operating corners, certified EMI performance, robust motor-load regulation, full-range current measurement accuracy, or complete thermal/protection coordination.

## Future revisions

1. **Resolve overheating and load sag** through controlled input-current, switch-node, thermal, diode, and load-regulation measurements before raising the operating limits.
2. **Improve current digitization** with properly verified ADC calibration—or, in a future hardware revision, a precision external ADC / digital current monitor. Reassess shunt value and amplifier gain so the intended current range fits the sensing supply and ADC range.
3. **Re-check the 2 A design target**, especially input-capacitor ripple-current margin, shared input-current paths, diode heating, regulator thermal performance, and PTC characteristics.
4. **Coordinate protection and voltage ranges**: verify TVS standoff/clamping relative to the real input/output voltages and capacitor ratings; update the adjustable voltage-sense divider before using higher output setpoints.
5. **Assess snubber trade-offs** with repeatable ringing, temperature, and efficiency measurements and a documented as-built component value.
6. **Complete formal validation** using reproducible resistive loads, ripple measurements, thermal measurements, and input/output power comparison.

## Repository contents and tools

```text
PMM/
├── README.md
├── media/
│   ├── demo/pmm-demonstration.mp4
│   ├── demo/pmm-preview.gif
│   ├── photos/                 # Assembled PCB and bench testing
│   ├── schematics/            # Screenshots of four design sheets
│   ├── pcb/                   # Layout and 4-layer stackup
│   └── tests/                 # DCM / snubber evidence
└── docs/
    └── LM2596_Buck_Design_Handoff.pdf
```

**Design and test tools:** Altium Designer (schematic capture and PCB layout), **Digilent Analog Discovery 2 / WaveForms** (bench measurements), Arduino IDE / C++ (ESP32 firmware), manufacturer datasheets, and soldering/assembly tools. The firmware source, native Altium project files, Gerbers, and complete test datasets should be added to this repository if/when exported; **they are not included in the present documentation bundle**.

## Technical references

1. [Texas Instruments — LM2596, SNVS124G](https://www.ti.com/lit/ds/symlink/lm2596.pdf): application design procedures, E×T nomograph, capacitors, diode, DCM waveforms.
2. [Bourns — SRR1210 series](https://www.bourns.com/docs/Product-Datasheets/SRR1210.pdf): 68 µH shielded inductor ratings.
3. [Panasonic — EEUTP1E471L](https://industrial.panasonic.com/ww/products/pt/aluminum-cap-lead/models/EEUTP1E471L): 470 µF / 25 V capacitor, ripple-current and impedance specifications.
4. [STMicroelectronics — STPS340](https://www.st.com/resource/en/datasheet/stps340.pdf): freewheeling Schottky diode specifications.
5. [Component Selection & Design Handoff](docs/LM2596_Buck_Design_Handoff.pdf): detailed record of the **original 1.5 A design process** and subsequent debugging changes.

---

*This repository documents an experimental engineering prototype and the reasoning behind its design. Calculated operating margins and intended specifications are distinguished from bench-verified performance throughout.*
