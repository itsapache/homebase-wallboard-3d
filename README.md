# Homebase wallboard 3D models

3D-printable wall mount for a 15.6-inch Homebase wall display. The enclosure holds a Raspberry Pi 5 hidden behind the screen and mounts flush to the wall. Every part fits the Bambu Lab P1S (256 x 256 x 256 mm bed).

Current revision: **v4-fixed** (reviewed and fixed for printability). Measure the display panel before printing; see [print-stls/README.txt](v4-fixed/print-stls/README.txt).

## Open in 3D (no download)

These links open the model in [Online 3D Viewer](https://3dviewer.net) in any browser, including on a phone.

**Reference models (wallboard only, no cable channel)**

- [Assembled wallboard (.glb, colored)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/v4-fixed/reference/wallboard-v4-assembly-reference.glb)
- [Exploded / blown-apart wallboard (.glb, colored)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/v4-fixed/reference/wallboard-v4-exploded-reference.glb)
- [Assembled wallboard (.stl)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/v4-fixed/reference/wallboard-v4-assembly-reference.stl)
- [Exploded / blown-apart wallboard (.stl)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/v4-fixed/reference/wallboard-v4-exploded-reference.stl)

**Key printable parts**

- [frame-left.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/v4-fixed/print-stls/parts/frame-left.stl)
- [rear-left.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/v4-fixed/print-stls/parts/rear-left.stl)
- [service-cover.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/v4-fixed/print-stls/parts/service-cover.stl)
- [flush-plate.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/v4-fixed/print-stls/parts/flush-plate.stl)

## Renders

| Front 3/4 | Side profile |
|---|---|
| ![Front 3/4 view](v4-fixed/renders/wallboard-v4-front-3-4.png) | ![Side profile](v4-fixed/renders/wallboard-v4-side-profile.png) |

| Rear 3/4 | Exploded |
|---|---|
| ![Rear 3/4 view](v4-fixed/renders/wallboard-v4-rear-3-4.png) | ![Exploded view](v4-fixed/renders/wallboard-v4-exploded.png) |

## Files

- `v4-fixed/reference/`: assembled and exploded reference models (.glb colored, .stl)
- `v4-fixed/print-stls/parts/`: 9 printable parts
- `v4-fixed/print-stls/coupons/`: 4 fit-check coupons (print these first)
- `v4-fixed/print-stls/README.txt`: full print settings, orientation, and quantities
- `v4-fixed/renders/`: 1080p preview images

## P1S print settings (summary)

- **PETG HF** for the frame, rear shell, service cover, flush plate, and dovetail keys. Dry at 65 C for 8 h first. Nozzle 250 C, textured PEI plate 70 C, max volumetric flow 21 mm3/s, aux fan 0%, 5 mm brim on the large parts.
- **PLA** for the coupons and the 240 mm snap-fit cable channel. Leave the door and lid open.
- 0.2 mm layers, 4 walls, 20-25% infill, seams on the back.

**Measure the panel before printing.** The files assume 355.1 x 210.1 x 5.84 mm, and the thickness and port/button positions are unverified.


---

# Countertop stand option: countertop-stand-v1-fixed

A printable countertop stand for the same v4-fixed wallboard. It uses the same 45-degree French cleat as the wall plate, so the wallboard drops on and lifts off the same way, with no change to the housing. The screen tilts 19 degrees back, and the bottom edge sits 24 mm above the counter so cords can pass and spills stay clear. The base is 220 x 370 mm, split into front and rear halves that lock together with a sliding dovetail key.

**Ballast is required.** Put at least 1.2 kg of steel in the base pockets: at least 0.70 kg in the two front pockets and at least 0.50 kg in the two rear pockets (steel flat bar, large washers, or bolts). Pack it so it cannot rattle. Without ballast, a firm sideways push at the top edge of the screen can tip the stand.

**Hardware:** 2x M3x8 socket-head screws and 2x M3 brass heat-set inserts (spine to base). Optional felt or non-slip pads can be stuck on the flat underside.

## Open the stand in 3D (no download)

**Reference models**

- [Wallboard on stand, assembled (.glb, colored)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/reference/wallboard-v4-stand-assembled.glb)
- [Wallboard on stand, exploded (.glb, colored)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/reference/wallboard-v4-stand-exploded.glb)
- [Stand only, assembled (.glb, colored)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/reference/stand-only-reference.glb)
- [Wallboard on stand, assembled (.stl)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/reference/wallboard-v4-stand-assembled.stl)
- [Wallboard on stand, exploded (.stl)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/reference/wallboard-v4-stand-exploded.stl)
- [Stand only, assembled (.stl)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/reference/stand-only-reference.stl)

**Printable parts**

- [stand-spine.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/stls/stand-spine.stl), spine with the cleat, printed on its side
- [stand-base-front.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/stls/stand-base-front.stl), front base half with two ballast pockets
- [stand-base-rear.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/stls/stand-base-rear.stl), rear base half with two ballast pockets and the cable exit
- [base-joint-key.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/stls/base-joint-key.stl), sliding dovetail key that locks the base halves
- [ballast-lids-front.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/stls/ballast-lids-front.stl), two flush lids for the front pockets
- [ballast-lids-rear.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/stls/ballast-lids-rear.stl), two flush lids for the rear pockets

**Test coupons (print these first)**

- [coupon-spine-foot-joint.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/stls/coupon-spine-foot-joint.stl), spine foot dovetail and base socket fit
- [coupon-base-joint.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/countertop-stand-v1-fixed/stls/coupon-base-joint.stl), base joint and dovetail key fit

## Stand renders

| Front 3/4 | Side profile |
|---|---|
| ![Stand front 3/4 view](countertop-stand-v1-fixed/renders/stand-front-3-4.png) | ![Stand side profile](countertop-stand-v1-fixed/renders/stand-side-profile.png) |

| Rear 3/4 | Exploded |
|---|---|
| ![Stand rear 3/4 view](countertop-stand-v1-fixed/renders/stand-rear-3-4.png) | ![Stand exploded view](countertop-stand-v1-fixed/renders/stand-exploded.png) |

## Stand files

- `countertop-stand-v1-fixed/reference/`: assembled, exploded, and stand-only reference models (.glb colored, .stl)
- `countertop-stand-v1-fixed/stls/`: 6 printable parts and 2 fit-check coupons, already in print orientation
- `countertop-stand-v1-fixed/renders/`: 1080p preview images
- `countertop-stand-v1-fixed/README.txt`: full print settings, plate layout, and assembly steps

## Stand print settings (eSUN PETG Basic Solid White, Bambu Lab P1S)

- Dry the spool at 60 C for more than 8 h first, and keep it dry in the AMS.
- Start from the Bambu Studio Generic PETG preset. Nozzle 250 C, textured PEI bed 75 C, max volumetric speed 12 mm3/s until the spool is flow-calibrated.
- 0.20 mm layers, 0.42 mm line width, 4 walls, 25% gyroid (40% on the base halves adds a little margin).
- Part fan 0% for layers 1-3, then 30-50%, and 80-100% on overhangs and bridges. Aux fan 0%. Front door closed, top glass cracked about 10 mm.
- 5 mm brim on the spine, both base halves, and the key. Glue stick on the textured PEI as a release layer, and let the bed cool below 35 C before removing parts. No supports. Seam aligned, on the back.
- Keep every part and its brim at least 10 mm clear of the front-left cutter exclusion zone; shift the 220 mm base halves toward the back-right.

---

# Curved ribbon stand option: ribbon-stand-v1-fixed

A printable countertop stand for the same v4-fixed wallboard, shaped as one curved ribbon with the long rear heel that Dylan chose. Reviewed and fixed for printing by Caliper. It uses the same 45-degree French cleat, tilts the screen 19 degrees back, and keeps the bottom edge 24 mm above the counter. The stand is 300 mm wide, 352 mm deep, and 184.5 mm high.

**Ballast is mandatory.** Put 1.10 kg of steel in the two front pockets, 0.55 kg in each, and pack it so it cannot rattle.

**Print the three coupons first** and check the fits before printing the full parts.

**Hardware:** 4x M3x8 socket-head screws and 4x M3 heat-set inserts (5.7 mm long, 4.0 mm pilot nominal). Optional felt pads can be stuck on the flat underside.

## Open the ribbon stand in 3D (no download)

**Reference models**

- [Wallboard on ribbon stand, assembled (.glb, colored)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/reference/wallboard-on-ribbon-assembled.glb)
- [Wallboard on ribbon stand, exploded (.glb, colored)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/reference/ribbon-exploded.glb)
- [Ribbon stand only, assembled (.glb, colored)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/reference/ribbon-stand-only.glb)
- [Wallboard on ribbon stand, assembled (.stl)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/reference/wallboard-on-ribbon-assembled.stl)
- [Wallboard on ribbon stand, exploded (.stl)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/reference/ribbon-exploded.stl)
- [Ribbon stand only, assembled (.stl)](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/reference/ribbon-stand-only.stl)

**Printable parts**

- [ribbon-core.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/ribbon-core.stl), center of the curved ribbon, with the cleat, printed on its side
- [ribbon-cheek-left.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/ribbon-cheek-left.stl), left side of the ribbon, printed on its inner face
- [ribbon-cheek-right.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/ribbon-cheek-right.stl), right side of the ribbon, printed on its inner face
- [base-front-left.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/base-front-left.stl), front left base with a ballast pocket
- [base-front-right.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/base-front-right.stl), front right base with a ballast pocket
- [base-rear-left.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/base-rear-left.stl), rear left base with half of the long heel
- [base-rear-right.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/base-rear-right.stl), rear right base with half of the long heel
- [key-front.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/key-front.stl), dovetail key joining the two front base halves
- [key-rear.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/key-rear.stl), dovetail key joining the two rear base halves
- [ballast-lid-left.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/ballast-lid-left.stl), flush lid for the left ballast pocket
- [ballast-lid-right.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/ballast-lid-right.stl), flush lid for the right ballast pocket

**Test coupons (print these first)**

- [coupon-base-joint.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/coupon-base-joint.stl), left/right base joint and dovetail key fit
- [coupon-cleat-engagement.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/coupon-cleat-engagement.stl), cleat engagement fit
- [coupon-insert-boss.stl](https://3dviewer.net/#model=https://raw.githubusercontent.com/itsapache/homebase-wallboard-3d/main/ribbon-stand-v1-fixed/stls/coupon-insert-boss.stl), M3 insert hole and screw clearance fit

## Ribbon stand renders

| Front 3/4 | Side profile |
|---|---|
| ![Ribbon stand front 3/4 view](ribbon-stand-v1-fixed/renders/front-3-4.png) | ![Ribbon stand side profile](ribbon-stand-v1-fixed/renders/side-profile.png) |

| Rear 3/4 | Exploded |
|---|---|
| ![Ribbon stand rear 3/4 view](ribbon-stand-v1-fixed/renders/rear-3-4.png) | ![Ribbon stand exploded view](ribbon-stand-v1-fixed/renders/exploded.png) |

## Ribbon stand files

- `ribbon-stand-v1-fixed/reference/`: assembled, exploded, and stand-only reference models (.glb colored, .stl)
- `ribbon-stand-v1-fixed/stls/`: 11 printable parts and 3 fit-check coupons, already in print orientation
- `ribbon-stand-v1-fixed/renders/`: 1080p preview images
- `ribbon-stand-v1-fixed/README.txt`: full print settings, plate layout, and assembly steps

## Ribbon stand print settings (eSUN PETG Basic Solid White, Bambu Lab P1S)

Use the same eSUN PETG baseline as the countertop stand above, with these settings for the ribbon stand:

- Front base halves: supports under the tenon undersides only (each area is 252 mm2, 3.25 mm above the bed).
- All base halves: 5 mm brim with a 0.15 mm gap. The key slot roofs are bridges of about 16 mm; use 80-100% fan on bridges.
- Keys: 6 walls and 40% gyroid.
- Print across 8 plates, starting with the three coupons; see the [README](ribbon-stand-v1-fixed/README.txt).
