# V21 implementation — promote the accepted interior byte for byte

Persistent role identity: WORKER
Logical whole identity: kysucka-moderna-chata-canonical-interior-promotion-v21
Worker session ordinal: 03
Worker exchange ordinal: 01
Worker session target: fresh-worker-session
Native planning mode: not-used
Worker session profile: Fresh Implementation Worker
Phase: implementation
Task identity: CANONICAL-INTERIOR-PROMOTION-V21-IMPL — replace the canonical interior with the accepted V20 bytes, with a verified backup and a cold open of the final path
Delivery route: manual Cooperator delivery
Reasoning recommendation: Medium — the file operation is bounded and the gates are already measured
Recommended context capacity: approximately 250k tokens
Independence required: no
Session continuity reason: the planning sessions did not return a measured terminal report, so this grant stands alone

Implementation authority: explicit
Exact baseline: project HEAD f600c7a8e69a23a029559872652302ac299c2aea; interior source 975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0; canonical predecessor c607cb21fbdb289b49f05596004b403e7dd5f96a64e900ce42ed8485f6a30449; exterior parity file 2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366
Changed-path allowlist: work/v21/kysucka_chata_interier_pre_v21.blend; work/v21/_v21_backup_tmp.blend; blender/_v21_sibling_probe.blend; blender/_v21_rollback.blend; blender/kysucka_chata_interier.blend; /tmp/v21_impl/; T/03_report_00.md
Implementation boundaries: byte copy and rename only; no geometry, material, camera, or packing edit; no builder import; no Git write
Evidence tier: E1
Evidence tier basis: reversible replacement of one tracked blend, with a hash-verified backup on the same filesystem
Validation ladder: not-used
Independent acceptance: not-required

## Accepted route

Promote the exact interior bytes onto `blender/kysucka_chata_interier.blend`. Acceptance of this grant binds to SHA-256 `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`, 437,469,874 bytes.

The Orchestrator opened both `_chodnik` files read-only in isolated Blender 5.3.0 after `02_report_00.md` arrived without the digest values. These measurements are the gates. `02_report_00.md` stays unchanged and is not a terminal Worker report.

Measured on the interior candidate, and identical for the three shared collections in the exterior candidate:

- Startup frame `181`, camera `Záber 07 | Obývačka a krb`, `METRIC`, scale `1.0`.
- 262 images, all packed. Zero libraries. Zero unpacked images, sounds, fonts, and movie clips. No path fix.
- `V20_B1_ENTRANCE`: 245 objects, digest `7bb5a6ec2b34e0f772d80426f5d25d64de6262762f5a11d19e85701a5460717a`.
- `V20_FOUNDATION`: 53 objects, digest `a21c3de47fb6be3053ecb79aa0d705be7dc37d6a96b7f78968be58dab8593ba8`.
- `V20_ENTRANCE_PATH`: 47 objects, including flags `V20_Path_Flag_00` through `V20_Path_Flag_30`, digest `a7f8374d772fbbd24cc9c6db3e12631cd296ff692bcbc9016ee85f548480cc6b`.
- `56_BASEMENT_V19`: present, 557 objects, digest `f704f3e6295077c483d957118bcd28bafa48e6097c6f1af2678de1a1b2167911`. The exterior file has no collection of that name. That absence is expected.
- `V20_EXTERIOR_HINGE` at location `(2.79, 5.418, 0.0)` with zero Euler rotation. `V20_Exterior_Leaf` is parented to that hinge with zero local rotation.
- Saved cameras include `Záber 07 | Obývačka a krb`, `CAM_V19_STAIR_ENTRY`, `V20_CAM_CORRIDOR`, `CAM_V19_B1_CELLAR`, and `Záber 05 | Západná strana`.

The historical collision evidence in V20 `03_report_03.md` and `05_report_00.md` binds to this exact source hash because these bytes are the accepted candidate and the shared collection digests match the exterior. Do not run a new body sweep. Do not import `work/v20/validate_v20.py`, `work/v20/build_v20.py`, or `work/v19/build_basement_v19.py`.

`FT-V20-01` through `FT-V20-03`, the bathroom, the bedrooms, and `R-V18-01` stay untouched. No Git add, commit, or publication.

## Identity and route

