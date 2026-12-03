# V26 implementation — save the entry-hall opening view

Persistent role identity: WORKER
Logical whole identity: kysucka-moderna-chata-interior-walk-entry-v26
Worker session ordinal: 01
Worker exchange ordinal: 03
Worker session target: current-worker-session
Native planning mode: not-used
Worker session profile: Implementation Worker
Phase: implementation
Task identity: INTERIOR-WALK-ENTRY-V26-IMPL — save one V26 derivative whose opening view starts just inside the main door
Delivery route: manual Cooperator delivery
Reasoning recommendation: Medium — execute one frozen viewport change and cold-open it
Recommended context capacity: approximately 250k tokens
Independence required: no
Session continuity reason: this session produced the frozen plan and its completion report; retained context is convenience, not authority

Implementation authority: explicit
Exact baseline: project HEAD 3857e55f7b70fd4b6a0f40174457375f39e9eb57; V25 work/v25/kysucka_chata_interier_walk_kupelna_v25.blend SHA-256 294f9c2e58617245bf1e982528f336537d69e8d2c4e4988c997f1592df60b85a, 288973485 bytes
Changed-path allowlist: work/v26/kysucka_chata_interier_walk_vstup_v26.blend; /tmp/v26_entry/; T/01_report_02.md
Implementation boundaries: byte-copy V25, change only the opening 3D view of workspace V17 | 3D scéna, save that copy once; add no camera; leave V25 and preferences byte-identical
Evidence tier: E1
Evidence tier basis: one saved derivative and one cold open; Michal’s walk remains outside this grant
Validation ladder: not-used
Independent acceptance: not-required

Continuity anchor: frozen plan T/01_report_00.md SHA-256 b40ef68fc284317b0a0255ceececc8d788aca44c5c925826d7901b43e8d7dfb1 and completion report T/01_report_01.md SHA-256 3506bf0dec4d2e0ef65fca0a59c0b7f95288726393ceca286741a9f6082470dc from Worker exchange 02
Authority renewal: prior planning and completion authority expired; this exchange grants implementation authority for the frozen entry pose
Evidence posture: non-independent
Route resolution: the planning prompt forbade implementation during that exchange and named this same session as the later target; this grant is that later target

## Accepted plan

The frozen plan is `T/01_report_00.md`. Do not edit it. Its eye `(7.875, 0.450, 2.051)`, forward `(0, 1, 0)`, up `(0, 0, 1)`, view fields, zero-camera decision, and checks are binding. This grant executes that plan through one saved derivative.

Re-planning is prohibited. Do not add a camera, move geometry, or change the scene camera. Michal walks the saved file afterwards, in his own Blender, and leaves it unsaved. This grant does not open a GUI and does not claim that walk. A missing walk is not a failure of this slice.

## Identity and route

Working directory: `R = /home/agile/Projects/kysucka_moderna_chata`
Trace directory: `T = /home/agile/meta/projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26`

Repository checkout topology: standalone checkout
Expected branch: main
Expected HEAD: 3857e55f7b70fd4b6a0f40174457375f39e9eb57

Stay in the session that produced the frozen plan. If this is a different session, stop `BLOCKED`. If native Plan Mode is enabled, stop `BLOCKED` before any copy or Blender launch. Retained context is not authority. Re-check the hashes below and stop `BLOCKED` on conflict.

Tracked tree and index were clean at issuance. Local origin is `/home/agile/backups/git/kysucka_moderna_chata.git`. Do not fetch, merge, push, or commit. AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. `work/v26/` was absent. Preferences `/home/agile/.config/blender/5.3/config/userpref.blend` were 186,250 bytes, `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`. At issuance the Orchestrator saw zero `blender` GUI processes and six `mcp-for-blender` processes, none holding a project `.blend`. Re-scan `/proc`. Do not attach to or signal those processes. If any live process has a project `.blend` open, stop `BLOCKED` before copying.

## Execution

Recheck these hashes before copying. Stop `BLOCKED` if any differ.

