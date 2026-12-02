# Schematic for the final ordered PCB

I transferred the regulator development into a complete KiCad schematic, adding the USB-C PD input, supply supervision, temperature control and relay output stage. The drawing is organized by function so the power path and control signals can be followed separately.

This schematic matches the final board ordered from AISLER.

<p align="center"><strong>Final KiCad schematic with TP1 through TP13</strong></p>

<p align="center">
  <a href="figures/final-ordered-schematic.png"><img src="figures/final-ordered-schematic.png" alt="Final schematic with test points TP1 through TP13" width="760"></a>
</p>

<p align="center"><a href="kicad-files/Practical_Electronics_OrderedBarePCB.pdf">Download the final schematic PDF</a></p>

[KiCad schematic and local libraries](kicad-files/) · [Final parts list](../05_pcb-hardware/Fabrication%20Files/README.md) · [Main-circuit datasheets](../datasheets/main-circuit/README.md)

## Power input and USB-C PD

The USB-C receptacle feeds the fused input and TPS25730 PD controller. Resistor straps configure the controller, and its power path supplies VIN for the linear regulator. TVS2200 provides the input transient-clamp function.

I kept the PD power path separate from the analog reference and feedback circuitry. CC1 and CC2 connect to the controller as individual configuration-channel signals.

## Reference and front-panel controls

The main circuit uses an LM4040 2.5 V reference. RV1 sets the voltage command; RV2 sets the current command through its range-setting resistor. Both controls connect through terminal blocks for panel mounting.

The 40 kΩ / 10 kΩ feedback divider sets the voltage-loop scale:

$$
V_{REG}\approx5V_{SET}
$$

This produces a nominal command ceiling of 12.5 V from the 2.5 V reference. The breadboard's divider reference and reduced adjustment ranges were lab substitutions; the main schematic restores the precision reference and full command range.

## Voltage regulator and pass stage

Q1 is the TIP35C pass transistor and Q2 is the BD235 driver. The LM324B voltage amplifier controls their drive from the difference between VSET and VFB. Compensation and drive resistance carry forward the lessons from the LTspice load-step work.

The 0.5 Ω shunt sits between VSENSE and VREG. Voltage feedback is taken after this shunt and before the relay.

## Current measurement and limiting

The difference amplifier measures the shunt voltage with a nominal gain of two:

$$
V_{IMON}=2I_{SHUNT}(0.5\,\Omega)
$$

The adjustable controller compares this signal with ISET and controls the drive-clamp transistor. A separate direct-shunt transistor provides the faster coarse clamp developed during the overload tests.

I replaced the four individual current-measurement resistors with RN1, a RES31A20 matched network. Keeping the divider ratios matched reduces the amount of output common-mode voltage that appears as a false current signal. Small capacitors at the sensing amplifier support the high-frequency response.

## Protection and output control

| Circuit | Function |
|---|---|
| Fuse and input TVS | Input fault-current interruption and transient clamping |
| Supply supervisor | Controls output permission as the input supply starts or falls |
| NTC and LM393B comparators | Temperature-command and sensor-fault logic |
| Relay and 2N7002 driver | Connect or isolate the external output |
| Flyback diode | Provides a path for relay-coil current at switch-off |
| Pass-stage protection diodes | Provide reverse-current and reverse base-emitter paths |

Keeping feedback on VREG lets the regulator operate while the relay disconnects VOUT. This is the physical implementation of the output-isolation arrangement examined in LTspice.

## PCB test points

The final schematic shows the 13 test pads on the [final ordered PCB layout](../04_pcb-design/README.md).

| Pad | Signal |
|---|---|
| TP1 | VIN, PD-switched input to the regulator |
| TP2 | GND_VIN |
| TP3 | VREF, 2.5 V reference |
| TP4 | VSET, voltage setpoint |
| TP5 | ISET, current-limit setpoint |
| TP6 | IMON, current-monitor signal |
| TP7 | VREG, regulated node before the relay |
| TP8 | VOUT, output after the relay |
| TP9 | RELAY_GATE, relay driver control |
| TP10 | TEMP, thermistor circuit signal |
| TP11 | GND_IMON |
| TP12 | GND_VREG |
| TP13 | GND_VOUT |

The four named ground pads connect to the common GND net.

## Corrections during schematic development

| Issue | Change |
|---|---|
| Different relay pin assignments between the lab relay and Omron part | Mapped the G5Q-1A coil to pins 1/5 and output contacts to pins 2/3 |
| Generic transistor symbols did not express the selected package pin order | Assigned the selected TIP35C, BD235 and BC547B parts and corresponding footprints |
| Current sensing depended on separate resistor ratios | Used the RN1 matched network |
| Control and power wiring became difficult to follow | Separated the drawing into functional blocks and named the shared signals |
| Prototype-only reference and adjustment restrictions | Restored the main circuit's precision reference and command networks |

## Files

Open [Practical_Electronics_PSU.kicad_pro](kicad-files/Practical_Electronics_PSU.kicad_pro) for the schematic project. The local symbol and footprint libraries are included. The combined schematic and routed board are in the [Draft 2 PCB project](../04_pcb-design/kicad-files/).
