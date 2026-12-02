# Integrated Circuits and Applications Lab — Simulation Experiments

**Course:** U23PC521EC — Integrated Circuits and Applications Lab  
**Programme:** B.E. (ECE), Semester V  
**Department:** Electronics and Communication Engineering  
**Institution:** Vasavi College of Engineering (Autonomous), Hyderabad  
**Academic Year:** 2025–26

---

## Overview

This repository is a visual record of the **six Cadence Virtuoso experiments** from the simulation part of the Integrated Circuits and Applications Lab. For each experiment it contains the schematic and the simulation-result plot captured from Cadence ADE.

The experiments cover a small but representative slice of analog/mixed-signal IC design:

| # | Experiment | Type of analysis |
|---|------------|------------------|
| 1 | [CMOS NAND gate](#1-cmos-nand-gate) | DC transfer characteristic |
| 2 | [Wilson current mirror](#2-wilson-current-mirror) | DC and AC |
| 3 | [Operational transconductance amplifier (OTA)](#3-operational-transconductance-amplifier-ota) | Transient |
| 4 | [Schmitt trigger using an op-amp](#4-schmitt-trigger-using-an-op-amp) | Transient |
| 5 | [Sample-and-hold circuit using an op-amp](#5-sample-and-hold-circuit-using-an-op-amp) | Transient |
| 6 | [R-2R ladder DAC](#6-r-2r-ladder-dac) | Transient |

> The lab manual also prescribes several breadboard experiments (op-amp amplifiers, 555 timer, counters, display drivers, etc.). This README documents only the Cadence simulation experiments whose schematics and results are archived here.

---

## Tools and simulation methodology

- **EDA tool:** Cadence Virtuoso Schematic Editor and ADE / ADE L.
- **Technology:** 45 nm generic CMOS process.
  - NMOS: `g45n1svt`
  - PMOS: `g45p1avt`
- **Device length:** 45 nm for the digital-style experiments (NAND, current mirror).
- **Analyses used:** DC sweep, AC sweep, and transient analysis.
- **Flow:** schematic entry → symbol creation → testbench → ADE setup → simulation → waveform capture.

All results below are **simulation results**, not silicon measurements. The values are read from the plotted axes and are therefore approximate.

---

## How to reproduce the simulations

This repository stores the resulting plots, not the Cadence libraries or testbench netlists. To rerun an experiment, rebuild the schematic and testbench using the device sizes and bias values listed in each section.

### Prerequisites

- Cadence Virtuoso Schematic Editor and ADE L (or ADE Explorer).
- A 45 nm GP PDK with the `g45n1svt` NMOS and `g45p1avt` PMOS models, with the model libraries configured in ADE.
- A behavioural op-amp model for the Schmitt trigger, sample-and-hold, and R-2R experiments (use the model available in your lab).
- The device sizes from the schematics. Sizes are given in nm or µm exactly as annotated.

### General workflow

1. Create a library and a `schematic` cellview for the experiment.
2. Place the devices, set **W**, **L**, and **m**, wire the circuit, add the input/output pins, and click **Check and Save**.
3. Create a symbol from the cellview (**Create → Cellview → From Cellview**).
4. Create a new test schematic, instantiate the symbol, add the supplies and stimulus sources, and connect the ground.
5. Launch **ADE L**, point it at the test schematic, load the model libraries, and set the design variables.
6. Choose the analysis, set the sweep range or stop time, select the signals to plot, and click **Run**.
7. Use the marker/calculator to measure the values, then save or export the waveform.

### Analysis settings at a glance

| Experiment | Analysis | Sweep / stop time | Main signals |
|------------|----------|-------------------|--------------|
| CMOS NAND | DC (transfer) and transient (logic) | DC 0–0.9 V; transient ≈40 ns | `A`, `B`, `Y` |
| Wilson current mirror | DC and AC | DC 0–1.1 V; AC 1 Hz–1 GHz | `/NM2/D` |
| OTA | Transient | ≈5 ms | `Nout`, `/net6` |
| Schmitt trigger | Transient | ≈8 µs | input, output |
| Sample-and-hold | Transient | ≈2 ms | input, pulse, output |
| R-2R DAC | Transient | 1 ms (plotted interval 300 ns) | `/net1`, `/b0`, `/b2` |

> These are starting values. Increase the stop time if you need more cycles, and make sure the time step is small enough to resolve the switching edges.

---

## 1. CMOS NAND gate

### Aim
Design and simulate a two-input CMOS NAND gate and obtain its DC transfer characteristic.

### Circuit and design
The gate uses the standard complementary CMOS topology:

- **Pull-down network:** two NMOS transistors in **series**.
- **Pull-up network:** two PMOS transistors in **parallel**.
- **NMOS:** `g45n1svt`, $W = 120\,\text{nm}$, $L = 45\,\text{nm}$, $m = 1$.
- **PMOS:** `g45p1avt`, $W = 240\,\text{nm}$, $L = 45\,\text{nm}$, $m = 1$.
- **Supply:** $V_{DD} = 0.9\,\text{V}$.

The PMOS width is increased relative to the NMOS width to compensate for the lower hole mobility. The two inputs are driven by `Vpulse` sources whose duty cycles are set to exercise all input combinations.

The logic function is

$$
Y = \overline{A \cdot B}
$$

so the output is low **only** when both inputs are high.

### Simulation setup
- DC sweep of the input voltage from 0 to 900 mV.
- The input and output ports are annotated as `A`, `B`, and `Y` (`vout` in the archived schematic).
- The DC response is plotted as $V_{out}$ versus the swept DC input.

### How to run

1. Build the NAND schematic with the NMOS pair in series and the PMOS pair in parallel, using the sizes listed above. Set $V_{DD}=0.9\,\text{V}$ and add pins `A`, `B`, and `Y`.
2. Create the symbol and place it in a test schematic. Connect the $V_{DD}$ source and ground.
3. **For the DC transfer curve:** hold `B` at 0.9 V (logic 1), connect a `vdc` source to `A`, choose **dc** analysis, and sweep `A` from 0 to 0.9 V. Plot `Y`.
4. **For logic verification:** replace `A` and `B` with `vpulse` sources swinging between 0 and 0.9 V. Set their delays and pulse widths so the combinations 00 → 01 → 10 → 11 appear. Choose **tran** analysis with a stop time of about 40 ns and plot `A`, `B`, and `Y`.
5. Run the simulation and use the calculator or measurement tool to record $V_{OH}$, $V_{OL}$, and the power.

### Results

<p align="center">
  <img src="CMOS%20NAND.png" width="48%" alt="CMOS NAND gate schematic"/>
  <img src="CMOS%20DC.png" width="48%" alt="CMOS NAND DC transfer characteristic"/>
</p>

The DC transfer characteristic shows:

- **High output level:** $V_{OH} \approx 0.9\,\text{V}$ (rail-to-rail high).
- **Low output level:** $V_{OL} \approx 0\,\text{V}$ (rail-to-rail low).
- A **sharp transition** around mid-supply (approximately 0.4–0.5 V).
- A very small transition region, which corresponds to high small-signal gain.

### Observation
The simulated curve confirms complementary CMOS operation: for low input the PMOS network is on and the output is pulled to $V_{DD}$; as the input passes the switching threshold the NMOS network turns on and the output falls to ground. The rail-to-rail swing and near mid-rail switching point validate the device sizing.

---

## 2. Wilson current mirror

### Aim
Design and simulate a Wilson current mirror and verify its current-copying and current-source behaviour.

### Circuit and design

- **Transistors:** three NMOS devices (`g45n1svt`), each with $W = 120\,\text{nm}$, $L = 45\,\text{nm}$, $m = 1$.
- **Supply:** $V_{DD} = 1.2\,\text{V}$.
- **Reference current:** $I_{DC} = 30\,\mu\text{A}$.
- **AC stimulus:** $v_a = 5\,\text{mV}$ at 1 kHz.

The Wilson configuration uses negative feedback around the mirror to increase the output resistance and reduce the error caused by channel-length modulation. Ideally,

$$
I_{out} \approx I_{ref}
$$

and the output behaves as a stiff current source.

### Simulation setup
- **DC analysis:** sweep the output-node voltage from 0 to 1.1 V and plot the mirror output current.
- **AC analysis:** sweep frequency and plot the phase response of the output current.

### How to run

1. Build the three-transistor mirror with the NMOS sizes listed above. Connect $V_{DD}=1.2\,\text{V}$ and ground, and connect the $30\,\mu\text{A}$ DC source to the reference branch.
2. Create the symbol and a test schematic. Set the input source AC magnitude to 5 mV and its frequency to 1 kHz.
3. **For the DC response:** add a `vdc` source at the output drain, choose **dc** analysis, and sweep that source from 0 to 1.1 V. Plot the drain current of `NM2` (`/NM2/D`).
4. **For the AC response:** enable **ac** analysis, sweep the frequency from 1 Hz to 1 GHz, and plot the magnitude and phase of `/NM2/D`.
5. Run the simulation and use markers to check that the DC current stays flat and to read the phase at low and high frequency.
6. The manual also mentions a transient step; for that, apply a small sine at the input and plot the output current versus time.

### Results

<p align="center">
  <img src="Wilson%20curr%20mirr.png" width="48%" alt="Wilson current mirror schematic"/>
  <img src="Wilson%20AC%20DC.png" width="48%" alt="Wilson current mirror DC and AC response"/>
</p>

- The **DC response is essentially flat** over the entire 0–1.1 V sweep. The current axis is highly zoomed (the trace varies by only about 0.002% around its bias value), which is exactly the expected behaviour of a high-output-resistance current source.
- The **AC phase response** moves from about **+25°** at low frequency to about **−35°** at the high-frequency end. This indicates a dominant pole and finite bandwidth, while the magnitude remains essentially constant at low and mid frequencies.

### Observation
The Wilson mirror holds the bias current nearly constant as the output voltage changes, confirming the improved output resistance for which the Wilson topology is used. The phase roll-off shows the frequency limit of the mirror's current-copying action.

---

## 3. Operational transconductance amplifier (OTA)

### Aim
Design and simulate an operational transconductance amplifier and observe its transient response.

### Circuit and design

- **Technology:** 45 nm CMOS.
- **PMOS current-mirror load:** $W = 84\,\mu\text{m}$, $L = 1\,\mu\text{m}$.
- **NMOS differential input pair:** $W = 7\,\mu\text{m}$, $L = 1\,\mu\text{m}$.
- **Tail current source:** $I_{DC} = 50\,\mu\text{A}$, implemented with a $W = 9\,\mu\text{m}$ NMOS.
- **Supply:** $V_{DD} = 1.8\,\text{V}$.
- **Input:** $1\,\text{mV}$ sine wave at 1 kHz.
- **Load:** $C_L = 10\,\text{pF}$.

The differential pair converts the input voltage into a differential current. The PMOS current mirror converts that differential current into a single-ended output current, which charges and discharges the load capacitor. The ideal small-signal relationship is

$$
i_{out} = g_m \, v_{in}
$$

### Simulation setup
- Transient analysis in ADE.
- Input and output waveforms are plotted together.
- The measurement tool is used to record the output swing and slope.

### How to run

1. Build the OTA with the NMOS differential pair, the PMOS current-mirror load, the $50\,\mu\text{A}$ tail source, and the $10\,\text{pF}$ output capacitor, using the sizes listed above.
2. Create the symbol and a test schematic. Connect $V_{DD}=1.8\,\text{V}$ and ground, and bias the input common mode at about 1 V.
3. Apply a $1\,\text{mV}$, 1 kHz sine to the input; keep the other input at its DC common-mode level.
4. In ADE L choose **tran** analysis, set the stop time to about 5 ms so that several cycles are visible, and select moderate accuracy.
5. Save and plot `Nout` and `/net6`. Use the measurement tool to record the peak-to-peak output swing and the slope $dy/dx$.
6. Run the simulation and compare the measured gain with the expected value.

### Results

<p align="center">
  <img src="Transconductance.png" width="48%" alt="OTA schematic"/>
  <img src="Transconductance%20transient.png" width="48%" alt="OTA transient response"/>
</p>

The transient response shows:

- **Output node `Nout`:** swings between approximately **1.18 V and 1.38 V**, i.e. about **217 mV peak-to-peak**.
- **Bias node `/net6`:** approximately **1.0 V**, with only a small ripple.
- **Measured output change:** $217.4557\,\text{mV}$ over $0.5\,\text{ms}$, giving an average slope of about **434.9 V/s**.
- With a **1 mV** input amplitude, the output swing corresponds to a voltage gain of approximately

$$
A_v \approx \frac{217\,\text{mV}_{pp}}{2\,\text{mV}_{pp}} \approx 108
$$

or about **40.7 dB**.

### Observation
The output is a clean sinusoid centred near 1.28 V, confirming that the OTA is biased correctly and that the differential pair plus current-mirror load provides the expected conversion from input voltage to output current. The 10 pF load integrates the output current, producing the observed phase shift and finite bandwidth.

---

## 4. Schmitt trigger using an op-amp

### Aim
Simulate a Schmitt trigger using an op-amp and observe its hysteresis and noise-immune switching behaviour.

### Circuit and design

- **Op-amp:** ideal/behavioural model with
  - open-loop gain $= 1\,\text{M}$,
  - unity-gain frequency $= 100\,\text{MHz}$,
  - input resistance $= 100\,\text{M}\Omega$,
  - input offset $= 10\,\text{nV}$,
  - input bias current $= 40\,\text{nA}$.
- **Supplies:** $V_{DD} = +1.8\,\text{V}$, $V_{SS} = -1.8\,\text{V}$.
- **Input:** $1\,\text{V}$ sine wave at 1 MHz.
- **Feedback:** positive feedback through a resistor network, which creates the two switching thresholds.

In a Schmitt trigger the output changes state at one input level when the input is rising and at a different level when the input is falling. The separation between these trip points is the **hysteresis**, which makes the circuit immune to noise around the threshold.

### Simulation setup
- Transient analysis in ADE.
- The input sine and the output square wave are plotted on the same time axis.

### How to run

1. Build the op-amp Schmitt trigger with the positive-feedback resistor network. Set the op-amp gain to 1 M, unity-gain frequency to 100 MHz, input resistance to 100 MΩ, input offset to 10 nV, and bias current to 40 nA.
2. Connect the supplies (+1.8 V and −1.8 V) and ground. Apply a 1 V, 1 MHz sine at the input.
3. In ADE L choose **tran** analysis and set the stop time to about 8 µs so that several input cycles are captured.
4. Save and plot the input and output waveforms.
5. Run the simulation and use markers to read the two trip points and the hysteresis width.

### Results

<p align="center">
  <img src="Schmitt%20trigger.png" width="48%" alt="Schmitt trigger schematic"/>
  <img src="Schmit%20trigger%20transient.png" width="48%" alt="Schmitt trigger transient response"/>
</p>

- The output is a **clean square wave** whose frequency matches the 1 MHz input.
- The output saturates near **±1.4 V**, close to the available supply rails.
- The output transitions occur at **different input voltages** on the rising and falling edges, clearly showing the hysteresis loop.
- The input sine passes smoothly through the trip region while the output switches abruptly between its two stable states.

### Observation
Positive feedback forces the op-amp output to one of two stable saturation levels. The resistor divider sets the positive and negative trip points; the gap between them is the hysteresis. The simulation confirms that a noisy or slowly varying input near the threshold produces a single, clean output transition instead of multiple false switches.

---

## 5. Sample-and-hold circuit using an op-amp

### Aim
Simulate a sample-and-hold circuit using an op-amp and verify that the output follows the input during the sample phase and remains constant during the hold phase.

### Circuit and design

- **Op-amp:** behavioural op-amp with a single **1.2 V** supply.
- **Input:** sine wave of about **10 mV** amplitude at **1 kHz**.
- **Sampling pulse:** `Vpulse` source, approximately **0–100 mV** at 1 kHz.
- **Hold element:** capacitor at the output of the sampling switch, buffered by the op-amp.
- **Series resistor:** $R_1 = 10\,\text{k}\Omega$.

The switch closes during the sample phase, allowing the hold capacitor to charge to the input voltage. When the switch opens, the capacitor retains the last sampled value and the op-amp buffers it to the output.

### Simulation setup
- Transient analysis in ADE.
- Input, sampling pulse, and output are plotted on a common time axis.

### How to run

1. Build the sample-and-hold circuit with the input buffer/switch, hold capacitor, output buffer, and $R_1=10\,\text{k}\Omega$ resistor. Use the 1.2 V single supply.
2. In the test schematic, apply a 10 mV, 1 kHz sine at the input. Set the `Vpulse` sampling source to swing between 0 and 100 mV at 1 kHz, with a duty cycle that provides a clear sample interval and a clear hold interval.
3. In ADE L choose **tran** analysis and set the stop time to about 2 ms so that at least two sample/hold cycles are visible.
4. Save and plot the input, sampling pulse, and output.
5. Run the simulation, zoom into a sample interval and the following hold interval, and check that the output tracks during sampling and stays flat during hold. Measure the droop if required.

### Results

<p align="center">
  <img src="S&H.png" width="48%" alt="Sample-and-hold schematic"/>
  <img src="S&H%20transient.png" width="48%" alt="Sample-and-hold transient response"/>
</p>

- The **input** is a small sine wave with approximately **±10 mV** swing.
- The **sampling pulse** swings between **0 and 100 mV** at 1 kHz.
- The **output** sits at a DC bias of about **650 mV** (roughly mid-rail for the single-supply op-amp) and shows **held levels that follow the input samples**, varying by roughly **10 mV** around that bias in the plotted interval.
- During the sample interval the output tracks the input; during the hold interval it stays flat. No significant droop is visible over the hold time.

### Observation
The circuit performs the required sample-and-hold action. The 650 mV offset is the single-supply operating point of the op-amp; the input signal appears as a small variation around that bias. The flat segments between clock pulses confirm that the hold capacitor retains the sampled voltage.

---

## 6. R-2R ladder DAC

### Aim
Design and simulate a four-bit R-2R ladder digital-to-analog converter.

### Circuit and design

- **Ladder resistors:** $R = 2\,\text{k}\Omega$ and $2R = 4\,\text{k}\Omega$.
- **Reference:** $V_{ref} = 5\,\text{V}$.
- **Digital inputs:** four bits, $b_3 b_2 b_1 b_0$, each switching between 0 V and 5 V.
- **Output buffer:** op-amp with high open-loop gain.
- **Op-amp supplies:** $\pm 12\,\text{V}$ (behavioural model), which allows the 0–5 V output swing.

An R-2R ladder produces binary-weighted currents using only two resistor values. The op-amp converts the summed current into a voltage:

$$
V_{out} = V_{ref}\left(\frac{b_3}{2} + \frac{b_2}{4} + \frac{b_1}{8} + \frac{b_0}{16}\right)
$$

For $V_{ref} = 5\,\text{V}$, the ideal LSB is

$$
V_{LSB} = \frac{5}{16} = 0.3125\,\text{V}
$$

and the ideal full-scale output is

$$
V_{FS} = 5\left(1 - \frac{1}{16}\right) = 4.6875\,\text{V}
$$

### Simulation setup
- Transient analysis with a stop time of 1 ms.
- The four digital inputs are switched through the binary code sequence.
- The analog output `/net1` and representative bit waveforms are plotted.

### How to run

1. Build the four-bit R-2R ladder with $R=2\,\text{k}\Omega$ and $2R=4\,\text{k}\Omega$. Connect the 5 V reference and the op-amp buffer, and use ±12 V op-amp supplies.
2. In the test schematic, drive the four input bits with `vpulse` or `vdc` sources switching between 0 and 5 V. Sequence the inputs through the binary codes 0000 to 1111.
3. Set the op-amp parameters to gain = 1 G, unity-gain frequency = 100 MHz, input resistance = 100 MΩ, input offset = 20 nV, bias current = 40 nA, slew rate = 100 M, and output resistance = 10 Ω.
4. In ADE L choose **tran** analysis, set the stop time to 1 ms (the archived plot shows the first 300 ns), and select moderate accuracy.
5. Save and plot `/net1`, `/b0`, and `/b2`.
6. Run the simulation and verify that the output has 16 monotonic levels and that the step size is close to the ideal LSB.

### Results

<p align="center">
  <img src="R-2R.jpeg" width="48%" alt="R-2R ladder DAC schematic"/>
  <img src="R-2R%20transient.png" width="48%" alt="R-2R ladder DAC transient response"/>
</p>

- The output `/net1` is a **monotonic staircase** with **16 levels**, one for each input code, shown over the first 300 ns.
- The output spans approximately **−0.438 V to 4.81 V**, close to the ideal 0–4.6875 V range; the small negative offset at code 0 is due to the op-amp offset/behavioural model.
- The step size is approximately **0.3 V**, close to the ideal LSB of 0.3125 V.
- The bit waveforms (`/b0`, `/b2`, etc.) switch between the logic levels and the analog staircase updates accordingly.

### Observation
The R-2R network produces the expected binary-weighted output. The staircase is uniform and monotonic, confirming that the ladder, the bit switches, and the output buffer are operating correctly. The R-2R topology is attractive because it needs only two resistor values and scales easily to more bits.

---

## Summary of results

| Experiment | Key simulation result |
|------------|-----------------------|
| **CMOS NAND** | Rail-to-rail DC transfer curve; $V_{OH} \approx 0.9$ V, $V_{OL} \approx 0$ V; switching near mid-supply; NAND logic verified. |
| **Wilson current mirror** | DC output current essentially constant over a 0–1.1 V sweep (high output resistance); AC phase rolls from about +25° to −35°. |
| **OTA** | 217 mV peak-to-peak output for a 1 mV input; voltage gain $\approx 108$ (≈40.7 dB); bias node ≈1.0 V. |
| **Schmitt trigger** | Clean square-wave output at the input frequency; saturation near ±1.4 V; pronounced hysteresis. |
| **Sample-and-hold** | Output tracks a ±10 mV input during sampling and holds sampled levels around a 650 mV bias between pulses. |
| **R-2R DAC** | 16-level monotonic staircase from about 0 V to 4.8 V; LSB ≈0.31 V. |

---

## Repository layout

```text
IC-LAB/
├── CMOS NAND.png                  # CMOS NAND schematic
├── CMOS DC.png                    # CMOS NAND DC transfer characteristic
├── Wilson curr mirr.png           # Wilson current mirror schematic
├── Wilson AC DC.png               # Wilson current mirror DC and AC results
├── Transconductance.png           # OTA schematic
├── Transconductance transient.png # OTA transient response
├── Schmitt trigger.png            # Schmitt trigger schematic
├── Schmit trigger transient.png   # Schmitt trigger transient response
├── S&H.png                        # Sample-and-hold schematic
├── S&H transient.png              # Sample-and-hold transient response
├── R-2R.jpeg                      # R-2R ladder DAC schematic
└── R-2R transient.png             # R-2R ladder DAC transient response
```

> `Schmit trigger transient.png` keeps the original file name as saved in the repository.

---

## Notes and limitations

- These are **pre-layout simulation results** from Cadence Virtuoso. They do not include parasitic extraction, Monte Carlo variation, or silicon measurements.
- Numeric values are read from the plotted axes and are rounded; refer to the original plots for exact simulation points.
- The repository contains images only. The Cadence libraries, device models, and testbench netlists are not included.
- The 45 nm PDK models (`g45n1svt`, `g45p1avt`) are used for the NAND gate, current mirror, and OTA experiments.

---

## References

1. *IC LAB MANUAL (2025–26)*, Department of Electronics and Communication Engineering, Vasavi College of Engineering (Autonomous), Hyderabad.
2. Cadence Virtuoso Schematic Editor and ADE documentation.
3. B. Razavi, *Design of Analog CMOS Integrated Circuits*, McGraw-Hill.
4. A. S. Sedra and K. C. Smith, *Microelectronic Circuits*, Oxford University Press.
5. P. E. Allen and D. R. Holberg, *CMOS Analog Circuit Design*, Oxford University Press.
