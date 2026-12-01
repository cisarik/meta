# V21 planning revision — measure the candidate before promotion

Persistent role identity: WORKER
Logical whole identity: kysucka-moderna-chata-canonical-interior-promotion-v21
Worker session ordinal: 02
Worker exchange ordinal: 01
Worker session target: fresh-worker-session
Native planning mode: required
Worker session profile: Planner
Phase: planning
Task identity: CANONICAL-INTERIOR-PROMOTION-V21-PLAN-REVISION — replace the unmeasured gates in the V21 planner artifact with a read-only inventory and one safe promotion procedure
Delivery route: manual Cooperator delivery
Reasoning recommendation: Medium — one read-only scene inventory decides whether the accepted bytes can move unchanged
Recommended context capacity: approximately 250k tokens
Independence required: no
Session continuity reason: the planner session that wrote the artifact is not a healthy continuity anchor in the Orchestrator chat

Planning cycle: targeted-revision
Prior planning report: T/01_report_00.md SHA-256 088acdb5f41e359ee5c57d2e0f39162337a46b23bb859a140e82aed4c9288b7e
Targeted revision basis: newly-identified-material-risk
Changed decision boundary: a cold check of the saved candidate must not import work/v20/validate_v20.py, work/v20/build_v20.py, or work/v19/build_basement_v19.py; collection digests, door poses, and a west pose that the artifact names but does not contain are not gates
Preserved unaffected decisions: promote work/v20/kysucka_chata_interier_pivnica_v20_chodnik.blend onto blender/kysucka_chata_interier.blend when this probe shows the bytes can move unchanged; backup work/v21/kysucka_chata_interier_pre_v21.blend of the current canonical file; sibling blender/_v21_sibling_probe.blend opened without a save; same-filesystem rename; cold open of the final path; rollback from the backup; no git add or commit; exterior checkpoint unchanged; FT-V20-01, FT-V20-02, FT-V20-03, the bathroom, the bedrooms, and R-V18-01 stay out of scope
Automatic targeted revisions used: 1

Planning layer: implementation-planning
Orchestration planning owner: ORCHESTRATOR
Worker planning scope: read-only inventory of the two _chodnik scenes and a revised promotion procedure whose every numeric gate is printed by this probe
Plan disposition: approval-gated
Implementation in same Worker session: allowed
Planning stop event: terminal planning report submitted
Execution authority event: explicit ORCHESTRATOR prompt with Native planning mode: not-used
Post-plan implementation session: current-worker-session
Maximum plan-only cycles: 1

## Why this revision exists

`T/01_report_00.md` is the received planner artifact. It does not start with `### Report for ORCHESTRATOR_CHAT` and it is not accepted. Leave that file unchanged.

The artifact recommends a byte copy and then tells the implementation to require "the three measured collection digests", "the recorded door poses", and "the temporary west pose above". None of those values are in the artifact. It also tells the implementation to run `work/v20/validate_v20.py`. That file loads `build_v20.py` through `runpy`, and `build_v20.py` loads `work/v19/build_basement_v19.py`. Those modules are builders. A cold open of the saved candidate must not import them and must not save the scene.

`/tmp/v21_plan` was absent when the artifact was reviewed. Treat frame 181, 262 packed images, 557 B1 objects, and zero external inputs as hypotheses from older reports, not as measurements of hash `975e278c…`. The figure 245 entrance objects is from `03_report_03.md` on the pre-foundation candidates. Remeasure.

## Goal

Return one decision-complete revision. This exchange does not copy, replace, pack, unpack, or save a scene.

Recommend byte-identical promotion only if the interior candidate has no unpacked image, sound, font, movie, or library whose path would change meaning when the same bytes are opened from `blender/` instead of `work/v20/`, and the three shared collections match the exterior. Otherwise recommend one path-fixed copy, name the files that must be packed or remapped, and state that acceptance binds to the new hash. Do not perform that fix.

## Baseline to reconfirm

Working directory: `R = /home/agile/Projects/kysucka_moderna_chata`
Trace directory: `T = /home/agile/meta/projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21`

Repository checkout topology: standalone checkout
Expected branch: main
Expected HEAD: f600c7a8e69a23a029559872652302ac299c2aea

Pinned hashes that must be unchanged at the end:

- `work/v20/kysucka_chata_interier_pivnica_v20_chodnik.blend` `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`, 437,469,874 bytes
- `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366`, 446,322,779 bytes
- `blender/kysucka_chata_interier.blend` `c607cb21fbdb289b49f05596004b403e7dd5f96a64e900ce42ed8485f6a30449`, 420,066,660 bytes
- `/home/agile/.config/blender/5.3/config/userpref.blend` `ae7a8626c3f41081ac7dde07f2ddcf2ab7d09c807a16ae2bdd5f6d233f88a9c0`

Local origin is `/home/agile/backups/git/kysucka_moderna_chata.git` at the same project commit. Public GitHub `main` `8218cb3a27a247cc73de940462d21f3bebc27f8a` is not scene authority. Do not fetch, merge, or push. AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. Meta HEAD `35fe126cfd893aed90dd87822aca1540736df83e`. Untracked files under `T/` are this trace. Do not edit them.

Mandatory reading: `T/00_handout.md`, `T/00_notes.md`, `T/01_planning_00.md`, `T/01_report_00.md`, and `R/docs/OPERATIONS.md` section `blender-local-v1`. Worker spine: `.ap/AP.md` WORKER row, RF-03, RF-06, and §18; `.ap/AP_WORKER.md` Worker Session Target and Reporting; `.ap/PROMPT_CONTRACTS.md` Worker Report Header, Planning Record, and Mutation Axes Record.

