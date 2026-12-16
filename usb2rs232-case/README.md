# Enclosure

[Assembly.sc](Assembly.sc) contains the editable enclosure and the populated USB adapter as an embedded STEP component. Hide the lid (Body2) to inspect the board. [Assembly.step](Assembly.step) and [Fit.step](Fit.step) include the electronics. The board alone is [usb2rs232.step](../usb2rs232-pcb/usb2rs232.step). Base and Lid are also supplied individually as SC, STEP, STL and 3MF.

The assembled plastic envelope is 46 × 45 × 21.2 mm. The board seats in a 42.6 × 34.6 mm recess. Two 3.2 mm openings align with TX and RX, centered 4 mm from the PCB USB edge and 9 and 25 mm from its top. T marks transmit and R marks receive.

## Fasteners and FDM printing

Use the matching base and lid. Install the screws from above. Both plastic halves have smooth 2.4 mm through holes on a 35 × 38.6 mm pattern. The assembly includes the populated board, four threaded socket-head screws and four full hex nuts.

| Location | Hardware | Head pocket depth | Head below top |
|---|---|---|---|
| Lower USB deck | 2 × M2 × 10 mm | 2.30 mm | 0.30 mm |
| Raised DB-9 deck | 2 × M2 × 15 mm | 5.80 mm | 3.80 mm |

Use fully threaded M2 × 0.4 screws measured under the head, with 3.8 mm diameter × 2 mm tall heads. The 4.4 mm counterbores allow a straight 1.5 mm hex key to reach the sockets. Each screw tip sits 0.40 mm above the bottom face. Check actual screw lengths before tightening.

Fit four 4.0 mm across-flats, 1.6 mm thick M2 nuts into the [underside pockets](Screws.png). The hex seats are 4.30 mm across flats and 2.65 mm deep. A seated nut is recessed 1.05 mm, leaving 0.65 mm of screw beyond the nut inside the pocket. The hex shape resists rotation. Hold the nuts in place during assembly, for example with temporary tape. See the [USB section](ScrewFit.png) and [DB-9 section](SerialFit.png).

Print [Base.3mf](Base.3mf) and [Lid.3mf](Lid.3mf) or their STL equivalents. No tapping is needed. The low USB deck cannot accommodate a 15 mm screw without protrusion. Keep the two lengths separate.

### Print checks

Both parts were checked in STL and 3MF. Each file contains one closed, consistently wound mesh with positive volume. The following settings are starting points for a 0.4 mm nozzle and 0.2 mm layers. No printer-specific slicing or physical print has been verified.

1. Print the two small [base](fit-test/Base.stl) and [lid](fit-test/Lid.stl) corner samples before committing to a full print. These include one screw seat, a hex pocket and a retention rib. Try a scrap of the actual board thickness under the rib. Check head seating, nut fit and the 1.65 mm board gap without forcing the halves together.
2. Place the base exterior floor on the bed. Check the first layers around the hex seats and the short bridges above the nut pockets. Use variable-width walls and inspect the 1 mm outer strips for continuous extrusion.
3. For the lid, try a long flat side on the bed with a brim. Support the opposite side and the port overhangs as needed. Keep support out of the screw holes and LED windows. Orienting it ribs-down gives only about 25 mm² of initial bed contact. For vertical screw holes instead, put the raised DB-9 roof down and support the lower deck, keeping the engraved letters clear.
4. Review the 0.75 mm USB recess wall and 0.8 mm roof above the recess in the layer preview. Verify two continuous lines where possible. If the printer cannot resolve them, use a smaller nozzle. The 0.05 mm nominal PCB clearance is less than one layer, so verify the finished parts before tightening.

See the [Prusa FDM design guide](https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135) for orientation, thin walls and support considerations.

Check USB plug and DB-9 cable access with real samples. CAD checks exclude cables, solder fillets and printer tolerances.

## CAD verification

The assembled board has no modeled volume overlap with either enclosure half. The full SolidCraft check reported 37 overlaps internal to the vendor models (27 in J1, eight in the resistors and two in the LEDs) and one between the DB-9 retaining clips and the PCB. The uncompressed clips extend approximately 0.08 mm radially into the 3.25 mm mounting holes. Check spring compression and retention with a connector sample before production. The supplied hole sizes follow the connector footprint. STEP import reported small edge tolerance adjustments under 0.002 mm.

## USB-C opening

The [USB end view](USB.png) shows a 9.90 × 4.10 mm opening for the GT-USB-7010ASV. The center is 17.05 mm from the PCB top edge and 3.20 mm above the board underside in the assembly. The 8.94 × 3.16 mm face has 0.48 mm clearance per side and about 0.45 mm above and below. A 16 × 7.75 mm recess extends 1.05 mm into the outer wall. The socket projects 1.10 mm beyond the board edge. Verify the cable overmold clears the recess and seats fully in both orientations. Keep SocketWidth consistent across the base, lid and assembly if adjusting it.

## PCB retention

[Four lid ribs](Ribs.png) sit above the base support ledges, two per long edge. Their centers are 8 and 27 mm from the USB edge. Each 4 × 1.55 mm foot faces a component-free area of the board. The ribs join both the lid roof and sidewalls. The [section through the USB-side rib](Retention.png) shows the board captured between the rib and base.

BoardSeatHeight sets the distance from the base ledge to the rib tips. At 1.65 mm, the nominal 1.60 mm board has 0.05 mm vertical clearance. The KiCad STEP board body measures 1.51 mm, leaving 0.14 mm in CAD. The ribs limit lift without intentional compression. Check the finished PCB thickness and printed fit before tightening the screws. If needed, adjust BoardSeatHeight in both Lid.sc and Assembly.sc.
