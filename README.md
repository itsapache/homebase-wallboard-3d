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
