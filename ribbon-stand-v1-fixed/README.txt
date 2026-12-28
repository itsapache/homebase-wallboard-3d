CURVED RIBBON COUNTERTOP STAND: ribbon-stand-v1-fixed
A printable curved-ribbon countertop stand for the center-pod-v4-fixed Homebase wallboard.
Caliper reviewed the original ribbon stand and fixed the joints, screws, and insert holes.
Dylan chose the long rear heel, which runs back to z=216 mm. The stand is 300 mm wide and
352 mm deep. The wallboard hangs on the same 45-degree cleat, tilts back 19 degrees, and
sits 24 mm above the counter.

BALLAST IS MANDATORY: 1.10 kg of steel, 0.55 kg in each front pocket.
Without it, the stand can tip much more easily, especially sideways or forward.
Print the three coupons first and check the fits before printing the full parts.

FILES
- stls/: 11 printable parts and 3 coupons, already in print orientation (print one of each).
- reference/: 1:1 assembled, exploded, and stand-only models. For viewing only; do not print these.
- renders/: 1920 x 1080 preview images.

PLATES (print in this order)
1. coupon-base-joint + coupon-cleat-engagement + coupon-insert-boss
2. base-front-left
3. base-front-right
4. base-rear-left
5. base-rear-right
6. ribbon-core
7. ribbon-cheek-left + ribbon-cheek-right
8. key-front + key-rear + ballast-lid-left + ballast-lid-right

PRINT SETTINGS: eSUN PETG Basic Solid White, Bambu Lab P1S, 0.4 mm stainless nozzle, textured PEI
- Dry the spool at 60 C for more than 8 h first, and keep it dry in the AMS.
- Start from the Bambu Studio Generic PETG preset. Nozzle 250 C, textured PEI bed 75 C,
  max volumetric speed 12 mm3/s until the spool is flow-calibrated.
- 0.20 mm layers, 0.42 mm line width, 4 walls, 25% gyroid.
- Part fan 0% for layers 1-3, then 30-50%, and 80-100% on overhangs and bridges.
  Aux fan 0%. Front door closed, top glass cracked about 10 mm.
- 5 mm brim on the base halves, ribbon core, cheeks, and keys. Seam aligned, on the back.
- Glue stick on the textured PEI as a release layer; let the bed cool below 35 C before removing parts.
- Front base halves: supports under the tenon undersides only. Each area is 252 mm2, 3.25 mm above the bed.
- All base halves: 5 mm brim with a 0.15 mm gap. The key slot roofs are bridges of about 16 mm;
  use 80-100% fan on bridges.
- Keys: 6 walls and 40% gyroid.
- Insert holes: 4.0 mm pilot; use 4.2 mm if your inserts need it.
- Keep every part and its brim at least 10 mm clear of the front-left cutter zone (18 x 28 mm).
- The bridges and supports have not been sliced yet; check the preview in the slicer.

ESTIMATE
About 1246 g of filament and roughly 58 h of printing. Not sliced.
With 1.10 kg of ballast, at a conservative 30% solid fraction, safety factors against a 10 N push:
  1.25 kg wallboard:  forward 1.52, backward 2.91, sideways 1.74
  1.558 kg wallboard: forward 1.69, backward 3.18, sideways 1.91
Panel mass is an estimate.

==================== CALIPER'S REVIEW AND ASSEMBLY NOTES ====================

ribbon-stand-v1-fixed for center-pod-v4-fixed
Caliper pre-print fixes. Original ribbon-stand-v1 files are unchanged.
Diff: make_ribbon_stand_v1.patch (ribbon-stand-v1/make_ribbon_stand_v1.py -> make_ribbon_stand_v1_fixed.py)
Verdict on v1: FIX FIRST. Fixed set: printable after coupons pass.

Unchanged: rear heel to z=216, footprint 300 x 352 x 184.5 mm, tilt 19 deg, bottom clearance 24 mm,
exact v4-fixed 45-deg cleat, side splits at x=+/-58, 1.10 kg front ballast.

WHAT CHANGED
1. Front/rear dovetails (x=+/-62) were open at the bottom (tenon and socket from y=0) and closed by a
   top skin at y=20.25-25.4. The front base dropped straight out when the stand was lifted.
   Now: rear socket has a 3.0 mm floor, socket opens through the deck, tenon runs y=3.25 to 23.5.
   Front base drops in from above and cannot drop out. Two dovetail outlines show on the deck at the joint.
2. Front left/right key had no stop: slot ran out through the front nose, key slid out forward.
   Now: front slot closed at z=-128.6 (front stop), open at the front/rear joint face z=10.
   Front key 137.5 mm long (z=-128 to 9.5), inserted from the joint face before the rear base is fitted.
   Rear slot now opens at the joint face too; rear key 129.5 mm (z=10.5 to 140), stop at z=141.
3. Left/right key slots were open trenches through the deck (key top y=15.5, deck y=19-28).
   Now roofed at y=15.75 (0.25 mm over the key). Deck seam gone. Roof is a ~16 mm bridge at print z=15.75.
4. M3x8 engagement: counterbore roof was y=22, leaving 6.0 mm of base above it, so only ~2.0 mm of
   screw entered the insert. Counterbore roof now y=24.0, grip 3.95 mm, engagement ~4.05 mm.
5. Insert holes were 5.6 mm deep from the y=28 foot face; a 5.7 mm M3 insert cannot seat.
   Now 6.8 mm deep (top y=34.8). Cheek minimum wall beside the hole 1.85 mm; core 5.2 mm.
6. Insert-boss coupon: insert hole was a sealed cavity (y=4.4-10.2), the negative shell trimesh counted
   as a 2nd component. Now an open 6.8 mm blind hole from the top. Diamond clearance was blind to y=10.2;
   now through. Coupon is one solid, one shell.
7. report.json: components now from Manifold decompose; added trimesh_shells, fits_256, bed_contact_mm2.

ASSEMBLY
1. Fit the front base halves. Slide key-front in from the rear joint face until it hits the front stop.
2. Fit the rear base halves. Slide key-rear in from the front joint face until it hits the rear stop.
3. Lower the front base onto the rear base from above; the two dovetails drop into the floored sockets.
4. Slide the ribbon-core rail into the rear base from the left until it stops.
5. From below, 2x M3x8 through the rear base into the core inserts.
6. Set each cheek against the core side; from below, 1x M3x8 into the cheek insert.
7. 0.55 kg steel in each front pocket, lids flush. Optional felt pads on the flat underside.
8. Seat the wallboard on the cleat: offer ~2 mm high, seat back, drop.

PLATES
1. coupon-base-joint + coupon-cleat-engagement + coupon-insert-boss
2. base-front-left
3. base-front-right
4. base-rear-left
5. base-rear-right
6. ribbon-core
7. ribbon-cheek-left + ribbon-cheek-right
8. key-front + key-rear + ballast-lid-left + ballast-lid-right
Keep every part and its 5 mm brim >= 10 mm clear of the front-left cutter zone (18 x 28 mm).

HARDWARE
4x M3x8 socket-head screws, 4x M3 heat-set inserts (5.7 mm long, 4.0 mm pilot nominal),
1.10 kg steel ballast (0.55 kg per front pocket). Ballast is mandatory.
