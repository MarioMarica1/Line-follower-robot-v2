<div align="center">

# Line Follower Robot v2

**God of Cheese · ROBOTEC UPT 2027**

![ESP32-S3](https://img.shields.io/badge/ESP32--S3-N16R8-334155?style=flat-square)
![Arduino](https://img.shields.io/badge/Arduino-Firmware-00878F?style=flat-square)
![KiCad](https://img.shields.io/badge/KiCad-10.0-3159A7?style=flat-square)

[Simulator](#browser-simulator) · [Firmware](#firmware) · [Hardware](#hardware) · [Schematic PDF](docs/schematic.pdf) · [Validation](docs/validation.md)

<img src="docs/robot.png" width="760" alt="Assembled God of Cheese robot with red drive wheels, an ESP32-S3 board and a front sensor array">

</div>

**God of Cheese** follows a line using 16 reflectance sensors and two independently driven wheels. The ESP32-S3 runs the steering loop and hosts a Wi-Fi control panel for calibration, live telemetry and PID tuning. A standalone browser simulator lets you try the same controls on a virtual track.

## Project files

| Directory | Where to start |
| --- | --- |
| [`Firmware/`](Firmware/) | Open the [Arduino sketch](Firmware/God_of_Cheese_LFR/God_of_Cheese_LFR.ino) to inspect the control loop or the [web interface](Firmware/God_of_Cheese_LFR/web_ui.h) to edit the dashboard. |
| [`Hardware/`](Hardware/) | Open the [KiCad project](Hardware/God_of_cheeseLFR.kicad_pro) to work on the schematic and two-layer PCB. |
| [`simulator/`](simulator/) | Open [`index.html`](simulator/index.html) locally to run a virtual lap or draw a track. |
| [`docs/`](docs/) | Browse the [schematic](docs/schematic.pdf), board previews and [design checks](docs/validation.md). |

## Browser simulator

Download or clone the repository, then open `simulator/index.html` in a browser. No server or hardware is required.

1. Select **ROBOTEC Competition Circuit** and press **START**.
2. Leave **Trasa Heatmap** enabled to see the path the robot takes through each turn.
3. Switch to **90° & Acute Hairpin Stress Test**. Run the same turn at two corner speeds and compare where the robot drifts away from the line.

Use **Custom Draw Mode** to sketch your own course. The simulator runs independently of the physical robot. Enter any changes you want to test on the robot through its Wi-Fi panel.

## Firmware

### How the robot follows the line

The firmware calibrates each sensor against the track and its background. It then calculates a weighted average of the readings to estimate where the line crosses the sensor array. A centered line gives a steering error of zero.

The PID controller converts this error into a speed difference between the wheels. As the error grows or changes rapidly, the controller reduces forward speed for the turn. If the line disappears, the robot searches in the last known direction. Optional backtracking uses recent motor commands to retrace part of the path.

### Upload to the ESP32-S3

Open [`God_of_Cheese_LFR.ino`](Firmware/God_of_Cheese_LFR/God_of_Cheese_LFR.ino) in Arduino IDE with the ESP32 board package installed. Keep [`web_ui.h`](Firmware/God_of_Cheese_LFR/web_ui.h) beside the sketch. The ESP32-S3 serves this page directly to your phone.

| Arduino IDE setting | Value |
| --- | --- |
| Board | ESP32S3 Dev Module |
| Flash size | 16 MB |
| PSRAM | OPI PSRAM |
| USB CDC On Boot | Enabled |
| CPU frequency | 240 MHz |

Select the board's USB port and click **Upload**.

### Calibrate and drive

1. Connect your phone to `GodOfCheese-LFR`. The sketch defines the Wi-Fi password in `AP_PASS`. Open [192.168.4.1](http://192.168.4.1/) if the dashboard does not appear automatically.
2. Select **Calibrare Manuala (4s)**. Move the array across the line so every sensor sees both the line and the background within four seconds. The firmware saves the calibration automatically.
3. Center the array over the line and press **START**. Press **STOP / FRANA** to stop.
4. Adjust speed and PID gains in the dashboard. Select **Salveaza in Flash** to keep the settings after a restart.

A short press of the **BOOT** button starts or stops the robot. Hold it for at least 1.5 seconds to toggle Wi-Fi.

## Hardware

| Subsystem | Components |
| --- | --- |
| Controller | ESP32-S3-N16R8 |
| Line sensing | Pololu QTR-MD-16RC, 16 reflectance channels |
| Drive | Two Pololu N20 brushed motors and a DRV8833 dual motor driver |
| Power | 2S LiPo battery mounted between the motors, 3 V buck converter |

### PCB and schematic

| Front | Back · mirrored |
| :---: | :---: |
| [![Front copper, silkscreen and board outline](docs/pcb-front.svg)](docs/pcb-front.svg) | [![Back copper, silkscreen and board outline](docs/pcb-back.svg)](docs/pcb-back.svg) |

[![Circuit schematic of the God of Cheese robot](docs/schematic.png)](docs/schematic.pdf)

[Open schematic PDF](docs/schematic.pdf) · [Schematic source](Hardware/God_of_cheeseLFR.kicad_sch) · [PCB source](Hardware/God_of_cheeseLFR.kicad_pcb)

### Open in KiCad

Open [`Hardware/God_of_cheeseLFR.kicad_pro`](Hardware/God_of_cheeseLFR.kicad_pro) in **KiCad 10.0** with the standard libraries installed. Keep the entire `Hardware/` directory together. KiCad resolves the [footprints](Hardware/footprints/), [symbols](Hardware/symbols/) and [3D models](Hardware/3dmodels/) relative to the project using `${KIPRJMOD}`.

### Design checks

| KiCad 10.0.5 report | Errors | Warnings |
| --- | ---: | ---: |
| [Schematic · ERC](docs/erc.json) | 0 | 19 |
| [PCB · DRC](docs/drc.json) | 0 | 106 |

The PCB report lists **0 unconnected items**. See the [validation notes](docs/validation.md) for the warning categories and commands to repeat the checks.

We chose to leave these warnings unresolved because we judged them unlikely to affect this build. The robot performed exceptionally well on the track, and we saw no issues related to the warnings. In future projects, we’ll review warnings earlier in the design process and document our reasons for leaving any unresolved.

> [!IMPORTANT]
> The [production files](Hardware/production/) and [Gerber exports](Hardware/Gerber/) are archived outputs. Their correspondence to the current PCB is unverified. Review the warnings, confirm the component values and supplier part numbers, and regenerate the fabrication files before ordering boards.
