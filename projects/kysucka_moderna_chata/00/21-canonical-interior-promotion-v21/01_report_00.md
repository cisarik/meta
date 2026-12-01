# V21 — Promote the accepted interior byte for byte

## Summary

Promote the 437,469,874-byte V20 interior, SHA-256 `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`, to `blender/kysucka_chata_interier.blend`. Use the verified V20 exterior as the parity reference and retain the prior canonical bytes as the rollback source. This plan covers `FT-V20-04`.

## Backup and sibling check

1. Under the explicit implementation grant, recheck the project identity, clean tree and index, three pinned scene hashes, Blender build, global preferences, available disk space, and Blender holders. Use an exclusive editing window and isolated background Blender with factory startup, auto-execution disabled, four threads, nice 10, and at least 10 GiB available before each load.
2. Copy the old canonical file to `work/v21/_v21_backup_tmp.blend`, verify and flush the copy, then rename it to `work/v21/kysucka_chata_interier_pre_v21.blend`. Verify the retained backup at SHA-256 `c607cb21fbdb289b49f05596004b403e7dd5f96a64e900ce42ed8485f6a30449`. Create the temporary paths exclusively and stop if a path is occupied unexpectedly.
3. Copy the accepted bytes to `blender/_v21_sibling_probe.blend`, verify the full candidate hash, and open the sibling in a fresh process without saving. Require frame 181, the living-room camera, metric scale 1.0, 262 packed images, zero active external inputs, the three measured collection digests, 557 B1 objects, and the recorded door poses.
4. Bind the historical V20 collision evidence to the exact candidate hash using the verified entrance and path parity. Run one targeted two-route check on the sibling using `work/v20/validate_v20.py` and the existing V19 waypoints. In memory, park the doors at 90° and check `court_outbound` and `1_descent_and_store` with the established 0.700 × 2.100 m body and sampling at most 0.040 m apart. Require zero collision samples. Use the saved review cameras and the temporary west pose above for the four view checks. A failed sibling check stops promotion before replacement.

## Replace, verify, and roll back

1. Recheck the old target hash and owner state. Flush the validated sibling, atomically rename it over the canonical file from the same directory, and flush the directory. Verify the canonical hash and open the exact canonical path in another fresh process. Repeat the sibling’s startup, dependency, collection, and saved door checks. Rehash the backup, both V20 checkpoints, and global preferences.
2. If a post-check fails, copy the verified backup to `blender/_v21_rollback.blend`, flush and hash it, atomically restore the canonical path, and rehash the restored file to `c607cb21…`. Preserve the backup separately. Escalate if a concurrent owner change prevents safe restoration.
3. Remove any remaining `_v21_backup_tmp.blend`, `_v21_sibling_probe.blend`, `_v21_rollback.blend`, and the isolated `/tmp/v21_impl/` directory. Michal retains `work/v21/kysucka_chata_interier_pre_v21.blend` and both V20 checkpoints. A successful promotion leaves only the tracked canonical blend modified. The implementation grant excludes `git add`, commits, and publication.
