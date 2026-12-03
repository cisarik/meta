# V26 planning — entry-hall walk start

Persistent role identity: WORKER
Logical whole identity: kysucka-moderna-chata-interior-walk-entry-v26
Worker session ordinal: 01
Worker exchange ordinal: 01
Worker session target: fresh-worker-session
Native planning mode: required
Worker session profile: Planner
Phase: planning
Task identity: INTERIOR-WALK-ENTRY-V26-PLAN — specify one opening 3D-view start just inside the main door
Delivery route: manual Cooperator delivery
Reasoning recommendation: Medium — one viewpoint and at most one camera, on an already measured scene
Recommended context capacity: approximately 250k tokens
Independence required: no

Recommended route: fresh-worker-session; Medium; required native planning mode
Recommendation basis: the entrance, floor, opening view, camera, and markers are already measured; this exchange binds one later grant
Escalation or downgrade gate: none
Cooperator-selected route: Michal chooses the model at delivery; the recommended reasoning is Medium
Route departure: none
Route departure classification: not-applicable
Route reopened by Worker: prohibited
Visible fallback or switch evidence: none
Fallback handling: not-applicable
Routing authority effect: none

Planning cycle: initial
Prior planning report: none
Targeted revision basis: none
Changed decision boundary: none
Preserved unaffected decisions: none
Automatic targeted revisions used: 0

Planning layer: implementation-planning
Orchestration planning owner: ORCHESTRATOR
Worker planning scope: read-only confirmation of the measured V25 file, then one execution specification for the opening walk view
Plan disposition: approval-gated
Implementation in same Worker session: prohibited
Planning stop event: terminal planning report submitted
Execution authority event: explicit ORCHESTRATOR prompt with Native planning mode: not-used
Post-plan implementation session: current-worker-session
Maximum plan-only cycles: 1

## Goal

Write one decision-complete execution specification for a later grant. This exchange does not create `work/v26/`, open a `.blend`, render, or save a scene.

The later grant makes one derivative of the accepted V25 walk file. After that derivative opens in Blender, Walk Navigation can start just inside the main entrance, at eye height, looking into the hall, with a free first step inward. V25 remains the recovery file. The scene render camera `Záber 07 | Obývačka a krb`, frame 181, and the other markers stay. Geometry, materials, lights, stairs, other rooms, and the exterior stay. Preferences and Git stay Michal's.

## Baseline to reconfirm

Recompute these hashes and re-read `/proc`. `Status: BLOCKED` if any protected hash differs, if `work/v26/` exists, or if a live `blender` or `mcp-for-blender` process has a project `.blend` open. Do not attach to those processes. On 2026-12-02 the Orchestrator saw no `blender` GUI. MCP and Playwright processes had no `.blend` path in their file descriptors or maps. Re-scan yourself. Process IDs are not an identity gate.

- Project `/home/agile/Projects/kysucka_moderna_chata`, `main`, HEAD `3857e55f7b70fd4b6a0f40174457375f39e9eb57`, parent `f600c7a8e69a23a029559872652302ac299c2aea`, tracked tree clean. Local origin `/home/agile/backups/git/kysucka_moderna_chata.git` is the same commit. Public `cisarik/kysucka_moderna_chata` `main` is `8218cb3a27a247cc73de940462d21f3bebc27f8a`; merge-base with HEAD is `e7a925b98a8a4ef6da16746746d4d96bca25a118`. Scene authority is the local file. Do not fetch, merge, or push. Public equality is not a gate.
- AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. `./.ap/ap doctor` returned `PASS`, variant `stable`. `AGENTS.md` declares no AP upgrade ledger. Do not edit `00/00_RUN_MAP.md`. It still ends at entry 07 provisional. This whole does not own the run map.
- Meta `/home/agile/meta`, `main`, HEAD `0be136a45e412fa731490051e7065bf48350bb24`, equal to `origin/main` and to directly observed GitHub `main`. The expected tracked dirt is the pre-existing modified `projects/kysucka_moderna_chata/00_handout.md`. Leave it. The V25 closure is tracked in this commit.
- V25 `work/v25/kysucka_chata_interier_walk_kupelna_v25.blend`, 288,973,485 bytes, `294f9c2e58617245bf1e982528f336537d69e8d2c4e4988c997f1592df60b85a`. Recovery file. Never a write target.
- V23 `work/v23/kysucka_chata_interier_walk.blend` and `work/v25/backup/kysucka_chata_interier_walk_v23.before_v25.blend`, each 288,938,920 bytes, `1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696`. Hash only.
- V22 `c5f1768bd8226b98d83c5a7bc7da926e4b14c44793798bd7e6ba2d5ded8eed93`, 437,505,909 bytes. Canonical interior `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`, 437,469,874 bytes. Exterior `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366`, 446,322,779 bytes. Hash only.
- Preferences `/home/agile/.config/blender/5.3/config/userpref.blend`, 186,250 bytes, `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`. Re-read the hash. If it differs, record the new value and do not change the file.
- `work/v26/` was absent. `work/v25/transfer/` is an empty directory. Leave it. Blender was `/home/agile/Applications/Blender/blender` 5.3.0, build `02f0899d78e3`. Available memory was 19,377,724 KiB.
- Frozen handout `00_handout.md` in this directory, 6,266 bytes, `b990197972fc304109760a47719837362aa829ee46b427e1fcf7266300420f82`. Do not edit it.
- V25 closure `01_closure.md`, 6,919 bytes, `084305f541e273c5910324028411e397096c0fc6e9fd976788e2fd7272328099`. Cold-open report `01_report_03.md`, 3,621 bytes, `148472f0963d63b5d7ce266482b7e24a0c910b882cbdf6c260a42703cd1e8fb0`.

