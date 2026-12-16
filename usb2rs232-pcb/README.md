# USB to RS-232 PCB

Open usb2rs232.kicad_pro in KiCad 10. The two-layer board is 42 × 34 × 1.6 mm. U2 sits above U1 on a common axis 19.8 mm from the USB edge. Both ICs are on the front layer. The layout uses the cs_bcc_hardware track presets and minimum clearances, with 0.30 mm signal tracks, 0.50 mm +5V tracks and 0.70 mm vias drilled at 0.30 mm. The 45 ground vias and grounded connector through holes tie all eight top ground regions to a single connected bottom plane. Each USB-C ground pad shares a local pour with a plated shell tab. Ground uses filled copper throughout. Refill both zones after editing and check connectivity before fabrication. USB data runs directly on the top layer. Impedance has not been verified against a fabricator stackup.

## Manufacturing and 3D files

Use the [Gerber and drill archive](usb2rs232-gerbers.zip) for the bare board. The [placement CSV](usb2rs232-positions.csv) includes all 18 components, including the through-hole DB-9. Positions are in millimeters using the same absolute origin as the Gerbers, with positive Y upward. Confirm the assembler’s rotation and origin conventions before loading the file.

The [populated PCB](usb2rs232.step) is embedded in the [enclosure assembly](../usb2rs232-case/Assembly.sc). The [detailed STEP](usb2rs232-detailed.step) additionally includes copper, via holes, solder mask and silkscreen. Both PCB models use the top-left board corner as the XY origin.

## Ground return and routing

The [bottom copper comparison](bottom-routing.png) shows both boards from above. Copper fill on B.Cu increased from 1,241 to 1,300 mm². The bottom layer carries 25.4 mm of signal tracks across three nets. Two vias form a short bridge for the TX LED branch. RS_CTS and RS_RTS each change layers once and finish at the DB-9 plated holes. All 5 V routing stays on top.

The revision reduced signal and power vias from 16 to four. Total routed length increased from 372.9 to 408.5 mm to keep the bottom layer clear. Sampling across the width of both USB traces found ground copper directly beneath them throughout.

## USB-C

J1 is the right-angle [G-Switch GT-USB-7010ASV](https://lionelectronic.ir/products/3242-GT-USB-7010ASV) ([LCSC C2988369](https://www.lcsc.com/product-detail/C2988369.html)). Lion listed 1,201 at the time of selection. The [SHOUHAN QTWT](https://lionelectronic.ir/products/4117-TYPE-C-16P-QTWT) has different shell lands and cannot be substituted directly.

The adapter operates as a 5 V USB 2.0 peripheral. A6/B6 share D+ and A7/B7 share D−. Each CC pin has a separate 5.1 kΩ ±1% 0805 resistor to ground. Lion showed no stock for [FRC0805F5101TS](https://lionelectronic.ir/products/1443-FRC0805F5101TS) at selection. R3 and R4 can use equivalent 0805 parts. SBU1 and SBU2 are open. No USB Power Delivery negotiation is implemented.

**Check J1 before ordering a batch.** The [connector drawing](https://www.lcsc.com/datasheet/lcsc_datasheet_2411221125_G-Switch-GT-USB-7010ASV_C2988369.pdf) specifies a 0.8 mm reference PCB. This board retains its 1.6 mm thickness for the enclosure and DB-9. The four shell tabs end inside the plated slots in CAD. Verify solder wetting from the component side, retention and cable insertion on a sample. The local footprint uses symmetric locating holes on 5.78 mm centers. The four VBUS and GND lands are shortened 0.10 mm on the locating-hole side to maintain the board's 0.25 mm hole clearance. The solder toes stay in place.

## Parts

The [WCH CH340C](https://datasheet.lcsc.com/lcsc/2304140030_WCH-Jiangsu-Qin-Heng-CH340C_C84681.pdf) uses its internal clock. Both ICs run from USB 5 V. C2 bypasses V3. The [MAX3232CSE+T](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX3222-MAX3241.pdf) uses 100 nF for C5 and 1 µF for C6–C8. C1–C8 and R1–R4 use 0805 packages. The 100 nF capacitors are 50 V X7R, the 1 µF capacitors are 100 V X7S and the 2.2 kΩ resistors are rated 125 mW. D1 and D2 remain 0603.

[BOM.csv](BOM.csv) links the Lion Electronic listings checked on 2026-12-16. The [MAX3232CSE+T listing](https://lionelectronic.ir/products/655-MAX3232CSE%2BT) showed a stock notification option. Confirm supply before fabrication. The right-angle male [D-DMR009PM-D002](https://www.lcsc.com/product-detail/C141880.html) was not confirmed at Lion. Verify the mounting clips, mating depth and 25 mm mounting pitch before substituting a connector.

Local symbols, footprints and STEP models came through KiCad LCSC Manager converters using EasyEDA data. The local copies include corrected electrical pin types, schematic pin placement, STEP offsets, connector fabrication markings and non-plated USB locating holes. Preserve these changes on reimport. The Gerber archive includes separate plated and non-plated drills.

## Bench checks

| DB-9 pin | Signal | Direction at adapter |
|---|---|---|
| 2 | RX | Input |
| 3 | TX | Output |
| 5 | Ground | Common |
| 7 | RTS | Output |
| 8 | CTS | Input |

Pins 1, 4, 6 and 9 are open. Both connector shells connect to ground. There is no galvanic isolation or added external TVS array.

1. Check for a short between +5V and ground before plugging into USB. Check each CC pin for approximately 5.1 kΩ to ground. Confirm 5 V and enumeration with both plug orientations on a USB-C host, then try a USB-A to USB-C data cable.
2. With no external equipment attached, link DB-9 pins 2 and 3. Disable local echo and flow control. Send a repeated pattern at 9600 and 115200 baud and compare returned bytes.
3. D1 is blue TX and D2 is yellow RX. They sink current on low logic bits through 2.2 kΩ resistors. Short bursts can be hard to see.
4. Link pins 7 and 8 separately and verify CTS follows RTS. Remove both links before connecting equipment.
