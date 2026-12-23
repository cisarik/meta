### Report for ORCHESTRATOR_CHAT

Logical whole identity: apskills-meta-evidence-ingestion
Worker session ordinal: 01
Worker exchange ordinal: 01
Persistent role identity: WORKER
Worker session target: fresh-worker-session
Native planning mode: required
Worker session profile: Planner
Phase: planning
Task identity: APSKILLS-META-EVIDENCE-INGESTION-PLAN-01
Planning cycle: initial
status: PASS
Phase-qualified result: not-applicable
Start commit: ef39010be0232f10ffab5af377ec311fc5ab5183
End commit: ef39010be0232f10ffab5af377ec311fc5ab5183
Report justification: new-evidence
Logical-whole closure: not-closed

**Result:** the plan is decision-complete, subject to the five Cooperator decisions in section 10. The recommendation is a small Python command that uses only the standard library. It reads one whole from one exact Meta commit through Git and prints one JSON document. PASS covers planning only.

**New fixture evidence:** two of the three archived bootstrap reports have all their metadata collapsed onto one line. The handout and prompt mention only the missing `###`. A parser that expects one field per line would find no coordinates in 02/01 or 02/02.

## 1. Gate and capability evidence

- **APSkills:** standalone checkout, `main`, expected HEAD and tree, clean. The `.ap` gitlink and submodule HEAD both equal `4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d`.
- **Meta:** designated checkout, `main` at `e72f40daa496e2ec060d3ca7abb27db61afd62b9`, not shallow. It is dirty with owner work, which I left alone. `README.md` equals the pinned blob.
- **Public refs:** `git ls-remote` showed both public `main` refs at the expected commits.
- **Directly observed:** Plan Mode is active, this prompt is the first message in the session, the client is Grok Build, and the session configuration names Claude Opus 5.6.
- **Unknown:** effective reasoning level and context capacity. The model identity is not independently attested.
- **Fixture facts:** the first-add commits match the prompt for all three exchanges.

## 2. Measured facts behind the design

These come from in-memory reads of the pinned commit. Nothing was written.

- 02/01 report: no `###`, and metadata collapsed onto line 2.
- 02/02 report: correct heading, metadata collapsed onto line 3. Its status is written `Status:`, then a non-breaking space, then `**BLOCKED**`. My first probe accepted only ordinary spaces and missed the outcome.
- 02/02 report: the `Worker session target` value has extra prose appended, so it is not an exact allowed value.
- Archive-wide, 2,113 files have exchange-style names. In their header region:
  - 993 claim the expected ordinal (index + 1)
  - 18 claim an ordinal equal to the index
  - 3 claim another value
  - 87 are malformed
  - 1,012 have no claim that the probe could find
- A filename alone therefore cannot prove an exchange ordinal.
- All 2,505 Markdown files under `projects/` are valid UTF-8 without NUL bytes. The largest is 487,900 bytes, and the largest whole has 175 entries.
- Other wholes contain images, nested directories and many legacy names.

## 3. Question 1: runtime and development envelope

**Recommendation:** Python 3.12 or newer, standard library only, `unittest`, the `git` executable, and no packaging yet. Run it from the repository root with `python3 -m apskills`.

- **Python floor:** this Mac has 3.11.16, 3.12.14 and 3.14.7, so both ends of the range can be tested. The system Python is 3.9.6 and must be refused with a clear message.
- **CachyOS:** not observed. I expect a recent rolling Python there, but support stays unclaimed until the tests run on it.
- **3.11 floor:** works, but adds an older version without a known user.
- **3.14 only:** simplest to test, but excludes older hosts for no feature this slice needs.
- **`pyproject.toml` with uv and pytest:** better once there is something to install. Today it adds a lockfile and tool choices without helping ingestion.
- **`pygit2` or `dulwich`:** rejected. They add a dependency where Git plumbing is enough.

## 4. Question 2: input and provenance

**Recommendation:** accept only an immutable commit in a local repository.

```fish
python3 -m apskills ingest \
  --repo /Users/agile/meta \
  --commit e72f40daa496e2ec060d3ca7abb27db61afd62b9 \
  --whole projects/apskills/00/01-apskills-ap-bootstrap
```

