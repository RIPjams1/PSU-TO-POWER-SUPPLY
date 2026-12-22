# Assembly and checks

[Back to the README](README.md) · [Parts list](README.md#parts-list) · [Wiring diagram](Diagrams/wiring.svg)

## Protection and limits

- Unplug the mains lead before wiring. The front switch leaves standby power active. Work only on the external low-voltage harness. Keep the PSU closed and leave its mains wiring untouched.
- The diagram records the original direct connections. The fixed rails bypass the XY-SK60 current limit. **Before use, protect each outgoing positive branch**, including the converter feed, near the source with a suitable DC fuse. Choose the rating for the weakest wire, connection and device in that path and the available fault current. See [circuit protection principles](https://www.bluesea.com/support/articles/95/Choosing_Circuit_Protection).
- Size shared returns for the total simultaneous current. Keep the unit unplugged if the conductor, connector, protection or cooling limits are unknown. Insulate unused leads individually and keep wires clear of the fan, rods and sharp edges.
- The supplied listing advertises 6–36 V input and 0.5–36 V adjustable output. This build uses the 12 V rail. The [SK60 module guide](https://telemetry2u.com/downloads/SK60_SK120_Power_Supply_User_Guide.pdf) covers several variants. Check your exact version. The finished unit has no verified continuous output rating.

## Assembly

1. **Test the fit.** With mains disconnected, check the printed parts against the PSU and front components. Check access to the rear inlet and switch. Seat the vents in their matching guides before closing the frame.
2. **Prepare the back.** For inserts, use the insert maker’s temperature and tool guidance. Seat each squarely in the empty printed part and let it cool. For hex nuts, press one nut flat into each rear pocket. Keep the threads clear.
3. **Mount the closed PSU.** Fit the four correct screws through the printed back. Check for full seating without excessive screw penetration. Do not obstruct ventilation.
4. **Populate the faceplate.** Fit the display, XT60 and bezel, posts, sockets, rocker and LED. Secure the bezel with the two self-tappers. Check that the component bodies and fasteners cannot touch adjacent terminals.
5. **Wire and inspect.** Follow the [wiring table](README.md#wiring) and [protection notes](#protection-and-limits). Check polarity, terminal retention and insulation. Verify the front switch and confirm there are no unintended shorts between rails before applying power.
6. **Close the enclosure.** Fit the spacer, faceplate and front frame. Keep cables clear of the rod channels. Fit a cap nut to each rod and turn the nut to thread the rod into the rear fixing. Start all four by hand, then tighten evenly in a diagonal pattern. Stop if a nut spins, a rod bottoms out or plastic starts to bow.
7. **Fit the feet.** Dry-fit the smaller locating ends into the underside recesses. Let the shoulders sit against the case and glue all four at equal height. Confirm that the enclosure stands level and vents remain open.
8. **Check before use.** Only energise the closed unit with no load attached. Use a meter to verify the standby indicator behaviour, each fixed voltage against the single COM socket, and the polarity and voltage of both adjustable connectors. Start at a low setting and verify current limiting with a suitable test load before attaching equipment.

## Checks

The nine STL meshes and both 3MF colour parts passed closed-edge checks. OrcaSlicer 2.5.0-alpha sliced all ten files in a test profile. Both colour toolpaths appear in the last five layers of the 3MF. The two CAD colour bodies have zero overlapping volume.

CAD checks found clear rod paths and no solid interference between the frame, panels, spacer, bezel and reference PSU in all four back and faceplate combinations. The four glued feet need a dry fit. In the original assembly their shoulders sit about 0.3 mm inside the case, so use the shoulder as a stop. The revised models have been checked digitally only. Physical fit, the hex nut rod length, screw selection, cooling, electrical safety and performance remain unverified. No machine G-code is distributed.
