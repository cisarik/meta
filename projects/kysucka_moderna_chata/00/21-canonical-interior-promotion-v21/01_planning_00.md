# V21 planning — promote the accepted interior into the canonical scene

Persistent role identity: WORKER
Logical whole identity: kysucka-moderna-chata-canonical-interior-promotion-v21
Worker session ordinal: 01
Worker exchange ordinal: 01
Worker session target: fresh-worker-session
Native planning mode: required
Worker session profile: Planner
Phase: planning
Task identity: CANONICAL-INTERIOR-PROMOTION-V21-PLAN — decide the exact local promotion of the accepted V20 interior onto `blender/kysucka_chata_interier.blend`, including dependency safety, shared-geometry parity, and rollback
Delivery route: manual Cooperator delivery
Reasoning recommendation: Medium — the route is a bounded file promotion; the open technical question is whether the accepted bytes can move directory unchanged
Recommended context capacity: approximately 250k tokens
Independence required: no

Planning cycle: initial
Prior planning report: none
Targeted revision basis: none
Changed decision boundary: none
Preserved unaffected decisions: none
Automatic targeted revisions used: 0

Planning layer: implementation-planning
Orchestration planning owner: ORCHESTRATOR
Worker planning scope: read-only inventory of the accepted V20 interior and exterior checkpoints, a decision between a byte-identical promotion and a path-fixed copy, and an exact implementation procedure for backup, sibling open, canonical replace, cold open, and rollback
Plan disposition: approval-gated
Implementation in same Worker session: allowed
Planning stop event: terminal planning report submitted
Execution authority event: explicit ORCHESTRATOR prompt with Native planning mode: not-used
Post-plan implementation session: current-worker-session
Maximum plan-only cycles: 1

## Goal and accepted constraints

Produce one decision-complete plan. This exchange does not copy, replace, or save a scene, and it does not write the Meta report file.

Michal selected V21: promote the accepted interior `work/v20/kysucka_chata_interier_pivnica_v20_chodnik.blend` to `blender/kysucka_chata_interier.blend` as the local file for later work. Keep both basement accesses. The shared entrance, foundation, and entrance path must match the accepted exterior. The previous canonical interior must remain recoverable by path and SHA-256. Geometry and material edits belong to later grants. V21 takes `FT-V20-04` only.

Leave these for a later decision by Michal: `FT-V20-01` lawn tufts at the path edge, `FT-V20-02` the 15 mm concrete-to-slate step, `FT-V20-03` the thin shadow under the fascia, the bathroom, the bedrooms, and `R-V18-01`. Do not plan fixes for them. Git commit and publication stay Michal's separate decision. Do not edit `00_RUN_MAP.md`.

Preserved product decisions:

- The source of the promotion is the exact interior bytes `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`, 437,469,874 bytes, unless this probe proves a path or packing change is required. Acceptance of a changed copy binds to that copy's new hash. The original checkpoint stays in place.
- The exterior checkpoint `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366`, 446,322,779 bytes, is the parity reference. Do not modify it.
- The current canonical interior `c607cb21fbdb289b49f05596004b403e7dd5f96a64e900ce42ed8485f6a30449`, 420,066,660 bytes, is the rollback source. Its Git blob id at HEAD is `3074b37a62d0a48cc3d66d7d31ffff4ece3268c8`. That id is not the SHA-256.
- `vychod.png` is an archive still from a temporary camera. That camera was not saved into the blend. Do not treat its absence from the file as a promotion defect.
- No structural, permit, energy, or site-calibration claim is implied.

## Verified Stage 1 baseline

The Orchestrator recorded the revalidation in `T/00_notes.md`. Reconfirm the pinned hashes before the probe. These identities were measured directly on 2026-12-01:

- Interior candidate `work/v20/kysucka_chata_interier_pivnica_v20_chodnik.blend`, 437,469,874 bytes, SHA-256 `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`.
- Exterior candidate `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend`, 446,322,779 bytes, SHA-256 `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366`.
- Canonical interior `blender/kysucka_chata_interier.blend`, 420,066,660 bytes, SHA-256 `c607cb21fbdb289b49f05596004b403e7dd5f96a64e900ce42ed8485f6a30449`. It is a tracked file. The project working tree and index were clean.
- `blender/` and `work/` are on the same ext4 filesystem, device `66306`, mount `/`. A later same-directory rename can be atomic.
- `work/v21/` did not exist.
- Five archive PNGs under `T/../20-basement-dual-access-and-interior-integration-v20/renders/2026-11-25_svetove-strany/` match the V20 closure hashes: `zapad.png` `6dbe739f1f4df74cefc8830b5e07978aced2009af7f2de4c9689aee4a02c6408`, `sever.png` `2995a61ebd8fbcd92f3955c64d6d5ee357afd3b15a3e890b9ac29f0d21eaacd9`, `juh.png` `b638d07cd8870d6984b47eda40275293baf6a43573deba580e7f5965d76f44f7`, `vychod.png` `0d919448a35ce9402ceb4ae26b75b19013065f95f3c65cc226b7fa61aec5c738`, `spojenie.png` `180e3ac82063d050e57be871869644a369c2f6e14ff89b948046b9a320ee1510`.
- V20 closure is `acceptance-PASS`. `05_report_00.md` records an exterior cold open: zero external libraries, foundation 53, entrance digest unchanged from the earlier build, path collection 47 objects and 31 flags. `03_report_03.md` recorded 245 shared entrance objects on the pre-foundation candidates, not on these `_chodnik` bytes. Stage 1 did not reopen either blend. Measure the `_chodnik` files. The handout's 245 / 53 / 31 figures are expectations, not a new measurement.
- Project HEAD `f600c7a8e69a23a029559872652302ac299c2aea`. Local origin is `/home/agile/backups/git/kysucka_moderna_chata.git` at that commit. Public GitHub `cisarik/kysucka_moderna_chata` `main` is `8218cb3a27a247cc73de940462d21f3bebc27f8a`. Scene authority is the local files.
- Meta HEAD and public `cisarik/meta` `main` are `35fe126cfd893aed90dd87822aca1540736df83e`. AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`, `ap doctor` PASS, variant `stable`.
- Blender binary `/home/agile/Applications/Blender/blender` is 5.3.0, build hash `02f0899d78e3`. Global preferences `/home/agile/.config/blender/5.3/config/userpref.blend` were `ae7a8626c3f41081ac7dde07f2ddcf2ab7d09c807a16ae2bdd5f6d233f88a9c0` before and after a version probe that used a temporary `BLENDER_USER_CONFIG`.
- A live GUI, PID `8491`, user `agile`, started `2026-12-01 12:36:34`, parent systemd `--user`, `WAYLAND_DISPLAY=wayland-1`, cwd `/home/agile/Applications/Blender`, had no project `.blend` path in its file descriptors or maps. Classify it as unrelated owner work. Do not attach to it. Idle `mcp-for-blender` wrappers are not the inspection route.
- Available RAM at Stage 1 was about 22 GiB. `lsof` is not installed; use `/proc/<pid>/fd`.

## Sources, identity, and repository gate

Working directory: `R = /home/agile/Projects/kysucka_moderna_chata`
Trace directory: `T = /home/agile/meta/projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21`

Repository checkout topology: standalone checkout
Expected branch: main
Expected HEAD: f600c7a8e69a23a029559872652302ac299c2aea

Repository identity:

- Project checkout at `R`, branch `main`, expected HEAD `f600c7a8e69a23a029559872652302ac299c2aea`, tracked tree and index clean. Local origin is the backup path above, at the same commit. Public GitHub `main` at `8218cb3a27a247cc73de940462d21f3bebc27f8a` is not a gate failure and is not scene authority. Do not fetch, merge, or push.
- Governing AP: `d7023cf037f6d17885c3ede5c04812c61640da50` at `.ap`, gitlink equal to submodule HEAD.
- Meta repository `/home/agile/meta`, branch `main`, expected HEAD `35fe126cfd893aed90dd87822aca1540736df83e`. Untracked files under `projects/kysucka_moderna_chata/00_handout.md` and `T/` are Orchestrator and owner trace for this opening. Do not edit them. A later Meta commit that leaves the pinned scene hashes and project HEAD unchanged is `accepted-continuation`.

Mandatory reading:

- Worker spine actually needed: `.ap/AP.md` Semantic Authority and the WORKER minimum-reading row, RF-03, RF-06, and §18; `.ap/AP_WORKER.md` Worker Session Target and Reporting; `.ap/PROMPT_CONTRACTS.md` Worker Report Header, Planning Record, Plan-to-Execution Gate, Worker Exchange Identity, and Mutation Axes Record.
- `R/AGENTS.md` and `R/docs/OPERATIONS.md` section `blender-local-v1`.
- `T/00_handout.md` and `T/00_notes.md`.
- V20 evidence as measurements to re-read, not as authority to mutate: Meta `01_closure.md`, `03_report_03.md`, and `05_report_00.md` in `projects/kysucka_moderna_chata/00/20-basement-dual-access-and-interior-integration-v20/`.

Pinned hashes that must be unchanged at the end:

- `work/v20/kysucka_chata_interier_pivnica_v20_chodnik.blend` `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`
- `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366`
- `blender/kysucka_chata_interier.blend` `c607cb21fbdb289b49f05596004b403e7dd5f96a64e900ce42ed8485f6a30449`
- `/home/agile/.config/blender/5.3/config/userpref.blend` `ae7a8626c3f41081ac7dde07f2ddcf2ab7d09c807a16ae2bdd5f6d233f88a9c0`

## Execution route

Bound route: isolated headless Blender 5.3.0 at `/home/agile/Applications/Blender/blender`. This is a read-only use of the local binary named by `blender-local-v1` on this Linux workstation. Live MCP, any `tools.blender.*` call, and attachment to PID `8491` are prohibited.

Before the first scene load, record available RAM and the SHA-256 of the global userpref. Re-read `/proc` for every `blender` process. If any open file resolves to one of the three pinned blend paths, stop with `Status: BLOCKED` and do not load a scene. If PID `8491` is gone, or if it is still running without those paths, a separate background process may proceed. If the binary is not 5.3.0 build `02f0899d78e3`, stop.

Run probes with `nice -n 10`, `--background --factory-startup --disable-autoexec --threads 4 --python-exit-code 2`, and an isolated environment: `BLENDER_USER_CONFIG`, `XDG_CACHE_HOME`, `TMPDIR`, `TMP`, `TEMP`, and `PYTHONPYCACHEPREFIX` under `/tmp/v21_plan`, plus `PYTHONDONTWRITEBYTECODE=1`. Put the probe script only under `/tmp/v21_plan`. Load one scene at a time. Require at least 10 GiB available RAM before each load. Do not call any save, pack, or unpack operator. Remove `/tmp/v21_plan` completely before the report, including after a failed probe. The global userpref hash after the last probe must equal the hash recorded before the first probe.

## Required planning deliverables

Put all of the following in the session report. Do not render.

1. **Reconfirm the baseline.** State the three SHA-256 values, sizes, project HEAD, and the userpref hash before and after. State the live GUI PID and whether its descriptors included a pinned blend. State that `/tmp/v21_plan` is gone.

2. **Dependency inventory of the interior candidate.** From a no-save open of `975e278c…` at its current path, report: startup frame and camera name; unit scale; count and paths of external libraries; every image, sound, font, and movie clip that is not packed, with its filepath; count of packed images. Quote any relative or missing path that would change meaning when the same bytes are opened from `blender/` instead of `work/v20/`.

3. **Shared-geometry parity.** On the interior and then on the exterior, for `V20_B1_ENTRANCE`, `V20_FOUNDATION`, and `V20_ENTRANCE_PATH`, report collection presence, object count, and a digest of sorted object name, type, and `matrix_world` rounded to six decimals. Report door objects and their rotation. Count stones and path slabs by the names actually present, and compare them with the expected 53 stones and 31 slabs. Report whether `56_BASEMENT_V19` is present and its object count. For the rest of each file, report counts only. Do not dump meadow or forest instances. Say whether the three shared collections are content-identical between the two files. The earlier figure of 245 entrance objects is an expectation from `03_report_03.md`; report the measured `_chodnik` count beside it.

4. **What Michal will open.** Name the startup camera and frame. Identify saved cameras or view layers that show the living room, the interior descent, B1, and the mouth of the exterior entrance. If one of those views has no saved camera, name that gap and the smallest later control view. Do not render it in this exchange. If the shared collections match, the implementation plan may bind the existing collision evidence in `03_report_03.md` and `05_report_00.md` to input hash `975e278c…` and add one targeted check of both accesses. If a transform differs, name the 3D checks the implementation must recompute. Do not run a body sweep in this exchange.

5. **Recommend exactly one promotion method.** Choose byte-identical replacement of the canonical file with `975e278c…`, or a path-fixed copy whose new hash becomes the acceptance identity. Specify the implementation sequence without performing it: copy the current canonical file to `work/v21/kysucka_chata_interier_pre_v21.blend` and hash it; open the candidate bytes from a temporary sibling `blender/_v21_sibling_probe.blend` in a fresh process with no save; replace `blender/kysucka_chata_interier.blend` through a temporary file on the same filesystem; cold-open the exact canonical path in another fresh process; confirm the backup hash and both accepted checkpoint hashes. On a failed post-check, restore the backup and rehash the restored canonical file. State which temporary paths the implementation must delete and which backup Michal retains. State that the implementation grant must not `git add` or commit. The project working tree will show the tracked blend modified.

## Authority and mutation axes

Positive authority: read `R`, `R/work/v20/**`, and `/home/agile/meta/projects/kysucka_moderna_chata/00/**`; run the isolated headless probe only inside `/tmp/v21_plan`; return the complete English report in the session output.

Negative authority: no writes to tracked project files, `R/blender/**`, `R/work/**`, or `/home/agile/meta/**`; no scene save, pack, or unpack; no live MCP; no attachment to the GUI; no change to global Blender preferences; no package or runtime install; no asset download; no Git operation in either repository; no closure signal; no edit of `FT-V20-01` through `FT-V20-03`, the bathroom, the bedrooms, or `R-V18-01`.

Repository mutation: none
Host/remote mutation: bounded temporary directory /tmp/v21_plan for isolated headless read-only Blender inspection, removed before the report
Trace persistence: none

External trace disposition: configured
Trace discovery: /home/agile/meta/projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21
Trace project key: kysucka_moderna_chata
Trace logical-whole projection identity: 21-canonical-interior-promotion-v21
Trace authority: historical-evidence-only
Trace archival owner: COOPERATOR
Trace visibility: public
Trace companion outcome: report
Trace self-granted status: none
Cooperator delivery / trace destination: configured
Downloadable prompt filename: 01_planning_00.md
Destination path: /home/agile/meta/projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21
Report filename: 01_report_00.md
Prompt persistence owner: ORCHESTRATOR
Report persistence owner: ORCHESTRATOR
Git publication owner: COOPERATOR
Archival: wait-for-report

Relay basis: this project's Plan Mode client does not write the report file, so the Orchestrator is the report persister named before the exchange. Return the complete report in the session. Do not write `T/01_report_00.md`.

Evidence tier: E0
Evidence tier basis: this exchange only measures the pinned scenes and recommends a later reversible promotion; it does not replace the canonical file
Validation ladder: not-used
Independent acceptance: not-required

Stopping conditions: project HEAD or a pinned hash differs; a Blender process has one of the three blend paths open; preferences change across the probe; available RAM is below 10 GiB before a load; the temporary directory remains; an instruction asks for a scene save, a canonical replace, or a geometry edit. Stop at the terminal planning report. Planning authority expires there.

Completion and report contract: begin line 1 with exactly `### Report for ORCHESTRATOR_CHAT`. Echo coordinates `kysucka-moderna-chata-canonical-interior-promotion-v21`, `01`, `01` once. Include `Status: PASS`, `PARTIAL`, or `BLOCKED`; `Phase-qualified result: not-applicable`; start and end project commit; changed files none; validation of hashes, userpref before/after, RAM, GUI descriptors, and removal of `/tmp/v21_plan`; Git result no writes; the one recommended promotion method; deviations and risks; one smallest next step; `Report justification: new-evidence`; `Logical-whole closure: not-closed`; authority expiry; `Orchestration critique` with `MEASURED` and `LEAD`; `Resolved Execution Issues / Near-Misses`; and `Pre-Existing Failure Classification`. The Orchestrator will save the session text to `T/01_report_00.md`.

Authority expiry: this terminal planning report, cancellation, or supersession ends this grant. Retained context is not continuing authority.
