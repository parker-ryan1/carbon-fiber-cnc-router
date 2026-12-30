# Carbon fiber CNC router

![The router in its enclosure](images/carbon-fiber-cnc-router.png)

A benchtop router for cutting carbon plate, with resin-printed brackets. These files match the design saved on December 29, 2026:
https://claude.ai/artifact/3uBr3cpKiYbGDcdSmt8ch6

**Nothing here has been built or tested yet.** Strength, wiring and prices are estimates from the design, shop pages and manuals.

## Get these checked first

- **Electrician or other qualified person:** all of `wiring/`, the mains inlet and cord, the ground wires, and the finished box, before the first plug-in.
- **Mechanical engineer or experienced machine builder:** the door, latches, door lock, spindle clamp and the two button boxes.
- **Machine shop and welder:** their own drawings, against your real parts.

## Measure these before you print or order metal

| Measure | The design uses | It sets |
|---|---|---|
| Spindle body | 65 mm across, 197 mm long overall | Z slide and clamp cap |
| T8 screw nut | 22 mm flange, 10.2 mm body, holes on a 16 mm circle | Legs, X carriage, Z slide |
| KFL08 bearing | holes 36 mm apart, 12 mm deep | Legs, pods, end blocks, X carriage |
| Motor and coupler | 42.3 x 40 mm, 23 mm shaft; 18 x 25 mm | Legs, pods, X carriage |
| Rail and carriage holes | MGN12H, 20 x 20 mm | Legs, X carriage, Z slide |
| Heat cutout | holes 24 mm apart | Z slide |
| Sheet pan | 28.6 mm tall, no more than 30 | Pan clamps |
| Vacuum hose | 38 mm outside | Hose port |
| Button depth behind the panel | 66 mm or less | Both button boxes |
| Hinges, latches, lock and key | see the drawing | Door frame |
| Drive, controller and supplies | must fit a 406 x 406 x 203 mm box | Electronics box |

If one differs, change the design first, then make new files. Don't stretch a print to fit.

## Order to work in

1. Read `assembly_instructions.pdf` right through.
2. Have the wiring and the door design checked.
3. Buy from `shopping_list.csv`: spindle, rails, bearings, nuts, motors, latches, hinges, lock and heat cutout first. Measure them.
4. Print `printed_parts/plates/plate_1_foot_trial.stl`. Measure it, then print the rest.
5. Cut the bars, screws and sheets from `cut_list.csv`.
6. Send out `machined/` and `door_frame/`, with your measured sizes and real parts.
7. Assemble steps 1 to 47. Drill the door sheet from the welded frame.
8. Wire steps 48 to 56, then do `wiring/continuity_checklist.pdf` unplugged.
9. Set up the drive and controller, then do every test in steps 59 to 62 with no cutter, collet or collet nut fitted.
10. Only then fit a bit and cut.

## What each file is for

| File | Use |
|---|---|
| `assembly_instructions.pdf` | Every step, with pictures. Print this |
| `shopping_list.csv` | 137 lines with pack sizes, prices and links. Only the three shop-made parts have no link |
| `cut_list.csv` | Every bar, rail, screw, sheet and tube to cut |
| `printed_parts/plates/` | Nine print plates, turned and tilted. Add supports in your slicer |
| `printed_parts/parts/` | The same parts one by one. Each name says how many to make |
| `printed_parts/print_notes.md` | Settings, supports, wash and cure, sizes and weights |
| `machined/` | STEP files and drawings for the Z slide and spindle clamp cap |
| `door_frame/` | STEP file, weld and drill drawing, and tab outlines |
| `flat_parts/` | Drawings and DXF outlines for the sheets, cutting board, lock plate and straps |
| `flat_parts/drill_templates_full_size.pdf` | Paper templates. Print at 100% and check the scale bar |
| `step_reference/` | STEP files of the printed parts and the whole machine, for other CAD programs |
| `wiring/` | Wiring diagram, numbered wire list and meter checks |
| `controller/` | Controller settings, first-motion file and setup guide |

The DXF for the cutting board has only the 5.5 mm holes. Its counterbores are on the drawing. The cap's DXF is its end outline, for reference. The bars need no drilling, only threads in the ends listed in the cut list.

## Cost

About **$6,169** in the US before tax and shipping: $4,641 from prices seen on December 29, 2026, and $1,528 of estimates. The two machined parts and door frame are a $780 guess, so get a quote. The printer, tools and carbon plate are extra.

## Still open

- **Mains inlet and breaker:** the switched and fused inlet first listed carries only 10 A, so it's replaced by a plain 15 A inlet, a separate 2-pole 15 A UL 489 breaker and a 15 A cord. The breaker was on back order, with more due January 8, 2027. The breaker sits inside the box, so the plug is how you cut the power. Have the electrician check this change, and confirm that switching the neutral through one pole is allowed where you live.
- **Breaker and drive current:** in a hot box the breaker carries only 13.8 A at 50 C, or 12.6 A at 60 C. The drive's plate hasn't been seen. Two web pages give 13 and 13.6 A for a drive like it, and the two supplies add to that. The electrician should settle this before you buy the drive.
- **Spindle kit:** a search result called the listing out of stock.
- **Drive keypad:** it's inside the box and works only with the mains on, so only the qualified person may set the drive. The maker's sheet shows a keypad for remote mounting, but only for its 220 and 380 V models. Ask the seller whether it fits the 110 V one.
- **USB socket:** its cutout drawing couldn't be opened, so check the hole and the steel's thickness against it. It's rated IP67 only with its own locking cable, so keep the cap on when no cable is in.
- **End brackets:** on back order when seen, with more due January 4, 2027.
- **Door latches:** the Southco latch listed states 1.56 kN, but it's sold in the UK, and nobody has checked its bolt against the door's tab. A US choice, the Baer L32 stainless ($17.07 with its catch), has no locking catch or swinging bolt and needs a different tab. Choose the latch before the shop makes the frame.
- **Hinges:** the 2 x 2 in hinge listed has the drawn 1.5 mm leaf, but its own holes are small and their places aren't on the page. Drill it to 5.3 mm, and have the frame drilled to match.
- **Control supply (HDR-60-24):** it was on back order.
- **Blade fuses:** sellers list a 1,000 A breaking rating at 32 V DC for the 10 A one. Check the 2 A and 1 A ones on the data sheet.
- **Pump adapter:** the pump's page doesn't give its outlet size, so measure it before you buy the barbed reducer.
- **Cooling pump:** its flow is a rough estimate. It must return 1 L in 30 seconds or less.
- **Motor current:** sources disagree on the board's sense resistors. Stay at 0.5 A until you've read the marking on yours.
- **Collisions:** each axis, the door and each latch were swept on their own, and only the cutter meets the plate and board, as it should. Not every combined position was proven, so jog slowly the first time.

## Keep it away from children

Take the machine's key out after every use, and lock up resin, alcohol and the key.

## About this copy

The claude.ai design link above is private to the owner. The same design is in `3d-builds/` as plain text (Partdown), and in `carbon-fiber-cnc-router.step` for any CAD program.

## Licence

No licence has been chosen yet. You can view this, but copying or reusing it needs the owner's permission.
