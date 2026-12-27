# Mourad — NFC Business Card

A battery-free NFC business card based on the Hack Club Advent Day 3 template. It uses the NT3H2111W0FHKH tag and the template's 25 × 48 mm etched antenna to communicate with a compatible phone, and a small LED is intended to light using energy harvested from the NFC field. The board has an 85 × 54 mm chamfered business-card outline, a minimalist white-on-black design, name and developer title on the front, a contactless-wave motif on the antenna, and a scannable GitHub QR code on the back. The antenna has been kept clear of copper fills and the components are clustered near its terminals to keep connections short; a rear-layer route crosses the antenna safely.

## Previews

### Front
![Front KiCad 3D render](images/front.png)

### Back
![Back KiCad 3D render](images/back.png)

### Schematic and board layout
![Schematic export](images/schematic.png)
![PCB layer export](images/pcb-layout.png)

## Circuit and BOM

| Designator | Component | Footprint | LCSC |
|---|---|---|---|
| U1 | NT3H2111W0FHKH, NFC tag | XQFN-8 1.6 × 1.6 mm | C710403 |
| C1 | 220 nF capacitor | 0603 | C21120 |
| R1 | 47 Ω resistor | 0603 | C23182 |
| D1 | Low-forward-voltage LED | 0805 | C2296 |
| AE1 | Etched 25 × 48 mm NFC antenna | Template PCB antenna | Not assembled |

VOUT is tied to VCC and decoupled to VSS with C1. R1 and D1 are connected in series from VOUT to VSS. LA and LB connect to the antenna. SCL, SDA and FD are intentionally unconnected.

**Manufacturing total: pending an actual JLCPCB quote.** No order has been placed and no price is claimed. The intended quote configuration is 2-layer FR-4, 5 bare boards, 2 economically assembled, lead-free HASL, front-side assembly, black solder mask and white silkscreen. Check part availability, assembly options, orientation, shipping to Tunisia and total price at checkout. Replace this line with the verified quote before submitting.

## KiCad project and fabrication

Open `NFC-business-card-PCB.kicad_pro` with KiCad 10.0.6 or later. The original Hack Club NFC component library is included; the other footprints use KiCad standard libraries.

- `fabrication/gerbers.zip`: Gerber and drill files.
- `fabrication/bom.csv`: JLCPCB-format BOM with the specified LCSC codes.
- `fabrication/positions.csv`: JLCPCB-format CPL converted from the KiCad position export.
- `fabrication/kicad-positions.csv`: original position data for review.
- `erc.rpt`, `drc.rpt`: final checks on KiCad 10.0.8, zero violations, zero unconnected pads and zero schematic parity issues.

The fabrication files were produced using KiCad CLI, not the Fabrication Toolkit plugin. Verify all four component orientations in JLCPCB's placement preview, especially LED cathode and U1 pin 1. Export again with the official toolkit if its automatic assembly rotation corrections are required.

## Programming and testing

After fabrication, initialize the tag according to the Advent guide and write a URL (e.g. https://github.com/Mouradshr) with an NFC application. NFC operation, read range, LED brightness and real manufacturing performance have not been tested on physical hardware. The back QR code decoded successfully to https://github.com/Mouradshr from the KiCad render; test it again on a manufactured card.

## Credits

Based on the [Hack Club Advent NFC business-card guide and template](https://advent.hackclub.com/app/mission/3/#overview). The NFC chip symbol and 3D model are attributed to SnapMagic under CC BY-SA 4.0 with Design Exception 1.0 as documented in the supplied library. The custom layout and text are AI-assisted; review and personalize them before submitting as your own work. The preview images are KiCad exports/renders, not screenshots of the editor UI.
