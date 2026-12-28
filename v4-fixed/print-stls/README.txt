Homebase wallboard, center pod v4 (fixed)
Print pack for the Bambu Lab P1S (256 x 256 x 256 mm, enclosed, 0.4 mm nozzle, textured PEI plate)

This pack uses the v4 geometry reviewed and fixed by Caliper (center-pod-v4-fixed).
The fixes were adopted on Dec 28, 2026.

MEASURE THE HOTYEAH PANEL BEFORE PRINTING
The panel size used for these files is the Amazon listing size:
  355.1 mm wide x 210.1 mm high x 5.84 mm thick.
That thickness is unverified. The listing also does not say which edge has
the ports, the power button, or the OSD buttons. The frame has a generous
port window on the left and three button windows on the right, placed
approximately.

Measure width, height, and thickness, and note the port and button edges.
If the size differs from 355.1 x 210.1 x 5.84 mm, regenerate before printing:
  python make_v4_fixed.py --bed 256 --panel-w W --panel-h H --panel-d D
  (generator script not included in this repo)
and send the revised STLs to Caliper for pre-print review before printing.
If the ports or buttons are on a different edge, move those windows before
printing. Do not print the frame from these defaults until the panel is measured.

WHAT CHANGED FROM THE EARLIER v4 PACK
- Outer size 376.8 x 226.2 mm (was 369.8 x 219.2). Edge 9.84 mm, deepest point 31.84 mm.
- Frame border 15.5 mm outside the viewing opening, with a 1.6 mm 45-degree front chamfer.
  The panel pocket is straight-walled; the rear shell rim holds the panel back with felt pads.
- Rear crown 6.0 mm thick, with a 45-degree self-supporting flare from a flat 3.2 mm rim flange.
- Flush plate hangs the unit on a recessed 88 x 5.5 mm 45-degree French cleat (no hook pins).
- Service cover is exported flat, outer face down, standoffs up. Pi 5 holes are 2.2 mm pilots
  for M2.5 self-tapping screws.
- Cable channel is 240 mm per segment, with snap-fit retention.
- coupon-frame-corner is a real top-right corner of the frame (front lip, pocket, chamfer, insert bore).

MATERIALS
PETG HF: parts/frame-left.stl, parts/frame-right.stl, parts/rear-left.stl, parts/rear-right.stl,
         parts/service-cover.stl, parts/flush-plate.stl, parts/dovetail-key.stl.
PLA:     the four coupons and the 240 mm snap-fit cable channel (base and cover).

PETG HF SETTINGS (Bambu Lab P1S)
Drying:            mandatory, dry PETG HF at 65 C for 8 h before printing
Nozzle:            250 C
Plate:             textured PEI, 70 C
Max volumetric flow: 21 mm3/s
Aux fan:           0%
Brim:              5 mm on the large parts (frame halves, rear halves)
Layer height:      0.2 mm
Walls:             4
Infill:            20 to 25%
Seams:             slicer seams on the back

PLA SETTINGS
Use the Bambu PLA profile. On the P1S, leave the door and the lid open for PLA.

ORIENTATION (as exported)
Frame halves: front face down.
Rear halves: open face down, rim flange on the plate.
Service cover: flat outer face down, standoffs up.
Flush plate: plate face down, cleat up.
Dovetail keys: flat, no supports.
Cable channel base: open side up. Cable channel cover: flat cap down, snap legs up.
Supports only inside the rear cavity if a boss overhangs, never on the outer skin.

QUANTITIES
parts/frame-left.stl                 1
parts/frame-right.stl                1
parts/rear-left.stl                  1
parts/rear-right.stl                 1
parts/service-cover.stl              1
parts/flush-plate.stl                1
parts/dovetail-key.stl               2   (1 used + 1 spare)
parts/cable-channel-base-240mm.stl   ceil(drop_mm / 240)
parts/cable-channel-cover-240mm.stl  ceil(drop_mm / 240)

Cable channel: each base and each cover is 240 mm long.
Segments = ceil(drop_mm / 240), where drop_mm is the drop from the bottom of the
wallboard to the outlet. Print one base and one matching cover per segment.
Example: a 600 mm drop needs ceil(600 / 240) = 3 bases and 3 covers.
The outlet distance is not measured yet, so count the segments after measuring.

coupons/coupon-frame-corner.stl      1
coupons/coupon-insert-boss.stl       1
coupons/coupon-plate-hook.stl        1
coupons/coupon-dovetail-key.stl      1

Print the coupons first. Check that the panel corner sits in the frame corner
without being pressed, an M3 insert seats flush, the flush plate cleat drops into
the crown recess and locks when the unit is lowered, and the dovetail key slides
in without forcing. coupon-plate-hook.stl is the flush plate itself, kept under
its old coupon name.

The frame halves also use two alignment pins across the left/right seam, in the
top and bottom border. Those pins are not in this pack. A short piece of 3 mm
filament, or a 3 mm rod, fits the 3.2 mm holes.

This zip is the print files only. It does not include the assembled or exploded
reference models.
