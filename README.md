# Adjustable Analog DC Power Supply

I designed an adjustable analog linear power supply for Practical Electronics at Hochschule Rhein-Waal, taking it from LTspice circuit development and a working breadboard prototype to a two-layer KiCad PCB.

The supply combines adjustable voltage regulation, adjustable current limiting, a transistor pass stage and relay-controlled output isolation. The main circuit uses USB-C Power Delivery for its input and includes temperature monitoring and supply supervision.

I ordered the final bare PCB from AISLER. The [matching schematic](02_schematic-design/README.md), [PCB layout](04_pcb-design/README.md), and [fabrication files and final parts list](05_pcb-hardware/Fabrication%20Files/README.md) document the order. Assembly and bench testing are pending.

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

## Final ordered PCB

<h3 align="center">Schematic for the final ordered PCB</h3>

<p align="center">
  <a href="02_schematic-design/figures/final-ordered-schematic.png"><img src="02_schematic-design/figures/final-ordered-schematic.png" alt="Final schematic with test points TP1 through TP13" width="760"></a>
</p>

<p align="center"><em>The final schematic combines the USB-C PD input, analog regulator and protection circuits with TP1 through TP13 for bench measurements.</em></p>

<p align="center"><a href="02_schematic-design/kicad-files/Practical_Electronics_OrderedBarePCB.pdf">Download the final schematic PDF</a></p>

<h3 align="center">Final ordered PCB layout</h3>

<p align="center">
  <a href="04_pcb-design/figures/final-ordered-pcb-layout.webp"><img src="04_pcb-design/figures/final-ordered-pcb-layout.webp" alt="Final ordered PCB layout with routing and labeled test pads" width="760"></a>
</p>

<p align="center"><em>The ordered board includes 13 labeled test pads, the Minion on the top silkscreen and accessible connections for the controls, sensor and output.</em></p>

<h3 align="center">KiCad 3D views of the final ordered PCB</h3>

<p align="center">
  <a href="04_pcb-design/figures/final-ordered-pcb-angled.webp"><img src="04_pcb-design/figures/final-ordered-pcb-angled.webp" alt="Angled KiCad 3D view of the final ordered PCB" width="760"></a>
</p>

<p align="center"><strong>Top view of the final ordered PCB</strong></p>

<p align="center">
  <a href="04_pcb-design/figures/final-ordered-pcb-top.webp"><img src="04_pcb-design/figures/final-ordered-pcb-top.webp" alt="Top KiCad 3D view of the final ordered PCB" width="760"></a>
</p>

<p align="center"><em>KiCad previews of the ordered layout with the available component models.</em></p>

## Development history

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

## Detailed documentation

| Chapter | Contents |
|---|---|
| [LTspice development](01_ltspice-development/README.md) | Reference bring-up, voltage/current loops, debugging comparisons, startup and thermal control |
| [Schematic design](02_schematic-design/README.md) | Final schematic PDF, editable project and test-point map |
| [Breadboard prototype](03_breadboard-prototype/README.md) | Specifications, BOM, build progression, measurements and prototype simulations |
| [PCB design](04_pcb-design/README.md) | Final ordered PCB project, layout and 3D views |
| [PCB hardware](05_pcb-hardware/README.md) | Submitted Gerbers and drill files, final BOM and build status |
| [Datasheets](datasheets/README.md) | Prototype and main-circuit component references |

## Next stage

I will assemble the board after it arrives and add photos and measurements to [PCB hardware](05_pcb-hardware/README.md).

## Final parts list

The [final BOM and supplier sheets](05_pcb-hardware/Fabrication%20Files/README.md) cover one build, including the board components and off-board controls.

The [provisional design BOM](02_schematic-design/BOM_provisional.csv) records the earlier part selections.

<details>
<summary>View historical provisional component tables</summary>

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
