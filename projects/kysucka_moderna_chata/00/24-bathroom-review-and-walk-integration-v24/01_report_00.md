## V24 upright shower review and gated walk transfer

The proposed 35 mm portrait frame contains the exposed lower glass at its floor channel, the shower entry, the drain, and the head. The physical bottom edge of the glass is embedded in the opaque channel. That edge is the unmet criterion behind `PARTIAL`. Grant A produces a still for Michal to judge the visible installation junction. Grant B requires his explicit visual acceptance tied to the exact V22 source and Grant A PNG.

### Open record

The physical project root, standalone `main` checkout, tracked tree, local backup origin, and parent `f600c7a8e69a23a029559872652302ac299c2aea` matched the grant. The AP gitlink and checkout matched `d7023cf037f6d17885c3ede5c04812c61640da50`. AP doctor passed with variant `stable`. Meta local `HEAD` and `origin/main` matched `423c67f271a245a1db47da42767fc64d01e51259`. Public refs remain Orchestrator evidence. V22 has the implementation disposition on record and its visual decision is open.

| Input | Bytes | SHA-256 verified before launch |
|---|---:|---|
| `work/v22/kysucka_chata_interier_kupelna_v22.blend` | 437,505,909 | `c5f1768bd8226b98d83c5a7bc7da926e4b14c44793798bd7e6ba2d5ded8eed93` |
| `work/v23/kysucka_chata_interier_walk.blend` | 288,938,920 | `1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696` |
| `blender/kysucka_chata_interier.blend` | 437,469,874 | `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0` |
| `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` | 446,322,779 | `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366` |
| `work/v22/bathroom_v22_diff.json` | 32,638 | `8bedb8dee3f0bb2cd1ee0036f9c3ebead3e079c9d5b8dbc492ee6ac893add802` |
| `work/v22/apply_bathroom_v22.py` | 18,906 | `bfd5ed7096c78e907fee1643752c1aac68c8eca2869e6851a25e6e163ded6ff5` |

- Pre-launch `MemAvailable` was 19,331,908 KiB (18.436 GiB). GUI PID `87877` and four Python MCP processes had zero pinned blend hits in descriptors and maps. The post-flight check included their four `uv` launchers and also found zero hits. The background process ran independently as PID `95846`.
- `/home/agile/Applications/Blender/blender` 5.3.0 build `02f0899d78e3` opened V22 once using `nice -n 10`, background factory startup, autoexec disabled, four threads, and Python exit code 2. Config, cache, temp, and Python cache variables pointed under `/tmp/v24_plan`. The other three blends were hashed only.
- The open read frame **181.0**, active `V22_CAM_DOOR`, metric scale **1.0**, **262 of 262 images packed**, **0 external libraries**, and world `V16_WORLD_MEADOW_BALANCE`. The frame-181 marker is bound to `Záber 07 | Obývačka a krb`.
- The V22 post-flight SHA-256 matched the table. The owner preference file `/home/agile/.config/blender/5.3/config/userpref.blend` was `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522` before and after. The probe exited successfully, `/tmp/v24_plan` was removed, and `work/v24/` remained absent. Changed project and Meta files: none. Commit and push: not applicable. This session delivers the report for the Orchestrator to persist and read back as `01_report_00.md`.

### Upright camera

World-space mesh bounds measured in metres from the open V22.

| Object | XYZ minimum | XYZ maximum |
|---|---|---|
| `V19_Shower_Glass` | `(4.306, 0.310, 0.454)` | `(4.316, 0.700, 2.360)` |
| `V19_Shower_Glass_Foot` | `(4.300, 0.300, 0.452)` | `(4.320, 0.700, 0.465)` |
| `V22_Glass_Seal_West` | `(4.300, 0.300, 0.465)` | `(4.306, 0.700, 0.468)` |
| `V19_Shower_Stone` | `(4.300, 0.300, 0.450)` | `(5.150, 1.500, 0.452)` |
| `V22_Drain_*`, union of recess, four rims and 12 slats | `(4.950, 0.778, 0.452)` | `(5.102, 0.854, 0.4595)` |
| `V19_Shower_Head` | `(4.920, 0.560, 2.375)` | `(5.125, 0.750, 2.395)` |
| `V19_Bath_Pocket_Wall_0` | `(2.700, 1.500, 0.451)` | `(3.470, 1.580, 3.050)` |
| `V19_Bath_Pocket_Wall_1` | `(4.370, 1.500, 0.451)` | `(5.150, 1.580, 3.050)` |
| `V19_Bath_Lintel` | `(3.470, 1.500, 2.631)` | `(4.370, 1.580, 3.050)` |
| `V22_Tile_Dry_Floor` | `(2.706, 0.306, 0.451)` | `(4.300, 1.470, 0.455)` |
| `V22_W01_Privacy_Insert` | `(4.150, 0.300, 1.350)` | `(5.150, 0.308, 2.500)` |

