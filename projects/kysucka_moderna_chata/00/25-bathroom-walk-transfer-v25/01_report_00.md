# V25 bathroom transfer into the V23 walk scene

## Result and write boundary

Create one derivative of the pinned V23 scene with the accepted V22 bathroom. V24 records Michal’s “Vsetko prijimam” for the pinned PNG and V22 source, including the weak drain contrast and buried physical glass edge. Use that PNG as the predecessor for V25. The V22 written disposition belongs to its Orchestrator. Judge V25 on the transfer, appearance match, privacy and walking.

The recovery original is `work/v23/kysucka_chata_interier_walk.blend`, a read-only input. The following table is the **entire changed-file allowlist** for the later implementation grant.

| Role | Path |
|---|---|
| Verified byte backup | `work/v25/backup/kysucka_chata_interier_walk_v23.before_v25.blend` |
| Donor | `work/v25/transfer/bathroom_v22_donor.blend` |
| Staging candidate | `work/v25/.kysucka_chata_interier_walk_kupelna_v25.staging.blend` |
| Final file | `work/v25/kysucka_chata_interier_walk_kupelna_v25.blend` |
| Shower still | `work/v25/review/sprcha_v25.png` |
| W01 day | `work/v25/review/w01_den.png` |
| W01 evening | `work/v25/review/w01_vecer.png` |

Reads of pinned inputs are allowed. Exclude writes to V22, V23, V24 review, the canonical interior, the exterior, preferences, Git, `AGENTS.md` and Meta. Use inline validation and session output for evidence. Suppress Blender versioned saves so no `.blend1` files appear. The hallway start, stair redesign, other rooms, exterior changes and architectural or site claims are outside the grant.

## Transfer and preservation checks

1. Recheck the pinned bytes, local Git baseline, path availability, Blender build and `/proc` gate before opening inputs. Record current owner preferences by hash. A preference difference is an observation to preserve. Use `blender-local-v1`, with separate, serial background processes for V22 and V23, factory startup, autoexec disabled, isolated settings and Python error propagation. Leave the existing GUI and MCP processes alone.
2. Before file creation, read the V22 donor closure and the five recipient object signatures. Snapshot the unmodified V23 and compare exact names, mesh names, world transforms, dimensions, bounds and original slots. Preflight donor ID names against V23 by datablock type. A collision, unexpected dependency or geometry mismatch stops the transfer before writing. Copy V23 byte-for-byte to the backup and staging paths, and verify both against the pinned V23 hash before modifying staging.
3. Export only `57_BATHROOM_V22` and the four explicit materials below to the donor, with its embedded shader trees. Check the inherited inventory of **60 objects**, comprising **53 meshes, five cameras and two lights**, with zero images, shared node groups, drivers, actions or external libraries in the donor dependency closure. Append the collection and explicit materials locally with `link=False`. `V22_Graphite | satin` comes through the collection. Preserve saved light flags and power for `V22_LIGHT_MIRROR` (enabled, 27 W) and `V22_LIGHT_EVENING` (disabled, 7.5 W).
4. Apply only the five object-level `OBJECT` material overrides below. Keep the underlying mesh slots and all other objects’ assignments intact.

| V23 object | Original mesh-slot material | V22 object override |
|---|---|---|
| `V19_Shower_Stone` | `V10_MAT_STONE_SLAB` | `V22_Shower \| honed mineral tray` |
| `V19_Shower_Glass` | `V10_MAT_GLASS_CLEAR` | `V22_Shower \| clear glass` |
| `V19_Shower_Glass_Foot` | `V10_MAT_STEEL_BLACK` | `V22_Graphite \| satin` |
| `V19_Basin_porcelain` | `V19 Ceramic glaze` | `V22_Basin \| satin white glaze` |
| `V19_Bath_Mirror` | `V10_MAT_STEEL_BRUSHED` | `V22_Mirror \| silvered glass face` |

5. Save staging in the V23 startup state and reopen it in a fresh background process. Expect **1,076 objects, 20 collections and zero external libraries**. Verify the exact donor additions and the five overrides. Compare existing objects and modifiers by name for **392 viewport-disabled bevels**, **135 viewport-disabled weighted normals** and **403 Geometry Nodes modifiers**. Preserve `Záber 07 | Obývačka a krb`, its markers, both interior stairs, the bathroom portal and pockets, the WC, basin and shower envelopes, the cabinet and matte W01 insert, and the B1 and gallery routes. Verify the shared wall, portal and W01 mesh slots against V23. Compare object and collection sets to confirm that forest, meadow, fence, terrain and the exterior stair remain in the exterior branch.

## Render, walk and promote

- **Shower.** On a disposable in-memory open of staging, evaluate frame **181**, subframe **0.0**, and confirm the marker selected `Záber 07 | Obývačka a krb`. Clear camera links in memory and assign the temporary `V24_CAM_SHOWER_UPRIGHT` using the pinned JSON’s `specified_matrix_world`. Copy `PERSP`, 35 mm, `VERTICAL`, 24 × 36 mm sensor, shifts `0.020953910425305367` and `0.24907320737838745`, and clips `0.014999999664723873`–`1000.0` m. Verify the evaluated camera immediately before render and in the render callback. Use the sidecar’s maximum matrix-element difference of `1e-6` and up deviation of `0.001°`. Keep the temporary camera and marker changes out of the saved scene.
- **Render profile.** Copy Cycles CPU, 64 samples, adaptive sampling off, seed 0, animated seed off, eight fixed threads and CPU OpenImageDenoise Accurate/High with `RGB_ALBEDO_NORMAL`. Use 1200 × 1800 at 100%, square pixels, AgX/None, exposure 0, gamma 1, sRGB, PNG RGBA 8-bit, compression 15, and Follow Scene color management. Disable stamp, border and film transparency. Keep compositing and sequencer enabled. Retain the saved V23 world and scene lighting with the appended lights in their saved states. The sidecar names `V16_WORLD_MEADOW_BALANCE` for V22. Record the actual V25 world during readback. Route the output to the named V25 PNG. Compare upright framing, glass and foot, entry, drain, head, finishes and lighting with the accepted predecessor.
- **W01.** Use the exact existing `V22_CAM_SOUTH` pose in V22 and staging, with the same render profile and camera-selection procedure. Render the saved day state first. For evening, enable only `V22_LIGHT_EVENING` in memory. Compare the matte insert and silhouette suppression. Allow reflection differences caused by the V23 surroundings. To keep the allowlist exact, use the two named W01 paths first for V22 reference renders, retain their PNG bytes in the comparison process, then replace those two outputs with the V25 renders and record both comparisons. Persist the saved day state in the scene.
- **Walk and promotion.** Have Michal walk the staging file without saving, from the living-room start to the bathroom, B1 and gallery, using his then-current preferences. If there is a slowdown, compare with V23 on the same route, machine, viewport and preferences. No historical V23 FPS is available. If a check fails, retain staging and the verified backup and stop promotion. After the staging checks pass, close the walk copy and atomically rename staging to the unused final path. Cold-open that exact final path in a fresh isolated process and repeat the semantic checks. If cold verification fails, return the candidate to staging and report the failure.
- **Evidence and cleanup.** Record the final byte count and SHA-256, protected-input and preference rechecks, structural and visual comparison results, the walk note, and the original and backup recovery paths. Retain the donor until the exact final file passes cold open, Michal accepts the derivative, and V23 recovery is verified. Then remove only the named donor.

Implementation requires one new, complete Orchestrator grant with `Native planning mode: not-used`. The present exchange supplies the technical plan and its write boundary.
