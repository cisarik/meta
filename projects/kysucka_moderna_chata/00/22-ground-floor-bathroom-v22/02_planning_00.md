# V22 planning revision — measure the open room before any layout

Persistent role identity: WORKER
Logical whole identity: kysucka-moderna-chata-ground-floor-bathroom-v22
Worker session ordinal: 02
Worker exchange ordinal: 01
Worker session target: fresh-worker-session
Native planning mode: required
Worker session profile: Planner
Phase: planning
Task identity: GROUND-FLOOR-BATHROOM-V22-PLAN-REVISION — replace the unmeasured bathroom layout with bounds from a no-save open of the canonical interior
Delivery route: manual Cooperator delivery
Reasoning recommendation: High — a 1.2 m room is decided by the real shell, leaf travel, and window
Recommended context capacity: approximately 250k tokens
Independence required: no
Session continuity reason: the session that produced the 01/01 artifact is not a healthy continuity anchor in the Orchestrator chat

Planning cycle: targeted-revision
Prior planning report: T/01_report_00.md SHA-256 d2dbd85123d5be9332db585f5bc9ed98af22f8c61b08a2be62f0714778e03974
Targeted revision basis: specifically-rejected-assumption
Changed decision boundary: every room, portal, leaf, window, and fixture coordinate in the layout is a world bound of a named object from a no-save open of SHA-256 975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0, or an envelope the report derives from those bounds
Preserved unaffected decisions: one ground-floor bathroom 03; test WC on the west, basin and storage on the south, shower on the east; witness diameter 0.700 m and height 2.100 m where it shows access; later working copy work/v22/kysucka_chata_interier_kupelna_v22.blend and collection 57_BATHROOM_V22; matte mineral surface, warm oak at the basin, muted graphite, face light at the mirror, and low evening light from the entry belong to the later grant; bedrooms, the technical room, and exterior work stay out; Git stays with Michal; Michal accepts the layout before implementation
Automatic targeted revisions used: 1

Planning layer: implementation-planning
Orchestration planning owner: ORCHESTRATOR
Worker planning scope: one no-save measurement of bathroom 03 and one layout whose every coordinate cites that measurement
Plan disposition: approval-gated
Implementation in same Worker session: allowed
Planning stop event: terminal planning report submitted
Execution authority event: explicit ORCHESTRATOR prompt with Native planning mode: not-used
Post-plan implementation session: current-worker-session
Maximum plan-only cycles: 1

## Why this revision exists

`T/01_report_00.md` is the received 01/01 artifact. Leave it unchanged. It does not start with `### Report for ORCHESTRATOR_CHAT`, it has no `Status`, and it names no Blender object. The Orchestrator does not accept its layout.

Its controlling sizes reproduce the V19 hypothesis: a 2.430 × 1.180 m shell is the 2.450 × 1.200 m box minus 10 mm on every side; the portal stays at `X 3.470` and `4.370`; the aisle is 800 mm and the portal 900 mm; the soffit is `Z +3.050`; W01 uses `Z +1.350–2.500`. Those are not yet scene measurements. The pocket-track shift, split-wall derivatives, fixed-glass channel, and opal insert in that artifact are not preserved decisions.

This is the one targeted revision. There is no second automatic revision.

## Goal

Open the canonical interior, measure the built shell, and recommend one layout. This exchange does not save a scene, create the working copy, or write the Meta report.

If the isolated probe cannot run, the session output is a terminal report with `Status: BLOCKED` and no layout. Do not submit the previous envelopes again.

Brochure evidence may be reused and stays labelled. The Geberit body is 360 × 480 mm in the brochure and 355 × 480 mm in the cited `500.349.01.7` entry. The cited Duofix frame is 500 × 1,140 × 80 mm. The installed pre-wall depth was unread. Ravak ASDP3 120 was reported with a 661 mm opening, 39 mm short of the witness, and ASDP3 80 with a 395 mm opening. Re-read a drawing only if a clearance margin depends on a dimension this artifact marked unread.

## Baseline to reconfirm

Measured on 2026-12-01 after the 01/01 artifact, before this prompt:

