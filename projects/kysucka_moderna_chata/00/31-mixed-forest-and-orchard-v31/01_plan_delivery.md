# V31 mixed forest, meadow and orchard

## Product and source bindings

- Under a new implementation grant, copy the verified V30 bytes to `work/v31/kysucka_chata_interier_walk_les_luka_jablon_v31.blend` and verify the copy before editing it. Stop if a source hash changes, the destination exists, a reserved collection collides, or a project blend is open elsewhere. Use the exact rows and bindings in [measurements.json](/tmp/v31-plan-01/measurements.json).
- Create `61_VIEW_V31_FOREST`, `62_VIEW_V31_MEADOW`, and `63_VIEW_V31_APPLE`. Use shared V30 mesh data for the forest, shared V30 Geometry Nodes groups for the meadow, and local appends of the V20 apple and blossom meshes for the orchard. The result has zero external Blender libraries. Retain the PlantCatalog and Lassi Kaukonen CC BY 4.0 credits and the existing V18 asset provenance.

## Forest and meadow

| Forest group | Centre XY and radius, metres | Composition | Height range |
|---|---|---|---|
| North meadow edge | `[38.11, 13.52]`, 9.7 | 8 detailed spruce, 1 detailed beech, 1 detailed birch | 4.57–9.24 m |
| South meadow edge | `[37.84, -7.94]`, 10.1 | 8 detailed spruce, 1 detailed beech, 1 detailed birch | 4.32–8.89 m |
| Farther south slope | `[61.00, -9.77]`, 10.5 | 8 lightweight spruce, 1 lightweight beech, 1 lightweight birch | 4.90–8.98 m |

- Create the 30 linked objects under their recorded `V31_FOREST_*` names. The detailed spruce sources are `V11_TREE_001`, `002`, and `004`, with totals of 6, 4, and 6 respectively. The farther group uses the corresponding 3,000-triangle branch meshes with totals of 3, 2, and 3. Use the recorded beech and birch bindings, scales, and individual yaws. The scale ranges are 0.46–0.79 north, 0.51–0.77 south, and 0.54–0.81 farther out.
- Check every forest stem in world XY against all existing stored tree and shrub roots, including filtered points. The minimum exclusion distances are 2.40 m from a tree, 0.80 m from a shrub, 0.08 m from any carrier root, and 3.20 m from another new forest stem. Use the recorded terrain-fitted Z, verify contact against the actual supporting triangles, and preserve the measured minimum 3.04 m from the new crown envelopes to the trail. The 149 basal samples required at most 96 mm of vertical seating on the slope.
- Use the north beech `N03`, spruce `N06`, and birch `N07` and the south birch `S03` and spruce `S06` as framing witnesses. The farther beech `F03` and birch `F08` frame the right side of the gallery view. Recheck the open horizon in East A around pixels `(537,288)`–`(572,283)`, in East A2 around `(496,281)`–`(527,277)`, and in the gallery around `(541,326)`–`(571,320)`. Gallery meadow remains open on both sides of the apple, including at `(450,514)` and `(638,523)`.

| Meadow mask, world XY | Before | Add | After |
|---|---:|---:|---:|
| Centre, X 19.22–21.22 / Y −0.15–8.58 | 431 | 54 | 485 |
| South transition, X 18.30–20.60 / Y −3.60–−0.12 | 249 | 31 | 280 |
| North transition, X 18.48–20.85 / Y 8.50–11.51 | 116 | 15 | 131 |
| **Total** | **796** | **100** | **896** |

- Use the exact polygons and 100 point rows in the receipt. The seven carriers `V31_MEADOW_01`–`07` take 1, 11, 63, 13, 2, 8, and 2 points respectively. Bind each to its recorded V30 node group and prototype indices, retaining the existing materials, scale, and rotation. Each new root is at least 0.085 m from an existing point, 0.12 m from another new tuft, and 0.45 m from gravel. Check its terrain contact within 10 mm. The placements stay within 0.33 m of their source stands, keeping the existing larger gaps.
- If the matched captures still show flat ground color, test a local copy of `MAT_V18_VALLEY_TERRAIN_4K.001` using packed `forrest_ground_01_diff_2k.jpg.001`. Apply the photographic detail within the same three masks at 2 m world-XY repeat, up to 10% blend weight, with a 0.25 m inward feather. Show the trial under the same world and lights. Keep the vegetation-only candidate as the review file pending an explicit decision on the material trial.

## Orchard

- Restore `V04_ORCHARD` and `V18_SPRING_ORCHARD_BLOSSOMS` as `V31_APPLE_RESTORED` and `V31_APPLE_RESTORED_BLOSSOMS`. Preserve their V20 matrices. The original origin is `[-1.10, -2.60, -0.0949664]` m at yaw −43.88°. The V20 and V30 surfaces both measure −0.055 m there, so the original trunk retains its 40 mm burial. Omit the 28 hidden fruit objects from the spring restoration.
- Share those two mesh datablocks with `V31_APPLE_NEW` and `V31_APPLE_NEW_BLOSSOMS`. Place the new tree at `[16.55, 4.45, -0.054973]` m, yaw **27°**, uniform scale **0.48**. Use the recorded blossom matrix, derived from the new tree transform and the inverse of the V20 tree transform. The scan base meets `V29_TERRAIN_NEAR` within 10 mm. The tree and blossoms span about 2 m in height.
- The new stem is 5.23 m from the trail, 2.03 m from the nearest wall or gable element, 9.21 m from the nearest door, and 2.13 m from the east glazing. It is 1.89 m from the historic fence, with at least 0.15 m of lateral crown clearance to that fence and 3.58 m to the trail. The projected crown and blossom geometry occupies about 2.9% of East A, 2.7% of East A2, and 1.0% of the gallery frame before foreground occlusion. Verify visible trunk, branching, and crown in the living-room pair.

## Verification and delivery

- Save, cold reopen, and hash the candidate. Recheck both source hashes and preferences. Compare the protected camera and frame 181, all eight markers, entrance, fireplace, lights, interior, both world outputs, nine `V29_CLEAR_OPENING` assignments including the two hidden original east panes, terrain vertex and topology fingerprints, and the 506 mm floor-to-grade step. Audit the three owned collections, original instance counts, packed images, and zero external libraries.
- Capture the three matched pairs from the exact V30 source and cold-opened V31. Use the recorded eyes, 28 mm, 1054 × 689 per view, and Material Preview with scene world and lights. Put V30 on the left and V31 on the right in a new attempt directory under `work/v31/`. Capture one garden detail from `[18.0, 7.8, 1.48]` toward `[16.55, 4.45, 0.95]` at 45 mm and 1054 × 689 using a temporary viewport pose. Keep camera 07 as the scene camera.
- On the Ryzen 5 3600 and RTX 3080 10 GiB workstation, replay the 217 saved entrance-to-gallery transforms at 947 × 689 under the same Material Preview profile. Run two cold passes per file and report the higher p95, longest stall, visible stalls, and measured RAM and VRAM. The historical 61.93 ms, 61.38 ms, and 59.724 ms are context. If V31 reaches 1.5× the matched V30 p95 or a stall reaches one second, keep the full candidate and repeat with each V31 collection hidden individually. Record the timings and exact hide settings for Michal. Acceptance requires Michal to approve the picture and walk on one saved file.
