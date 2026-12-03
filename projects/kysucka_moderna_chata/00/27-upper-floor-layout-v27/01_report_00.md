# V27 upper-floor layout

## 1. Measured floor, roof and openings

**Use one west bedroom and one open east gallery with a combined work, music and library corner.** The bedroom gets visual privacy from a capped partition and borrowed light above it. The sole upper exterior aperture is the shared east gable glazing over the living-room void. The programme fits the existing deck and stairs.

All coordinates are in world metres. +X is east, +Y north and +Z up in the project’s review convention. Heights of 2.00 m and 2.10 m are visualization guides.

| Survey feature | Measured result |
|---|---|
| Gallery support | `V10_GALLERY_slab` has a continuous top face at **Z +3.250**, X 2.70–8.80, Y 0.30–8.10, totaling **47.58 m²**. Its underside is +3.050. The +3.250 cap of `WALL_left_closed` continues west to the opaque gable plane at X 2.40. Use the timber deck for all proposed standing positions and furniture. |
| Void and guard | The east edge is X 8.80. `V10_GALLERY_railing` has 1.050 m top rails at Y 1.27–3.35 and 4.40–7.13, with lower cables reaching Y 0.362 and 8.038. The innermost face is X 8.745. The edge beam occupies X 8.80–8.92, Y 0.30–3.35, Z +2.95–3.25. Its strip sits beneath it at +2.944–2.950. |
| Roof | The lining rises from the eaves toward Y 4.20. Seven 80 mm wide rafters cross the deck at X 3.10, 4.00, 4.90, 5.80, 6.70, 7.60 and 8.50, each dropping 0.113 m below the lining. The ridge beam underside is **+6.960** at Y 4.13–4.27. The smallest measured clearance on the gross deck is **0.000 m** where rafters meet the eave floor, for example at `(6.70, 0.31)` and `(6.70, 8.09)`. The two overhead spot fittings over the deck reach down to +6.083. |
| Chimney and columns | `V10_FIREPLACE_breast` occupies X 10.65–11.95, Y 2.75–3.65, east of the gallery and stair. `CHIMNEY_shaft` is X 10.90–11.70, Y 2.80–3.60, Z +6.35–8.10. `CHIMNEY_course` and `.001`–`.005` sit above +6.57. `CHIMNEY_cap` sits at +8.34–8.45 and its four `CHIMNEY_cap_post` objects at +8.10–8.34. The two stair support posts sit east of the deck below +0.951. The standing surface has zero through-deck columns. |
| Actual stair faces | Lower flight X 9.80–10.75 ascends +Y from its first nosing at Y 6.02. The intermediate landing is X 8.80–10.75, Y 7.10–8.10, **Z +1.325688**. Upper flight X 8.80–9.75 ascends −Y. Its last tread is Y 4.40–4.67 at **+3.075063**. The final 0.174937 m rise leads to X 8.80–9.75, Y 3.35–4.40 at **+3.250**. Turn west at `(9.275, 3.875)` and cross the flush seam at X 8.80. The guard edges leave Y 3.385–4.400 clear on that crossing. |

The face-derived standing areas account for the spaces between rafters. The last column also subtracts conservative footprints for the retained guard and lamp. The stair platform is separate.

| Height guide | Continuous Y band through the rafters | Deck area under the measured roof | Deck area after retained obstructions |
|---|---:|---:|---:|
| 2.00 m | 2.313–6.087 | 24.27 m² | **24.00 m²** |
| 2.10 m | 2.413–5.987 | 23.05 m² | **22.82 m²** |

**Openings.** `V10_GLASS_G02_upper_glass_clear` is the upper east aperture at X 14.412, Y 1.35–7.05 and Z +3.18–7.27. Its transom, mullions and two `GABLE_upper_edge` frames remain in place. A ray from the north rail lookout reaches the pane at `(14.412, 5.45, 5.45)`. A ray from the south lookout reaches `(14.412, 2.40, 4.85)`, on the other side of the chimney. Downward views from the arrival reach the ground-floor `V10_GLASS_G01_lower_glass_clear` to the east, `V10_FRONT_GLAZING_glass` to the south and `W04_glass` to the north. `W01` faces south and `W02`–`W04` face north. All eight `W01_rail` through `W04_rail.001` objects are ground-floor frames, with full rail Z ranges of +1.353–2.498 for W01, +1.353–2.548 for W02/W03 and +1.553–2.648 for W04. The deck blocks the tested downward views toward W01–W03. The west gable is opaque.

