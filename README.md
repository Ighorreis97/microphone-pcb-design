# Custom microphone PCB design

[Engineering portfolio](https://github.com/Ighorreis97) · KiCad · analog electronics · PCB fabrication

**KiCad · two-layer PCB routing · analog electronics · hardware integration**

A personal hardware design project adapting a reference microphone preamplifier design into a routed PCB in KiCad. The routed KiCad layout brings together analog signal-conditioning components, a power-conversion module, connectors and mechanical mounting features on a single board.

**Development status:** PCB design and fabrication completed. The manufactured board is awaiting component soldering and electrical testing.

## Full PCB layout

![Complete microphone preamplifier PCB layout](images/pcb.png)

Full PCB design showing component placement, copper routing, connectors, board outline and mechanical mounting features.

## Manufacturing artwork

![Front and back copper layers rendered from the manufacturing Gerbers](images/copper-layers.svg)

This preview is derived from the actual copper Gerber coordinates, apertures and plated drill positions. Both layers are shown in the same top-view orientation. The four mounting cutouts are represented from Edge_Cuts. It is a simplified copper visualization rather than a full Gerber viewer or photograph of the manufactured board.

## Verified fabrication specifications

| Specification | Exported design value |
| --- | --- |
| CAD tool | KiCad PCBnew 10.0.7 |
| Export date | 29 October 2026 |
| Board profile | 90 × 56 mm nominal rectangular outline; 90.05 × 56.05 mm in Gerber job metadata |
| Copper layers | 2 |
| Board thickness | 1.6 mm |
| Dielectric | FR4, 1.51 mm nominal |
| Copper thickness | 35 µm per layer |
| Minimum line width / listed clearances | 0.20 mm |
| Plated component-drill positions | 96 (3 × 0.75 mm; 93 × 0.80 mm) |
| Mounting cutouts | Four 6 mm diameter circles in Edge_Cuts |
| Non-plated drill export | Present; contains no drill coordinates |

These are specifications read from the exported design files, not independently measured properties of the manufactured board.

## Manufacturing package

[Browse the original manufacturing files](manufacturing/) · [Gerber job metadata](manufacturing/microphone-2-job.gbrjob)

The repository includes all 17 supplied manufacturing exports, including front/back copper, solder mask, silkscreen, paste, fabrication and courtyard layers, board outline, margin, drill files and job metadata. All original file contents were preserved and checked against the uploaded files.

## Design evidence

The original KiCad layout screenshot shows the following features:

| Feature | Observed design evidence |
| --- | --- |
| Analog preamplification | THAT1512 microphone preamplifier IC footprint |
| Power conversion | NMA0515SC DC–DC converter footprint |
| Discrete circuitry | BC557 transistor, resistors and capacitors |
| Interconnections | Multiple through-hole connector footprints |
| Routing | Visible red and blue copper routes, consistent with two copper layers |
| Mechanical integration | Rectangular board outline and four mounting holes |
| Component libraries | Custom KiCad symbol and footprint assets prepared in an earlier project archive |

The screenshot and prior design documentation support component placement and routing work. They do not establish an exact netlist, a complete bill of materials, or measured circuit performance. The original manufacturing exports are included; the editable native KiCad schematic, PCB and component library files are not included yet.

## Engineering considerations

This design brings electrical and physical constraints together. Important review topics include component footprints and pin assignments, supply and signal routing, return-current paths, coupling between power conversion and low-level audio signals, capacitor voltage and polarity, component clearances and enclosure fit.

These are design-review considerations, not claims that electrical compliance or noise performance has already been verified.

## Project status

| Stage | Status |
| --- | --- |
| Component placement and copper routing | Completed |
| Custom component libraries | Prepared |
| Schematic and PCB design | Completed; native files not included in this repository |
| Pre-fabrication design checks | Completed, as reported by the project author |
| Manufacturing file preparation | Completed; all 17 supplied exports included |
| PCB fabrication | Completed |
| Component assembly and soldering | Pending |
| Electrical testing | Pending |

## Next validation milestone

The next step is physical assembly and electrical characterization, not another layout illustration. Before powering the board, inspect component orientation, solder joints, supply-to-ground continuity and the schematic against the reference design. Verify supply rails with a current-limited source and an appropriate test setup; only then measure gain, frequency response and output noise using known input signals. Record test conditions, instruments, observed values and photographs. No measurements are claimed until the manufactured board has been assembled and tested.

## Skills demonstrated

- Using KiCad for component placement and PCB routing.
- Working with custom component library assets.
- Integrating analog circuitry, power components and connectors into a physical layout.
- Considering electrical, mechanical and manufacturing constraints.

Ighor Halmenschlager Reis — independent engineering project, 2026.
