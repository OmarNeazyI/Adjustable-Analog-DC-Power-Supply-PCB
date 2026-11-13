# Adjustable Analog DC Power Supply

I designed an adjustable analog linear power supply for Practical Electronics at Hochschule Rhein-Waal, taking it from LTspice circuit development and a working breadboard prototype to a two-layer KiCad PCB.

The supply combines adjustable voltage regulation, adjustable current limiting, a transistor pass stage and relay-controlled output isolation. The main circuit uses USB-C Power Delivery for its input and includes temperature monitoring and supply supervision.

## Technical specifications

| Parameter | Main design |
|---|---|
| Input | USB-C PD, nominal 20 V |
| Output voltage | Adjustable; nominal command range up to 12.5 V |
| Output current | Adjustable limit, 1 A design target |
| Control | Analog constant-voltage / constant-current regulation |
| Pass stage | TIP35C power transistor with BD235 driver |
| Current measurement | 0.5 Ω shunt and gain-two difference amplifier |
| Reference | 2.5 V LM4040 |
| Output control | Relay with startup/supply supervision and thermal control |
| PCB | Two layers, 114.6 × 80 mm |
| Development tools | LTspice, KiCad, bench power supply and multimeter |

## Project overview

<h3 align="center">Prototype circuit in LTspice</h3>

<p align="center">
  <a href="03_breadboard-prototype/figures/prototype-schematic.png"><img src="03_breadboard-prototype/figures/prototype-schematic.png" alt="Breadboard prototype LTspice schematic" width="760"></a>
</p>

<p align="center"><em>I developed a simplified 12 V bench-powered circuit to build and test the voltage loop, current control and relay switching with available lab components.</em></p>

<h3 align="center">Breadboard prototype</h3>

<p align="center">
  <a href="03_breadboard-prototype/photos/prototype-final-selected.png"><img src="03_breadboard-prototype/photos/prototype-final-selected-display.svg" alt="Final breadboard prototype" width="280"></a>
</p>

<p align="center"><em>I assembled and debugged the circuit on a breadboard, measured its reference and control signals, demonstrated voltage/current adjustment and tested output switching. The build progressed from loose jumper wiring to the organized layout shown here.</em></p>

<h3 align="center">Main circuit in LTspice</h3>

<p align="center">
  <a href="01_ltspice-development/figures/final-ltspice-schematic.png"><img src="01_ltspice-development/figures/final-ltspice-schematic.png" alt="Revised working LTspice circuit" width="760"></a>
</p>

<p align="center"><em>I developed the main regulator through block-by-block simulation, then examined load changes, current clamping, startup connection and temperature-dependent response.</em></p>

<h3 align="center">KiCad schematic</h3>

<p align="center">
  <img src="02_schematic-design/figures/main-schematic.png" alt="Main KiCad schematic organized into functional blocks" width="760">
</p>

<p align="center"><em>The full schematic combines the USB-C PD input, precision reference, analog regulator, current measurement, protection logic and output relay in clearly separated functional blocks.</em></p>

<p align="center"><a href="02_schematic-design/kicad-files/PE_19_AnalogPSU_Draft2_Schematic.pdf">Download the schematic PDF</a></p>

<h3 align="center">PCB layout</h3>

<p align="center">
  <img src="04_pcb-design/figures/pcb-layout.png" alt="Two-layer analog power supply PCB layout" width="760">
</p>

<p align="center"><em>I designed the two-layer board around the power path, Kelvin current sensing, a matched resistor network and local analog routing, with accessible connections for the controls, sensor and output.</em></p>

<h3 align="center">3D board preview</h3>

<p align="center">
  <a href="04_pcb-design/figures/pcb-3d-angled.png"><img src="04_pcb-design/figures/pcb-3d-angled.png" alt="Angled KiCad 3D preview of the power supply PCB" width="760"></a>
</p>

<p align="center"><strong>Top KiCad 3D preview of the power supply PCB</strong></p>

<p align="center">
  <a href="04_pcb-design/figures/pcb-3d-top.png"><img src="04_pcb-design/figures/pcb-3d-top.png" alt="Top KiCad 3D preview of the power supply PCB" width="760"></a>
</p>

<p align="center"><em>The 3D views show the component arrangement, connectors and through-hole power devices before fabrication.</em></p>

## Detailed documentation

| Chapter | Contents |
|---|---|
| [LTspice development](01_ltspice-development/README.md) | Reference bring-up, voltage/current loops, debugging comparisons, startup and thermal control |
| [Schematic design](02_schematic-design/README.md) | Functional blocks, component choices and protection circuits |
| [Breadboard prototype](03_breadboard-prototype/README.md) | Specifications, BOM, build progression, measurements and prototype simulations |
| [PCB design](04_pcb-design/README.md) | Placement, routing, current sensing and fabrication details |
| [PCB hardware bring-up](05_pcb-hardware/) | Reserved for the physical board build |
| [Datasheets](datasheets/README.md) | Prototype and main-circuit component references |