**Survey inventory.** The 65 raw mesh bounds intersecting deck XY at Z ≥ +2.80 account for the following objects. All rows except the loose equipment use **keep**.

| Count | Classification and measured limits |
|---:|---|
| 9 | Overhead envelope `RIDGE_cap`, `ROOF_tiles_0/1`, `ROOF_underlay_0/1`, `SOFFIT_wood_0/1`, `V10_CEILING_lining` and `V10_CEILING_rafters`. The lining and rafters supply the governing underside faces. |
| 11 | Slab, edge beam, gallery guard, `V10_STAIR_treads`, `V10_STAIR_structure`, `V10_STAIR_railing`, `V10_SPOT_fixtures`, `V10_REPL_WALL_front_3_0`, `V10_WALL_plaster`, `WALL_left_closed`, `WALL_rear_4_0`. The wall heads end at +3.250. Keep the adjacent `V10_GALLERY_edge_strip` and `V10_STAIR_strips` as well. |
| 29 | Ground-floor construction ending at +3.050. `PARTITION_proposed.005`–`.011`. `V19_01_02_Demising`, `V19_02_03_Demising`, `V19_Bath_Lintel`, `V19_Bath_Pocket_Wall_0/1`, `V19_North_Separator`, `V19_Pocket_Back`, `V19_Pocket_East_Skin`, `V19_Pocket_Mouth_Header`, `V19_Pocket_West_Skin`, `V19_South_Service_Wall`, `V19_Spur_jamb_0/1`, `V19_Spur_lintel`, `V19_Technical_Lintel`. `V22_Tile_East`, `V22_Tile_North_East`, `V22_Tile_North_West`, `V22_Tile_South_Above_Mirror`, `V22_Tile_South_West`, `V22_Tile_South_Window_Head`, `V22_Tile_West`. |
| 1 | `V11_TERRAIN_NEAR_V19_STUDY`, the already hidden terrain witness. Its broad bounds cross the survey rectangle. |
| 15 | Gallery furniture and props listed below. |

The B1 `V19_STAIR_Oak_Handrail` spans Z −1.424 to +1.313. Its `V19_STAIR_Rail_Bracket_11`, `_2`, `_5`, `_8` occupy Z −0.985 to −0.953, +0.751 to +0.783, +0.172 to +0.205 and −0.406 to −0.374 respectively. Keep the B1 rail, brackets and treads. `CAM_V10_GALLERY` is a camera with world origin `(8.70, 2.60, 4.85)`. Keep it and the lights, including `V10_LIGHT_GALLERY_EDGE` at `(8.86, 1.825, 2.94)` and `V10_LIGHT_GALLERY_LAMP` at `(6.75, 6.00, 4.55)`.

## 2. Dimensioned arrangement and walking line

The plan grid samples every 0.25 m in X and every 0.50 m in Y. The dimension tables govern edges between grid points. The east glazing is beyond the right edge at X 14.412.

```text
 +Y N
 8.00 |~~~~~~~~~~~~P~~~~~~~~~~~~mmmm|
 7.50 |~~~~~~~~~~~~P~~~~~~~~~~~~mmmm|
 7.00 |~~~~~~~~~~~~P~~~~~~~~~~~=tttt|
 6.50 |~SSSSSSS~~~~P~~~~~LLLL~~=tttt|
 6.00 |~~dddd~~~~~~P~~~l~~~~~~~=tttt|
 5.50 |..+++++++++.P.RR...+....=tttt|
 5.00 |.BBBBBBBB.+.P.RR...+..+.=tttt|
 4.50 |.BBBBBBBB.+.P......+..+.=tttt|
 4.00 |.BBBBBBBB.+.P..++++++++++a+aa|
 3.50 |..........+....+......+..aaaa|
 3.00 |..+++++++++++++..CC...+.=    |
 2.50 |........ooooP...........=    |
 2.00 |~~~~~~~~~~~~P~~DDDDDD~~~=    |
 1.50 |~~~~~~~~~~~~P~~~~~~~~~~~=    |
 1.00 |~~~~~~~~~~~~P~~~~~~~~~~~~    |
 0.50 |~~~~~~~~~~~~P~~~~~~~~~~~~    |
       |    |      |    |      |   |
      2.75 4.00   5.75 7.00   8.75 9.75  +X E
```

`~` low eave, `.` standing band, `=` rail, `m/t/a` mid-landing/upper treads/arrival, `+` walking line, `P/o` partition/open leaf, `B/S/d` bed/storage/drawer, `D/C/L/R/l` desk/chair/library/perch/retained lamp.