- `R/blender/kysucka_chata_interier.blend`, 437,469,874 bytes, SHA-256 `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`. Project HEAD `3857e55f7b70fd4b6a0f40174457375f39e9eb57`, tracked tree clean. Git blob `a10de9cd8e92779020a04b9e3c75a9a7d32f520f`.
- Rollback `work/v21/kysucka_chata_interier_pre_v21.blend` `c607cb21fbdb289b49f05596004b403e7dd5f96a64e900ce42ed8485f6a30449`, 420,066,660 bytes.
- `work/v20/kysucka_chata_interier_pivnica_v20_chodnik.blend` same bytes as the canonical interior. Exterior `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366`, 446,322,779 bytes.
- Userpref `ae7a8626c3f41081ac7dde07f2ddcf2ab7d09c807a16ae2bdd5f6d233f88a9c0`. `/tmp/v22_plan` and `work/v22/` were absent. Available RAM was about 19.6 GiB.
- A live GUI, PID `28868`, user `agile`, started `2026-12-01 16:04:12`, parent systemd `--user`, cwd `/home/agile/Applications/Blender`, `WAYLAND_DISPLAY=wayland-1`, had no project `.blend` in its file descriptors or maps. Do not attach to it. Classify it as unrelated owner work unless a later check shows a pinned blend path.
- Expected open echo from the V21 cold open of these same bytes: frame 181, camera `Záber 07 | Obývačka a krb`, metric scale 1, 262 packed images, zero libraries. A mismatch at an unchanged hash is a probe error.
- Meta HEAD `f1b8c2b94f7769513e93f6021efbbae2532455e2`. AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. Public product `main` `8218cb3a27a247cc73de940462d21f3bebc27f8a` is not scene authority.

Working directory: `R = /home/agile/Projects/kysucka_moderna_chata`
Trace directory: `T = /home/agile/meta/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22`

Repository checkout topology: standalone checkout
Expected branch: main
Expected HEAD: 3857e55f7b70fd4b6a0f40174457375f39e9eb57

`git rev-parse --show-toplevel` is `R`. Do not fetch, merge, or push. Do not edit `T/01_report_00.md`, `T/01_planning_00.md`, `T/00_handout.md`, or `T/00_notes.md`. A later Meta commit that leaves the pinned scene hashes and project HEAD unchanged is `accepted-continuation`.

Mandatory reading: the Worker spine named in `T/01_planning_00.md`; `R/AGENTS.md`; `R/docs/OPERATIONS.md` section `blender-local-v1`; `T/00_handout.md`; `T/00_notes.md`; this prompt. The 01/01 artifact is a rejected hypothesis, not a measurement source.

Pinned hashes that must be unchanged at the end are the four blend hashes and the userpref hash above.

## Execution route

Bound route: isolated headless Blender 5.3.0 at `/home/agile/Applications/Blender/blender`, read-only, `blender-local-v1`. Live MCP and attachment to PID `28868` are prohibited.

Before the load, record RAM and the userpref hash. Re-read `/proc` for every `blender` process. If any open file resolves to one of the four pinned blend paths, stop with `Status: BLOCKED`. If PID `28868` is gone, or is still running without those paths, a separate background process may proceed. If the binary is not 5.3.0 build `02f0899d78e3`, stop.

Run `nice -n 10` with `--background --factory-startup --disable-autoexec --threads 4 --python-exit-code 2`. Isolate `BLENDER_USER_CONFIG`, `XDG_CACHE_HOME`, `TMPDIR`, `TMP`, `TEMP`, and `PYTHONPYCACHEPREFIX` under `/tmp/v22_rev`, plus `PYTHONDONTWRITEBYTECODE=1`. Put the script only there. Require at least 10 GiB available RAM. Load `R/blender/kysucka_chata_interier.blend` once. Do not save, pack, or unpack. Open the exterior only if the interior has no south window assembly, after the interior process has exited, and do not save it. Remove `/tmp/v22_rev` before the report, including after a failure. The userpref hash must match across the probe.

## Required result

The terminal session output is the standard report. Line 1 is exactly `### Report for ORCHESTRATOR_CHAT`. A planner artifact does not replace it.

1. **Open record.** Four blend hashes and sizes, project HEAD, userpref before and after, RAM, process check, removal of `/tmp/v22_rev`, startup frame, camera, unit scale, packed-image count, library count, and unpacked media.