## Next stage

I plan to order the PCB, assemble it and test the completed supply. I will add assembly photos, bring-up measurements and hardware results to `05_pcb-hardware/` as the build progresses.

## Provisional main-circuit BOM

The provisional BOM below follows the main KiCad schematic. RN1 is one physical resistor-network component. Final ordering codes and assembly hardware will be completed when I order the board.

[Download the full BOM](02_schematic-design/BOM_provisional.csv).

<details>
<summary>View component tables</summary>

### Semiconductors and resistor network

| Reference | Part / value | Quantity |
|---|---|---:|
| D1 | 1N4148 | 1 |
| D2 | Flyback diode, SMA; exact part to select | 1 |
| D3 | SS34 | 1 |
| D4 | SS34 | 1 |
| D5 | SS34 | 1 |
| D6 | 1N4148 | 1 |
| Q1 | TIP35C | 1 |
| Q2 | BD235 | 1 |
| Q3 | BC547B | 1 |
| Q4 | 2N7002 | 1 |
| Q5 | BC547B | 1 |
| RN1 | RES31A20DDFR | 1 |
| U1 | LM4040B25IDBZR | 1 |
| U2 | TPS3760A012DYYR | 1 |
| U3 | LM324BIDR | 1 |
| U4 | LM393B | 1 |
| U5 | TVS2200DRV | 1 |
| U6 | TPS25730DREFR | 1 |

### Resistors

| Value | Package | Quantity | References |
|---|---|---:|---|
| 10 kΩ | 0805 | 10 | R1, R11, R16, R18, R19, R20, R21, R23, R27, R30 |
| 15 kΩ | 0805 | 1 | R2 |
| 0.5 Ω | 2512 | 1 | R3 |
| 1 kΩ | 0805 | 2 | R8, R9 |
| 40 kΩ | 0805 | 1 | R10 |
| 0.1 Ω | 2512 | 1 | R12 |
| 100 kΩ | 0805 | 1 | R13 |
| 22 Ω | 0805 | 1 | R14 |
| 470 Ω / 0.5 W | 2512 | 1 | R15 |
| 215 kΩ | 0805 | 1 | R17 |
| 2 kΩ | 0805 | 1 | R22 |
| 150 kΩ | 0805 | 1 | R24 |
| 240 kΩ | 0805 | 1 | R25 |
| 4.99 kΩ | 0805 | 1 | R26 |
| 140 kΩ | 0805 | 2 | R28, R32 |
| 60.4 kΩ | 0805 | 2 | R29, R34 |
| 200 kΩ | 0805 | 1 | R31 |
| 1 kΩ | 2512 | 1 | R33 |
| 47 kΩ | 0805 | 2 | R35, R36 |
| 220 kΩ | 0805 | 1 | R37 |
| 100 Ω | 0805 | 1 | R38 |

### Capacitors

| Value | Package / type | Quantity | References |
|---|---|---:|---|
| 100 nF | 0805 | 6 | C1, C2, C3, C8, C9, C10 |
| 330 pF | 0805 | 3 | C4, C13, C24 |
| 47 µF | Electrolytic, SMD | 1 | C5 |
| 100 pF | 0805 | 1 | C6 |
| 22 nF | 0805 | 1 | C7 |
| 10 µF | 1206 | 3 | C11, C14, C22 |
| 4.7 µF | 1206 | 1 | C12 |
| 10 nF / 50 V | 0805 | 4 | C15, C16, C17, C18 |
| 22 pF | 0805 | 2 | C20, C21 |
| 68 µF | Electrolytic, radial | 1 | C23 |

### Relay, input, controls and connections

| Reference | Part / value | Quantity |
|---|---|---:|
| K1 | Omron G5Q-1A, 12 V coil | 1 |
| F1 | 2 A / 32 V DC fuse position; 5 × 20 mm fuse holder | 1 set |
| J1 | GCT USB4105-GF-A USB-C receptacle | 1 |
| J2 | Two-position output terminal block, 5 mm pitch | 1 |
| J3 | Two-position NTC terminal block, 5 mm pitch | 1 |
| RV1, RV2 | Nominal 10 kΩ panel controls, connected through three-position terminal blocks | 2 sets |
| TH1 | NTCALUG01T103G201A; 10 kΩ / B3984, offboard | 1 |

Panel potentiometers use board-mounted connectors. The physical build will also include a heatsink, mounting hardware, a fuse and panel wiring.

[Full provisional BOM with individual references, footprints and recorded MPNs](02_schematic-design/BOM_provisional.csv).

</details>