- `--repo` must be the repository root itself. Parent discovery is blocked.
- `--commit` must be a full object ID. Branch names, `HEAD` and abbreviations are refused.
- `--whole` must match `projects/<project>/<NN>/<NN>-<identity>` exactly and name a tree in that commit. Absolute paths, `..`, empty segments and backslashes are refused.
- Dirty and untracked files are never read. The local bootstrap `01_closure.md` is therefore correctly absent at the pinned commit.
- **Rejected:** worktree input, because its content can change during a run and has no commit provenance. Supporting both modes would double the contract.

**Where Git is necessary:** resolving the commit, listing the tree, reading blobs and finding first additions.

**First-add evidence**
- Record every reachable commit that adds the path, without rename detection.
- Compare prompt and companion by commit ancestry, not by date.
- In a shallow repository, first-add status is `unproven`, because a boundary commit can look like the first addition.
- Missing objects are never fetched. A missing required object stops the run.

**Not inferable:** delivery time, delivered text, authorship, whether a claimed model really ran, whether a PASS was true, whether the commit is public, and why a companion is late or missing.

## 5. Question 3: output contract

**Recommendation:** Python dataclasses internally, and one canonical JSON document on stdout.

- **JSON Lines:** useful for many wholes, but it splits one bounded result.
- **Markdown:** readable, but the analyzer would have to parse it again.
- **SQLite:** conflicts with the no-database boundary.
- **Python API only:** ties every consumer to this process and version.

Top-level structure:

- `schema`: `apskills.meta-evidence`; `schema_version`: `1`
- `source`: commit, commit tree, whole path, whole tree, object format, Meta README blob, history state
- `whole`: project, archive sequence, whole sequence, identity
- `artifacts`: relative path, role, mode, blob ID, size, first-add evidence, heading state, extracted claims
- `exchanges`: filename-derived session and exchange, lists of prompts, reports and interruptions, coordinate agreement, first-add relation, claimed outcome
- `findings`: code, kind, subject, optional line, bounded details

Rules:

- **Claims** keep the raw value, a normalized value or `null`, the line number, and the form (`line` or `collapsed`).
- **Ordering:** artifacts by path bytes, exchanges by session then exchange, findings by path, line and code.
- **Encoding:** sorted keys, ASCII-escaped JSON, two-space indent, one final newline.
- **Excluded:** local paths, run time, tool environment, commit author identity and artifact bodies. The analyzer can fetch a body by blob ID.
- **Versioning:** removing a field or changing its meaning increases the version. New optional fields and finding codes do not.
- **Exit codes:** `0` document produced, even with findings; `2` invalid arguments; `3` source refused, unavailable or over a limit. Failure prints no partial JSON.

## 6. Question 4: grammar and uncertainty

**Filenames**
- Prompt: `NN_<kebab-phase>_XX.md`. Companion: `NN_report_XX.md` or `NN_interruption_XX.md`.
- Session is `01` to `99`. Exchange ordinal is `XX + 1`.
- Supporting files: `00_notes.md`, `NN_handout.md`, `NN_closure.md`.
- `report`, `interruption`, `handout`, `closure` and `notes` cannot be prompt phases.
- Everything else, including AP's unsuffixed `NN_report.md`, is inventoried as unsupported and never paired by resemblance.

**Headers**
- Scan at most 80 lines. Stop at the first Markdown heading after line 1, and skip fenced blocks.
- Extract only a fixed list of known labels, including requested model or route and native mode.
- Accept one field per line, or several known labels collapsed onto one line that begins with a known label. Accept non-breaking spaces.
- Strip only surrounding emphasis or backticks when normalizing. Never guess from prose.
- Compare coordinates with the filename and with the companion.

**Finding kinds**
- `violation`: observed content differs from the documented form.
- `unknown`: the snapshot cannot establish the fact.
- `notice`: useful context without a defect claim.

**Initial finding codes**
- **Pairing:** `missing-prompt`, `missing-companion`, `duplicate-prompt`, `conflicting-companions`, `session-gap`, `exchange-gap`
- **Header:** `report-heading-nonstandard`, `metadata-collapsed`, `claim-missing`, `claim-duplicate`, `claim-value-nonstandard`, `coordinate-mismatch`, `companion-claim-mismatch`
- **Provenance:** `companion-added-separately`, `multiple-additions`, `first-add-unproven`
- **Content:** `unsupported-name`, `nonstandard-whole-identity`, `not-decoded`, `file-too-large`, `link-not-followed`

