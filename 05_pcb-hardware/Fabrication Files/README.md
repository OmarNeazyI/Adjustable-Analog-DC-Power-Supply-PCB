# Final ordered PCB fabrication and parts list

The [Gerbers and drill files](FinalPCB_Gerbers/) are the manufacturing files submitted to AISLER for the final ordered PCB.

## Parts list (BOM)

Quantities are for one power supply. The [six priced ordering sheets](Final_PE19_Priced_Parts_Lists/) contain the supplier codes and pricing. The December 2, 2026 estimate is **€38.04 before VAT** and **€45.27 including VAT**, excluding shipping.

### Capacitors

| Reference | Qty | Value / package / rating | Purchasing part number |
|---|---:|---|---|
| C1, C2, C3, C8, C9, C10 | 6 | 100 nF; 0805; X7R; 50 V; ±10% | 08055C104KAT2A |
| C4, C13, C24 | 3 | 330 pF, 0805, C0G, 50 V, ±5% | KGM21BCG1H331JT |
| C6 | 1 | 100 pF; 0805; C0G; 50 V; ±5% | 08055A101JAT2A |
| C7 | 1 | 22 nF, 0805, X7R, 50 V, ±10% | 08055C223KAT4A |
| C15, C16, C17, C18 | 4 | 10 nF; 0805; X7R; 50 V; ±10% | 08055C103KAT2A |
| C20, C21 | 2 | 22 pF, 0805, C0G, 50 V, ±5%, soft termination | C0805X220J5GACAUTO |
| C11, C14, C22 | 3 | 10 µF; 1206; X7R; 25 V; ±5% | C1206C106J3RACTU |
| C12 | 1 | 4.7 µF; 1206; X7R; 50 V; ±10% | TDK C3216X7R1H475K160AC |
| C5 | 1 | 47 µF; 35 V; ±20%; 105 °C; SMD can Ø6.3 mm × about 5.8 mm | EEE-FN1V470L |
| C23 | 1 | 68 µF; 35 V; ±20%; 105 °C; radial Ø6.3 mm; 2.5 mm pitch | EEU-FR1V680 |

### Resistors and resistor network

| Reference | Qty | Value / package / rating | Purchasing part number |
|---|---:|---|---|
| R1, R11, R16, R18, R19, R20, R21, R23, R27, R30 | 10 | 10 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-0710KL |
| R2 | 1 | 15 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-0715KL |
| R8, R9 | 2 | 1 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-071KL |
| R10 | 1 | 40 kΩ; 0805; ±1%; ≥0.125 W | CRCW080540K0FKEA |
| R13 | 1 | 100 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-07100KL |
| R14 | 1 | 22 Ω; 0805; ±1%; ≥0.125 W | RC0805FR-0722RL |
| R17 | 1 | 215 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-07215KL |
| R22 | 1 | 2 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-072KL |
| R24 | 1 | 150 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-07150KL |
| R25 | 1 | 240 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-07240KL |
| R26 | 1 | 4.99 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-074K99L |
| R28, R32 | 2 | 140 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-07140KL |
| R29, R34 | 2 | 60.4 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-0760K4L |
| R31 | 1 | 200 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-07200KL |
| R35, R36 | 2 | 47 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-0747KL |
| R37 | 1 | 220 kΩ; 0805; ±1%; ≥0.125 W | RC0805FR-07220KL |
| R38 | 1 | 100 Ω; 0805; ±1%; ≥0.125 W | RC0805FR-07100RL |
| R3 | 1 | 0.5 Ω, 2512, ±1%, 1 W current-sense resistor | WSL2512R5000FEA |
| R12 | 1 | 0.1 Ω; 2512; ±1%; ≥1 W nominal | WSL2512R1000FEA |
| R15 | 1 | 470 Ω; 2512; ±1%; ≥0.5 W | RC2512FK-07470RL |
| R33 | 1 | 1 kΩ; 2512; ±1%; 1 W | RC2512FK-071KL |
| RN1 | 1 | Exact RES31A20DDFR; DDF/TSOT-8 | RES31A20DDFR (DigiKey) |

### Semiconductors and relay

| Reference | Qty | Value / package / rating | Purchasing part number |
|---|---:|---|---|
| D1, D6 | 2 | 1N4148; axial DO-35; form leads to 7.62 mm pitch | 1N4148TR |
| D2, D3, D4, D5 | 4 | Schottky; 3 A; 40 V; SMA / DO-214AC | B340A-13-F |
| Q1 | 1 | TIP35C; NPN; TO-247; pins B-C-E | STMicroelectronics TIP35C |
| Q2 | 1 | BD235; NPN; TO-126; board expects E-C-B | CDIL BD235 (Reichelt) |
| Q3, Q5 | 2 | BC547B; NPN; TO-92; C-B-E; form for wide-inline footprint | BC547BTA |
| Q4 | 1 | 2N7002; N-channel; SOT-23; 1 gate, 2 source, 3 drain | 2N7002,215 |
| U1 | 1 | LM4040B25; 2.5 V shunt reference; SOT-23 | LM4040B25IDBZR |
| U2 | 1 | Exact TPS3760A012DYYR; DYY-14 | TPS3760A012DYYR |
| U3 | 1 | LM324BIDR; SOIC-14 | LM324BIDR |
| U4 | 1 | LM393BIDR; SOIC-8 | LM393BIDR |
| U5 | 1 | TVS2200DRV; WSON-6 with exposed pad | TVS2200DRVR |
| U6 | 1 | Exact TPS25730DREFR; REF-38 | TPS25730DREFR |
| K1 | 1 | G5Q-1A DC12; SPST-NO; 12 V coil | G5Q-1A-DC12 |

### Connectors and fuse holder

| Reference | Qty | Value / package / rating | Purchasing part number |
|---|---:|---|---|
| J1 | 1 | GCT USB-C receptacle, 16 contacts, top mount, 0.95 mm shell stakes | USB4105-GF-A |
| J2, J3 | 2 | 2 positions; 5.00 mm pitch; horizontal wire entry | 1935161 |
| RV1, RV2 | 2 | PCB hardware: 3-position 5.00 mm terminal blocks | 1935174 |
| F1 | 1 | PCB hardware: open horizontal 5 × 20 mm fuseholder | 0031.8201 |

### Off-board parts

| Item | Qty | Specification | Part number |
|---|---:|---|---|
| TH1 | 1 | Wired ring-lug NTC, 10 kΩ at 25 °C, B ≈ 3984 K | NTCALUG01T103G201A |
| Voltage and current controls | 2 | 10 kΩ linear panel potentiometers, wired to the RV1/RV2 terminal blocks | Bourns PDB181-E420K-103B (±20%) |
| Potentiometer wiring | As needed | 0.25 mm² stranded wire | University lab stock |
| Fuse cartridge for F1 | 1 | 2 A, 5 × 20 mm, medium time lag, 125 VDC | Schurter 0034.2519 |
| Q1 heatsink | 1 | Salvaged from the existing JL-12A300 buck converter | Reused part |

TP1–TP13 are copper test pads built into the PCB and require no purchased parts.
