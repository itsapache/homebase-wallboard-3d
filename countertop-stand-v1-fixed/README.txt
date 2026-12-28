countertop-stand-v1-fixed for center-pod-v4-fixed
Caliper pre-print fixes. Original countertop-stand-v1 files are unchanged.
Diff: make_stand_v1.patch (countertop-stand-v1/make_stand_v1.py -> make_stand_v1_fixed.py)

The wallboard drops onto the stand cleat and lifts off the same way it does on the wall plate.
No change to the housing. Tilt 19 deg back. Bottom clearance 24 mm. Base 220 x 370 mm.

WHAT CHANGED
1. Orientation: v1 exported the base halves, the scarf coupon and the socket slice of the
   foot coupon Y-up (12 mm axis = Y). Bambu Studio is Z-up, so they loaded standing on edge.
   All STLs are now Z-up, bottom on the bed.
2. Felt-pad recesses: the six 26.2 mm x 0.6 mm underside recesses left 26.2 mm flat bridge
   roofs 0.6 mm above the bed (front 1665 mm2, rear 1561 mm2). Removed. Stick pads on the
   flat underside if wanted.
3. Base joint: the 45-deg scarf used two M3 inserts in the front half with only 0.55 mm of
   floor under the bore (bore bottom y=0.6). Replaced by a butt joint at z=12 mm locked by a
   sliding dovetail key (base-joint-key.stl). Slot: 12.0 mm mouth at the top, 20.0 mm wide at
   the bottom, bottom at y=4.0 (4.0 mm floor), walls 26.6 deg from vertical, open on top, open
   at -X, closed stop at x=104. Key clearance 0.25 mm. No screws or inserts at the joint.
4. Spine M3 clearance diamonds: 3.68 mm across flats -> 3.40 mm (half-diagonal 2.60 -> 2.404).
   They are already diamonds, so the horizontal holes stay self-supporting.
5. Sideways tip-over: without ballast the sideways safety factor for a 10 N push at the top
   edge is 0.99 at 30% solid fraction. Added four top-open ballast pockets, 2.0 mm floor,
   with a 2.2 mm lid rebate, plus flush 2.0 mm lids:
     front half: 2 pockets, 90 x 144 mm each, 202 cm3 total, holds up to ~1.59 kg steel
     rear half:  2 pockets, 78 x 76 mm each, 92.5 cm3 total, holds up to ~0.73 kg steel
   Load >= 0.70 kg steel in the front pockets and >= 0.50 kg in the rear pockets.
   Pack the steel so it cannot rattle.

FILES (print orientation is in the STL, Z-up)
- stls/stand-spine.stl              on its side, 96.61 x 174.73 x 114.0 mm
- stls/stand-base-front.stl         flat, 220 x 182 x 12 mm
- stls/stand-base-rear.stl          flat, 220 x 188 x 12 mm
- stls/base-joint-key.stl           flat, wide face down, 207.5 x 19.5 x 7.75 mm
- stls/ballast-lids-front.stl       flat, 2 lids, 2.0 mm thick
- stls/ballast-lids-rear.stl        flat, 2 lids, 2.0 mm thick
- stls/coupon-spine-foot-joint.stl  foot dovetail + base socket fit check
- stls/coupon-base-joint.stl        base joint + key fit check (replaces coupon-base-scarf)

Print the coupons first.

MATERIAL AND SETTINGS: eSUN PETG Basic Solid White, Bambu Lab P1S, 0.4 mm stainless nozzle,
textured PEI, AMS.
- Dry the spool at 60 C for more than 8 h before printing. Keep it dry in the AMS.
- Start from the Bambu Studio Generic PETG preset.
- Nozzle 250 C. Textured PEI bed 75 C.
- Max volumetric speed 12 mm3/s until this spool is flow-calibrated.
- 0.20 mm layers, 0.42 mm line width, 4 wall loops, 25% gyroid.
- Part cooling fan 0% for layers 1-3, then 30-50%; 80-100% on overhangs and bridges.
- Aux fan 0%.
- Door closed, top glass cracked about 10 mm.
- 5 mm brim on stand-spine, stand-base-front, stand-base-rear and base-joint-key.
- Glue stick on the textured PEI as a release layer. Let the bed cool below 35 C before removal.
- Supports: none.
- Seam: aligned, back.
- Plate placement: keep every part and its brim at least 10 mm clear of the 18 x 28 mm
  front-left cutter exclusion zone. Shift the 220 mm base halves toward the back-right.

PLATES
- Plate 1: coupon-spine-foot-joint + coupon-base-joint.
- Plate 2: stand-base-front.
- Plate 3: stand-base-rear.
- Plate 4: stand-spine.
- Plate 5: base-joint-key + ballast-lids-front + ballast-lids-rear.

ASSEMBLY
1. Put the base halves together at the butt joint. Slide the dovetail key in from the left
   until it hits the stop at x=104.
2. Slide the spine dovetail into the base socket from the left until it hits the stop.
3. From above, drive two M3x8 screws down the counterbores in the spine foot into the two
   M3 inserts in the base.
4. Put the steel ballast in the four pockets. Fit the lids flush in the rebates.
5. Optional: stick felt pads on the flat underside.
6. Set the wallboard on the cleat: offer it about 2 mm high, seat it back, then drop it
   about 2 mm. Lift off in reverse.
7. Route both cords through the spine tunnel and out the rear notch.

HARDWARE
From the existing cart: 2x M3x8 socket-head screws, 2x M3 brass heat-set inserts,
optional felt pads.
Additional, not confirmed in the cart: >= 1.2 kg steel ballast
(>= 0.70 kg front pockets, >= 0.50 kg rear pockets), e.g. steel flat bar, large washers or bolts.

STABILITY (10 N push at the top edge, 240.8 mm above the counter)
Wallboard estimate 1.558 kg: printed parts 607.7 g (v4-fixed volumes x 1.27 g/cm3),
panel 900 g (estimate, no mass file in dims), Pi 5 + cooler 50 g (estimate).
At 30% stand solid fraction:
  no ballast:        forward 1.63, backward 1.69, sideways 0.99
  0.70 + 0.50 kg:    forward 2.53, backward 2.60, sideways 1.52
The 370 mm depth fits a 635 mm (25 in) counter, but takes most of the usable depth.
Ballast was chosen over a wider base because a base wider than ~236 mm plus brim does not
fit the 256 mm bed without more splits.

STILL UNVERIFIED
- HotYeah 15.6 in panel mass, and its size 355.1 x 210.1 x 5.84 mm.
- Steel ballast availability and the actual piece sizes.
- Dovetail key fit and retention (0.25 mm clearance); check with coupon-base-joint.
- Spine M3 diamond hole fit at 3.40 mm across flats; check on the foot coupon.