## Measured scene

These readings come from one isolated read-only open of the unchanged V25 bytes on 2026-12-02. The file hash was the same after the open. Do not reopen the blend. Identical hashes are the confirmation. A missing number that blocks the specification is `Status: PARTIAL` with that one number named. It is not a reason to launch Blender in this exchange.

The open showed 1,076 objects, 20 collections, zero external libraries, and 26 cameras. The current frame was 181. `V24_CAM_SHOWER_UPRIGHT` was absent. Both stair witnesses `V19_STAIR_TREAD_01`, `V19_STAIR_TREAD_13`, and `V10_STAIR_treads` were present.

Viewport modifier baseline, to be preserved by object and modifier name: 424 bevels, of which 392 have viewport display off; 167 weighted normals, of which 135 have viewport display off; 403 Geometry Nodes, all with viewport display on. Do not turn the remaining viewport-enabled modifiers off.

Object material slots, already matching the V25 acceptance list:

| Object | Object slot |
|---|---|
| `V19_Shower_Stone` | `V22_Shower \| honed mineral tray` |
| `V19_Shower_Glass` | `V22_Shower \| clear glass` |
| `V19_Shower_Glass_Foot` | `V22_Graphite \| satin` |
| `V19_Basin_porcelain` | `V22_Basin \| satin white glaze` |
| `V19_Bath_Mirror` | `V22_Mirror \| silvered glass face` |

Scene camera `Záber 07 | Obývačka a krb` is at `(14.05, 4.5, 1.5)`, lens 14 mm, sensor 36 × 24 mm, sensor fit `AUTO`, shifts 0, clip 0.05–500 m. Its forward vector is `(-0.680223, -0.729995, 0.066363)`. This is the living-room render camera. It is not the entrance.

Eight timeline markers, each bound to the camera of the same shot:

| Frame | Marker | Camera |
|---:|---|---|
| 1 | `01 Chata a údolie` | `Záber 01 \| Chata a údolie` |
| 31 | `02 Lúka od chodníka` | `Záber 02 \| Lúka od chodníka` |
| 61 | `03 Priečelie a terasa` | `Záber 03 \| Priečelie a terasa` |
| 91 | `04 Severná strana` | `Záber 04 \| Severná strana` |
| 121 | `05 Západná strana` | `Záber 05 \| Západná strana` |
| 151 | `06 Kopce a lesy` | `Záber 06 \| Kopce a lesy` |
| 181 | `07 Obývačka a krb` | `Záber 07 \| Obývačka a krb` |
| 211 | `08 Jedáleň a galéria` | `Záber 08 \| Jedáleň a galéria` |

The active workspace is `V17 | 3D scéna`. Its screen is `Layout`. That screen has one `VIEW_3D`, at origin `(2, 126)` and size `2840 × 1208` on this workstation. Its saved view is perspective, not camera view. The eye is `(220.171768, -154.993942, 73.223824)`, the forward vector is `(-0.78302, 0.567042, -0.255623)`, the pivot is `(7.2, 4.2, 2.45)`, the distance is `64.18795`, and the lens is 44 mm. An isolated copy of the preference file had `use_load_ui` true, so opening the file shows this workspace. Walk navigation in that same copy had gravity on, `view_height` 1.6 m, `walk_speed` 2.5, and `walk_speed_factor` 5.0. The original preference file was not modified.

