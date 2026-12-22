# 3D printed ATX bench power supply

A desktop enclosure for an ATX power supply and an XY-SK60 adjustable DC converter. Three orange terminals provide **12 V, 5 V and 3.3 V**. The XT60 and centre binding posts share **one adjustable output**.

[Print files](#print-files) · [Blank faceplate](#blank-faceplate) · [Parts list](#parts-list) · [Wiring](#wiring) · [Assembly](#assembly) · [Checks](#checks)

<img src="Images/bench-supply.jpg" width="390" alt="Original black and yellow bench supply with an XT60 at the top, digital controller, two adjustable posts and three orange fixed outputs">

*Original build with heat-set inserts. The downloadable parts have revised PSU mounting holes and faceplate details.*

> [!WARNING]
> Work only on the low-voltage harness of a closed, undamaged ATX supply. Unplug the mains lead before assembly or wiring. The front switch leaves standby power active. Never open the PSU or modify its mains wiring. Keep its inlet, fan and exhaust clear. Read [Protection and limits](#protection-and-limits) before connecting a load.

## Print files

Print **11 pieces**. Choose one back and one faceplate, then print the other six designs below. The foot is the only repeated part. Dimensions are in millimetres. Open a file and use GitHub’s **Download raw file** button to save it.

| Part | Print | File | Notes |
|---|---:|---|---|
| Rear enclosure | 1 | [M4 inserts](STL/Back-Plates/back-heat-set.stl) or [M4 hex nuts](STL/Back-Plates/back-hex-nut.stl) | Use the matching hardware below |
| Front frame | 1 | [STL](STL/Common/front-frame.stl) | Outer frame around the faceplate |
| Middle spacer | 1 | [STL](STL/Common/middle-spacer.stl) | 60 mm deep |
| Faceplate | 1 | [Plain STL](STL/Common/faceplate.stl) or [two-colour 3MF](3MF/faceplate-two-colour.3mf) | 94 × 160 × 4.9 mm |
| XT60 bezel | 1 | [STL](STL/Common/xt60-bezel.stl) | Fits above the controller |
| Upper vent | 1 | [STL](STL/Common/vent-top.stl) | Stepped, 4.34 mm overall |
| Lower vent | 1 | [STL](STL/Common/vent-bottom.stl) | Flat, 1.75 mm |
| Feet | 4 | [STL](STL/Common/foot.stl) | Glue into the underside recesses |

### Blank faceplate

**[Download the blank STEP](CAD/blank-faceplate.step)** · [Open the dimensioned drawing](Diagrams/blank-faceplate.svg)

Use this solid to design a custom panel. It has no component holes, lettering or mounting holes. Keep the four open corner reliefs for the M4 rods. Print your finished design in place of the standard faceplate.

| Feature | Dimensions in mm |
|---|---|
| Overall width × height × thickness | 94 × 160 × 4.9 |
| Visible opening inside the frame | 88 × 154, with R2 corners |
| Centred rectangle clear of the rear spacer | 87 × 151 |
| Corner reliefs | 4 × R2.1 |

Sketch on the front face at Z = 0. The origin is at the centre, with X across the width and Y up the panel. Cut through towards Z = −4.9 mm. Check that bezels clear the front frame and that component bodies, retaining clips and wiring fit behind the plate.

[![Front, edge and corner views with dimensions and clearance guides](Diagrams/blank-faceplate.svg)](Diagrams/blank-faceplate.svg)

### Two-colour faceplate

Load the 3MF as **one object with two aligned parts**. Assign yellow to the body and black to the markings if your slicer does not pick up the colours. Select your own machine and material profiles. The file contains geometry and colour assignments, with no printer-specific G-code.

The letters and lines fill 1 mm recesses and finish flush. The decimal point was enlarged to 1.25 mm so it survives slicing. The black outline follows the revised rectangular cutout. Both colours print in the same layers, so a single filament swap at a fixed height will colour the whole surface. Check the decimal in **3.3 V** and the opening above the black ground socket in the layer preview. The black lines are panel graphics. Use the [wiring diagram](Diagrams/wiring.svg) for electrical connections.

<img src="Images/faceplate-slice.png" width="420" alt="Top layer toolpaths show black 12 V, 5 V and 3.3 V labels in a yellow faceplate with a visible decimal point">

*Detail of the final OrcaSlicer toolpaths at 0.20 mm layers with a 0.4 mm nozzle.*

### Before a full print

- The PSU reference body is 150 mm wide, 86 mm high and 140 mm deep. Check your unit’s depth, cable exit, inlet position and fan orientation. Allow room for the harness and bends. Longer ATX units may not fit.
- The largest single part measures 102 × 166 × 145 mm in its exported orientation. Use millimetres at 100% scale. Check bed adhesion, bridges, overhangs and support access in your own slicer. Choose material suitable for the measured enclosure temperature.
- Trial-print a thin section around the connector holes and one fixing pocket before committing to the whole case. The revised fixed socket holes are **4 mm**. The original faceplate used 5 mm holes. Match the mounting shank to the print.

## Parts list

### Electrical parts

| Qty | Component | Fit and function |
|---:|---|---|
| 1 | Enclosed ATX PSU with matching cables and mains lead | Check the label for individual and combined rail limits |
| 1 | DONGKER XY-SK60 buck-boost converter | Panel opening 74.2 × 39 mm. Check your revision and retaining clips |
| 1 | XT60 panel connector and mating lead | Check polarity markings and compatibility with the printed bezel |
| 1 pair | Red and black binding posts | Adjustable output, 5 mm mounting holes on 20 mm centres |
| 3 | Orange panel sockets | Fixed rails, top to bottom 12 V, 5 V, 3.3 V |
| 1 | Black panel socket | Fixed rail return, ATX COM |
| 1 | Latching on/off rocker switch | PS_ON# control, 20 × 12 mm opening |
| 1 | Indicator LED | Standby, 4.7 mm opening. Check bezel or lens fit |
| 1 | 470 Ω series resistor | Standby LED, ¼ W is sufficient for this 5 V circuit |
| As needed | Insulated wire, suitable terminals, heat shrink, strain relief and cable ties | Match conductor and termination ratings to the intended current |
| As designed | DC branch fuses and holders | Recommended addition to the photographed build. See [protection](#protection-and-limits) |

The 14 × 6 mm rectangular opening above the fixed ground terminal is retained from the final CAD. No additional electrical function was specified for it.

### Shared hardware

| Qty | Item | Notes |
|---:|---|---|
| 4 | M4 threaded rods | 215 mm each on the original insert build. Allow for cutting and deburring |
| 4 | M4 domed cap nuts | Front end of the rods |
| 4 | PSU mounting screws | Match the thread and allowed insertion depth to your PSU. Check the head fits the 5.6 mm recess |
| 2 | Black self-tapping screws | XT60 bezel, 2.6 mm pilot holes on 32 mm centres. Choose length after checking internal clearance |
| As needed | Adhesive compatible with the printed material | For four feet |
| 1 set | Panel hardware | Retaining nuts, washers and clips as supplied with the components |

The original builder reported M3 screws. The [Intel ATX12V drawing](https://www.intel.com/content/dam/www/public/us/en/documents/design-guides/resellers-power-supply-design-guide-changes.pdf#page=52) specifies four #6-32 UNC threads. Each printed rear plate has **four 4 mm clearance holes**. Use the correct PSU screws and never force a mismatched thread or drill the PSU.

### Choose one set of rear fixings

| Version | Extra hardware | Fit check |
|---|---|---|
| Heat-set | 4 × M4 heat-set inserts | Each 5.6 mm bore runs 12 mm deep and then narrows to 4.8 mm. These are hole dimensions. Check the insert maker’s bore specification and test on scrap. The original insert size is unknown |
| Hex nut | 4 × M4 hex nuts | Pockets measure 7.2 mm across flats and 4 mm deep. Test seating and rod engagement before cutting all four rods |

With the back, spacer and front frame seated, the nominal distance from the rear face to the front rim is about 215 mm. A 215 mm rod must also engage the cap nut and rear fixing. **Dry-fit one rod first**, especially with hex nuts. Allow for the actual seated nut positions and thread engagement. Start with longer stock if necessary.

## Wiring

[Open the full-size wiring diagram](Diagrams/wiring.svg)

![ATX low-voltage wiring with fixed rails, XY-SK60 and parallel outputs, rocker and standby LED](Diagrams/wiring.svg)

Identify signals at the **motherboard end** of the correct ATX cable using the [Intel connector reference](https://www.intel.com/content/dam/www/public/us/en/documents/design-guides/resellers-power-supply-design-guide-changes.pdf#page=32) and your PSU documentation. The colours below are conventional. Verify the pinout even if wire colours match. [Modular PSU cables can differ between models](https://www.corsair.com/ww/en/explorer/diy-builder/power-supply-units/are-psu-cables-universal/).

| Source | Destination |
|---|---|
| ATX +12 V, usually yellow | Top orange socket and a separate feed to XY-SK60 IN+ |
| ATX +5 V, usually red | Middle orange socket |
| ATX +3.3 V, usually orange | Bottom orange socket |
| ATX COM, usually black | Single fixed black socket, converter IN−, rocker return and LED cathode |
| ATX PS_ON#, usually green | Other rocker terminal. Closing the switch connects PS_ON# to COM |
| ATX +5VSB, usually purple | 470 Ω resistor → LED anode. LED cathode → COM |
| XY-SK60 OUT+ | Centre red post and XT60 + |
| XY-SK60 OUT− | Centre black post and XT60 − |

Use the terminal markings on your module. Keep the adjustable return on OUT−. Do not add a jumper to ATX COM or assume the converter provides isolation. The XT60 and centre posts are live together when the converter output is enabled. Never feed a second source into either connector.

The [standby rail](https://www.intel.com/content/dam/www/public/us/en/documents/design-guides/resellers-power-supply-design-guide-changes.pdf#page=24) is active whenever the PSU receives AC. The reported LED wiring indicates standby power. If it only lights under load, recheck the actual circuit with power disconnected. An unlit LED does not prove that power is absent.

### Protection and limits

- The diagram records the original direct connections. The fixed rails bypass the XY-SK60 current limit. **Before use, protect each outgoing positive branch**, including the converter feed, near the source with a suitable DC fuse. Choose the rating for the weakest wire, connection and device in that path and the available fault current. See [circuit protection principles](https://www.bluesea.com/support/articles/95/Choosing_Circuit_Protection).
- Size shared returns for the total simultaneous current. Keep the unit unplugged if the conductor, connector, protection or cooling limits are unknown. Insulate unused leads individually and keep wires clear of the fan, rods and sharp edges.
- The supplied listing advertises 6–36 V input and 0.5–36 V adjustable output. This build uses the 12 V rail. The [SK60 module guide](https://telemetry2u.com/downloads/SK60_SK120_Power_Supply_User_Guide.pdf) covers several variants. Check your exact version. The finished unit has no verified continuous output rating.

## Assembly

1. **Test the fit.** With mains disconnected, check the printed parts against the PSU and front components. Check access to the rear inlet and switch. Seat the vents in their matching guides before closing the frame.
2. **Prepare the back.** For inserts, use the insert maker’s temperature and tool guidance. Seat each squarely in the empty printed part and let it cool. For hex nuts, press one nut flat into each rear pocket. Keep the threads clear.
3. **Mount the closed PSU.** Fit the four correct screws through the printed back. Check for full seating without excessive screw penetration. Do not obstruct ventilation.
4. **Populate the faceplate.** Fit the display, XT60 and bezel, posts, sockets, rocker and LED. Secure the bezel with the two self-tappers. Check that the component bodies and fasteners cannot touch adjacent terminals.
5. **Wire and inspect.** Follow the table and protection notes. Check polarity, terminal retention and insulation. Verify the front switch and confirm there are no unintended shorts between rails before applying power.
6. **Close the enclosure.** Fit the spacer, faceplate and front frame. Keep cables clear of the rod channels. Fit a cap nut to each rod and turn the nut to thread the rod into the rear fixing. Start all four by hand, then tighten evenly in a diagonal pattern. Stop if a nut spins, a rod bottoms out or plastic starts to bow.
7. **Fit the feet.** Dry-fit the smaller locating ends into the underside recesses. Let the shoulders sit against the case and glue all four at equal height. Confirm that the enclosure stands level and vents remain open.
8. **Check before use.** Only energise the closed unit with no load attached. Use a meter to verify the standby indicator behaviour, each fixed voltage against the single COM socket, and the polarity and voltage of both adjustable connectors. Start at a low setting and verify current limiting with a suitable test load before attaching equipment.

## Checks

The nine STL meshes and both 3MF colour parts passed closed-edge checks. OrcaSlicer 2.5.0-alpha sliced all ten files in a test profile. Both colour toolpaths appear in the last five layers of the 3MF. The two CAD colour bodies have zero overlapping volume.

CAD checks found clear rod paths and no solid interference between the frame, panels, spacer, bezel and reference PSU in all four back and faceplate combinations. The four glued feet need a dry fit. In the original assembly their shoulders sit about 0.3 mm inside the case, so use the shoulder as a stop. The revised models have been checked digitally only. Physical fit, the hex nut rod length, screw selection, cooling, electrical safety and performance remain unverified. No machine G-code is distributed.
