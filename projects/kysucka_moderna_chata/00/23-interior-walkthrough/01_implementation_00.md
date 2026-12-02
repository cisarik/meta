# V23 implementation — interior walk file without the exterior bulk

Persistent role identity: WORKER
Logical whole identity: kysucka-moderna-chata-interior-walkthrough-v23
Worker session ordinal: 01
Worker exchange ordinal: 01
Worker session target: fresh-worker-session
Native planning mode: not-used
Worker session profile: Fresh Implementation Worker
Phase: implementation
Task identity: INTERIOR-WALKTHROUGH-V23-IMPL — make one interior working copy that keeps the house, basement stair, and gallery stair, and removes the exterior bulk
Delivery route: manual Cooperator delivery
Reasoning recommendation: High — the strip must not take the basement stair, the gallery stair, or the shell with it
Recommended context capacity: approximately 250k tokens
Independence required: no
Session continuity reason: Michal ordered this route directly; the Orchestrator measured the load; this grant stands alone

Implementation authority: explicit
Exact baseline: project HEAD 3857e55f7b70fd4b6a0f40174457375f39e9eb57; canonical interior blender/kysucka_chata_interier.blend SHA-256 975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0, 437469874 bytes
Changed-path allowlist: work/v23/kysucka_chata_interier_walk.blend; work/v23/strip_exterior_v23.py; work/v23/strip_v23_diff.json; /tmp/v23_impl/; T/01_report_00.md
Implementation boundaries: copy the canonical interior, delete only the named exterior collections, and disable viewport evaluation of bevel and weighted-normal modifiers; do not edit the canonical file, preferences, or the V22 bathroom copy
Evidence tier: E1
Evidence tier basis: one reversible working copy; the canonical interior stays byte-identical
Validation ladder: not-used
Independent acceptance: not-required

## What Michal decided

On 2026-12-02 he ordered an interior walkthrough with gravity, including the existing way down to the basement and up to the gallery. The exterior is no longer part of this file and stays a separate line of work. Interior finish can continue after this copy opens in the GUI. This grant does not design a new stair and does not merge the V22 bathroom layer.

The Orchestrator measured the canonical file without saving it. A background open reads it in about 0.3 s. The GUI load is the heavy part: 2,522 objects, 2,895,559 base polygons, 563 geometry-node modifiers, 909 bevels, and 584 weighted normals. Packed images are 354,322,661 bytes. The fence collection alone has 405 bevels and 405 weighted normals. Exterior-named objects hold 1,734,833 of the base polygons. Both stairs are already in the file: `V19_STAIR_TREAD_01` through `_13` descend to the basement, and `V10_STAIR_treads` rises from about `Z 0.576` to the gallery at `Z 3.250`.

A Blender GUI, PID `28868`, has been running since 2026-12-01 16:04 and used about 4.3 GiB. Do not attach to it and do not quit it.

## Identity and route

Working directory: `R = /home/agile/Projects/kysucka_moderna_chata`
Trace directory: `T = /home/agile/meta/projects/kysucka_moderna_chata/00/23-interior-walkthrough`

Repository checkout topology: standalone checkout
Expected branch: main
Expected HEAD: 3857e55f7b70fd4b6a0f40174457375f39e9eb57

Tracked tree and index were clean. Local origin is `/home/agile/backups/git/kysucka_moderna_chata.git`. Do not fetch, merge, push, or commit. AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. Use `/home/agile/Applications/Blender/blender` 5.3.0, build `02f0899d78e3`, with `--background --factory-startup --disable-autoexec --threads 4 --python-exit-code 2`. Isolate `BLENDER_USER_CONFIG`, `XDG_CACHE_HOME`, `TMPDIR`, `TMP`, `TEMP`, and `PYTHONPYCACHEPREFIX` under `/tmp/v23_impl`. Set `PYTHONDONTWRITEBYTECODE=1` and `nice -n 10`. Require 10 GiB free RAM before the load. The global userpref `ae7a8626c3f41081ac7dde07f2ddcf2ab7d09c807a16ae2bdd5f6d233f88a9c0` must stay unchanged. If any Blender process has the canonical file or the new copy open, stop with `Status: BLOCKED`.

`work/v23/` must not already exist. `work/v22/` is the bathroom candidate and is not an input.

## Strip

Copy the canonical file to `work/v23/kysucka_chata_interier_walk.blend`, fsync, and require the source hash before the copy is opened. Open only the copy.

Delete these collections and their objects when the collection exists:

`V04_ORCHARD`, `V04_PLANTING`, `V04_YOUNG`, `V05_FENCE`, `V05_CAMERAS`, `V06_CAMERAS`, `V07_CAMERAS`, `V07_DETAILS`, `V07_MASTER_LITTER`, `V07_MASTER_STONES`, `V07_ROOT`, `V07_TERRAIN`, `V09_MASTER_LAWN_RENDER`, `V09_MASTER_MEADOW_RENDER`, `V10_HILL_FORESTS`, `V11_FOREST`, `V11_GRASS_CORE`, `V11_MASTER_FOREST_RENDER`, `V11_MASTER_MEADOW_RENDER`, `V11_MEADOW`, `V11_TERRAIN`, `V12_WORK_EXTERIOR_MEADOW`, `V13_COHERENT_EXTERIOR_MEADOW`, `V13_MEADOW_CLOUDS`, `V16_MASTER_MEADOW_RENDER`, `V16_MASTER_SHOULDER_RENDER`, `V16_SHOULDERS`, `V17_BOTANICAL_RENDER`, `V17_BROADLEAF_RENDER`, `V17_GROUND_COVER_RENDER`, `V17_GROUND_COVER_WORK`, `V17_NATURE_DETAIL`, `V17_TRAIL_EDGE_RENDER`, `70_SITE`, `95_LANDSCAPE_V04`, `96_SITE_V05`, `97_VEGETATION_V06`, `99_EXTERIOR_V11`, `99_NATURE_STUDY_V09`, `V20_FOUNDATION`, `V20_ENTRANCE_PATH`, `V20_B1_ENTRANCE`, `V20_Active_Derivatives`, `V20_RETAINED_ORIGINALS`.

