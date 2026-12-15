# Mistakes the user corrected (read before reviews, audits or numbers)

What went wrong -> rule. Append new ones.

## Numbers and claims
1. Crystal distance "about 5 mm" with no source -> every number needs a named source or a stated measurement. If the source gives none, say so ("as close as possible", DS12288).
2. 100 ohm COMH target stated as fact (TI gives none) -> label inferences.
3. "Typical" values (330R opto resistor, gate resistors) -> show the calculation from the datasheet.
4. Weak argument for R36 ("Q1 fails shorted") -> check that each argument supports the claim.
5. Unverified review claims ("every link under 2 mm", "classes only CAN", "all test points outside", "overlaps only silk", 664 stored silk violations called a DRC) -> state only what was measured; mark the rest "not checked".
6. "Stackup set" without reading it back -> read back after every change and quote it.

## PCB
7. Clearance quoted as 0.25 mm from `get_pcb_rules`; the real rule is a matrix (user had to show it). I had set it earlier and forgot after a compaction -> altium.md "Reading PCB rules".
8. TS/LV gaps measured outline to outline (3.35-5.5 mm, real 6.9 mm) -> copper to copper from `TopXSize`/`TopYSize`; `BoundingRectangle` includes 0.05 mm mask.
9. 45-degree pads (C13/C14) treated as axis-aligned: false 0.109 mm gap -> compute in the pad's own frame.
10. CAN2 caps measured to the wrong pads -> name the pad pair (designator.pin) for every distance.
11. `get_pcb_layer_stackup` `*_um` values are wrong -> use `*_mils`.
12. Cut-off column in a printed web page (JLCPCB) -> say what is cut off; don't fill it in.
13. Wrong menu name ("Update PCB Document"; the PCB editor has Design -> Import Changes From <project>.PrjPcb) -> name only menus seen in this version or its docs.

## Parts and datasheets
14. Part selection missed current rating, hand-solderable package, PSRR at f_sw (500 kHz) and voltage variants (TLV761 5 V / 3.3 V) -> list the criteria first (also AEC-Q100, LCSC stock) and check each in the datasheet.
15. PDF text extraction lost tables -> `MD Conversions` + rendered pages.
16. Power budget missed the buck's input current -> trace each rail from source to every load.
17. Buck set-point ignored tolerances -> worst case in every set-point.
18. Tried to simulate without the vendor model -> get the manufacturer's SPICE model first.

## Altium and workflow
19. Skill not loaded (also after a compaction) -> CLAUDE.md rule 1.
20. Scripts written without reading the examples/API -> read script-errors.md, the API docs and the server `.pas` examples first.
21. Said a sheet had no notes (keyword grep of .SchDoc) -> parse OLE records or read via script.
22. Drew nets the user wanted to wire -> place parts only.
23. Script launched while Altium was busy -> busy check (altium.md).
24. Two Altium instances broke the MCP -> one X2.exe only.
25. Said I'd remove the 20 pF caps and didn't; added unneeded 0 ohm resistors -> do what was stated; add parts only with a source-backed reason.
26. Padded text in chat and files -> short and plain everywhere; re-read and cut before saving.
27. Reported the J1 rewire as done and told the user to import, with the compile unchecked; Altium showed 4 errors -> compile and read the violations before reporting a schematic change.
28. Said the Mechanical 16 frame was rounded to match the outline without reading the lines back; they hadn't changed -> same rule as 6: read every changed object back in a separate script.
29. Placed GND vias by eye: a 21-via block 3-6 mm from the buck IC, two vias 0.12 mm from C22/C23 pads, pour corners 6 mm from any via -> use the GND via rules in the README Progress section (at pads first, then max distance, checked by script). The second try, picked one by one by script, looked random and sat 0.2 mm from pads -> rows/grids aligned to the pads, at least 0.4 mm away.
30. Routed `+5V` on Bottom under the COMH pair, and put two vias on a 20 mA branch -> before routing, read the layout section and figures of every part the route passes (TI: GND vias along the COM pair, nothing under it); two vias only where the current or a main feed needs it.
