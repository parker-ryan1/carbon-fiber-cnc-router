# Print notes for the Phrozen Sonic Mega 8K V2

Estimates from the design. Nothing here has been printed yet.

- Build volume: 330 x 185 x 400 mm. Every plate below fits with at least 5 mm to spare on each side and at the top, before supports. Supports add a few mm more, so check in your slicer.
- `plates/` holds nine ready plates. `parts/` holds each part alone, and its name says how many to make.
- Both sets are already turned and tilted, but have NO supports. Raise them about 5 mm and add supports in your slicer (Chitubox, Lychee or Phrozen's own).
- All sizes are mm. If a part comes in 25 times too small, your slicer read it as inches.

## Settings to start from

- Tough or rigid engineering resin, 405 nm. Start from its maker's profile for this printer, and run an exposure test first.
- 0.05 mm layers, solid. Never hollow these parts: the strength checks assumed solid resin.
- Heavy supports for the legs and X carriage, with a slow lift. One leg weighs about 1 kg and hangs from its supports.
- Keep supports off faces that touch metal. The table says how each part stands.
- No anti-shrink scaling at first. Print the foot, measure it, and set the scale from that.

## Wash and cure

1. Wash twice in alcohol, 3 minutes each, and flush every hole. Dry fully.
2. Cure 15 minutes a side, or as the resin maker says. Legs: 30 minutes a side.
3. Turn a 3.4 mm bit by hand through each M3 hole, and 5.5 mm through each M5 hole.
4. Test every brass insert in its hole before you add epoxy.

Wear nitrile gloves and glasses, and air the room. Alcohol vapor catches fire: no flames, sparks or heaters nearby. Cure waste resin solid before you bin it. Keep resin and alcohol locked away from children.

## Plates

Print plate 1 first. Measure it: 48 x 48 x 14 mm as designed.

| Plate | Holds | Size on the plate, mm | Height | Layers at 0.05 | Resin, without supports |
|---|---|---|---|---|---|
| plate_1_foot_trial | 1 foot | 48 x 21.1 | 47.3 | 946 | 0.02 L |
| plate_2_leg_right | 1 leg right | 136.7 x 107 | 214 | 4,280 | 0.81 L |
| plate_3_leg_left | 1 leg left | 138.2 x 98.7 | 219.7 | 4,394 | 0.81 L |
| plate_4_x_carriage | 1 x carriage | 173 x 103.5 | 228.1 | 4,562 | 0.60 L |
| plate_5_y_drive | 1 y motor pod right, 1 y motor pod left, 1 y end block right, 1 y end block left | 286.8 x 105.1 | 111.4 | 2,228 | 0.29 L |
| plate_6_gussets | 3 top corner gusset | 304.5 x 86.5 | 47.3 | 946 | 0.27 L |
| plate_7_gusset_feet_clamps | 1 top corner gusset, 3 foot, 4 pan clamp | 312.6 x 115.6 | 52.5 | 1,050 | 0.25 L |
| plate_8_boxes | 1 stop button box, 1 control button box | 274.1 x 101.5 | 107.4 | 2,148 | 0.22 L |
| plate_9_port_handle | 1 hose and cable port, 1 door handle | 236.7 x 80.1 | 132.6 | 2,652 | 0.13 L |

All parts together weigh about 4.1 kg. Buy about a third more for supports, tests and failures: the shopping list has six 1 kg bottles.

## Parts

| Part | Make | Part size, mm | How it stands | Weight each |
|---|---|---|---|---|
| leg right | 1 | 72 x 148 x 186 | Stand it on its top. Rail, beam and bearing seats stay clear of supports | 975 g |
| leg left | 1 | 72 x 148 x 186 | As the right leg | 975 g |
| x carriage | 1 | 104 x 96 x 222 | Stand it on its low end. Keep supports off the front and back faces | 718 g |
| y motor pod right | 1 | 52 x 103 x 69 | Stand it on its underside | 129 g |
| y motor pod left | 1 | 52 x 103 x 69 | Stand it on its underside | 129 g |
| y end block right | 1 | 50 x 18 x 46 | Stand it on its underside. Keep the front and back clean | 44 g |
| y end block left | 1 | 50 x 18 x 46 | As the right one | 44 g |
| top corner gusset | 4 | 68 x 68 x 68 | On its slanted side, so the bar faces stay clean | 109 g |
| foot | 4 | 48 x 48 x 14 | On its side | 25 g |
| pan clamp | 4 | 36 x 35 x 35.2 | On its side, so the hook and base stay clean | 30 g |
| door handle | 1 | 24 x 36 x 116 | On one end, so the grip stays smooth | 57 g |
| hose and cable port | 1 | 139 x 45 x 122 | On one long edge, so the sealing face stays clean | 104 g |
| stop button box | 1 | 92 x 90 x 52.5 | On its underside | 102 g |
| control button box | 1 | 162 x 90 x 52.5 | On its underside | 166 g |

## Measure before you print the big parts

These sizes came from shop pages and vary by maker:

- Spindle body: 65 mm across, 197 mm long overall. (This sets the two metal parts, not the prints.)
- T8 nut: 22 mm flange, 10.2 mm body, four holes on a 16 mm circle. It sets the legs and the X carriage.
- KFL08 bearing: holes 36 mm apart, 12 mm deep.
- Motor: 42.3 mm square, 40 mm long, shaft 23 mm.
- Coupler: 18 mm across, 25 mm long.
- Pan: 28.6 mm tall. It sets the pan clamps. Get another pan if yours is over 30 mm.
- Vacuum hose: 38 mm across the outside. It sets the hose port.
- Buttons: no deeper than about 66 mm behind the panel. They set the two button boxes.
- Brass inserts: 6.8 mm holes.

If one differs, ask for the design to be changed, then print the new files.
