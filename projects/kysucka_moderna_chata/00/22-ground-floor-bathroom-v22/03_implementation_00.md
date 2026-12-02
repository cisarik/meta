# V22 implementation — furnish the measured bathroom in a working copy

Persistent role identity: WORKER
Logical whole identity: kysucka-moderna-chata-ground-floor-bathroom-v22
Worker session ordinal: 03
Worker exchange ordinal: 01
Worker session target: fresh-worker-session
Native planning mode: nottyhj-§ô.,čšľľľľľľľľ
Worker session profile: Fresh Implementation Worker
Phase: implementation
Task identity: GROUND-FLOOR-BATHROOM-V22-IMPL — build the accepted bathroom finish, storage, privacy insert, and review views in one working copy
Delivery route: manual Cooperator delivery
Reasoning recommendation: High — shared walls and the narrow room leave little slack, and the new layer must stay inside the measured faces
Recommended context capacity: approximately 250k tokens
Independence required: no
Session continuity reason: the planning sessions did not return a measured terminal report; Michal accepted the Orchestrator's measured arrangement, so this grant stands alone

Implementation authority: explicit
Exact baseline: project HEAD 3857e55f7b70fd4b6a0f40174457375f39e9eb57; canonical interior blender/kysucka_chata_interier.blend SHA-256 975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0, 437469874 bytes; rollback work/v21/kysucka_chata_interier_pre_v21.blend c607cb21fbdb289b49f05596004b403e7dd5f96a64e900ce42ed8485f6a30449; V20 interior checkpoint the same bytes as the canonical file; exterior work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend 2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366
Changed-path allowlist: work/v22/kysucka_chata_interier_kupelna_v22.blend; work/v22/apply_bathroom_v22.py; work/v22/bathroom_v22_diff.json; work/v22/renders/; /tmp/v22_impl/; T/03_report_00.md; T/renders/
Implementation boundaries: copy the canonical interior and add only collection 57_BATHROOM_V22 plus the named material edits; do not move the measured shell, proxies, pockets, W01, or shared walls; no Git write
Evidence tier: E1
Evidence tier basis: one reversible working copy under work/v22, with the canonical interior left byte-identical
Validation ladder: not-used
Independent acceptance: not-required

## Accepted arrangement

Michal accepted this measured arrangement on 2026-12-01. `01_report_00.md` and `02_report_00.md` are the same unmeasured artifact, SHA-256 `d2dbd85123d5be9332db585f5bc9ed98af22f8c61b08a2be62f0714778e03974`. Leave both unchanged. They are not the layout authority.

The clear shell is `X 2.700–5.150` by `Y 0.300–1.500`, floor `Z +0.451`, soffit `Z +3.050`. The portal is `X 3.470–4.370` with lintel underside `Z +2.631`. Both pocket leaves stay parked. The aisle is `Y 1.580–2.380`. W01's opening is `X 4.150–6.150`, `Z +1.350–2.500`; only the part west of `X 5.150` belongs to the bathroom.

Keep the existing WC, basin, mirror, shower tray, partial glass, parked leaves, and pocket walls at the world bounds below. Add an oak cabinet inside the basin footprint, a matte privacy insert on the bathroom part of W01, a readable drain and joints, a seal at the existing glass foot, a mirror light on the face, and a low evening light from the entry. Mineral tile is a new inner finish, not a moved wall. Do not build the 10 mm inset shell, the floor at `Z +0.461`, or the 15 mm track shift.

No bedroom, technical-room fit-out, or exterior day/night edit. No structural, permit, energy, or site-calibration claim. Git in both repositories stays with Michal.

## Identity and route

Working directory: `R = /home/agile/Projects/kysucka_moderna_chata`
Trace directory: `T = /home/agile/meta/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22`

Repository checkout topology: standalone checkout
Expected branch: main
Expected HEAD: 3857e55f7b70fd4b6a0f40174457375f39e9eb57

`git rev-parse --show-toplevel` is `R`. The tracked tree and index were clean at issuance. Local origin is `/home/agile/backups/git/kysucka_moderna_chata.git` at that commit. Public GitHub `main` `8218cb3a27a247cc73de940462d21f3bebc27f8a` is not scene authority. Do not fetch, merge, or push. AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. `blender/` and `work/` are ext4 `/`, device `66306`. About 108 GiB were free. `work/v22/` did not exist.

Mandatory reading: `T/00_handout.md`, `T/00_notes.md`, and this prompt. `R/AGENTS.md` and `R/docs/OPERATIONS.md` section `blender-local-v1`. Worker spine: `.ap/AP.md` WORKER row, RF-03, RF-06, and §18; `.ap/AP_WORKER.md` Reporting; `.ap/PROMPT_CONTRACTS.md` Worker Report Header and Mutation Axes Record.

## Execution route