2. **Named shell.** For the bathroom, portal, both leaves through their full travel, W01, the stair wall toward B1, the aisle from the corridor, and any existing fixture, give the object name and world bounds in metres. Report gross and clear sizes, soffit, threshold, and wall thickness. A coordinate with no object name is not a measurement. Search from the V19 box `X 2.700–5.150`, `Y 0.300–1.500`, then replace that box with the faces you find.

3. **One tested layout.** Prefer WC west, basin and storage south, shower east. Include pre-wall depth, basin projection, handles, glass thickness, and glass travel. Compare the fixed screen with the sliding assembly using the measured opening. Apply the 0.700 × 2.100 m witness from the aisle to each fixture in the leaf and glass position that use requires. Where it does not fit, report the location and the shortfall in millimetres and leave the alternative to Michal. State the sightline from a south eye through the measured W01. Recommend one local privacy treatment only if that ray enters the room, and describe its effect on the facade. Do not build it.

4. **Decision packet.** One plan SVG, one section through the shower and window, the clear-dimension schedule, and one placement with the reason. For each recommended edge, cite the measured object bound it comes from. Mark unread brochure dimensions. If an unread dimension exceeds the remaining clearance margin, use `Status: PARTIAL` and name the drawing. A complete measurement with a named witness shortfall is `Status: PASS`.

## Authority and mutation axes

Positive authority: read `R`, `R/work/v20/**`, `R/work/v21/**`, and `/home/agile/meta/projects/kysucka_moderna_chata/00/**`; run the isolated probe only inside `/tmp/v22_rev`; return the complete English report in the session output.

Negative authority: no writes to tracked project files, `R/blender/**`, `R/work/**`, or `/home/agile/meta/**`; no scene save, pack, or unpack; no live MCP; no attachment to the GUI; no preference change; no install; no asset saved into the project; no Git operation; no closure signal; no edit of the 01/01 files.

Repository mutation: none
Host/remote mutation: bounded temporary directory /tmp/v22_rev for isolated headless read-only Blender inspection, removed before the report
Trace persistence: none

External trace disposition: configured
Trace discovery: /home/agile/meta/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22
Trace project key: kysucka_moderna_chata
Trace logical-whole projection identity: 22-ground-floor-bathroom-v22
Trace authority: historical-evidence-only
Trace archival owner: COOPERATOR
Trace visibility: public
Trace companion outcome: report
Trace self-granted status: none
Cooperator delivery / trace destination: configured
Downloadable prompt filename: 02_planning_00.md
Destination path: /home/agile/meta/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22
Report filename: 02_report_00.md
Prompt persistence owner: ORCHESTRATOR
Report persistence owner: ORCHESTRATOR
Git publication owner: COOPERATOR
Archival: wait-for-report

Relay basis: this project's Plan Mode client does not write the report file, so the Orchestrator is the report persister named before the exchange. Return the complete report in the session. Do not write `T/02_report_00.md`.

Evidence tier: E0
Evidence tier basis: this exchange measures the pinned interior and recommends a layout; it does not create the V22 working copy
Validation ladder: not-used
Independent acceptance: not-required

Stopping conditions: project HEAD or a pinned hash differs; a process has one of the four blend paths open; preferences change; RAM is below 10 GiB before the load; `/tmp/v22_rev` remains; the client refuses the probe; the output recommends coordinates with no named source object. Stop at the terminal report. Planning authority expires there.

Completion and report contract: begin line 1 with exactly `### Report for ORCHESTRATOR_CHAT`. Echo coordinates `kysucka-moderna-chata-ground-floor-bathroom-v22`, `02`, `01` once. Include `Status: PASS`, `PARTIAL`, or `BLOCKED`; `Phase-qualified result: not-applicable`; start and end project commit; changed files none; validation of hashes, userpref, RAM, descriptors, open echo, and removal of `/tmp/v22_rev`; Git result no writes; the named bounds; the one placement and witness result; both SVGs when Status is not `BLOCKED`; deviations and risks; one smallest next step; `Report justification: new-evidence`; `Logical-whole closure: not-closed`; authority expiry; `Orchestration critique` with `MEASURED` and `LEAD`; `Resolved Execution Issues / Near-Misses`; and `Pre-Existing Failure Classification`. Remarks to Michal outside the report are Slovak, in the masculine. The report itself is English. The Orchestrator will save the session report to `T/02_report_00.md`.

Authority expiry: this terminal planning report, cancellation, or supersession ends this grant. Retained context is not continuing authority.
