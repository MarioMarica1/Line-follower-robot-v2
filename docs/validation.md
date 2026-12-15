# Validation notes

Checked with **KiCad 10.0.5** on **15 December 2026** after moving the project to [`Hardware/`](../Hardware/). The ERC and DRC results match the reports from 7 November 2026.

## Project layout

- The schematic, PCB and project settings are unchanged by the move. Keep `fp-lib-table` and `sym-lib-table` beside the [KiCad project](../Hardware/God_of_cheeseLFR.kicad_pro).
- The project uses `${KIPRJMOD}` paths for [footprint libraries](../Hardware/footprints/), [symbol libraries](../Hardware/symbols/) and [local models](../Hardware/3dmodels/).
- The ESP32-S3 STEP model and footprint library were recovered from the local `Line_follower2` project. The original absolute model path was unavailable; the supplied local model is used for visualization.
- Custom symbol libraries were extracted from the current schematic's embedded definitions; custom footprint libraries were copied from the project and local KiCad libraries.
- Every custom footprint referenced by the PCB is present in the repository. No absolute machine paths remain in the uploaded design and library files.
- Existing fabrication exports and original mechanical assets were copied without modification.
- Both PCB SVG previews, the schematic SVG, and the schematic PDF exported successfully.

## Rule-check results

These are the findings in the supplied design. Upload preparation did not attempt electrical or layout corrections.

The schematic was updated with the author's `PWR_FLAG` on the buck input supply. ERC was rerun on the updated schematic: **0 errors and 19 warnings**. The previous `power_pin_not_driven` error is resolved. The `PWR_FLAG` value label is visible in the published schematic. The PDF, SVG, and README PNG preview were regenerated from this version.

| Check | Severity | Type | Count |
| --- | --- | --- | ---: |
| DRC | warning | `lib_footprint_mismatch` | 12 |
| DRC | warning | `silk_over_copper` | 44 |
| DRC | warning | `silk_overlap` | 50 |
| ERC | warning | `endpoint_off_grid` | 19 |

DRC reported **0 unconnected items**. Schematic/PCB parity and zone refill were not requested for this snapshot.

See the full [DRC](drc.json) and [ERC](erc.json) reports. Review these findings and regenerate fabrication files before manufacturing.

## Reproduce the exports and checks

Run these commands from the repository root with `kicad-cli` on your path. They overwrite the corresponding files in `docs/`.

```powershell
kicad-cli pcb export svg --output docs/pcb-front.svg --layers 'F.Cu,F.SilkS,Edge.Cuts' --page-size-mode 2 --mode-single Hardware/God_of_cheeseLFR.kicad_pcb
kicad-cli pcb export svg --output docs/pcb-back.svg --layers 'B.Cu,B.SilkS,Edge.Cuts' --page-size-mode 2 --mode-single --mirror Hardware/God_of_cheeseLFR.kicad_pcb
kicad-cli sch export pdf --output docs/schematic.pdf Hardware/God_of_cheeseLFR.kicad_sch
kicad-cli sch export svg --output docs/ Hardware/God_of_cheeseLFR.kicad_sch
kicad-cli pcb drc --format json --output docs/drc.json Hardware/God_of_cheeseLFR.kicad_pcb
kicad-cli sch erc --format json --output docs/erc.json Hardware/God_of_cheeseLFR.kicad_sch
```
