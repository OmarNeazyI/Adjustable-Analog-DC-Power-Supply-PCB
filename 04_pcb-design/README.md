# Final ordered rev2 PCB design

I designed a 114.6 × 80 mm, two-layer board to combine the USB-C PD input, analog regulator, current sensing, protection logic and output relay. I ordered this Draft 2 rev2 bare board from AISLER. The board uses nominal 1.6 mm thickness and 35 µm copper.

<p align="center"><strong>Final rev2 PCB layout</strong></p>

<p align="center">
  <img src="figures/pcb-layout.png" alt="Final rev2 analog power supply PCB layout" width="760">
</p>

The final top silkscreen includes the Minion artwork and labels for the 13 test pads. The [schematic test-point table](../02_schematic-design/README.md#pcb-test-points) maps each PCB label to its reference.

[Complete KiCad project](kicad-files/) · [Final schematic](../02_schematic-design/README.md) · [Final fabrication files and parts list](../05_pcb-hardware/Fabrication%20Files/README.md)

<h2 align="center">3D views of the ordered rev2 bare PCB</h2>

<p align="center">
  <a href="figures/pcb-3d-angled.png"><img src="figures/pcb-3d-angled.png" alt="Angled KiCad render of the ordered rev2 bare PCB" width="760"></a>
</p>

<p align="center"><strong>Top view of the ordered rev2 bare PCB</strong></p>

<p align="center">
  <a href="figures/pcb-3d-top.png"><img src="figures/pcb-3d-top.png" alt="Top KiCad render of the ordered rev2 bare PCB" width="760"></a>
</p>

<p align="center"><em>The KiCad renders show the footprints, labeled test pads and top silkscreen on the bare board submitted for fabrication.</em></p>

## Placement and the power path

I arranged the input, pass stage, shunt and output relay around the main current path. The power transistors use through-hole packages for accessible heatsink mounting; most control parts use SMD footprints.

Wide power tracks carry the load current. Local bypass and compensation components sit near the relevant IC pins and control nodes. Terminal blocks connect the output, NTC sensor and panel potentiometers.

## Current sensing and RN1

Dedicated connections from the shunt pads carry the sense signals to the difference amplifier. These Kelvin pickups reduce the influence of voltage drop in the surrounding power tracks.

I placed the RES31A20 matched network beside the LM324B to shorten the high-impedance input routing. Matching the resistor ratios matters because the small shunt voltage rides on top of the output's common-mode voltage.

## Ground and copper zones

The bottom layer provides a broad ground return around the routed signals. I kept the PD_DRAIN copper separate from GND because those are distinct controller connections. Relay and power returns were considered alongside the analog reference and measurement paths.

Feedback is taken at VREG before the relay, allowing the voltage loop to operate while the external output is disconnected.

## Footprints and fabrication details

| Item | Layout choice |
|---|---|
| Q1 / Q2 | Through-hole TIP35C with 1.85 mm drills and BD235 |
| Q3 / Q5 | BC547B footprints with wider formed-lead spacing |
| U6 | TPS25730 footprint with separate GND and PD_DRAIN connections |
| USB input | GCT USB4105 receptacle with shell-slot geometry |
| Vias | 100 on the board |
| Fuse | Replaceable 5 × 20 mm fuse holder |
| Libraries | Project-local symbols and 84 local footprint files |

During layout I adjusted the via dimensions, U6 copper clearances, USB shell slots and silkscreen text for the fabrication constraints. CC1 and CC2 were routed as separate configuration signals.

## Thermal planning

The linear pass stage dissipates the voltage difference between VIN and the regulated output. With a 20 V input and 1 A current, low-output operation is the demanding case. Allowing 0.5 V across the shunt gives a first-order pass-device estimate near 19.5 W:

$$
P_{PASS}\approx(20-0.5)\,\mathrm{V}\times1\,\mathrm{A}=19.5\,\mathrm{W}
$$

The through-hole power package and offboard NTC connection support heatsink mounting and temperature sensing in the physical build.

## Opening the board

Open [Practical_Electronics_PSU_Draft2.kicad_pro](kicad-files/Practical_Electronics_PSU_Draft2.kicad_pro) in KiCad 10. Keep the `Libraries/` directory, `sym-lib-table` and `fp-lib-table` with the project so the local libraries resolve.

The [PCB hardware chapter](../05_pcb-hardware/README.md) contains the manufacturing files and one-unit parts list for the board submitted to AISLER.