Use `/home/agile/Applications/Blender/blender` 5.3.0, build `02f0899d78e3`, with `--background --factory-startup --disable-autoexec --threads 8 --python-exit-code 2`. Isolate `BLENDER_USER_CONFIG`, `XDG_CACHE_HOME`, `TMPDIR`, `TMP`, `TEMP`, and `PYTHONPYCACHEPREFIX` under `/tmp/v22_impl`. Set `PYTHONDONTWRITEBYTECODE=1` and `nice -n 10`. Live MCP and attachment to a GUI are prohibited. Cycles renders use CPU only. Do not change the global userpref.

Before the first load, require at least 10 GiB available RAM. Read `/proc/<pid>/fd` and maps for every `blender` process. PID `28868`, user `agile`, started `2026-12-01 16:04:12`, cwd `/home/agile/Applications/Blender`, had no project blend in its descriptors or maps at issuance. If any descriptor resolves to the canonical interior, a V20 or V21 checkpoint, or the working copy, stop with `Status: BLOCKED`. The global userpref is `ae7a8626c3f41081ac7dde07f2ddcf2ab7d09c807a16ae2bdd5f6d233f88a9c0` and must stay that hash.

Open the canonical file only for a no-save digest. Every save goes to the working copy and nowhere else.

## What the copy contains

Create collection `57_BATHROOM_V22`. Link it to the scene collection. Every new object belongs to that collection and to none of `V20_B1_ENTRANCE`, `V20_FOUNDATION`, `V20_ENTRANCE_PATH`, or `56_BASEMENT_V19`.

Finish sheets are at most 6 mm, on the bathroom inner faces only:

- West sheet `X 2.700–2.706`, between the south and north inner faces, outside the WC tank where the tank already occupies `X 2.710–2.880`.
- East sheet `X 5.144–5.150`, `Y 0.306–1.494`.
- South sheet `Y 0.300–0.306`, except the insert span `X 4.150–5.150`, `Z 1.350–2.500` and the cabinet footprint.
- North sheet `Y 1.494–1.500`, outside the portal `X 3.470–4.370`.
- Dry floor sheet from `Z 0.451` to at most `Z 0.455`, stopping at `Y 1.470` so the portal threshold stays the existing floor, and omitting the shower-stone footprint `X 4.300–5.150`, `Y 0.300–1.500`.

The mineral shader is matte large-format tile, about 0.6 m tiles, joints about 2 mm, roughness between 0.55 and 0.75. Build it procedurally. Do not assign it to `WALL_*`, `W01_*`, the oak floor, or the gallery slab.

Oak cabinet: `X 3.820–4.120`, `Y 0.300–0.580`, `Z 0.455–1.240`, sliding fronts, recessed pulls. Warm oak, roughness about 0.5. Leave the basin body, which starts at `Z 1.256`, clear.

Privacy insert: `X 4.150–5.150`, `Y 0.300–0.308`, `Z 1.350–2.500`, matte and diffuse, so the bathroom half of W01 no longer shows the shower while the existing frame and glass stay put.

Drain: a small graphite object on `V19_Shower_Stone`, top at or below `Z 0.460`. Do not boolean the stone. Glass seal: a thin new object at the existing foot `X 4.300–4.320`, `Y 0.300–0.700`, without moving `V19_Shower_Glass`. Graphite flush plate: a plate about 2 mm proud of the tank face `X 2.880`, inside the tank's Y span. These three are the graphite accents.

Mirror light: a visible graphite bar just above the mirror, at about `Z 2.070–2.090`, `X 3.820–4.120`, and a warm light aimed at face height in front of the basin, about `(3.97, 0.90, 1.70)`. Evening light: a low warm light in the aisle just north of the portal. In the saved file the mirror light is enabled and the evening light is present and disabled. The evening render enables it for that still only, then the saved file is not overwritten.

Material edits are allowed only on `V19_Shower_Stone`, `V19_Shower_Glass`, `V19_Shower_Glass_Foot`, `V19_Basin_porcelain`, and `V19_Bath_Mirror`. Shower glass stays clear, roughness at most 0.05. Record each old and new material name. Do not add modifiers to existing objects.

Cameras, all in the new collection, sensor 36 mm:

- `V22_CAM_DOOR`: aisle, `Y 1.75–2.10`, near `X 3.92`, eye `Z 2.05`, 40 mm, looking south into the room.
- `V22_CAM_SHOWER`: inside the room, west of the glass, eye `Z 2.05`, 40 mm, so the tray, glass, head, and drain read. Do not go below 35 mm.
- `V22_CAM_PLAN`: orthographic top of the bathroom and aisle.
- `V22_CAM_SOUTH`: porch side, `Y < 0`, eye near `Z 2.05`, 40 mm, aimed at the bathroom half of W01, with the bathroom lights on.
- `V22_CAM_CORRIDOR`: aisle or spur, eye `Z 2.05`, 35–50 mm, framing the bathroom portal and the technical lintel together.