The clear portal is between the named pocket walls at X 3.470–4.370 m, under the lintel at Z 2.631 m. The shower entry runs north of the screen’s Y 0.700 m end.

`V22_CAM_SHOWER` as stored, with row-major `matrix_world`:

```text
[ 0.2311528474, 0.0389210694, -0.9721386433, 2.7149999142 ]
[-0.5141144991, 0.8531864285, -0.0880862996, 0.5400000215 ]
[ 0.8259871006, 0.5201519728,  0.2172263563, 2.0499999523 ]
[ 0,            0,             0,            1            ]
```

It is perspective, **40 mm**, `HORIZONTAL`, sensor **36 × 24 mm**, shifts **0, 0**, clips **0.015–1000 m**. The angle between camera local +Y and world +Z is **58.6576°**.

Set `V24_CAM_SHOWER_UPRIGHT` to the following row-major `matrix_world`:

```text
[-0.3321611319, 0, -0.9432226579, 2.8400000000 ]
[-0.9432226579, 0,  0.3321611319, 1.4600000000 ]
[ 0,            1,  0,            0.7700000000 ]
[ 0,            0,  0,            1            ]
```

Use perspective **35 mm**, `VERTICAL`, sensor **24 × 36 mm**, `shift_x = 0.0209539112`, `shift_y = 0.2490732037`, clips **0.015–1000 m**, and **1200 × 1800 px** at 100% with square pixels. View up is world +Z, yielding **0.0°** deviation. The camera sits in the dry zone, 0.315 m above the finished floor.

At that position, geometric rays reached 4 of 6 sampled channel points, 4 of 6 adjoining dry floor points, all 6 entry samples, all 10 drain samples, and all 5 head samples. All 6 samples inside the lower channel at Z 0.460 m were occluded. Projection puts the exposed glass immediately above the seal within the frame. The head bounds span normalized X 0.414–0.571 and Y 0.887–0.970, so the plan calls for one PNG. Rendered contrast at the glass and seal remains the visual check.

- Use the overhead `podorys.png` as the comparison anchor for the entry and drain layout. Its SHA-256 is `517a27536c50e7f4a3d2941f76c57f8f8df043f3da9e34ac2a228fd0e45b57e7`. [Working copy](/home/agile/Projects/kysucka_moderna_chata/work/v22/renders/podorys.png) · [Meta copy](/home/agile/meta/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22/renders/podorys.png)
- `sprcha.png` is the rolled view the review still replaces. Its SHA-256 is `5cd3f53092a34ecf961d4b1a01bb7adbeb93f0de05845e21e2a2591048b6ce99`. [Working copy](/home/agile/Projects/kysucka_moderna_chata/work/v22/renders/sprcha.png) · [Meta copy](/home/agile/meta/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22/renders/sprcha.png)

### Grant A · One still from the pinned V22

1. After plan acceptance, issue a fresh execution grant with native planning mode `not-used`. Recheck the V22 hash, Blender build, preferences, memory, and live process gate. Open V22 in an isolated background process. Add the camera in memory and render frame **181**, Cycles **CPU**, **64 samples**, CPU **OIDN Accurate/High**, adaptive sampling off, fixed **8 threads**, seed **0**, **AgX/None**, exposure **0**, gamma **1**. Retain the saved world, lights and material assignments.
2. Set frame 181, record the camera Blender selected, then clear timeline camera links in memory and assign the upright camera. Assert the camera name, matrix, and projection immediately before render and in the render callback. Deliver `work/v24/review/sprcha_vzpriamene.png` and `work/v24/review/V24_CAM_SHOWER_UPRIGHT.json`. Record the confirmed camera in PNG metadata and verify it by reading the PNG. The sidecar records the source hash, Blender build, frame, full camera and render settings, and final PNG SHA-256. The head fits the proposed frame. A second PNG `sprchova_hlavica_vzpriamene.png` is reserved for an upright head crop only if the head falls outside the primary at the required scale.
3. Check upright verticals and the legibility of the exposed glass-to-channel-to-floor junction, entry, drain, and head. Recheck V22 and preference hashes with zero scene saves. Michal decides whether the visible junction is sufficient. The V22 Orchestrator records the visual disposition. A geometry or material request returns to V22 and a revised source needs a new identity and acceptance before transfer.

### Grant B · Local bathroom append into a V23 derivative

Begin only after Michal explicitly accepts the Grant A PNG and its V22 identity. Issue a separate fresh execution grant. Hash-check both inputs, make and verify a byte-copy backup at `work/v24/backup/kysucka_chata_interier_walk_v23.before_v24.blend`, and take a separate V23 byte copy at `work/v24/.kysucka_chata_interier_walk_kupelna_v24.staging.blend`. Preserve both original inputs.