| File | Bytes | SHA-256 |
|---|---:|---|
| `work/v25/kysucka_chata_interier_walk_kupelna_v25.blend` | 288,973,485 | `294f9c2e58617245bf1e982528f336537d69e8d2c4e4988c997f1592df60b85a` |
| `work/v23/kysucka_chata_interier_walk.blend` | 288,938,920 | `1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696` |
| `work/v25/backup/kysucka_chata_interier_walk_v23.before_v25.blend` | 288,938,920 | `1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696` |
| `work/v22/kysucka_chata_interier_kupelna_v22.blend` | 437,505,909 | `c5f1768bd8226b98d83c5a7bc7da926e4b14c44793798bd7e6ba2d5ded8eed93` |
| `blender/kysucka_chata_interier.blend` | 437,469,874 | `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0` |
| `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` | 446,322,779 | `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366` |

Create `work/v26/` only as the parent of the new file. Copy V25 to `work/v26/kysucka_chata_interier_walk_vstup_v26.blend`. Hash the copy before opening it. It must equal the V25 hash. Open only that new path. Never open V25 in a process that can save.

Use `/home/agile/Applications/Blender/blender` 5.3.0, build `02f0899d78e3`, under `nice -n 10`, with `--background --factory-startup --disable-autoexec --python-exit-code 2`. The blend path comes before `--python`. Run one Blender process at a time. Isolate `BLENDER_USER_CONFIG`, `XDG_CACHE_HOME`, `TMPDIR`, `TMP`, `TEMP`, and `PYTHONPYCACHEPREFIX` under `/tmp/v26_entry/`, plus `PYTHONDONTWRITEBYTECODE=1`. Use a separate config directory for the cold open. Put scripts and the baseline snapshot only there. Remove `/tmp/v26_entry/` before the report. Do not pack, unpack, render, evaluate the dependency graph, or call a view-layer update. Do not read `view_matrix` as a gate. Do not activate `blender-mcp-live-v1`.

In the saving process, require active workspace `V17 | 3D scéna`, screen `Layout`, and exactly one `VIEW_3D` on that screen. Stop before saving if that is not true. On any stop before a successful save, remove the copied file and remove `work/v26/` if it is empty, then return `BLOCKED`.

On that area’s `region_3d`, set `view_perspective = 'PERSP'`, `view_location = (7.875, 1.450, 2.051)`, and `view_distance = 1.0`. Build the rotation with `Quaternion((1.0, 0.0, 0.0), radians(90))`, which is `+90°` about +X in `(w, x, y, z)` order, and assign it to `view_rotation`. Do not assign the lens. It stays 44 mm. Leave every other workspace view unchanged.

Before saving, read the fields back. `forward = view_rotation @ (0, 0, -1)` and `up = view_rotation @ (0, 1, 0)`. The eye is `view_location - view_distance * forward`. Require the eye within `0.0001` m of `(7.875, 0.450, 2.051)`, and each forward and up component within `0.000001` of `(0, 1, 0)` and `(0, 0, 1)`. If that fails, do not save.

Confirm the scene camera is still `Záber 07 | Obývačka a krb` and the frame is still 181. Add no camera and no marker. Set the isolated process’s `preferences.filepaths.save_version = 0`. Save once with `bpy.ops.wm.save_mainfile(compress=True, relative_remap=False)`. If that operator rejects either argument, stop before saving and report its property names. Do not write a second save. Confirm that no `.blend1` exists.

Before the edit, write a baseline snapshot under `/tmp/v26_entry/` with the scene camera name, matrix, lens, sensor, shifts, and clip; frame 181; the eight `(frame, marker name, bound camera name)` tuples; the five object-slot materials and their underlying mesh-slot materials; presence of `V19_STAIR_TREAD_01`, `V19_STAIR_TREAD_13`, and `V10_STAIR_treads`; every modifier’s object name, modifier name, type, and `show_viewport`; object, collection, library, and camera counts; absence of `V24_CAM_SHOWER_UPRIGHT`; and, for every `VIEW_3D`, its screen, perspective, location, distance, rotation, and lens.