Set the saved scene camera to `V22_CAM_DOOR`. Do not move existing cameras. Keep metric scale 1. If a view does not fit at 35 mm, move the camera inside the allowed zone. Do not use a wider lens.

## Unchanged bounds

After the save, these world AABBs must match within 0.5 mm. Values are min X Y Z, then max X Y Z, in metres.

| Object | Min | Max |
|---|---|---|
| `V19_WC_porcelain` | 2.8820 0.7750 0.4510 | 3.2960 1.1350 0.8560 |
| `V19_WC_tank` | 2.7100 0.7850 0.4550 | 2.8800 1.1260 1.1300 |
| `V19_Basin_porcelain` | 3.8200 0.3000 1.2560 | 4.1200 0.5800 1.3410 |
| `V19_Bath_Mirror` | 3.7900 0.3040 1.5000 | 4.1500 0.3150 2.0600 |
| `V19_Shower_Stone` | 4.3000 0.3000 0.4500 | 5.1500 1.5000 0.4520 |
| `V19_Shower_Glass` | 4.3060 0.3100 0.4540 | 4.3160 0.7000 2.3600 |
| `V19_Shower_Glass_Foot` | 4.3000 0.3000 0.4520 | 4.3200 0.7000 0.4650 |
| `V19_Bath_Parked_Leaf_0` | 3.0050 1.5030 0.4600 | 3.4550 1.5290 2.6220 |
| `V19_Bath_Parked_Leaf_1` | 4.3850 1.5030 0.4600 | 4.8350 1.5290 2.6220 |
| `V19_Bath_Pocket_Wall_0` | 2.7000 1.5000 0.4510 | 3.4700 1.5800 3.0500 |
| `V19_Bath_Pocket_Wall_1` | 4.3700 1.5000 0.4510 | 5.1500 1.5800 3.0500 |
| `V19_Bath_Lintel` | 3.4700 1.5000 2.6310 | 4.3700 1.5800 3.0500 |
| `V19_02_03_Demising` | 5.1500 0.3000 0.4510 | 5.3000 1.5800 3.0500 |
| `V19_Spur_jamb_0` | 2.7000 3.2000 0.4510 | 2.7800 3.3500 3.0500 |
| `V19_Spur_jamb_1` | 3.6800 3.2000 0.4510 | 3.8300 3.3500 3.0500 |
| `V19_Technical_Lintel` | 5.1500 1.5800 2.6310 | 5.3000 2.3800 3.0500 |
| `W01_glass` | 4.2000 -0.0715 1.4000 | 6.1000 -0.0485 2.4500 |
| `WALL_left_closed` | 2.4000 0.0000 0.4500 | 2.7000 8.4000 3.2500 |
| `WALL_front_0_0` | 2.4000 0.0000 0.4500 | 7.2500 0.3000 1.3500 |
| `WALL_front_1_0` | 2.4000 0.0000 1.3500 | 4.1500 0.3000 2.5000 |
| `V10_FLOOR_oak_V19_STUDY` | 2.4600 0.0000 0.4510 | 14.4000 8.4000 0.4510 |
| `V10_GALLERY_slab` | 2.7000 0.3000 3.0500 | 8.8000 8.1000 3.2500 |

Also record, from the canonical open and again from the copy, the names and bounds of objects that meet `X 4.2–5.6`, `Y 4.4–5.0`, `Z 0.45–3.05`. Those bedroom-portal bounds must match. Do not move them.

Use this digest for `V20_B1_ENTRANCE`, `V20_FOUNDATION`, `V20_ENTRANCE_PATH`, and `56_BASEMENT_V19`. Membership is `collection.all_objects`. Sort rows. Join with `\n` and a trailing `\n` when the collection is not empty.

```python
def row_for(ob):
    m = ob.matrix_local
    flat = [round(m[i][j], 6) for i in range(4) for j in range(4)]
    parent = ob.parent.name if ob.parent else ""
    return "\t".join([
        ob.name, ob.type, parent, ob.parent_type,
        str(tuple(round(v, 6) for v in ob.location)),
        str(tuple(round(v, 6) for v in ob.rotation_euler)),
        ob.rotation_mode,
        str(tuple(round(v, 6) for v in ob.scale)),
        str(flat),
        str(bool(ob.hide_viewport)),
        str(bool(ob.hide_render)),
    ])
```

The copy's four digests must equal the digests of the no-save canonical open made in this grant. Historical V21 digest strings are not a failure gate. No new object may be a member of those four collections, and hide flags of their existing objects stay as opened.

## Procedure

Stop before the copy if a gate fails. Stop if `work/v22/` already exists.