**Critical cross-section at X 4.00, looking east.** Draw Y horizontally and Z vertically. The floor is +3.250 throughout. Join the measured underside points on each pitch and use the flat ridge underside between Y 4.13 and 4.27. The bed occupies Y 3.60–5.20 and the open drawer starts at Y 5.98.

| Y | 0.300 | 2.313 | 2.413 | 3.600 | 4.130–4.270 | 5.200 | 5.980 | 6.087 | 8.100 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Underside Z | 3.250 | 5.250 | 5.350 | 6.537 | 6.960 | 6.137 | 5.357 | 5.250 | 3.250 |

**Long section along the walking axis.** Use chainage from the upper arrival at `(9.275, 3.875)`, with Z +3.250 throughout. Go west to the seam at chainage 0.475, then to X 6.38 at 2.895. That leg has lining Z +6.925 with rafter dips to +6.812. Turn south to Y 3.10 at chainage 3.670. Continue west through the portal at 4.310–4.390, where the proposed head is +5.420. Finish at the south bedside `(3.24, 3.10)` at 6.810. Beyond the door, lining Z is +6.150 and rafter undersides are +6.037.

| Tight point | Width or floor support | Lowest overhead in the stated envelope |
|---|---:|---:|
| Intermediate turn at Y 7.51 | 0.950 m tread support on each flight. Turn across the level landing. | 2.151 m at the north edge of the 0.70 m walking envelope, at Y 7.86 |
| Upper arrival to deck | 1.015 m between the guard limits | 3.072 m at the south limit beneath the rafter at X 9.40 |
| Gallery spine at Y 3.875 | Reserve Y 3.40–4.36 with the chair pulled out | 3.212 m across the 0.70 m walking envelope on the straight leg |
| Bedroom portal | 0.935 m with leaf open | 2.170 m at the lintel |
| Bed foot and south side | 0.830 m at the foot, 0.955 m between open leaf and bed side | 2.332 m at the open-leaf side of the south aisle |
| North bedside with drawer open | **0.780 m** between bed and drawer | **2.107 m** at Y 5.98 across the full aisle, 2.147 m on the tested walking envelope |
| South fireplace lookout `(8.26, 2.72)` | 0.865 m between the desk end and the guard | **2.120 m**, the smallest clearance on the proposed upper walking envelope, at approximately `(8.460, 2.433)` |
| Library approach `(7.62, 5.57)` | 1.10 m across the shelf approach | 2.167 m across the 0.70 m walking envelope |

From the spine, turn south at X 6.38 and enter the bedroom at Y 3.10. Use X 5.24 across the foot of the bed to reach the north aisle at Y 5.59. Reach the pulled-out chair from `(8.26, 3.05)` via `(7.85, 3.05)`. Reach the library from X 7.62 and the reading seat from `(7.08, 5.30)`. Keep the eastern gallery edge open. From the stair arrival the portal, the route and the roof above the partition are visible. From `(8.26, 2.72, 4.85)` a direct ray reaches the fireplace glass at `(11.84, 2.75, 1.34)`. The north rail lookout retains the east gable view.

## 3. Programme and existing equipment

Use the loft reference for the rail, roof and fireplace relationship. Use the bedroom image for the bed and storage priorities, and the two studio images for one shared desk and a reading corner. The bathroom and kitchen pairs inform the space tests below. The V26 faces supply the dimensions. [Reference analysis](/home/agile/Projects/kysucka_moderna_chata/02_ANALYZA_REFERENCII.md)

- A **1.55 × 1.54 m WC** at X 5.90–7.45, Y 4.39–5.93 would consume the reading seat and narrow the library approach. A **2.20 × 2.10 m shower room** over X 6.00–8.20, Y 3.90–6.00 would overlap the gallery spine. Moving it fully north of the spine puts part of its standing area beneath the low pitch.
- A **second double bedroom** with the same bed and aisles requires about 2.83 × 3.00 m before partitions. In the east bay it would occupy the desk zone and the landing approach. The selected programme uses that bay for the shared gallery.
- A **straight kitchen run** could occupy the desk strip. A 0.65 m run, 1.00 m work aisle, 0.90 m island and 1.00 m seating aisle would use 3.55 m of depth and cross the proposed walking line. The existing ground-floor kitchen serves W04.
- A **private exterior view for the bedroom** requires a separate envelope decision. The west gable and roof define the present bedroom. Its high interior gap admits borrowed light and shares air with the gallery.