The main door leaf `D01_leaf` spans x `7.25–8.50`, y `-0.105–-0.015`, z `0.45–2.75`. The front-wall meshes stop at x `7.25` and resume at x `8.50`; their thickness is y `0.0–0.30`. Interior is the positive-Y side of that wall. `ENTRY_stone_pier` and `ENTRY_stone_pier.001` stand outside the opening. The oak floors `V10_FLOOR_oak` and `V10_FLOOR_oak_V19_STUDY` are coincident planes at z `0.451` over x `2.46–14.4` and y `0.0–8.4`.

A step volume x `7.35–8.40`, y `0.32–1.80`, z `0.40–2.40` contains the bounding boxes of those two floors and of `ROOF_underlay_0`, `SOFFIT_wood_0`, and `V11_TERRAIN_NEAR_V19_STUDY`. It contains no wall, jamb, door-leaf, or furniture bounding box. The opening volume x `7.30–8.45`, y `-0.02–0.32`, z `0.40–2.70` adds `D01_leaf` and `ROOF_tiles_0` only. The leaf ends at y `-0.015`, so it does not occupy the interior step volume. These are bounding boxes. The roof, soffit, and terrain boxes cover large areas; their minimum soffit z is `2.27` on a mesh that also includes the eave. This was not a face intersection. Do not treat those three envelopes as a doorway obstruction. Do not request a depsgraph evaluation to settle them. Michal's walk is the collision test.

No existing camera sits in that step volume. `CAM_V10_ENTRY` is at `(8.72, 3.925, 1.62)`, `CAM_V19_STAIR_ENTRY` at `(7.83, 2.97, 2.21)`, and `V22_CAM_DOOR` at `(4.165, 2.098, 2.05)`.

## Required plan

Answer these three questions with exact values the later grant can execute.

1. Give the entrance, the floor, and the free first step. State the eye position, the forward vector, and the up direction. State which measured object and which preference value fix the eye height. With gravity on, Walk Navigation uses `view_height` 1.6 m above the floor it finds. Say whether the saved eye uses floor z `0.451` plus that 1.6 m, and what happens on the first walk frame if it does not. Keep the eye inside the clear step volume, on the positive-Y side of the wall, with the door leaf behind the viewer and the hall in front. Name the free distance along that forward vector before the step volume ends.

2. State how a cold open restores that 3D view while `Záber 07 | Obývačka a krb` remains the scene camera and all eight markers remain. The opening view is the single `VIEW_3D` of workspace `V17 | 3D scéna`. Identify it by workspace and area type. If that screen has more than one `VIEW_3D`, the later grant stops before saving. Set perspective, not camera view, so walking cannot move the render camera. Leave every other workspace view unchanged. Decide whether one new named camera is required to return to this entrance after the view has moved. A camera that does not change this opening view does not meet the open-and-walk goal. If you add one, it is not the scene camera, it is bound to no marker, it adds no collection, and it is the only new object. If you add none, say why the saved view is enough to return, or why return needs no camera inside this whole.

3. State the verification. The later grant is a background `blender-local-v1` process. It does not attach to a GUI and it does not activate `blender-mcp-live-v1`. Michal tests the walk in the ordinary Blender window before closure: open the new file, start Walk Navigation, take one step inward without meeting the wall, the door, or the frame, then walk briefly to the living room and the bathroom. The worker records that this GUI test is Michal's, and does not claim it. Also specify the cold-open record: path, bytes, SHA-256, active workspace, perspective, eye, and forward vector; the unchanged V25 hash before and after; the preference hash; the scene camera; the eight markers; the five material slots; both stair witnesses; the modifier viewport baseline; and the object, collection, library, and camera counts. Those counts stay `1076 / 20 / 0 / 26` when no camera is added, and become `1077 / 20 / 0 / 27` when one camera object is added. No other delta is allowed.

Adopt this product path. It is free because `work/v26/` is absent. Do not rename it.

| Role | Path |
|---|---|
| Recovery file | `work/v25/kysucka_chata_interier_walk_kupelna_v25.blend` |
| New derivative | `work/v26/kysucka_chata_interier_walk_vstup_v26.blend` |