Working directory: `R = /home/agile/Projects/kysucka_moderna_chata`
Trace directory: `T = /home/agile/meta/projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21`

Repository checkout topology: standalone checkout
Expected branch: main
Expected HEAD: f600c7a8e69a23a029559872652302ac299c2aea

The tracked tree and index are clean at issuance. Local origin is `/home/agile/backups/git/kysucka_moderna_chata.git` at that commit. Public GitHub `main` `8218cb3a27a247cc73de940462d21f3bebc27f8a` is not scene authority. Do not fetch, merge, or push. AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. `blender/` and `work/` are the same ext4 filesystem, device `66306`, with about 110 GiB free. A rename inside one directory is atomic.

Mandatory reading: `T/00_handout.md`, `T/00_notes.md`, and this prompt. `R/docs/OPERATIONS.md` section `blender-local-v1`. Worker spine: `.ap/AP.md` WORKER row, RF-03, RF-06, and §18; `.ap/AP_WORKER.md` Reporting; `.ap/PROMPT_CONTRACTS.md` Worker Report Header and Mutation Axes Record.

## Execution route

Use `/home/agile/Applications/Blender/blender` 5.3.0, build `02f0899d78e3`, with `--background --factory-startup --disable-autoexec --threads 4 --python-exit-code 2`. Isolate `BLENDER_USER_CONFIG`, `XDG_CACHE_HOME`, `TMPDIR`, `TMP`, `TEMP`, and `PYTHONPYCACHEPREFIX` under `/tmp/v21_impl`. Set `PYTHONDONTWRITEBYTECODE=1` and `nice -n 10`. Live MCP and attachment to a GUI are prohibited.

Before each load, require at least 10 GiB available RAM. Read `/proc/<pid>/fd` for every `blender` process. PID `8491` was a live GUI at issuance and did not hold a project blend. If any descriptor resolves to one of the three pinned blend paths or to a path this grant creates, stop with `Status: BLOCKED`. The global userpref `/home/agile/.config/blender/5.3/config/userpref.blend` is `ae7a8626c3f41081ac7dde07f2ddcf2ab7d09c807a16ae2bdd5f6d233f88a9c0` and must stay that hash.

Each cold open is a fresh process. Do not save, pack, or unpack.

## Digest

Recompute each collection digest with this exact function. `collection.all_objects` is the membership. Sort the rows before hashing. The blob is the rows joined by `\n`, plus a trailing `\n` when the collection is not empty.

```python
def row_for(ob):
    m = ob.matrix_local
    flat = [round(m[i][j], 6) for i in range(4) for j in range(4)]
    parent = ob.parent.name if ob.parent else ""
    return "\t".join([
        ob.name,
        ob.type,
        parent,
        ob.parent_type,
        str(tuple(round(v, 6) for v in ob.location)),
        str(tuple(round(v, 6) for v in ob.rotation_euler)),
        ob.rotation_mode,
        str(tuple(round(v, 6) for v in ob.scale)),
        str(flat),
        str(bool(ob.hide_viewport)),
        str(bool(ob.hide_render)),
    ])

def digest(col):
    rows = sorted(row_for(ob) for ob in col.all_objects)
    blob = ("\n".join(rows) + ("\n" if rows else "")).encode()
    return len(rows), hashlib.sha256(blob).hexdigest()
```

An image counts as packed when `packed_file` is set or `packed_files` is non-empty.

## Procedure

Stop before any replacement if a gate fails. Stop at the start if any of these paths already exists: `work/v21/kysucka_chata_interier_pre_v21.blend`, `work/v21/_v21_backup_tmp.blend`, `blender/_v21_sibling_probe.blend`, `blender/_v21_rollback.blend`.

1. Recheck project HEAD, a clean tracked tree, the three scene hashes and sizes, Blender build, userpref, free space of at least 2 GiB, RAM, and Blender descriptors.

2. Create the backup. Copy `blender/kysucka_chata_interier.blend` to `work/v21/_v21_backup_tmp.blend` with an exclusive create, flush and fsync the file, and require SHA-256 `c607cb21fbdb289b49f05596004b403e7dd5f96a64e900ce42ed8485f6a30449`, 420,066,660 bytes. Rename it to `work/v21/kysucka_chata_interier_pre_v21.blend`, fsync that directory, and verify the same hash. This backup remains.

