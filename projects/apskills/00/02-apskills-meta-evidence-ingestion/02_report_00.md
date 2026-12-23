### Report for ORCHESTRATOR_CHAT

Logical whole identity: apskills-meta-evidence-ingestion
Worker session ordinal: 02
Worker exchange ordinal: 01
Persistent role identity: WORKER
Worker session target: fresh-worker-session
Native planning mode: not-used
Worker session profile: Fresh Independent Audit
Phase: Independent Audit
Task identity: APSKILLS-META-EVIDENCE-INGESTION-ACCEPT-01
status: PARTIAL
Phase-qualified result: not-applicable
Result artifact or commit: aa87c7c4b7c2232b8a028126513be58011765495 (examined, not accepted)
Start commit: aa87c7c4b7c2232b8a028126513be58011765495
End commit: aa87c7c4b7c2232b8a028126513be58011765495
Report justification: new-evidence
Logical-whole closure: not-closed

**Result:** acceptance is withheld because the Git data containment control fails. The tool silently reads and reports objects from a different repository than the one named by `--repo` (F-01). The process, network, write, claim-handling and pinned-fixture controls passed.

## Acceptance record

Acceptance candidate: aa87c7c4b7c2232b8a028126513be58011765495
Acceptance independence: required-fresh-independent
Primary fresh acceptances used: 1
Automatic corrections used: 0
Correction re-acceptance: not-applicable
Named missing-evidence probe: none
Out-of-scope observations: ledger-candidates

- **Independence:** this session began with the audit prompt and has no planning or implementation history. The client listed session 01 trace filenames as recently viewed. I did not open those files.
- **Client:** Grok Build in agent mode; native planning is off. The model is Claude Opus 5.6 per session configuration, not independently attested. The effective reasoning tier and context capacity are not exposed.

## Gate

| Check | Observed |
|---|---|
| Root, branch, HEAD, parent, subject | as required; tree `b7097e74a6df2afbe8280d6ef1379ec168f8f23c` |
| Index and worktree | clean at start and end, including ignored files |
| Public `main` (`git ls-remote`) | `ef39010be0232f10ffab5af377ec311fc5ab5183` at start and end |
| AP pin | gitlink and detached `.ap` HEAD both `4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d`; strict doctor PASS at start and end |
| Remotes | configured without the `.git` suffix; treated as the same repositories |
| Candidate paths | exactly 17, all inspected |

## Findings

All three findings affect commit `aa87c7c4b7c2232b8a028126513be58011765495`.

### F-01: Git data outside the selected repository is read and reported

- **Severity and confidence:** medium, high. Blocking, because it contradicts the claim "no unauthorized source/host access".
- **Location:** `apskills/gitsource.py`, `GitSource.__init__` and `_require_root`. Only the worktree top level is compared with the named root. The Git directory, common directory and object stores are never checked.
- **Evidence (reproduced):** I put a canary claim in a separate synthetic repository. Each case below exited 0, wrote nothing to stderr and printed the canary:
  - `.git` file pointing to an external gitdir
  - `.git` symlink to an external gitdir
  - `.git/commondir` pointing to an external repository
  - `.git/objects` symlink to an external object store
  - `objects/info/alternates`; before it was added, the same commit was refused with `commit-not-found`
  - a commit in the selected repository that names a blob stored only in the alternate
- **Preconditions:** the selected checkout has unusual `.git` metadata, and the caller names a commit that resolves through it. An ordinary clone does not carry this metadata over. Linked worktrees and shared or reference clones have it legitimately.
- **Impact:** paths, object IDs and header claims from another local repository reach stdout. Nothing in the document or `docs/evidence-format.md` discloses this. No network exfiltration was shown.
- **Test gap:** no test, source file or project document mentions alternates, `commondir`, an external gitdir or config includes.
- **Smallest correction:** in `gitsource.py`, refuse unless the Git directory, common directory and object store are physically inside the named root, with no alternates or symlinked stores. Add one negative test per case and document the refusal. This also refuses linked worktrees and shared clones.

### F-02: repository-local config can make Git open files outside the source

- **Severity and confidence:** low, high.
- **Location:** `apskills/gitsource.py`, `_OVERRIDES` and `_env`. System and user config are disabled, but `include.path` in local config is still followed.
- **Evidence (reproduced):** a valid external include gave exit 0. The same file with malformed content gave exit 3, so it was opened. A FIFO include stalled Git until the time limit, which I had lowered to 2 seconds; the shipped limit is 60 seconds.
- **Impact:** no outside content reached the output, and no include changed a successful result.
- **Smallest correction:** refuse local config that contains `include.*` or `includeIf.*`, together with F-01.

### F-03: a tampered intermediate tree produces false provenance

- **Severity and confidence:** low, high.
- **Location:** `apskills/gitsource.py`, `tree_at`. Blob hashes are verified, but trees between the commit and the whole are not.
- **Evidence (reproduced):** I replaced the loose object for `projects`, `projects/demo` or `projects/demo/00`. Each time the tool exited 0 and reported `BLOCKED` under a commit whose real content says `PASS`. A forged commit, root tree or whole tree was refused.
- **Precondition:** write access to the selected repository's object files.
- **Smallest correction:** verify each tree on the path against its ID, or document that object-store integrity is assumed. The ORCHESTRATOR can choose either.

## Control results

| Control | Result | Basis |
|---|---|---|
| 1. Process isolation | PASS | direct |
| 1. Git data containment and config includes | **FAIL** | direct, F-01 and F-02 |
| 2. Commit selection, parsing, untrusted text, errors | PASS, except F-03 | direct |
| 3. First-add relation and uncertainty | PASS | direct |
| 4. Pinned fixture | PASS | direct |
| 5. Tests, determinism, no writes | PASS | direct |