| Existing equipment | Measured footprint or position | Proposal |
|---|---|---|
| `V10_GALLERY_ARMCHAIR` | X 6.671–7.578, Y 4.976–5.731 | Hide |
| `V10_GALLERY_OTTOMAN` | X 7.690–8.312, Y 4.910–5.794 | Hide |
| `V10_GALLERY_RUG` | X 6.50–8.30, Y 4.60–6.10, top +3.262 | Hide |
| `V10_GALLERY_PLANT_00`, `_01`, `_02` | X 8.134–8.651 / 7.897–8.774 / 8.097–8.689. Y 4.233–4.747 / 4.208–5.012 / 4.191–4.783 | Hide all three |
| `V10_GALLERY_SHELF`, `V10_GALLERY_SHELF_BOOKS_00`–`_05`, `V10_GALLERY_SHELF_VASE` | Shelf X 8.28–8.62, Y 2.05–3.15. Books and vase occupy Z +3.950–4.352 above it. | Hide all eight |
| `V10_GALLERY_LAMP` and `V10_LIGHT_GALLERY_LAMP` | Fixture X 6.57–6.93, Y 5.82–6.18, top +4.780. Emitter Z +4.55. | Keep both in place |

## 4. Later grant, exact geometry and acceptance

After programme acceptance, issue a separate implementation grant with `Native planning mode: not-used`. Recheck the V26 preflight and copy its exact bytes to `work/v27/kysucka_chata_interier_walk_poschodie_dispozicia_v27.blend`. Verify the copy hash before opening it. Use V26 as the recovery file. Use the same isolated `blender-local-v1` invocation, with `nice -n 10`, factory startup, auto-execution disabled and isolated config, cache, temp and Python cache paths. Open the derivative before the Python argument.

Link one new collection, `58_UPPER_LAYOUT_V27`, directly under the scene collection. Create the ten meshes below with the shared `V27_MAT_NEUTRAL`, a matte warm grey. Set `hide_viewport` and `hide_render` on the fourteen named hide proposals. Retain their datablocks, transforms, links, slots and modifier settings.

| New mesh | Exact geometry and saved pose |
|---|---|
| `V27_Bed_Partition` | Closed extrusion X 5.66–5.74, Y 0.32–8.08, bottom Z 3.25 and top `min(5.65, 3.03 + Y, 11.43 − Y)`. Open portal at Y 2.58–3.58, Z 3.25–5.42. |
| `V27_Bed_Door` | Pivot `(5.66, 2.605, 3.26)`. Local box X 0–0.04, Y 0–0.955, Z 0–2.12. Save at +90° about Z, opening west into the room. Test the full 0–90° sweep. The sweep reaches at most Y 3.561 and clears the bed at Y 3.60. |
| `V27_Bed` | X 2.83–4.83, Y 3.60–5.20, Z 3.25–3.87. |
| `V27_Bed_Storage` | X 2.84–4.74, Y 6.26–6.78, Z 3.25–4.05. Front recess X 3.16–4.12, Y 6.26–6.57, Z 3.60–3.87. |
| `V27_Bed_Drawer` | X 3.18–4.10, Y 5.98–6.28, Z 3.62–3.85. Save extended. Closed witness translates +0.28 m in Y. |
| `V27_Studio_Desk` | X 6.32–7.88, Y 1.80–2.45. Top Z 3.98–4.02. Side supports X 6.32–6.58 and 7.62–7.88, with the same Y and Z 3.25–3.98. |
| `V27_Studio_Music` | One equipment block on the shared desk, X 6.61–7.59, Y 1.88–2.10, Z 4.02–4.43. |
| `V27_Studio_Chair` | Pulled-out seat/base X 6.79–7.43, Y 2.68–3.32, Z 3.25–3.74. Back uses the same X, Y 3.21–3.32 and Z 3.74–4.25. Tucked witness translates −0.28 m in Y. |
| `V27_Studio_Library` | Open-front storage volume X 7.06–8.16, Y 6.22–6.70, Z 3.25–4.15, accessed from the south. |
| `V27_Reading_Seat` | X 6.03–6.68, Y 4.96–5.66, Z 3.25–3.78, accessed from the east. |

Save the door, drawer and chair in the stated test poses. Record their movement and access envelopes in the plan evidence. Use the candidate’s actual faces to check the 0.70 m walking envelope, the door sweep against jambs and bed, the drawer travel, the chair’s knee space, and support and clearance at the two stair landings. Set `preferences.filepaths.save_version = 0` inside the isolated saving process before one compressed save with `relative_remap=False`.

