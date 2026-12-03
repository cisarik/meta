# V27 material palette on the accepted upper floor

## Outcome

Make the ten layout volumes read as parts of the same interior. Use oak for the joinery, matte graphite for the studio equipment and cabinetry, pale textile for the bed and reading seat, and warm plaster for the partition. The walk photos already show wood in the roof and floor. The material pass addresses the uniform grey of the desk and chair, the reading seat and library, and the bed and storage. [Study walk view](/home/agile/meta/projects/kysucka_moderna_chata/00/27-upper-floor-layout-v27/walk/01_pracovna.jpg) · [Gallery walk view](/home/agile/meta/projects/kysucka_moderna_chata/00/27-upper-floor-layout-v27/walk/02_galeria.jpg) · [Bedroom walk view](/home/agile/meta/projects/kysucka_moderna_chata/00/27-upper-floor-layout-v27/walk/03_spalna.jpg)

## Material assignments

In the later grant, byte-copy the pinned V27 file to `work/v27/kysucka_chata_interier_walk_poschodie_materialy_v27.blend`. Open only that copy. The accepted V27 layout is the immediate recovery file and V26 remains the predecessor. Limit edits to material slots, face assignments and UVs on the ten existing meshes in `58_UPPER_LAYOUT_V27`.

| Existing role | Finish |
|---|---|
| `V27_Bed_Partition` | New `V27_LOOK_PLASTER` on all faces. |
| `V27_Bed_Door` | Existing `V10_MAT_OAK`, with grain along local Z on the door faces. |
| `V27_Bed` | Existing `V10_MAT_FABRIC_CUSHION` on the upward top face at Z +3.870. Existing `V10_MAT_OAK` on the sides and underside. |
| `V27_Bed_Storage`, `V27_Bed_Drawer` | Existing `V10_MAT_OAK`, with grain along X on the cabinet and drawer fronts. |
| `V27_Studio_Desk` | Existing `V10_MAT_OAK` on worktop faces entirely at or above Z +3.980, with grain along X. Existing `V10_MAT_KITCHEN_FRONT` on the pedestal faces below. |
| `V27_Studio_Music` | Existing `V10_MAT_STEEL_BLACK` on the equipment block. |
| `V27_Studio_Chair` | Existing `V10_MAT_KITCHEN_FRONT` on the chair volume. |
| `V27_Studio_Library` | Existing `V10_MAT_KITCHEN_FRONT` on the carcass. Existing `V10_MAT_OAK` with vertical grain on the recessed south-facing back at Y 6.66. |
| `V27_Reading_Seat` | New `V27_LOOK_BOUCLE` on all faces. |

The four donor material names are present in the pinned blend. Reuse their existing node graphs. Add a metric `V10_UV` layer on the textured role meshes, consistent across coplanar faces. Align U with the desired grain before the oak graph’s existing rotation and scale. Use the existing metric UV scale for the bed textile. [V10 material definitions](/home/agile/Projects/kysucka_moderna_chata/model/interior_v10.json) · [V10 shader and UV implementation](/home/agile/Projects/kysucka_moderna_chata/scripts/interior_v10.py)

Use the three `beige_wall_001` maps and the three `curly_teddy_natural` maps from `assets/textures/first_floor/web_get_v27/`. Use project-relative paths from the derivative. Connect diffuse as sRGB, roughness as Non-Color, and the OpenGL normal as Non-Color through a tangent-space Normal Map node. Both graphs use opaque Principled surfaces and the same UVs for all three channels.

- **Plaster.** Use the 3.00 × 3.00 m repeat. Mix 45% of the diffuse map with 55% warm cream `(0.72, 0.66, 0.58)` in linear RGB. Use a normal strength of 0.25 and a viewport swatch of `(0.55, 0.48, 0.40, 1)`.
- **Bouclé.** Use the 0.335804 × 0.3309 m repeat and the diffuse map directly. Use a normal strength of 0.45, sheen weight of 0.20 and a viewport swatch of `(0.82, 0.64, 0.50, 1)`.

The oak-plank maps suit flooring, hessian suits coarse woven furnishings, and stacked stone suits a masonry treatment. This grant uses the verified veneer already in the scene and leaves those three trial sets available for their intended surfaces. [Trial-map documentation](/home/agile/Projects/kysucka_moderna_chata/assets/textures/first_floor/web_get_v27/README.md)

## Save and evidence

Use the isolated `blender-local-v1` route for the edit and cold reopen. Take the baseline from the byte copy before edits. Preserve all ten meshes’ vertices and topology, their authored transforms and parent links, the fourteen hidden props, both stair flights, the roof, chimney, facade, cameras, frame and markers, and all saved entrance-view fields. Preserve existing modifiers and shared material graphs. Expect **1,086 objects, 21 collections, 0 external libraries, and 26 cameras**.

Compare authored transform fields, including rotation mode, delta transforms and parent inverse, on cold reopen. The earlier raw `matrix_world` identity on the disabled armchair was a cold-read cache issue reconciled by the Orchestrator using stored fields. Compare the geometry fingerprints and confirm the frozen 0.70 m walking envelope, 0–90° door sweep, drawer travel and pulled-out chair clearance. Verify all six new image paths resolve, and verify the V27 recovery and V26 checksums. [Frozen geometry and clearance plan](/home/agile/meta/projects/kysucka_moderna_chata/00/27-upper-floor-layout-v27/01_report_00.md)

Save once with `save_version = 0`, compression enabled and relative remapping disabled. Allow durable writes to the derivative and four files under `work/v27/review_materialy/`. The later grant should explicitly authorize a separate local Blender GUI process to capture the saved copy. Use transient viewport poses and close that process without saving. Capture all three in Material Preview with the same neutral `studio.exr` lighting, scene lights and world disabled in the preview, and overlays off. This mode shows the mapped surfaces and roughness without a Cycles render.

| Evidence | Match to the walk photo |
|---|---|
| `01_pracovna.png` | 1024 × 461. Keep the low foreground rail, desk front corner, equipment block, pulled-out chair and open portal in the same framing. Show oak against graphite. |
| `02_galeria.png` | 1024 × 617. Keep the lamp near the centre, reading seat to its left, open library to its right, and rail entering from the lower right. Show cream upholstery against the cabinet and plaster. |
| `03_spalna.png` | 1024 × 582. Keep the bed top in the foreground and the storage with its extended drawer beyond it. Show the pale top separately from the oak sides and cabinetry. |
| `cold_open.json` | Record the source and product hashes, byte count, preservation diff, inventory, texture checks, clearance witnesses, and each capture’s eye, rotation, lens, crop and preview settings. |

The JPEGs supply framing landmarks. Match those landmarks in the review viewport and record the resulting poses as reconstructed views. Keep the saved entrance pose for the subsequent walk. Treat an obscured or unmatched view as incomplete evidence.

## Reference gaps after this grant

The loft and bedroom references will still differ in furniture profiles, layered bedding, headboard, rugs, joinery and detailed lighting. The bedroom will retain its existing borrowed-light arrangement, so the balcony and private landscape view stay outside this step. Both studio references will still need a real chair, monitors, instruments, books, acoustic treatment and task lighting. The bathroom and kitchen pairs inform the palette. Their room arrangements, glazing, fixtures and lighting are outside the accepted upstairs programme. The three views test the material palette on the walkable layout. Full graphic acceptance remains open. [Reference analysis](/home/agile/Projects/kysucka_moderna_chata/02_ANALYZA_REFERENCII.md)

