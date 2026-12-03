# Line Follower Robot v2 · God of Cheese

![KiCad 10](https://img.shields.io/badge/KiCad-10.0-blue)
![Hardware](https://img.shields.io/badge/project-PCB%20%26%20schematic-orange)
![ROBOTEC UPT 2027](https://img.shields.io/badge/ROBOTEC-UPT%202027-yellow)

Line follower robot hardware for **ROBOTEC UPT 2027**. This repository contains the **God of Cheese** KiCad project, its custom libraries, mechanical models, and existing fabrication exports.

![Assembled God of Cheese line follower robot](footprints/robot.png)

*The robot uses a two-cell (2S) LiPo battery that fits between the motors. The battery is not visible in this photo.*

An **ESP32-S3** reads a **16-channel Pololu QTR reflectance sensor array** and controls the **Pololu N20 motors with carbon brushes** through a **DRV8833 motor driver**. The board includes a buck converter set to a fixed output of **3 V**, a battery connection, a slide switch, and connections for the motors and sensor array. Firmware is not included in this repository.

## PCB

| Front | Back (mirrored) |
| :---: | :---: |
| ![Front copper and silkscreen](docs/pcb-front.svg) | ![Back copper and silkscreen, mirrored](docs/pcb-back.svg) |

These previews are generated from the committed PCB and show copper, silkscreen, and board outline.

## Schematic

![God of Cheese schematic with the buck input PWR_FLAG](docs/schematic.png)

[View or download the schematic PDF](docs/schematic.pdf).

## Open the project

1. Clone or download the entire repository.
2. Install **KiCad 10.0 or newer** with its standard symbol, footprint, and 3D model libraries.
3. Open [`God_of_cheeseLFR.kicad_pro`](God_of_cheeseLFR.kicad_pro) in the KiCad Project Manager.
4. Open the schematic or PCB from that project.

Designed in **KiCad 10.0**. Project-specific libraries use `${KIPRJMOD}` paths so the project can be opened from a different computer.

## Repository contents

| Path | Contents |
| --- | --- |
| `God_of_cheeseLFR.kicad_pro` | Main project and design settings |
| `God_of_cheeseLFR.kicad_sch` | Circuit schematic |
| `God_of_cheeseLFR.kicad_pcb` | Two-layer PCB layout |
| `footprints/*.pretty/` | Custom footprints, including board artwork |
| `symbols/` | Custom symbol libraries recovered from the schematic's embedded symbols |
| `3dmodels/` | STEP, STL, and SolidWorks mechanical assets |
| `fp-lib-table`, `sym-lib-table` | Portable project library tables |
| `docs/` | PCB previews, schematic PDF, and validation reports |
| `production/` | Existing Gerber archive, BOM, positions, designators, and IPC netlist |

## Design status

This is a hardware design snapshot. See [the validation notes](docs/validation.md) for checks run before publication and the outstanding findings.

The updated schematic includes the input supply `PWR_FLAG` and passes ERC with **0 errors**; 19 connection-grid warnings remain.

The files in `production/` and `Gerber/` are preserved exports supplied with the project; they were **not regenerated** for this upload and their correspondence to the current PCB has not been established. Review the current design and regenerate fabrication outputs before ordering boards. Some BOM entries still contain generic values and empty supplier part numbers.

Local backups, autosaves, editor history, caches, locks, and per-user KiCad settings are excluded from version control.
