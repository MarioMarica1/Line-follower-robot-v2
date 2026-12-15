# Line Follower Robot v2 · God of Cheese

![KiCad 10](https://img.shields.io/badge/KiCad-10.0-blue)
![Firmware](https://img.shields.io/badge/ESP32--S3-Arduino-00979D)
![ROBOTEC UPT 2027](https://img.shields.io/badge/ROBOTEC-UPT%202027-yellow)

**God of Cheese** is a line follower robot for **ROBOTEC UPT 2027**. This repository includes the [ESP32-S3 firmware](#firmware-and-wi-fi-controls), a [browser simulator](#browser-simulator), and the [KiCad hardware design](#pcb).

![Assembled God of Cheese line follower robot](footprints/robot.png)

*The robot uses a two-cell (2S) LiPo battery that fits between the motors. The battery is not visible in this photo.*

An **ESP32-S3** reads a **16-channel Pololu QTR reflectance sensor array** and controls the **Pololu N20 motors with carbon brushes** through a **DRV8833 motor driver**. The board includes a buck converter set to a fixed output of **3 V**, a battery connection, a slide switch, and connections for the motors and sensor array.

## Firmware and Wi-Fi controls

The [Arduino sketch](God_of_Cheese_LFR/God_of_Cheese_LFR.ino) uses a weighted average of the 16 calibrated sensor readings to locate the line. A PID controller adjusts the speed of each wheel to bring the line back to the center of the array. The robot slows down for curves. If it loses the line, it turns toward the last known direction and can briefly retrace its path.

### Upload and calibrate

1. Open `God_of_Cheese_LFR/God_of_Cheese_LFR.ino` in Arduino IDE. Keep [`web_ui.h`](God_of_Cheese_LFR/web_ui.h) in the same folder. It contains the control panel that the ESP32-S3 serves over Wi-Fi.
2. Select **ESP32S3 Dev Module** with **16 MB flash**, **OPI PSRAM**, **USB CDC On Boot** enabled and a **240 MHz** CPU. Select the board's USB port and upload the sketch.
3. Connect your phone to `GodOfCheese-LFR` using the password defined by `AP_PASS` in the sketch. Open [192.168.4.1](http://192.168.4.1/) if the control panel does not open automatically.
4. Select **Calibrare Manuala (4s)** and move the sensor array across the line and background so each sensor sees both surfaces. The robot saves the calibration automatically.
5. Center the robot over the line and press **START**. Use **STOP / FRANA** to stop. You can adjust speed and PID gains in the panel, then select **Salveaza in Flash** to keep those settings after a restart.

## Browser simulator

After cloning or downloading the repository, open [`simulator/index.html`](simulator/index.html) locally in a browser. Choose a track and press **START**. Try the hairpin course at two different corner speeds and compare the paths with **Trasa Heatmap** enabled. You can also draw a track in **Custom Draw Mode**.

The simulator runs independently of the robot. Changes in the simulator do not update the ESP32-S3.

## PCB

| Front | Back (mirrored) |
| :---: | :---: |
| ![Front copper and silkscreen](docs/pcb-front.svg) | ![Back copper and silkscreen, mirrored](docs/pcb-back.svg) |

These previews are generated from the committed PCB and show copper, silkscreen, and board outline.

## Schematic

![God of Cheese schematic with the buck input PWR_FLAG](docs/schematic.png)

[View or download the schematic PDF](docs/schematic.pdf).

## Open the KiCad project

1. Clone or download the entire repository.
2. Install **KiCad 10.0 or newer** with its standard symbol, footprint, and 3D model libraries.
3. Open [`God_of_cheeseLFR.kicad_pro`](God_of_cheeseLFR.kicad_pro) in the KiCad Project Manager.
4. Open the schematic or PCB from that project.

Designed in **KiCad 10.0**. Project-specific libraries use `${KIPRJMOD}` paths so the project can be opened from a different computer.

## Repository contents

| Path | Contents |
| --- | --- |
| [`God_of_Cheese_LFR/`](God_of_Cheese_LFR/) | Arduino sketch and embedded Wi-Fi control panel |
| [`simulator/index.html`](simulator/index.html) | Standalone simulator with built-in tracks and a track editor |
| `God_of_cheeseLFR.kicad_pro` | Main project and design settings |
| `God_of_cheeseLFR.kicad_sch` | Circuit schematic |
| `God_of_cheeseLFR.kicad_pcb` | Two-layer PCB layout |
| `footprints/*.pretty/` | Custom footprints, including board artwork |
| `symbols/` | Custom symbol libraries recovered from the schematic's embedded symbols |
| `3dmodels/` | STEP, STL, and SolidWorks mechanical assets |
| `fp-lib-table`, `sym-lib-table` | Portable project library tables |
| `docs/` | PCB previews, schematic PDF, and validation reports |
| `production/` | Existing Gerber archive, BOM, positions, designators, and IPC netlist |

## Hardware design status

See [the validation notes](docs/validation.md) for hardware checks and outstanding findings.

The updated schematic includes the input supply `PWR_FLAG` and passes ERC with **0 errors**; 19 connection-grid warnings remain.

The files in `production/` and `Gerber/` are preserved exports supplied with the project; they were **not regenerated** for this upload and their correspondence to the current PCB has not been established. Review the current design and regenerate fabrication outputs before ordering boards. Some BOM entries still contain generic values and empty supplier part numbers.

Local backups, autosaves, editor history, caches, locks, and per-user KiCad settings are excluded from version control.
