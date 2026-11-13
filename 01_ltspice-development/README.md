# LTspice circuit development

I developed the supply one block at a time, starting with the reference and adjustment networks, then adding voltage regulation, current sensing, current limiting and output control. Load-step tests exposed problems that a correct DC operating point alone did not reveal.

<p align="center"><strong>Revised working LTspice schematic</strong></p>

<p align="center">
  <a href="figures/final-ltspice-schematic.png"><img src="figures/final-ltspice-schematic.png" alt="Revised working LTspice schematic" width="760"></a>
</p>

<p align="center"><a href="figures/final-ltspice-schematic.png">View the full-resolution schematic</a></p>

[LTspice circuit files and models](ltspice-files/) · [Simulation logs](results/) · [Model references](MODEL_REFERENCES.md)

## 1. Reference and adjustment networks

VREF supplies the adjustment networks. VSET commands the output voltage, ISET sets the current limit and VIMON reports the sensed current. I began with a divider and buffer, then used a 2.5 V shunt reference in the main simulation.

The reference had to remain steady after connecting both setting networks. The breadboard work made the loading effect particularly clear: buffering the divider stopped the potentiometer networks from pulling down its voltage.

| Circuit | Development step |
|---|---|
| `01_voltage_divider.asc` | Establish the divider voltage |
| `02_buffered_Output.asc` | Isolate the reference from its load |
| `02_stable_reference.asc` | Introduce the shunt reference |
| `03_adjustable_voltage_setpoint.asc` | Add the adjustable command |

## 2. Closing the voltage loop

The voltage amplifier compares VSET with VFB. The 40 kΩ / 10 kΩ feedback divider gives:

$$
V_{FB}=V_{OUT}\frac{10\,\mathrm{k}\Omega}{40\,\mathrm{k}\Omega+10\,\mathrm{k}\Omega}=\frac{V_{OUT}}{5}
$$

At the regulated operating point:

$$
V_{OUT}\approx5V_{SET}
$$

The pass transistor supplies load current. I added a driver transistor to reduce the base current required from the amplifier. The two transistor junctions also increase the voltage headroom needed between the amplifier output and the regulated output.

The early voltage-loop circuits are `04_error_amplifier.asc`, `05_pass_transistor.asc`, `06_load_regulation_test.asc` and `08_09_Driving_transistor.asc`.

## 3. Measuring and limiting current

The 0.5 Ω shunt sits in the positive output path. A gain-two difference amplifier measures the voltage across it:

$$
V_{IMON}=2(V_{SENSE}-V_{REG})=2I_{SHUNT}(0.5\,\Omega)
$$

This gives a nominal scale of 1 V/A. Comparing VIMON with ISET lets the current controller reduce transistor drive when the selected current is exceeded.

During bring-up I corrected reversed current-controller inputs, which had caused drive to be removed below the current limit. I also traced an incorrect regulation point to a remaining wire across a removed diode: the current-injection path was still connected to VFB.

## 4. Stopping current-loop oscillation

### Current-loop oscillation — before compensation

<a href="figures/oscillation-before-detail.png"><img src="figures/oscillation-before-detail.png" alt="Current-loop oscillation — before compensation" width="100%"></a>

<p align="center"><em>LTspice transient test with a <strong>1 Ω load</strong> and a nominal <strong>1 A current setting</strong>. The close-up around 10 ms shows VOUT pulsing from approximately <strong>0.4 V to 6.1 V</strong>, repeating about every <strong>10 µs (100 kHz)</strong> while ISET stays near 1 V. The oscillation continues well after startup.</em></p>

I added R17 = 10 kΩ between ISET and the current amplifier's inverting input, with C1 = 10 nF from its output to that input. The capacitor provides local feedback during fast changes, while the resistor separates the feedback node from the setting network.

### Current-loop response — after compensation

<a href="figures/compensation-after-overview.png"><img src="figures/compensation-after-overview.png" alt="Current-loop response — after compensation" width="100%"></a>

