# Breadboard prototype

I built a simplified version of the regulator using available lab parts: a 12 V bench supply, LM324N, discrete transistors, LM393 and a 12 V relay. The breadboard let me check voltage regulation, current-control response and relay switching before moving to the full PCB.

## Technical specifications

| Parameter | Prototype |
|---|---|
| Input | Nominal 12 V bench supply |
| Reference | Buffered 40 kΩ / 10 kΩ divider, approximately 2.4 V |
| Voltage adjustment | Gain-five feedback; nominal command ceiling approximately 4.8 V |
| Tested operating point | Approximately 4 V / 48 mA for 1–2 minutes |
| Current sensing | Two parallel 1 Ω resistors, nominal 0.5 Ω; gain-two monitor |
| Output switching | 12 V relay with LM393 comparator and transistor driver |
| Temperature command | Third potentiometer used to exercise the switching threshold |
| Instruments | Bench power supply and multimeter |

## Prototype BOM


The later prototype uses the parts below. Series and parallel combinations are listed as networks.

| Part / value | Quantity | Use |
|---|---:|---|
| LM324N | 1 | Reference buffer and voltage/current control |
| LM393 | 1 | Temperature-command comparator |
| BD235 | 2 | Pass transistor and driver |
| BC547C | 2 | Current clamp and relay driver |
| TIANBO 12 V relay | 1 | Output isolation; coil measured approximately 387 Ω |
| 1N4148 | 1 | Relay flyback diode |
| 10 kΩ nominal potentiometers | 3 | Voltage, current and simulated temperature adjustment |
| 15 kΩ resistors | 2 | Voltage/current command feed |
| 1 kΩ resistors | 3 | Drive isolation, base-emitter path and ISET range adjustment |
| 100 Ω resistor | 1 | VIMON pull-down |
| 4.7 kΩ resistor | 1 | Relay-driver base |
| 10 kΩ resistors | 10 direct positions | Divider, monitor, current-clamp and thermal/relay logic; network parts below are additional |
| 40 kΩ equivalent series networks | 2 | Reference and voltage-feedback dividers |
| 20 kΩ equivalent series networks | 2 | Current-monitor resistor network |
| 5 kΩ equivalent parallel networks | 2 | Two 10 kΩ resistors per network; thermal-pot feed and comparator pull-up |
| 1 Ω shunt resistors | 2 | Parallel pair gives 0.5 Ω |
| 100 nF capacitors | 4 | Supply bypass and command filtering |
| 1 nF capacitor | 1 | Voltage-loop compensation |
| 10 µF capacitor | 1 | VSET soft start |
| 270 Ω and 82 Ω test loads | 1 each | Used at different bring-up checkpoints |
| Breadboard, jumpers and supply leads | 1 set | Prototype assembly |

The original voltage/current pot tracks measured 7.92 kΩ and 8.48 kΩ; their assignment was not recorded. The third control was treated as nominal 10 kΩ. [Download the prototype parts list](BOM_prototype.csv).


<h2 align="center">Prototype LTspice circuit</h2>

<p align="center">
  <a href="figures/prototype-schematic.png"><img src="figures/prototype-schematic.png" alt="Integrated prototype LTspice schematic" width="760"></a>
</p>

<p align="center"><a href="figures/prototype-schematic.png">View the full-resolution schematic</a></p>

<p align="center"><em>The prototype circuit brings together the divider reference, adjustment networks, voltage/current loops and relay control. The numbered <a href="ltspice-files/">LTspice files</a> show the individual development stages; <code>Final Prototype simulation.asc</code> contains the integrated drawing.</em></p>

## Build progression

<h3 align="center">Initial jumper wiring</h3>

<p align="center">
  <a href="photos/jumper-wiring-top.png"><img src="photos/jumper-wiring-top-display.svg" alt="Initial loose jumper-wire breadboard build" width="280"></a>
</p>

<p align="center"><em>I started with the reference and regulation circuitry concentrated on one part of the breadboard, using long jumper leads while establishing the connections.</em></p>

<h3 align="center">Spreading out the circuit</h3>

<p align="center">
  <a href="photos/spread-layout-in-progress.png"><img src="photos/spread-layout-in-progress-display.svg" alt="Breadboard layout spread out during assembly" width="280"></a>
</p>

<p align="center"><em>I distributed the blocks across the board and shortened connections as the circuit grew.</em></p>

<h3 align="center">Adding current control and switching</h3>

<p align="center">
  <a href="photos/populated-layout-with-jumpers.png"><img src="photos/populated-layout-with-jumpers-display.svg" alt="More complete prototype with the relay and temporary jumper connections" width="280"></a>
</p>

<p align="center"><em>The fuller build added the remaining control circuitry and relay, with temporary jumpers for bring-up.</em></p>

<h3 align="center">Final prototype</h3>

<p align="center">
  <a href="photos/prototype-final-selected.png"><img src="photos/prototype-final-selected-display.svg" alt="Final organized breadboard prototype" width="280"></a>
</p>

<p align="center"><em>The final layout integrates the regulator, adjustment controls and output-switching circuitry. <a href="photos/README.md">Additional build photos</a> show the other views.</em></p>

## Reference loading and adjustment ranges

The 40 kΩ / 10 kΩ divider produces about 2.4 V from 12 V. Connecting the setting networks directly loaded the divider, reducing the reference to around 1.46 V in the early simulation. I used an LM324 follower to isolate it from those networks.