**Donor inventory measured from V22.** Export `57_BATHROOM_V22` from a separate isolated background process into `work/v24/transfer/bathroom_v22_donor.blend`. The measured collection contains 60 objects, comprising 53 meshes, five V22 cameras, and two area lights. Export the four off-collection-only materials explicitly. The fifth assignment, graphite, already has collection users. Append this collection and the four explicit materials as local IDs with `link=False`.

| Material | Observed users and reason to carry it |
|---|---|
| `V22_Mineral \| warm limestone walls` | `V22_Tile_*` wall sheets carry the local tile finish. |
| `V22_Mineral \| dry floor` | `V22_Tile_Dry_Floor` carries the floor finish. |
| `V22_Cabinet \| dark oak recess` | Slider pulls, dark tracks and recessed plinth use it. |
| `V22_Oak \| warm brushed veneer` | Cabinet frames, shelf and slider fronts use it. |
| `V22_Opal \| matte diffuse privacy` | `V22_W01_Privacy_Insert` provides the matte bathroom-local pane. |
| `V22_Mirror \| warm diffuser` | `V22_Mirror_Diffuser` provides the emissive strip. |
| `V22_Graphite \| satin` | Drain, glass seals, flush controls, mirror bar and `V19_Shower_Glass_Foot` use it. |
| `V22_Shower \| honed mineral tray` | `V19_Shower_Stone` uses it. |
| `V22_Shower \| clear glass` | `V19_Shower_Glass` uses it. |
| `V22_Basin \| satin white glaze` | `V19_Basin_porcelain` uses it. |
| `V22_Mirror \| silvered glass face` | `V19_Bath_Mirror` uses it. |

- Keep the embedded shader trees with their IDs. The dependency scan found **zero image, shared node-group, driver, action, or external-library dependencies** for these roots. Carry `V22_LIGHT_MIRROR` for the enabled 27 W mirror light and `V22_LIGHT_EVENING` for the saved-disabled 7.5 W evening light. Preserve each light’s saved flags.
- Match the five named V19 objects by exact name, mesh name, world transform and bounds. Check their single baseline mesh slots in the order stone, glass, foot, basin, mirror: `V10_MAT_STONE_SLAB`, `V10_MAT_GLASS_CLEAR`, `V10_MAT_STEEL_BLACK`, `V19 Ceramic glaze`, `V10_MAT_STEEL_BRUSHED`. Set only their object-linked slots to the matching V22 materials above. Protect the measured wall mesh materials `MAT_INTERIOR_PLASTER` and `V10_MAT_PLASTER`, the portal trim `V10_MAT_OAK`, and the W01 mesh materials `MAT_GLASS` and `MAT_FRAME`. The W01 names are source-derived. Confirm actual donor and destination slots during Grant B.
- Snapshot V23 before append and compare after a fresh background open. Expect **1,076 objects**, **20 collections**, the exact transferred collection membership, **0 external libraries**, and five correct `OBJECT` slots with identical underlying mesh slots. Preserve the start camera `Záber 07 | Obývačka a krb`, its markers, both stairs, bathroom portal and pockets, B1 and gallery routes, and shared geometry. Compare flags by existing object and modifier name for all **392 viewport-disabled bevels**, **135 viewport-disabled weighted normals**, and **403 Geometry Nodes modifiers**. Compare object and collection sets against the V23 baseline plus the donor allowlist so the removed fence, forest, meadow, and exterior stairs stay absent.
- Use the accepted camera sidecar and the Grant A settings to compare V22 and V24. Check W01 from the same existing `V22_CAM_SOUTH` pose in both scenes using the saved day state and a second run with only `V22_LIGHT_EVENING` enabled in memory. Compare matte appearance and silhouette suppression. Reflections can differ with the V23 surroundings. Have Michal check the bathroom, B1 and gallery routes in the V24 GUI copy with his existing Walk Navigation settings.
- Promote the verified staging file to `work/v24/kysucka_chata_interier_walk_kupelna_v24.blend` and cold-open that exact final path. Record its size and SHA-256, source hashes, dependency and preservation checks, comparison images, and walk disposition. Remove the donor and temporary copies after successful cold reopen, Michal’s acceptance of the walk derivative, and verification of the retained recovery copy. On a failed check, stop promotion and retain the original V23 and verified backup.

Non-goals are a hallway start camera, stair redesign, other rooms, exterior changes, Git publication, preference changes, and architectural or site calibration.

Smallest next step: the Orchestrator decides whether to authorize Grant A as a review of the visible glass-to-floor junction.