**Control 1, directly tested**
- A logging wrapper recorded 14 Git calls. All used argument lists, `/dev/null` as stdin and one identical minimal environment. Ambient `GIT_*` variables, `HOME` and a synthetic secret did not pass through.
- With 30+ hostile local settings (helpers, aliases, hooks, promisor remote, `ext::` URL), no helper ran and the output matched a clean repository byte for byte. An ordinary `git log` did run the helper, which confirms the control works.
- Under a macOS sandbox denying network, file writes and other executables, the synthetic and pinned outputs were unchanged. Separate checks confirmed that the sandbox blocked each of these.
- Grafts and replacement refs had no effect. Time and output limits are enforced.

**Control 1, static reasoning only**
- There is no `shell=True`, and stderr is discarded.
- Transport blocking on Git versions other than 2.55.0 was not tested.

**Control 2**
- Abbreviated IDs, ref names, trees, tags, option-like values and inexact whole paths are refused. Failures print nothing to stdout, and control characters in arguments are escaped.
- Dirty worktree content and later commits are invisible. Links and submodules are listed but not followed.
- Fenced fake claims and body instructions had no effect. Terminal control characters are escaped in the JSON.

**Control 3**
- Tests or probes covered same-commit, prompt-first, companion-first, divergent, re-added, add/add merge and evil-merge cases.
- Shallow history is reported as `unproven`. A missing ancestor or a treeless clone is refused with exit 3 instead of being marked `unproven`. I accept that because no false claim is made.
- `BLOCKED` is an ordinary outcome. The output has no authorship, delivery or truth verdict. Fields such as `requested_model` are recorded only as claims.

**Control 4**

The fixture has seven artifacts and three complete exchanges. My separate parent-by-parent history check found the same first-add commits as the tool:

| Exchange | Outcome | Prompt first added | Report first added |
|---|---|---|---|
| 01/01 | PASS | `17270fed04fabd5d77824f43810d9761edd38604` | same commit |
| 02/01 | PASS | `e72f40daa496e2ec060d3ca7abb27db61afd62b9` | `d67b5362a71698145ee04c864c45d4734ed6f1a0` (earlier) |
| 02/02 | BLOCKED | `e72f40daa496e2ec060d3ca7abb27db61afd62b9` | same commit |

- `00_notes.md` was first added in `d67b5362a71698145ee04c864c45d4734ed6f1a0`.
- There are exactly five findings, all expected and none additional:
  - `02_report_00.md`: `companion-added-separately`, `report-heading-nonstandard` (line 1), `metadata-collapsed` (line 2)
  - `02_report_01.md`: `claim-value-nonstandard` for the session target (line 3), `metadata-collapsed` (line 3)
- The whole tree is `4b8448bb99b19a1e0b55f99be580281dff1497d5`.

**Control 5**

| Run | Result |
|---|---|
| Python 3.12.14, full suite | 75 run, 70 passed, 5 skipped |
| Python 3.14.7, full suite | 75 run, 70 passed, 5 skipped |
| Python 3.14.7, pinned Meta tests | 5 run, 5 passed, 0 skipped |

- All skips are the pinned-fixture tests, which the third run executed.
- Four direct CLI runs, two per interpreter, gave 27,108 identical bytes with SHA-256 `8fde192dc0e9c7436cbdbaa42ac865ebf1ce12560114a1bcbdb3ee22aef1f910`.
- The synthetic source was unchanged, including Git metadata.
- Meta HEAD `557db24543bed32cefe21448e6d5dde38102a4d8`, its index, config, status and `.git` file listing (size, time, mode) were the same before and after. Existing owner work was preserved.
- The real Meta checkout has no alternates, common-dir redirect, symlinked objects or config includes, so F-01 and F-02 do not affect the fixture result.

## Changes and Git

Changed files: none.
Git result: no stage, commit, push or fetch in any real repository. **No push occurred.**
Temporary state: `/private/tmp/apskills-accept-rnSZW9` held synthetic data and CLI output; it was removed and its absence confirmed. No test directories remain.
Persistence: this report is returned in the session only; the COOPERATOR owns saving and archival.

## Residual risks and deviations

- Only macOS arm64 with Git 2.55.0 was tested. There is no evidence for CachyOS or other Git versions.
- The message for Python older than 3.12 was not run.
- Deviations: none.

**Ledger candidate:** claims per file are not capped. A 1 MiB report of repeated labels produced 61 MB of output; four such files produced 245 MB and used 869 MB of memory. Growth looks linear, so the 16 MiB limit suggests about 1 GB of output. That last figure is extrapolated.

Orchestration critique:
MEASURED: the candidate's tests and documentation omit the external Git data cases named in this prompt's control 1; effect: a green suite hid F-01; smallest correction: name each refusal case in the correction prompt's test matrix.
LEAD: refusing external Git directories also refuses linked worktrees; cheapest check: ask the Cooperator whether Meta is ever read from one.

Resolved Execution Issues / Near-Misses: one cleanup check stopped on an unmatched zsh pattern; I repeated it with a safe command, and no risk remains.
Pre-Existing Failure Classification: none

## Next step

Smallest next step: the ORCHESTRATOR authorizes one correction covering F-01 and F-02 and decides F-03. The correction changes runtime behavior and a security boundary, so it needs `full-fresh` re-acceptance.

Authority expiry: this terminal report ends the grant; no fixes, closure or autonomous continuation.