3. Copy the source `work/v20/kysucka_chata_interier_pivnica_v20_chodnik.blend` to `blender/_v21_sibling_probe.blend` with an exclusive create, fsync, and require SHA-256 `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`, 437,469,874 bytes.

4. Open the sibling in a fresh process and do not save. Require frame 181, camera `Záber 07 | Obývačka a krb`, metric scale 1.0, 262 packed images, zero unpacked images, sounds, fonts, and movie clips, zero libraries, the four collection counts and digests above, 31 path flags, the hinge pose above, and the five camera names above. On failure, remove only the sibling, leave the backup and the canonical file, and return `BLOCKED`.

5. Recheck that the canonical file is still `c607cb21…` and that no Blender process holds it. Rename `blender/_v21_sibling_probe.blend` onto `blender/kysucka_chata_interier.blend` from the same directory and fsync the directory.

6. Require the canonical hash `975e278c…` and size 437,469,874. Open that exact path in another fresh process, do not save, and repeat the gates from step 4.

7. Rehash the retained backup, both V20 checkpoints, and the global userpref. They must be unchanged. `git status --porcelain` in `R` must show only the modified canonical blend. Do not run `git diff` on it and do not stage it.

8. If step 6 fails after the rename, copy the verified backup to `blender/_v21_rollback.blend`, fsync, require `c607cb21…`, rename it onto the canonical path, fsync the directory, and rehash the restored file to `c607cb21…`. Preserve the backup. Return `BLOCKED` with both hashes.

9. Remove `work/v21/_v21_backup_tmp.blend` if it remains, `blender/_v21_sibling_probe.blend` if it remains, `blender/_v21_rollback.blend` if it remains, and `/tmp/v21_impl/`. Do not remove `work/v21/kysucka_chata_interier_pre_v21.blend` or either V20 checkpoint.

## Authority and mutation axes

Positive authority: the changed-path allowlist above; isolated Blender under `/tmp/v21_impl`; write `T/03_report_00.md` and read it back.

Negative authority: no edit to either V20 checkpoint, `T/01_report_00.md`, `T/02_report_00.md`, preferences, builders, or validators; no save from Blender; no pack or unpack; no live MCP; no install; no asset download; no Git operation; no closure signal; no geometry or material change.

Repository mutation: blender/kysucka_chata_interier.blend; blender/_v21_sibling_probe.blend; blender/_v21_rollback.blend only if step 8 runs; work/v21/kysucka_chata_interier_pre_v21.blend; work/v21/_v21_backup_tmp.blend
Host/remote mutation: temporary directory /tmp/v21_impl, removed before the report
Trace persistence: direct-write /home/agile/meta/projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21/03_report_00.md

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
Downloadable prompt filename: 03_implementation_00.md
Destination path: /home/agile/meta/projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21
Report filename: 03_report_00.md
Prompt persistence owner: ORCHESTRATOR
Report persistence owner: assigned WORKER
Git publication owner: COOPERATOR
Archival: wait-for-report

Stopping conditions: a pinned hash, HEAD, or userpref differs before replacement; a Blender process holds a pinned or in-progress path; a sibling gate fails; a post-check fails and the restored canonical hash is not `c607cb21…`; a temporary path remains besides the retained backup. Do not improvise a repack or a second copy.

Completion and report contract: write `T/03_report_00.md` and read it back. Line 1 is exactly `### Report for ORCHESTRATOR_CHAT`. Echo `kysucka-moderna-chata-canonical-interior-promotion-v21`, `03`, `01` once. Include `Status`; `Phase-qualified result: implementation-PASS` only when the final canonical hash is `975e278c…` and every gate passed, otherwise `BLOCKED` or `PARTIAL`; start and end project commit; changed files and their hashes; the cold-open results; backup path and hash; `git status --porcelain`; userpref hash; `Report justification: new-mutation`; `Logical-whole closure: not-closed`; authority expiry; `Orchestration critique` with `MEASURED` and `LEAD`; `Resolved Execution Issues / Near-Misses`; and `Pre-Existing Failure Classification`.

Authority expiry: this terminal report, cancellation, or supersession ends this grant. Retained context is not continuing authority.
