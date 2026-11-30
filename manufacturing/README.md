# Original manufacturing exports

KiCad PCBnew 10.0.7 — exported 29 October 2026.

All files in this directory are the original, unchanged exports supplied by the project author. See the [design overview](../README.md) for specifications, artwork and project status.

| File group | Purpose |
| --- | --- |
| F_Cu / B_Cu | Front and back copper |
| F_Mask / B_Mask | Solder mask |
| F_Silkscreen / B_Silkscreen | Legend |
| F_Paste / B_Paste | Paste layer exports |
| F_Fab / B_Fab | Assembly drawings |
| F_Courtyard / B_Courtyard | Component courtyards |
| Edge_Cuts | Outer profile and four circular cutouts |
| Margin | Margin layer |
| PTH.drl | 96 plated drill positions |
| NPTH.drl | Non-plated drill export (no drill coordinates) |
| job.gbrjob | Gerber job metadata, stackup and nominal design rules |

Some exported layers contain no drawing primitives. The original filenames and contents have been retained so that the job metadata resolves correctly.

The mounting holes are represented as cutouts in Edge_Cuts, not as NPTH drill coordinates. No additional fabrication or electrical validation is implied by these files. Editable KiCad project files are separate from manufacturing outputs.
