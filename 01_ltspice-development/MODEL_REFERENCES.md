# SPICE model references

I used device models to examine the regulator's output swing, current drive and transient response. The early conceptual circuits use UniversalOpAmp2; later stages use the LM324B manufacturer model.

| Model or symbol | Reference |
|---|---|
| `LMx24B_LM2902B.lib` | [Texas Instruments LM324B model archive](https://www.ti.com/lit/zip/slom520). Subcircuit order: INM, INP, VCC, VEE, OUT. |
| `LM324B_Channel.asy` | Single-channel symbol mapped to the TI model's terminal order. |
| `TIP35C_vendor.lib` | [onsemi TIP35C model](https://www.onsemi.com/pub/Collateral/TIP35C.LIB), model name `Qtip35c`. |
| `BC547B_Philips.lib` | [Archived Philips BC547B model](https://ltwiki.org/files/LTspiceIV/Vendor%20List/Philips/Philips_Spice/BC547B.lib), used in `PSU_revised_working.asc`. |
| `BC547B.LIB` | [onsemi BC547B model](https://www.onsemi.com/pub/Collateral/BC547B.LIB), retained with the development files. |
| `BD235_OrCAD.lib` | Archived OrCAD BD235 model carried forward from the prototype development; model name `BD235_ORCAD`. |
| `LM393_ST_original.lib` | Archived LMx93 comparator model used during development. |
| LT1634-2.5 | LTspice reference-library model used in the regulator simulations. The KiCad circuit uses LM4040. |
| Output and thermal switches | LTspice voltage-controlled switches used to exercise connection timing and thermal permission. |

The thermal-command test varies TSINK to calculate NTC resistance. The final load-step test varies electrical model temperature with `.step temp list 0 27 70` and keeps TSINK at 25°C.

Model headers remain with their libraries. [Component datasheets](../datasheets/README.md) cover the devices used in the prototype and main schematic.