Before deleting a collection, keep any of its objects whose name starts with `V19_STAIR`, `V10_STAIR`, `V10_GALLERY`, `V10_FLOOR`, `WALL_`, `W0`, or `D01`. Move each kept object to collection `23_KEPT_FROM_EXTERIOR` and name it in the diff. Do not delete `56_BASEMENT_V19`, `55_V10_STRUCTURE`, `55_V10_FURNITURE`, `10_ENVELOPE`, `20_ROOF`, `30_GLAZING`, `40_ENTRY_DETAILS`, or the camera collections.

On every remaining object, set `show_viewport` False on modifiers of type `BEVEL` and `WEIGHTED_NORMAL`. Leave `show_render` as it was. Do not disable geometry nodes; those modifiers still build cladding and furniture.

Purge unused datablocks, including images that no remaining object uses. Save only the working copy. Pack any image that is still used and was packed. External libraries must stay zero. Leave the scene camera as `Záber 07 | Obývačka a krb` if that object still exists. Do not add a rigid-body world and do not write Blender preferences. Gravity for walking stays Michal's own navigation preference.

Write `work/v23/strip_exterior_v23.py` so the same strip can be repeated on a fresh byte copy, and `work/v23/strip_v23_diff.json` with deleted collection names, kept objects, modifier counts before and after, file sizes, and the stair bounds below.

## Gates

Cold-open the saved copy in a new process and do not save. Require all of these:

- Canonical file still `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`, 437,469,874 bytes.
- Userpref still `ae7a8626c3f41081ac7dde07f2ddcf2ab7d09c807a16ae2bdd5f6d233f88a9c0`.
- Zero external libraries.
- `V19_STAIR_TREAD_01` and `V19_STAIR_TREAD_13` present, and `V10_STAIR_treads` present, with world bounds within 0.5 mm of a no-save read of the canonical file.
- `V10_GALLERY_slab` and `V10_FLOOR_oak_V19_STUDY` present and within 0.5 mm.
- None of the deleted collection names remain.
- Viewport-disabled bevel and weighted-normal count is reported. Geometry-node modifiers on the remaining shell and furniture are still enabled for the viewport.
- `git status --porcelain` in `R` shows no tracked change.

Remove `/tmp/v23_impl/`. If a gate fails after the copy exists, delete `work/v23/` and return `BLOCKED`. Do not repair the canonical file; it was not opened for writing.

## Authority and mutation axes

Positive authority: the changed-path allowlist; isolated Blender under `/tmp/v23_impl`; write `T/01_report_00.md` and read it back.

Negative authority: no write to `blender/kysucka_chata_interier.blend`, `work/v22/**`, `work/v20/**`, `work/v21/**`, preferences, or Git; no live MCP; no GUI attachment; no new stair, no bathroom merge, no asset download.

Repository mutation: work/v23/kysucka_chata_interier_walk.blend; work/v23/strip_exterior_v23.py; work/v23/strip_v23_diff.json
Host/remote mutation: temporary directory /tmp/v23_impl, removed before the report
Trace persistence: direct-write /home/agile/meta/projects/kysucka_moderna_chata/00/23-interior-walkthrough/01_report_00.md

External trace disposition: configured
Trace discovery: /home/agile/meta/projects/kysucka_moderna_chata/00/23-interior-walkthrough
Trace project key: kysucka_moderna_chata
Trace logical-whole projection identity: 23-interior-walkthrough
Trace authority: historical-evidence-only
Trace archival owner: COOPERATOR
Trace visibility: public
Trace companion outcome: report
Trace self-granted status: none
Cooperator delivery / trace destination: configured
Downloadable prompt filename: 01_implementation_00.md
Destination path: /home/agile/meta/projects/kysucka_moderna_chata/00/23-interior-walkthrough
Report filename: 01_report_00.md
Prompt persistence owner: ORCHESTRATOR
Report persistence owner: assigned WORKER
Git publication owner: COOPERATOR
Archival: wait-for-report

Stopping conditions: canonical hash or userpref changes; a Blender process holds the canonical file or the copy; a protected stair or floor bound moves; a deleted collection still exists; a tracked path changes. Planning authority is not active. This grant expires at the terminal report.

Completion and report contract: write `T/01_report_00.md` and read it back. Line 1 is exactly `### Report for ORCHESTRATOR_CHAT`. Echo `kysucka-moderna-chata-interior-walkthrough-v23`, `01`, `01` once. Include `Status`; `Phase-qualified result: implementation-PASS` only when every gate passed; the copy path, size, and SHA-256; object and modifier counts before and after; stair confirmation; canonical hash; userpref hash; `git status --porcelain`; `Report justification: new-mutation`; `Logical-whole closure: not-closed`; authority expiry; `Orchestration critique` with `MEASURED` and `LEAD`; `Resolved Execution Issues / Near-Misses`; and `Pre-Existing Failure Classification`. Remarks to Michal outside the report are Slovak, in the masculine. The report itself is English.

Authority expiry: this terminal report, cancellation, or supersession ends this grant. Retained context is not continuing authority.