1. Recheck HEAD, a clean tracked tree, the four pinned hashes and sizes, Blender build, userpref, at least 2 GiB free, RAM, and Blender descriptors.

2. Write `work/v22/apply_bathroom_v22.py` so a later run can rebuild this layer from a fresh byte copy. No unseeded random. No download. No import of `build_scene.py` or the V19/V20 builders.

3. Copy `blender/kysucka_chata_interier.blend` to `work/v22/kysucka_chata_interier_kupelna_v22.blend` with an exclusive create, flush, and fsync. Require SHA-256 `975e278c…` and 437,469,874 bytes before Blender opens it.

4. Open only that copy. Apply the layer. Save only that path. Pack generated images. External libraries must be zero. Restore any temporary world strength before the save. Write `work/v22/bathroom_v22_diff.json` with new object names, material edits, the previous and new scene camera, and confirmation that the world datablock name and strength match the opened file.

5. Cold-open the saved copy in a new process and do not save. Require scene camera `V22_CAM_DOOR`, metric scale 1, zero libraries, the new collection, the unchanged bounds, the bedroom-portal record, and the four digests equal to the canonical open. Rehash the canonical file, the V21 rollback, both V20 checkpoints, and the userpref.

6. Render six stills from the saved copy without saving it again: `dvere.png` from `V22_CAM_DOOR`, `sprcha.png` from `V22_CAM_SHOWER`, `vecer.png` as the evening variant of the door camera, `podorys.png` from `V22_CAM_PLAN`, `juh_w01.png` from `V22_CAM_SOUTH`, `chodba.png` from `V22_CAM_CORRIDOR`. Cycles CPU, OIDN, 64 samples, 1280×720, 8 threads, AgX, exposure 0, gamma 1. Write them under `work/v22/renders/` and copy the same bytes to `T/renders/`. If one view exceeds 20 minutes, keep the finished images, skip the rest of that view, and use `Status: PARTIAL`.

7. Remove `/tmp/v22_impl/`. Leave the working copy, the recipe, the diff, and the renders. `git status --porcelain` in `R` must show no tracked change. Do not stage or commit.

## Authority and mutation axes

Positive authority: the changed-path allowlist; isolated Blender under `/tmp/v22_impl`; write `T/03_report_00.md`, read it back, and write the six review PNGs under `T/renders/`.

Negative authority: no write to `blender/kysucka_chata_interier.blend`, `work/v20/**`, `work/v21/**`, `scripts/**`, `model/**`, or the earlier V22 trace files; no live MCP; no GUI attachment; no preference change; no install; no asset download; no Git operation; no closure signal; no bedroom, technical-room, or exterior redesign.

Repository mutation: work/v22/kysucka_chata_interier_kupelna_v22.blend; work/v22/apply_bathroom_v22.py; work/v22/bathroom_v22_diff.json; work/v22/renders/
Host/remote mutation: temporary directory /tmp/v22_impl, removed before the report
Trace persistence: direct-write /home/agile/meta/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22/03_report_00.md and /home/agile/meta/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22/renders/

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
Downloadable prompt filename: 03_implementation_00.md
Destination path: /home/agile/meta/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22
Report filename: 03_report_00.md
Prompt persistence owner: ORCHESTRATOR
Report persistence owner: assigned WORKER
Git publication owner: COOPERATOR
Archival: wait-for-report

Stopping conditions: a pinned hash, HEAD, or userpref differs; a Blender process holds a pinned or in-progress blend; `work/v22/` already exists; a save targets any path other than the working copy; a protected bound or digest differs; an external library remains; a tracked Git path changes. On a failed build, delete only the incomplete `work/v22/` tree and `/tmp/v22_impl/`, leave the canonical file, and return `BLOCKED`.

Completion and report contract: write `T/03_report_00.md` and read it back. Line 1 is exactly `### Report for ORCHESTRATOR_CHAT`. Echo `kysucka-moderna-chata-ground-floor-bathroom-v22`, `03`, `01` once. Include `Status`; `Phase-qualified result: implementation-PASS` only when the copy, cold open, bounds, digests, and six images passed, otherwise `PARTIAL` or `BLOCKED`; start and end project commit; the copy path, size, and SHA-256; canonical hash after the run; userpref hash; digest pairs; bound check; render filenames and wall times; `git status --porcelain`; `Report justification: new-mutation`; `Logical-whole closure: not-closed`; authority expiry; `Orchestration critique` with `MEASURED` and `LEAD`; `Resolved Execution Issues / Near-Misses`; and `Pre-Existing Failure Classification`. Remarks to Michal outside the report are Slovak, in the masculine. The report itself is English. Visual acceptance remains Michal's. This grant does not close the whole.

Authority expiry: this terminal report, cancellation, or supersession ends this grant. Retained context is not continuing authority.
