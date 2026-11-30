# Custom microphone PCB design

**KiCad · two-layer PCB routing · analog electronics · hardware integration**

A personal hardware design project adapting a reference microphone preamplifier design into a routed PCB in KiCad. The routed KiCad layout brings together analog signal-conditioning components, a power-conversion module, connectors and mechanical mounting features on a single board.

**Development status:** PCB design and fabrication completed. The manufactured board is awaiting component soldering and electrical testing.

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

The screenshot and prior design documentation support component placement and routing work. They do not establish an exact netlist, a complete bill of materials, or measured circuit performance. The original layout screenshot and design archive remain to be added to this repository.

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
| Manufacturing file preparation | Completed; files not included in this repository |
| PCB fabrication | Completed |
| Component assembly and soldering | Pending |
| Electrical testing | Pending |

## Skills demonstrated

- Using KiCad for component placement and PCB routing.
- Working with custom component library assets.
- Integrating analog circuitry, power components and connectors into a physical layout.
- Considering electrical, mechanical and manufacturing constraints.

Ighor Halmenschlager Reis — independent engineering project, 2026.