**Resulting inventory:** **1,086 objects, 21 collections, 0 external libraries, 26 cameras**. Use zero temporary cameras. Derive comparison poses as matrices for the evidence only. Keep the packed V26 image inventory of 187 file images.

**Durable write allowlist:** the derivative path above and these five files under `work/v27/review/`. Use isolated temporary storage for scripts and remove it after verification.

| Evidence file | Required content |
|---|---|
| `layout.svg` | 1:50 plan with metre scale bar, axes, measured standing bands, guards, exact footprints, walking line, and door, drawer and chair envelopes. |
| `sections.svg` | 1:50 section at X 4.00 and developed section along the walking axis, with floor levels and clearance witnesses. |
| `clearances.json` | Measured support and underside hits, minimum widths and heights, walking-envelope checks, and closed-to-open sweep results. |
| `shot07_ab.svg` | Matched direct-visibility comparison from the saved frame-181 camera. Project and depth-test the same raw building faces using the stored camera matrix, 14 mm lens, 36 mm horizontal sensor and 16:9 frame. Mark the opening at these normalized top-left screen points in order: `(0.5563, 0.3664)`, `(1, 0.1765)`, `(1, 0)`, `(0.6879, 0)`, `(0.5562, 0.3564)`. Preserve the slab and rail silhouettes. A visible patch of the partition and the pulled chair falls inside this region. Check for zero direct geometry differences outside it. |
| `cold_open.json` | Record the product path, bytes and SHA-256 before and after an independent cold reopen, the exact scene diff, inventory, protected checks and the GUI walk disposition. Include three upper sightline witnesses from the arrival `(9.275, 3.875, 4.85)` toward the portal at `(5.70, 3.10, 4.30)`, the south lookout toward the fireplace, and the north lookout `(8.26, 4.91, 4.85)` toward the east pane. |

On cold reopen, compare every pre-existing object’s mesh data, transform, links, material slots and modifiers to the pre-edit snapshot. Accept only the named visibility changes. Check all 1,019 modifier rows by object and modifier name, including 424 bevels with 392 viewport-off, 167 weighted normals with 135 viewport-off, and 403 Geometry Nodes with all viewport-on. Confirm `V19_STAIR_TREAD_01`, `V19_STAIR_TREAD_13` and `V10_STAIR_treads`, the expected absence of `V24_CAM_SHOWER_UPRIGHT`, the V26 and V25 hashes, the preference hash and zero `.blend1` files.

Keep `Záber 07 | Obývačka a krb` at `(14.05, 4.50, 1.50)` with its exact matrix, 14 mm lens, 36 × 24 mm sensor, zero shifts and 0.05–500 m clipping. Compare all marker name and camera tuples at frames **1, 31, 61, 91, 121, 151, 181, 211** and the saved frame **181**. Compare all ten saved 3D view slots. `V17 | 3D scéna` / `Layout` opens in `PERSP`, pivot `(7.875, 1.450000048, 2.051000118)`, distance `1`, quaternion `(0.707106829, 0.707106769, 0, 0)` in `w,x,y,z` order, lens 44 mm. Reconstruct the entrance eye from those fields as `(7.875, 0.450000048, 2.051000118)` facing +Y.

Verify the five `OBJECT` slots exactly: `V19_Shower_Stone` → `V22_Shower | honed mineral tray`, `V19_Shower_Glass` → `V22_Shower | clear glass`, `V19_Shower_Glass_Foot` → `V22_Graphite | satin`, `V19_Basin_porcelain` → `V22_Basin | satin white glaze`, and `V19_Bath_Mirror` → `V22_Mirror | silvered glass face`. Keep the existing mesh-slot assignments as well.

**Michal’s unsaved walk.** Open the cold-verified derivative with Load UI enabled. From the entrance, walk via `(7.78, 1.10)`, `(7.78, 3.875)` and `(10.275, 3.875)` to the lower stair at Y 6.02. Ascend, turn at intermediate Y 7.51, and head south on the upper flight. Turn west on the upper arrival. Visit both bedsides with the door and drawer open, pass the pulled-out chair, reach the library and reading seat, then look through the east glazing and down to the fireplace. Return by the same stairs to the entrance. Check the first and last risers and both turns. Close the derivative without saving. A failed geometry or preservation check returns the exact discrepancy for Orchestrator disposition.