`companion-claim-mismatch` covers differing mode or task claims. Observed-model statements in prose or tables are not extracted, so model contradictions there remain for the later analyzer. BLOCKED is an ordinary outcome claim, never a finding.

## 7. Question 5: security boundary

- Read Git objects by ID, never worktree paths. Links and submodules are listed from their mode and never followed.
- Run Git with an argument list, no shell, closed stdin, a timeout and a minimal environment.
- Ignore system and global Git configuration, replacement refs and grafts. Disable optional locks, prompts, lazy fetching and all transports.
- Use only `rev-parse`, `ls-tree`, `cat-file`, `log` and `merge-base`. Avoid `status` and content diffs, which can invoke configured helpers.
- I confirmed that transport denial blocks an HTTPS read, that isolated commit resolution works, and that parent discovery can be blocked.
- **Limits:** 1 MiB per decoded file, 512 entries and 16 MiB decoded per whole, 512 characters per claim. An oversized file becomes a finding. Exceeding a whole-level limit stops the run.
- Decode strict UTF-8 without replacement, and recompute each blob ID after reading.
- Errors contain a stable code and the selected argument, never file content or raw Git output.
- This is not a secret scanner. A secret inside an extracted claim could still appear, so output needs the same care as its source.

## 8. Question 6: controls and fixtures

**Expected result for the pinned bootstrap whole:** seven artifacts, three complete exchanges and exactly five findings.

- **01/01:** claimed PASS, both files first added in `17270fed04fabd5d77824f43810d9761edd38604`, no findings.
- **02/01:** claimed PASS, with three findings:
  - `report-heading-nonstandard`
  - `metadata-collapsed`
  - `companion-added-separately`; the report came from `d67b5362a71698145ee04c864c45d4734ed6f1a0` and the prompt from `e72f40daa496e2ec060d3ca7abb27db61afd62b9`
- **02/02:** claimed BLOCKED, same first-add commit, with two findings:
  - `metadata-collapsed`
  - `claim-value-nonstandard` for the session target

**Synthetic controls:** tests build small Git repositories in a temporary directory with fixed identities and dates.
- **Positive:** a clean pair, an interruption, later exchanges, supporting files.
- **Negative:** each finding code, shallow history, missing object, delete and re-add, symlink, submodule entry, invalid UTF-8, NUL, oversized input, hostile filename, traversal selector, embedded instructions, fake fields inside a fence.

**Proofs**
- **Determinism:** identical bytes across repeated runs, two clones at different paths, and different time zone, locale and hash seed.
- **Provenance:** recomputed blob IDs and exact expected commits.
- **No writes:** the complete synthetic repository, including `.git`, has identical hashes and modification times before and after. It also works when read-only.
- **Real Meta:** compare HEAD, index hash and status before and after. A concurrent owner edit makes this check inconclusive, not failed.

The pinned test reads the repository named by `APSKILLS_META_REPO`. Without it the test reports a skip, and a skip never counts as real-fixture evidence.

## 9. Question 7: paths, lifetime, validation and Git

**Proposed allowlist, 17 paths**
- **Edit:** `README.md` for status and usage; `AGENTS.md`, only the project-owned bullet that calls the runtime undecided.
- **Project support:** `.gitignore` for Python caches; `docs/evidence-format.md` for the output contract.
- **Code:** `apskills/__init__.py`, `apskills/__main__.py`, `apskills/gitsource.py`, `apskills/layout.py`, `apskills/claims.py`, `apskills/evidence.py`.
- **Tests:** `tests/__init__.py`, `tests/support.py`, `tests/test_layout.py`, `tests/test_claims.py`, `tests/test_gitsource.py`, `tests/test_ingest.py`, `tests/test_pinned_meta.py`.

**Excluded:** `.ap/`, the managed AGENTS block, all Meta files, packaging files, lockfiles, CI, `.apskills/`, provider code, and any archive bodies or chat logs.

**Fixture metadata:** commit it. Handwritten expectations in `tests/test_pinned_meta.py` need only paths, object IDs, coordinates, outcomes and finding codes. Do not commit archive text or an automatically generated expected document.