<p align="center"><em>I repeated the 1 Ω load test with <strong>R17 = 10 kΩ</strong> between ISET and the current amplifier’s inverting input, and <strong>C1 = 10 nF</strong> from its output to that input. The repeated large oscillation disappears; after an initial excursion, the output approaches approximately <strong>1 V by 2 ms</strong>.</em></p>

| Before | After |
|---|---|
| `010_startup_test.asc` | `10_2_current_compensation_1ohm.asc` |
| Sustained large pulses | Initial excursion followed by settling |

## 5. Load release and output capacitance

### Load release — without an output capacitor

<a href="figures/release-no-cap-detail.png"><img src="figures/release-no-cap-detail.png" alt="Load release — without an output capacitor" width="100%"></a>

<p align="center"><em>I switched the load <strong>20 Ω → 5 Ω → 20 Ω</strong> at <strong>3 ms and 6 ms</strong>, with a voltage command near 6.25 V and a current setting near 1 A. At release, the pass stage takes time to reduce its current and <strong>VOUT briefly reaches approximately 18 V</strong>, followed by an undershoot and recovery.</em></p>

### Load release — adding 10 µF output capacitance

<a href="figures/release-with-10uF-overview.png"><img src="figures/release-with-10uF-overview.png" alt="Load release — adding 10 µF output capacitance" width="100%"></a>

<p align="center"><em>I added a <strong>10 µF output capacitor</strong> with <strong>0.1 Ω modeled series resistance</strong>, keeping the same load sequence. The capacitor reduces the large release spike, but the initial light-load interval develops oscillation around the voltage setting. This led to the voltage-loop compensation change.</em></p>

The capacitor changes the output dynamics:

$$
\frac{dV_{OUT}}{dt}=\frac{I_{EXCESS}}{C_{OUT}}
$$

I then used local voltage-loop compensation between the voltage amplifier output and VFB. The later compensated circuits retain this feedback path.

| Comparison | Circuit |
|---|---|
| No output capacitor | `11_1_load_release_no_output_cap.asc` |
| 10 µF plus 0.1 Ω | `11_2_load_release_10uF.asc` |
| Compensated voltage loop | `11_load_step_copy.asc` and later stages |

## 6. Correcting the current monitor's low-level response

### Current monitor — before the pull-down

<a href="figures/12-without-pulldown-overload.png"><img src="figures/12-without-pulldown-overload.png" alt="Current monitor — before the pull-down" width="100%"></a>

<p align="center"><em>LTspice overload-entry test using <code>12_LM324B_load_step.asc</code>, with the load changing from <strong>20 Ω to 1 Ω at 3 ms</strong>. Before the change, VIMON is approximately <strong>0.52 V</strong> although shunt current is about <strong>0.31 A</strong>. At the load edge, VIMON briefly falls towards zero while actual current rises.</em></p>

The pull-down gives current fed into the amplifier output a path to ground, improving low-output operation.

### Current monitor — after the pull-down

<a href="figures/13-with-pulldown-overload.png"><img src="figures/13-with-pulldown-overload.png" alt="Current monitor — after the pull-down" width="100%"></a>

<p align="center"><em>I added <strong>1 kΩ from VIMON to ground</strong> in <code>13_LM324B_sense_pulldown.asc</code>. Before overload, the monitor now reads about <strong>0.31 V</strong>, matching the nominal 1 V/A scale for a current near 0.31 A. It rises promptly at the load change; the shunt-current peak is approximately <strong>4.6 A</strong>.</em></p>

| Observation | Version 12 | Version 13 |
|---|---:|---:|
| Pre-overload shunt current | ≈0.31 A | ≈0.31 A |
| Pre-overload VIMON | ≈0.52 V | ≈0.31 V |
| Peak shunt current | ≈5 A | ≈4.6 A |

These values are approximate readings from the plots. The circuits are `12_LM324B_load_step.asc` and `13_LM324B_sense_pulldown.asc`.

## 7. Separating capacitor discharge from regulator current