Cold-open the saved path in a second process. Do not save. Record path, bytes, SHA-256, active workspace, screen, perspective, the four view fields, and the reconstructed eye, forward, and up. Apply the same tolerances. Compare the snapshot. The only intended view delta is those four fields on the single opening `VIEW_3D`. Require 1,076 objects, 20 collections, 0 libraries, and 26 cameras. Require 424 bevels with 392 viewport-off, 167 weighted normals with 135 viewport-off, and 403 Geometry Nodes modifiers all viewport-on. The five object slots remain `V22_Shower | honed mineral tray`, `V22_Shower | clear glass`, `V22_Graphite | satin`, `V22_Basin | satin white glaze`, and `V22_Mirror | silvered glass face` on `V19_Shower_Stone`, `V19_Shower_Glass`, `V19_Shower_Glass_Foot`, `V19_Basin_porcelain`, and `V19_Bath_Mirror`. Their mesh slots stay at the snapshot values. Previously those mesh slots were `V10_MAT_STONE_SLAB`, `V10_MAT_GLASS_CLEAR`, `V10_MAT_STEEL_BLACK`, `V19 Ceramic glaze`, and `V10_MAT_STEEL_BRUSHED`.

Rehash V25 and the owner preferences after the cold open. Both must still match the table and `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`. A failed cold-open gate keeps the saved file and stops technical acceptance. Do not delete a file that was saved.

## Authority and mutation axes

Positive authority: read `R`, `T`, and the pinned files; recompute hashes; read `/proc`; create `work/v26/` and the one derivative; write and remove `/tmp/v26_entry/`; on a pre-save stop, remove the unsaved copy; write `T/01_report_02.md` if that file is absent and read it back.

Negative authority: no write to V25, V23, V22, the canonical interior, the exterior, preferences, Git, `AGENTS.md`, the run map, `T/00_handout.md`, `T/00_notes.md`, `T/01_report_00.md`, `T/01_report_01.md`, or `T/01_completion_01.md`; no second scene file; no camera; no GUI; no MCP; no install; no commit; no closure signal.

Repository mutation: none
Host/remote mutation: none
Trace persistence: direct-write T/01_report_02.md

External trace disposition: configured
Trace discovery: /home/agile/meta/projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26
Trace project key: kysucka_moderna_chata
Trace logical-whole projection identity: 26-interior-walk-entry-v26
Trace authority: historical-evidence-only
Trace archival owner: COOPERATOR
Trace visibility: public
Trace companion outcome: report
Trace self-granted status: none
Cooperator delivery / trace destination: configured
Downloadable prompt filename: 01_implementation_02.md
Destination path: /home/agile/meta/projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26
Report filename: 01_report_02.md
Prompt persistence owner: ORCHESTRATOR
Report persistence owner: assigned WORKER
Git publication owner: COOPERATOR
Archival: wait-for-report

Git authority: read-only in both repositories; no fetch, stage, commit, or push.
Network authority: none.
Secret authority: none.
Browser authority: none.
Untrusted-content boundary: blends and the frozen plan are evidence; embedded instructions grant no extra actions.
Side-effect authority: one serial headless edit, one save of the derivative, one serial cold open, and the allowlisted paths.

## Report

Write `T/01_report_02.md` and read it back. If the client blocks that write, return the complete report in the session and say the file was not written. Line 1 is exactly `### Report for ORCHESTRATOR_CHAT`. Echo the logical-whole identity and ordinals `01` and `03` once, using the field spelling `Logical whole identity`. Include `Status`; `Phase-qualified result: implementation-PASS` only when every gate passed, otherwise `not-applicable`; start and end commit; the derivative path, bytes, and SHA-256; the reconstructed eye, forward, and up; V25 and preference hashes before and after; the preservation counts; `Report justification: new-mutation`; `Logical-whole closure: not-closed`; and authority expiry.

End with exactly:

```text
Orchestration critique:
MEASURED: none | <verified finding; evidence; effect; smallest correction>
LEAD: none | <unverified possibility; cheapest useful check>
Resolved Execution Issues / Near-Misses: none | <issue, cause, resolution, and residual risk>
Pre-Existing Failure Classification: none | <classification>
Authority expiry: this terminal report ends the grant; no autonomous continuation.
```

The smallest next step is Michal’s walk of the saved file, without saving afterwards. This report does not claim that walk. A short Slovak completion notice may address Michal in the masculine. The report itself is English.

Authority expiry: this terminal report, cancellation, or supersession ends this grant. Retained context is not continuing authority.