| Checkpoint | Value |
|---|---:|
| Early divider simulation, unloaded | 2.400 V |
| Buffered reference simulation | 2.402 V |
| Reference measurements on the breadboard | Approximately 2.393–2.399 V |
| LM324 supply measurement | Approximately 11.96 V |

The voltage and current controls use 15 kΩ feed resistors and nominal 10 kΩ tracks. I added 1 kΩ across the complete current-pot track to make low-current adjustment easier. The two original pot tracks measured 7.92 kΩ and 8.48 kΩ.

## Voltage loop and transistor drive

The voltage amplifier compares VSET with the divided output. I added a driver transistor before the pass transistor so the amplifier did not have to supply all the pass transistor's base current. The later physical prototype used two BD235 transistors.

In the earlier low-current simulation, VSET = 0.4805 V produced VREG = 2.413 V. DRIVE was 3.706 V and BMAIN was 3.098 V, showing the additional drive voltage required by the transistor stage.

## Wiring faults and repairs

I checked the supply and reference first, then traced the signal path through the voltage loop, current monitor and relay driver.

| Symptom | Cause and repair |
|---|---|
| Apparent VIMON around 1.45 V | I was probing LM324 pin 8 instead of pin 7; I corrected the measurement point |
| Current controller did not receive the monitor signal | Added the missing pin 7 → pin 10 jumper |
| Drive-clamp connection was incorrect | Connected Q3 collector to Q2 base |
| Relay would not switch | Added the missing common return to PSU negative |

The final prototype VIMON pull-down was 100 Ω, measured at approximately 99 Ω. It helped the low-level current monitor operate in this build. The main-circuit current range used a different loading arrangement.

## Bench results

| Test | Measurement or observation |
|---|---|
| Voltage-regulation point | Approximately 4 V output |
| Shunt voltage | 24 mV across nominal 0.5 Ω |
| Calculated current at that point | Approximately 48 mA |
| Duration | Approximately 1–2 minutes |
| VIMON | 46 mV |
| Current-controller output | Approximately 0 V at that CV point |
| ISET reduced to 26 mV | Output fell to approximately 3.3 V |
| ISET increased again | Output returned to approximately 4 V |

$$
I_{SHUNT}=\frac{24\,\mathrm{mV}}{0.5\,\Omega}=48\,\mathrm{mA}
$$

Reducing ISET demonstrated current-control response and recovery. With the intended 82 Ω load, the 3.3 V result corresponds to roughly 40 mA, so that checkpoint was not an accurate 26 mA calibration.

## Relay control and soft start

I used a third potentiometer to vary the LM393 input and exercise the temperature-command logic. The relay disconnected and restored the load as the control crossed the threshold. Its coil measured approximately 387 Ω.

Adding 10 µF from VSET to ground removed the visible startup CC indication on the bench supply. The capacitor slows the voltage command as the circuit starts. These bench checks used the supply display and multimeter.

## Prototype LTspice load-step tests

### Prototype CV stage — load-step response

<a href="figures/03_Voltage_Regulation_LoadStep_5m_Plot.png"><img src="figures/03_Voltage_Regulation_LoadStep_5m_Plot.png" alt="Prototype CV stage — load-step response" width="100%"></a>

<p align="center"><em>I applied a <strong>+5 mA current pulse</strong> alongside a nominal <strong>240 Ω base load</strong> in the earlier BC547C-pair voltage-regulation circuit. This LTspice overview shows the full load sequence; the output excursion is small at this vertical scale.</em></p>

### Prototype CV stage — load-release close-up

<a href="figures/03_Voltage_Regulation_LoadStep_5mA_Zoomedin_Plot.png"><img src="figures/03_Voltage_Regulation_LoadStep_5mA_Zoomedin_Plot.png" alt="Prototype CV stage — load-release close-up" width="100%"></a>

<p align="center"><em>The close-up at pulse removal resolves an output excursion of <strong>tens of millivolts</strong> that is difficult to see in the overview. This is the same earlier CV-stage load-step test.</em></p>

### Prototype CV stage — 1 µF output-capacitor test

<a href="figures/04_Voltage_Regulation_LoadStep_OutputCap_1uF_Pulse_Plot.png"><img src="figures/04_Voltage_Regulation_LoadStep_OutputCap_1uF_Pulse_Plot.png" alt="Prototype CV stage — 1 µF output-capacitor test" width="100%"></a>

<p align="center"><em>I repeated the CV-stage load-step test with a <strong>1 µF output capacitor</strong> and <strong>0.1 Ω modeled series resistance</strong> to examine how output capacitance changes the transient response.</em></p>

These plots cover the earlier CV stage. The later integrated drawing adds the BD235 devices, current control and LM393/relay block. The integrated model encountered a startup timestep failure during this stage; I continued the main-regulator simulation work separately in the [LTspice development chapter](../01_ltspice-development/README.md).

## Files

| Folder | Contents |
|---|---|
| [ltspice-files](ltspice-files/) | Prototype circuits, symbols and model dependencies |
| [results](results/) | LTspice logs |
| [figures](figures/) | Circuit preview and LTspice plots |
| [photos](photos/README.md) | Breadboard build views |
| [Prototype datasheets](../datasheets/prototype/README.md) | Device references |