Plotting load, shunt and capacitor currents together showed why the instantaneous load pulse could exceed the current setting.

### Overload entry — separating the current paths

<a href="figures/overload-current-paths-detail.png"><img src="figures/overload-current-paths-detail.png" alt="Overload entry — separating the current paths" width="100%"></a>

<p align="center"><em>I plotted <code>I(R6)</code> for load current, <code>I(R8)</code> for shunt current and <code>I(C2)</code> for output-capacitor current in the version-13 circuit. The initial load pulse reaches approximately <strong>5.7 A</strong>, with capacitor discharge near <strong>−5.3 A</strong>. Shunt current reaches a separate peak near <strong>4.6 A</strong> later in the transition. These peaks occur at different times.</em></p>

$$
I_{LOAD}\approx I_{SHUNT}-I_{CAPACITOR}
$$

The peaks occur at different times. The capacitor pulse and the regulator's delayed correction are two different parts of the transient.

## 8. Adding the fast clamp

The revised stage adds direct shunt sensing, diode clamping and revised current-loop compensation. The shunt-sensing transistor removes driver current as the shunt voltage rises, acting before the adjustable loop finishes correcting.

### Overload entry — revised fast-clamp stage

<a href="figures/fast-clamp-current-detail.png"><img src="figures/fast-clamp-current-detail.png" alt="Overload entry — revised fast-clamp stage" width="100%"></a>

<p align="center"><em>LTspice transient test using <code>17_Q5_fast_clamp_test.asc</code>. The traces are <code>I(R22)</code> for load current, <code>I(RIout)</code> for shunt current and <code>I(C6)</code> for capacitor current. The revised stage reduces peak shunt current from about <strong>4.6 A to 1.5 A</strong>, then brings it towards the selected 1 A. The brief load pulse near <strong>5.7 A</strong> remains because the output capacitor still discharges into the load.</em></p>

| Approximate plot reading | Version 13 | Version 17 |
|---|---:|---:|
| Shunt-current peak | 4.6 A | 1.5 A |
| Immediate load-current peak | 5.7 A | 5.7 A |
| Capacitor-discharge pulse | −5.3 A | −5.3 A |

The regulator excursion is much smaller, while the capacitor still supplies its brief discharge pulse. At 1.5 A, the nominal shunt voltage is 0.75 V, enough to turn on the coarse transistor clamp. The adjustable loop then brings current towards the selected 1 A.

The circuit is `17_Q5_fast_clamp_test.asc`; the direct clamp is labelled Q3 inside that development file. Compensation and diode changes are part of this revision too.

## 9. Delaying the output connection

I separated the internal regulated node VREG from the external VOUT with an output switch. Feedback remains on VREG so the regulator can settle while the load is disconnected.

### Startup — delayed output connection

<a href="figures/startup-delayed-output.png"><img src="figures/startup-delayed-output.png" alt="Startup — delayed output connection" width="100%"></a>

<p align="center"><em>I plotted <code>V(VREG)</code>, <code>V(VOUT)</code> and <code>V(OUT_EN)</code> in <code>29_output_enable_design.asc</code>. VREG settles near <strong>6.25 V</strong> while VOUT stays near zero. The enable signal rises at <strong>15 ms</strong>, connecting the output to the load. The timed switch models the output-delay function.</em></p>

VREG settles near 6.25 V while VOUT stays near zero. At 15 ms, OUT_EN rises and the load connects. This tests the output-delay function with a timed switch; the KiCad circuit implements output isolation with a relay.

Circuit: `29_output_enable_design.asc`.

## 10. Thermal output control

I swept the prescribed NTC sensor temperature through 25°C and 85°C. The NTC is the upper divider resistor, so heating lowers its resistance and raises TEMP.

### Thermal control — cool and hot sensor conditions

<a href="figures/thermal-25C-85C-sweep.png"><img src="figures/thermal-25C-85C-sweep.png" alt="Thermal control — cool and hot sensor conditions" width="100%"></a>