**Lifetime:** source, tests and format documentation are durable and Cooperator-owned. Command output is transient unless the caller saves it. Temporary repositories are removed by the tests.

**Order**
1. Git source boundary and its negative tests.
2. Filename grammar and claims.
3. Evidence assembly and CLI.
4. Pinned Meta check.
5. Documentation and final diff review.

**Validation**

```fish
python3.12 -B -m unittest discover -s tests -t .
python3.14 -B -m unittest discover -s tests -t .
env APSKILLS_META_REPO=/Users/agile/meta python3.14 -B -m unittest tests.test_pinned_meta
git diff --check
```

**Rollback:** before a commit, remove only the new allowlisted files and restore the two edited files, under an explicit grant. After a local commit, use a separately authorized correction. After publication, use a forward revert.

**Separate gates**
1. Implementation grant, including temporary-directory Git writes for tests.
2. Stage and commit grant: the literal paths, parent `ef39010be0232f10ffab5af377ec311fc5ab5183`, proposed subject `feat: ingest one Meta logical whole as structured evidence`. Check the full message for unwanted trailers.
3. Orchestrator acceptance of the exact commit. A fresh independent review is useful for the untrusted-input boundary, but AP does not require it here.
4. Push grant for that exact commit to `refs/heads/main`, then public verification.
5. A CachyOS test run before claiming support there.

## 10. Cooperator decisions required

1. **Runtime:** adopt Python 3.12 or newer, standard library, `unittest`, and no packaging yet? Recommended: yes.
2. **Input:** accept only full commit IDs, so uncommitted Meta files stay invisible? Recommended: yes.
3. **Output:** adopt versioned JSON without artifact bodies? Recommended: yes.
4. **Fixture metadata:** commit the handwritten expectations described above? Recommended: yes.
5. **Project rule:** update the runtime bullet in `AGENTS.md` in the same change? Recommended: yes, otherwise it becomes false.

## 11. Risks and unknowns

- Collapsed parsing depends on known labels. An unknown label can remain attached to the preceding raw value; exact-value checks expose this only for constrained fields.
- Many older files will have no extractable coordinates. This is reported, not repaired; broad legacy support needs its own decision.
- Current grammar applied to an old whole may produce many findings. They describe format differences, not historical misconduct.
- Git object alternates may place objects outside the selected repository directory. Object IDs still protect content identity.
- The finding list and limits were probed against the archive, but the complete implementation has not been run.

## 12. Execution record

- **Changed files:** no project files. The only intended trace write is this report.
- **Prompt file:** already present, saved by the Orchestrator according to the notes. I did not rewrite it.
- **Validation:** read-only repository checks, first-add checks, an archive census, a header probe and Git isolation probes. No test suite exists.
- **Reading limit:** tool output cut parts of three long fixture files. The probe scanned the header region of every exchange file, but I did not read every body in full.
- **Git result:** no fetch, stage, commit, push or configuration change in either repository.
- **Persistence:** Plan Mode blocked direct writing, so this content was frozen in the plan output. Saving and readback are confirmed only in the separate completion notice.
- **Internal delegation:** not used.

**Deviations:** none in scope or authority.

**Resolved Execution Issues / Near-Misses:** the first header probe missed the BLOCKED status because of a non-breaking space. The plan now requires that case; the corrected rule has not been run.

**Pre-Existing Failure Classification:** none

**Orchestration critique:**

MEASURED:
- The fixture facts omit collapsed metadata in 02/01 and 02/02. Effect: a plan built only from the prompt would fail on two of three reports. Smallest correction: add this fact to the implementation prompt.
- Prompt persistence is assigned to the Cooperator, while the Worker also receives write authority and the notes record an Orchestrator write. Effect: unclear ownership, but no conflicting file. Smallest correction: name one actual persister.

LEAD:
- Collapsed metadata may come from copying rendered client output. Cheapest check: compare one directly saved report with one copied from the client.

**Smallest next step:** the Orchestrator reconciles this report and obtains the five decisions. If accepted, it issues a complete `01/02` implementation prompt to this session with `Native planning mode: not-used`. The coding and local tests would take me roughly 5 to 10 minutes, excluding decisions and review.

**Authority expiry:** submission of this terminal report ends the planning grant. Plan approval, Build or Continue does not authorize implementation.