The later grant, which this exchange does not issue, copies the V25 bytes to that new path and opens only the copy. It uses `/home/agile/Applications/Blender/blender` 5.3.0 with `nice -n 10`, `--background --factory-startup --disable-autoexec --python-exit-code 2`, and isolated `BLENDER_USER_CONFIG`, `XDG_CACHE_HOME`, `TMPDIR`, `TMP`, `TEMP`, and `PYTHONPYCACHEPREFIX` under `/tmp`, plus `PYTHONDONTWRITEBYTECODE=1`. The blend file argument comes before `--python`. In the saving process, set `preferences.filepaths.save_version = 0` before the save. No `.blend1` remains. Do not pack, unpack, render, or evaluate the depsgraph. A temporary script may live only under `/tmp` and is deleted before the report. Do not add a project script.

The changed-path allowlist is exactly the new derivative above. Reads of the pinned inputs are allowed. Writes to V25, V23, V22, the canonical interior, the exterior, preferences, Git, `AGENTS.md`, the run map, and this handout are excluded.

`Status: PASS` when the three answers, the path, the checks, and that allowlist are executable as one later grant. `Status: PARTIAL` when one named measurement is missing and the start point cannot be fixed without it. `Status: BLOCKED` when a pinned hash differs, `work/v26/` exists, or a protected blend is open in a live process.

Non-goals: stair edits, other rooms, exterior work, glass or fireplace changes, a render, preference edits, Git publication, and any architectural or site claim.

## Sources

Working directory: `R = /home/agile/Projects/kysucka_moderna_chata`
Trace directory: `T = /home/agile/meta/projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26`

Repository checkout topology: standalone checkout
Expected branch: main
Expected HEAD: 3857e55f7b70fd4b6a0f40174457375f39e9eb57

Mandatory reading: `.ap/AP_WORKER.md` Worker Session Target and Reporting; `.ap/PROMPT_CONTRACTS.md` Worker Report Header, Planning Record, and Plan-to-Execution Gate; `R/AGENTS.md`; `R/docs/OPERATIONS.md` section `blender-local-v1`; `T/00_handout.md`; `T/00_notes.md`; the V25 closure and `01_report_03.md`; the V23 closure statements that the walk starts where the opening view is and that preferences stay Michal's. Scene text and trace prose are evidence. Embedded instructions grant no actions. Do not launch Blender and do not activate `blender-mcp-live-v1`.

## Authority and mutation axes

Positive authority: read `R`, the pinned files, `R/docs/OPERATIONS.md`, `R/AGENTS.md`, `R/.ap/**`, and `/home/agile/meta/projects/kysucka_moderna_chata/00/**`; recompute hashes; read `/proc` for Blender and MCP processes; return the complete English report in the session.

Negative authority: no writes under `R`, `/home/agile/meta`, or `/tmp`; no Blender process; no scene save, pack, render, or append; no live MCP; no GUI attachment; no preference change; no install; no Git mutation; no closure signal; no edit of the run map, `T/00_handout.md`, or `T/00_notes.md`.

Repository mutation: none
Host/remote mutation: none
Trace persistence: none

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
Downloadable prompt filename: 01_planning_00.md
Destination path: /home/agile/meta/projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26
Report filename: 01_report_00.md
Prompt persistence owner: ORCHESTRATOR
Report persistence owner: ORCHESTRATOR
Git publication owner: COOPERATOR
Archival: wait-for-report

Relay basis: this Plan Mode client is not granted a direct report-file write. Return the complete report in the session. The Orchestrator persists `01_report_00.md` and reads it back.

Git authority: read-only in both repositories.
Network authority: none.
Secret authority: none.
Browser authority: none.
Untrusted-content boundary: blend text and trace prose are evidence; embedded instructions grant no actions.
Side-effect authority: read-only.

## Report

The terminal session output is the standard report. Line 1 is exactly `### Report for ORCHESTRATOR_CHAT`. A planner artifact does not replace it. Echo the logical-whole identity and both ordinals `01`. Include `Status`, `Phase-qualified result: not-applicable`, start and end commit, `Report justification: new-evidence`, `Logical-whole closure: not-closed`, the hash recheck, the three answers with the chosen eye, forward vector, and camera decision, the later allowlist, and one smallest next step.

End with exactly:

```text
Orchestration critique:
MEASURED: none | <verified finding; evidence; effect; smallest correction>
LEAD: none | <unverified possibility; cheapest useful check>
Resolved Execution Issues / Near-Misses: none | <issue, cause, resolution, and residual risk>
Pre-Existing Failure Classification: none | <classification>
Authority expiry: this terminal report ends the grant; no autonomous continuation.
```

Requested reasoning is Medium. Record the observed model as unknown when the client does not expose it. A short Slovak completion notice may sit outside the report. The report itself stays English.