<p align="center"><em>I swept the prescribed sensor temperature with <code>.step param TSINK list 25 85</code>, keeping electrical model temperature at <strong>27°C</strong>. At <strong>25°C</strong>, TEMP is about <strong>1.25 V</strong> and the output connects after 15 ms. At <strong>85°C</strong>, TEMP rises to about <strong>2.26 V</strong> and the output stays disconnected. VREG remains active in both cases.</em></p>

| Sensor temperature | TEMP voltage | Output |
|---|---:|---|
| 25°C | ≈1.25 V | Connects after 15 ms |
| 85°C | ≈2.26 V | Stays disconnected |

VREG remains active in both cases. This test checks the sensor-command logic at two prescribed temperatures. Electrical model temperature is 27°C for this test.

Circuit: `30_thermal_shutdown_design.asc`.

## 11. Revised main circuit and temperature sweep

The revised working circuit uses a TIP35C pass transistor, BD235 driver, 100 kΩ / 200 kΩ current-sense resistors, 22 pF sense capacitors and a 47 µF output capacitor. The larger sense-resistor values retain gain two while reducing loading. Local compensation and the direct shunt clamp shape its transient response.

### Revised circuit — load steps across temperature

<a href="figures/native-load-overview.png"><img src="figures/native-load-overview.png" alt="Revised circuit — load steps across temperature" width="100%"></a>

<p align="center"><em>LTspice transient test of <code>PSU_revised_working.asc</code> with <code>.step temp list 0 27 70</code>. I switched an additional load on at <strong>30 ms</strong> and off at <strong>40 ms</strong>, giving approximately <strong>0.1 → 0.9 → 0.1 A</strong>. Total load current is <code>I(RLoad)+I(RSTEP)</code>. All three temperature steps complete to <strong>60 ms</strong>, showing brief voltage excursions followed by recovery.</em></p>

| Model temperature | Minimum after load application | Maximum after load removal |
|---|---:|---:|
| 0°C | 12.346 V | 12.619 V |
| 27°C | 12.340 V | 12.645 V |
| 70°C | 12.323 V | 12.713 V |

### Load application — voltage dip and recovery

<a href="figures/native-load-application.png"><img src="figures/native-load-application.png" alt="Load application — voltage dip and recovery" width="100%"></a>

<p align="center"><em>At <strong>30 ms</strong>, the additional load connects and the output briefly dips before recovering towards its heavier-load operating point. The <code>.meas</code> minimum VOUT results are <strong>12.346 V at 0°C</strong>, <strong>12.340 V at 27°C</strong> and <strong>12.323 V at 70°C</strong>.</em></p>

### Load removal — overshoot and recovery

<a href="figures/native-load-removal.png"><img src="figures/native-load-removal.png" alt="Load removal — overshoot and recovery" width="100%"></a>

<p align="center"><em>At <strong>40 ms</strong>, the additional load disconnects and the output briefly overshoots before returning towards its light-load voltage. The <code>.meas</code> maximum VOUT results are <strong>12.619 V at 0°C</strong>, <strong>12.645 V at 27°C</strong> and <strong>12.713 V at 70°C</strong>.</em></p>

The settled voltage changes from about 12.499 V to 12.459 V under the heavier load. Feedback senses VREG before the output switch, whose modeled ON resistance is 0.05 Ω:

$$
\Delta V\approx\Delta I\,R_{ON}=0.8\,\mathrm{A}\times0.05\,\Omega=40\,\mathrm{mV}
$$

Circuit: [PSU_revised_working.asc](ltspice-files/PSU_revised_working.asc). Its analysis text includes the switched RSTEP load and `.meas` commands. Total load current is `I(RLoad)+I(RSTEP)`.

## Opening the simulations

Open the `.asc` files in LTspice and keep the accompanying `.asy` and model libraries in the same folder. The numbered circuits follow the development sequence; `PSU_revised_working.asc` contains the later main-regulator load-step setup.

The plots above are LTspice simulation results. Breadboard measurements are documented in the [prototype chapter](../03_breadboard-prototype/README.md).
