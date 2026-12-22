# Brake System Plausibility Device (BSPD) — Formula Student

Standalone, non-programmable safety circuit designed for the ESTACARS electric Formula Student vehicle.

| Assembled BSPD | KiCad 3D model |
| :---: | :---: |
| <img src="docs/images/BSPD_Assembled_PCB.jpeg" alt="Assembled BSPD circuit board" height="220" width="391"> | <img src="docs/images/3D_PCB_KiCAD.png" alt="BSPD custom PCB - 3D view in KiCad" height="220" width="349"> |

[Full design report (PDF)](BSPD_Report.pdf) · [Project portfolio](https://lucasfrery.com/projects/bspd-safety-critical-pcb)

## Project overview

The BSPD is an independent hardware safety function that monitors brake pressure and traction current. Its purpose is to detect simultaneous hard braking and propulsion power delivery and command the opening of the vehicle's Shutdown Circuit (SDC). It also monitors sensor signals for out-of-range conditions.

The circuit was developed without a microcontroller or firmware, using analog signal conditioning, comparators, discrete logic and an RC timing stage.

## Hardware architecture

| Function | Implementation |
| --- | --- |
| Brake pressure measurement | Variohm EPT3100 hydraulic pressure sensor |
| Traction current measurement | LEM HASS 200-S Hall-effect current sensor |
| Power supplies | LT1963A (12 V) and LT1117-5 (5 V) linear regulators |
| Current signal conditioning | AD8541 operational amplifiers for buffering, offset subtraction and amplification |
| Plausibility and fault detection | LM311 comparators and CD4078B logic |
| Timing and shutdown command | Analog RC timing stage and MOSFET-controlled external SDC relay |

The hierarchical KiCad schematic separates the supply and interfaces, the current signal conditioning stage, and the logic stage.

### Sheet 1 — Root schematic

![BSPD hierarchical root schematic](docs/images/BSPD_schematic_root.png)

### Sheet 2 — Current sensor signal conditioning

![BSPD current sensor signal conditioning schematic](docs/images/BSPD_schematic_amplifying.png)

### Sheet 3 — Logic and shutdown circuit

![BSPD logic and shutdown circuit schematic](docs/images/BSPD_schematic_logic.png)

## PCB design



| KiCad PCB layout | Manufactured bare PCB |
| :---: | :---: |
| <img src="docs/images/Layout_PCB_KiCAD.png" alt="BSPD two-layer PCB routing and dimensions" width="510"> | <img src="docs/images/BSPD_Bare_PCB.jpeg" alt="Manufactured BSPD PCB before assembly" width="205"> |

The repository includes editable KiCad design files, the associated component libraries, historical manufacturing files and a STEP model.

## Simulation and validation

LTspice was used to model the analog circuitry and evaluate its transient response. The simulation includes the supply stages, current sensor conditioning, comparator thresholds and shutdown logic.

The current sensor was characterized on a bench using a 24-turn test winding to generate equivalent currents from 0 to 12 A. The measured output variation agreed with the calculated response within 1 mV over the tested range, as documented in the design report.

![Current sensor characterization bench setup](docs/images/TestingSetup_CurrentSensor_Validation.png)

The assembled board has been validated supplied by a laboratory supply before being validated inside the vehicle.

![Assembled BSPD connected to an oscilloscope and laboratory power supply](docs/images/BSPD_Bench_Testing.jpeg)

### Vehicle integration

The following photos show the BSPD connected during vehicle integration work and the Hall-effect current sensor installed around a traction-system busbar.

| BSPD vehicle integration | Traction current sensor |
| :---: | :---: |
| ![BSPD wired beside the Formula Student vehicle](docs/images/BSPD_Vehicle_Integration.jpeg) | ![Hall-effect current sensor installed around the traction current busbar](docs/images/BSPD_Current_Sensor_Integration.jpeg) |

The report details the design calculations, component choices and sensor measurements.

## Repository structure

| Path | Contents |
| --- | --- |
| [KiCad/](KiCad/) | Schematic, PCB layout and component libraries |
| [sim/](sim/) | LTspice simulation and custom LM311 dependencies |
| [fab/](fab/) | Historical Gerber and drill files, soldering inventory |
| [step/](step/) | STEP assembly model |
| [docs/](docs/) | Datasheets, images and Electrical System Form (ESF) |
| [BSPD_Report.pdf](BSPD_Report.pdf) | Complete design report |
| [BSPD_Cost.xlsx](BSPD_Cost.xlsx) | Component cost estimate |

## Open the project

- **KiCad:** Open [BSPD.kicad_pro](KiCad/BSPD.kicad_pro) with KiCad 10. The custom symbol, footprint and 3D-model paths are relative to the project folder.
- **LTspice:** Open [BSPD_COMPLET.asc](sim/BSPD_COMPLET.asc) and run its transient analysis. If `sim/models/LM311.sub` is missing, obtain the compatible six-terminal [LM311 macromodel](https://github.com/mpkopec/ltspice-lib/blob/master/sub/LM311.sub) with appropriate permission and save it at that location. The symbol was reconstructed and the replacement model was checked against sampled historical simulation results; exact equivalence to the original is not established.