## Execution route

Bound route: isolated headless Blender 5.3.0 at `/home/agile/Applications/Blender/blender`, build hash `02f0899d78e3`. This is read-only use of `blender-local-v1`. Live MCP and attachment to a GUI are prohibited.

Before the first scene load, record available RAM and the userpref hash. Read `/proc/<pid>/fd` for every `blender` process. PID `8491` was a live GUI at issuance. If any descriptor resolves to one of the three pinned blend paths, stop with `Status: BLOCKED`. If the binary is not the build above, stop.

Run with `nice -n 10`, `--background --factory-startup --disable-autoexec --threads 4 --python-exit-code 2`, and `BLENDER_USER_CONFIG`, `XDG_CACHE_HOME`, `TMPDIR`, `TMP`, `TEMP`, and `PYTHONPYCACHEPREFIX` under `/tmp/v21_plan`, plus `PYTHONDONTWRITEBYTECODE=1`. The probe script stays under `/tmp/v21_plan`. Load one scene at a time. Require at least 10 GiB available RAM before each load. Do not save, pack, or unpack. Remove `/tmp/v21_plan` before the report. The userpref hash must match afterwards.

The probe script must not import `validate_v20.py`, `build_v20.py`, or `build_basement_v19.py`.

## Required inventory

1. Restate the three SHA-256 values, sizes, project HEAD, userpref before and after, GUI PID and whether it held a pinned blend, and removal of `/tmp/v21_plan`.

2. From the interior candidate, report startup frame and the exact camera name; unit scale; external library count and paths; every unpacked image, sound, font, and movie clip with its filepath; packed-image count. Quote any relative or missing path that would change meaning under `blender/`.

3. For `V20_B1_ENTRANCE`, `V20_FOUNDATION`, and `V20_ENTRANCE_PATH` in the interior and then in the exterior, report object count and a digest of sorted object name, type, and `matrix_world` rounded to six decimals. List door objects and their rotation. Count stones and path slabs by the names present. Report whether `56_BASEMENT_V19` exists and its object count. For everything else, report counts only. State whether the three collections are content-identical. Put the measured entrance count beside the older expectation of 245, and the stone and slab counts beside 53 and 31.

4. Name saved cameras that show the living room, the interior descent, B1, and the mouth of the exterior entrance. If one view has no saved camera, say so. Do not invent an unsaved west pose. Do not render.

5. If the three collections match, the later implementation may cite `03_report_03.md` and `05_report_00.md` against input hash `975e278c…` and may run one targeted two-access sample only under the implementation grant, in memory, without a save and without the builder modules. This revision does not run that sample. If a transform differs, name the 3D checks to recompute later.

6. Give the implementation sequence with the measured gates written out: backup of `c607cb21…` to `work/v21/kysucka_chata_interier_pre_v21.blend`; sibling copy `blender/_v21_sibling_probe.blend`; no-save open; same-filesystem replace of the canonical path; fresh cold open of that exact path; rehash of the backup and both checkpoints. On failure, restore the backup and rehash the restored canonical file. Name the temporary paths to delete. Michal retains the backup and both V20 checkpoints. The grant must not `git add` or commit.

## Authority and mutation axes

Positive authority: read `R`, `R/work/v20/**`, and `/home/agile/meta/projects/kysucka_moderna_chata/00/**`; run the isolated probe only inside `/tmp/v21_plan`; return the complete English report in the session output.

Negative authority: no writes under `R/blender/**`, `R/work/**`, or `/home/agile/meta/**`; no edit of `T/01_report_00.md`; no scene save, pack, or unpack; no import of the three builder or validator modules named above; no live MCP; no preference change; no install; no asset download; no Git operation; no closure signal.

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
Downloadable prompt filename: 02_planning_00.md
Destination path: /home/agile/meta/projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21
Report filename: 02_report_00.md
Prompt persistence owner: ORCHESTRATOR
Report persistence owner: ORCHESTRATOR
Git publication owner: COOPERATOR
Archival: wait-for-report

Relay basis: Plan Mode does not write the report file. Return the complete report in the session. Do not write `T/02_report_00.md` and do not replace `T/01_report_00.md` with a shortened plan.

Evidence tier: E0
Evidence tier basis: this exchange only measures the pinned scenes; it does not replace the canonical file
Validation ladder: not-used
Independent acceptance: not-required

Stopping conditions: a pinned hash or project HEAD differs; a Blender process holds one of the three blend paths; preferences change; available RAM is below 10 GiB before a load; the temporary directory remains; a scene save or a canonical replace is requested. This is the only targeted revision. Planning authority expires at the terminal report.

Completion and report contract: line 1 is exactly `### Report for ORCHESTRATOR_CHAT`. Echo `kysucka-moderna-chata-canonical-interior-promotion-v21`, `02`, `01` once. Include `Status`; `Phase-qualified result: not-applicable`; start and end project commit; changed files none; the measured gates; the one promotion method; `Report justification: new-evidence`; `Logical-whole closure: not-closed`; authority expiry; `Orchestration critique` with `MEASURED` and `LEAD`; `Resolved Execution Issues / Near-Misses`; and `Pre-Existing Failure Classification`. The Orchestrator saves the session text to `T/02_report_00.md`.

Authority expiry: this terminal planning report, cancellation, or supersession ends this grant. Retained context is not continuing authority.
