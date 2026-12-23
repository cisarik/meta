# APSkills — bounded correction of independently verified defects

Logical whole identity: apskills-meta-evidence-ingestion
Worker session ordinal: 03
Worker exchange ordinal: 01
Persistent role identity: WORKER
Worker session target: fresh-worker-session
Native planning mode: not-used
Worker session profile: Bounded Correction Worker
Phase: correction
Task identity: APSKILLS-META-EVIDENCE-INGESTION-CORRECT-01
Implementation authority: explicit
Delivery route: manual Cooperator delivery
Reasoning recommendation: High — concrete Git containment, provenance and resource-limit defects.
Recommended context capacity: approximately 250k tokens
Cooperator-selected route: Grok 4.7 High Fast (original selected route); confirm actual model and mode before delivery; no silent substitution.
Independence required: no
Internal delegation: not-used

Historical anchors: implementation 01/02, local candidate
aa87c7c4b7c2232b8a028126513be58011765495, independent audit 02/01.
Correction exchange 01/03 was BLOCKED due to wrong-session delivery
before any mutation. Its coordinates are consumed and report preserved.
This is the same one approved correction, now routed to a genuinely
new Worker session; no additional correction cycle is authorized.
Confirm no prior task prompt or execution authority in this session;
do not continue either the blocked session or the auditor. This is
implementation, not independent review. Authority derives only from
this prompt. Plan Mode must be OFF at delivery.

## Accepted correction and immutable baseline

Acceptance candidate: aa87c7c4b7c2232b8a028126513be58011765495
Acceptance owner map: gitsource.py owns Git containment and object integrity;
claims.py owns bounded extraction; evidence.py and __main__.py own bounded
assembly/rendering and failure contract; docs/evidence-format.md documents
behavior; focused tests prove fixed controls.
Acceptance allowlist: exact paths in changed-path allowlist below.
Acceptance risk claims: no reading outside selected Git source, no following
external config, true content-addressed provenance throughout selected tree
path, explicitly bounded claims/findings/JSON, no regression in existing v1.
Acceptance control matrix: all four finding reproductions and positive
controls below plus existing v1 tests and pinned fixture.
Acceptance independence: required-fresh-independent (subsequent re-acceptance,
not this implementing/correcting Worker).
Primary fresh acceptances used: 1
Automatic corrections used: 1
Correction re-acceptance: full-fresh
Named missing-evidence probe: none
Out-of-scope observations: ledger-candidates

Independent audit 02/01 was PARTIAL. The Cooperator explicitly approved
one correction of F-01, F-02, F-03 and measured claim/output amplification
(F-04 for this correction). No scope change, no legacy/fenced parsing,
no AI or new features, no general hardening audit. The original security
and provenance claims remain required; do not reduce them merely by
documenting an unsafe assumption.

Repository: https://github.com/cisarik/apskills.git
Working directory: /Users/agile/Projects/apskills
Repository checkout topology: standalone canonical checkout, main.
Exact baseline: aa87c7c4b7c2232b8a028126513be58011765495
Tree: b7097e74a6df2afbe8280d6ef1379ec168f8f23c
Parent/public main: ef39010be0232f10ffab5af377ec311fc5ab5183
Governing AP: 4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d
Meta: /Users/agile/meta, https://github.com/cisarik/meta.git
Pinned fixture: e72f40daa496e2ec060d3ca7abb27db61afd62b9,
projects/apskills/00/01-apskills-ap-bootstrap.

Mandatory reading: governing Worker spine, project AGENTS.md, relevant
acceptance/correction and reporting contracts, current candidate code/docs,
exact independent findings below. Re-gate physical roots, main, HEAD,
tree/parent, origin, clean status/index including ignored/untracked,
AP pin and strict doctor, no active operations, public project baseline.
Recheck actual fresh session/client/mode/model, Python 3.12/3.14 and permissions.
Meta may have unrelated owner work; preserve it and use pinned objects.
Unknown capability observations remain unknown.

Changed-path allowlist:
apskills/gitsource.py
apskills/claims.py
apskills/evidence.py
apskills/__main__.py
tests/support.py
tests/test_gitsource.py
tests/test_claims.py
tests/test_ingest.py
docs/evidence-format.md
README.md

Implementation boundaries: change only the subset actually necessary
within these ten paths. README only correction-related documentation.
Do not alter other files, pinned fixture expectations, .ap, AGENTS.md,
Git metadata, or unrelated behavior.
Repository mutation: exact allowlisted worktree paths only.
Host/remote mutation: no durable mutation or external side effects.
Only owned temporary synthetic repositories/canary files and test output
with exact cleanup authorized.
Trace persistence: none.
Dependency authority: none.
Git authority: read-only APSkills, AP and Meta; local Git mutations
permitted only inside owned temporary synthetic test repositories.
No staging, commit, push, fetch, reset, checkout, clean, configuration
change in real repositories; no provider calls, credentials, or
unrelated filesystem reads. Stop if scope changes are required.

## F-01: enforce physical containment before Git reads

Independent reproduction: each of external gitdir (.git file or symlink),
commondir redirection, symlinked object store, objects/info/alternates,
and a selected commit whose blob exists only in an alternate caused
the candidate to report a harmless canary from another synthetic repo.

For v1, support ordinary standalone worktree repositories only.
Refuse linked worktrees, shared/reference clones, and ambiguous layouts
rather than traversing external metadata. Perform a fail-closed
filesystem preflight BEFORE the first repository-aware Git command:
- Verify selected physical root and ordinary non-symlink .git directory.
  Reject .git file, symlink, commondir redirection and unexpected
  external/common Git directory or object store.
- Reject symlinked metadata paths that Git can follow, including config,
  refs/packed-refs, objects, object fan-out, packs and info paths. Do not
  follow symlinks during containment checks. Reject alternates and
  http-alternates declarations, grafts and data relocation. Check actual
  Git/common/object identity after safe preflight as defense in depth.
- Keep minimal child environment; reject/neutralize ambient Git path,
  object, alternate and config overrides. Preserve existing no-network,
  no-helper, no-shell and read-only protections.
- Establish bounded metadata inspection; do not recursively read
  unrelated data or follow external paths just to see whether they exist.
  Document selected source stability assumption; fail closed on detected
  metadata changes, do not claim atomic protection from concurrent hostile
  rewrites. No use of private real files to test this.

Add distinct negative synthetic controls for each reproduced case,
including alternate-only blob. The assertion must establish refusal
before external Git data can be consumed, not just absence of canary
in output. Use harmless canaries or safe instrumented probes.

## F-02: prevent external local configuration reads

Independent reproduction: a repository-local include.path loaded an
external config; malformed content changed the outcome and a FIFO
stalled Git. Refuse include.* and includeIf.* directives in local
configuration before any repository-aware Git command can follow
them. Inspect only a physically contained regular config file with
a parser or Git explicit-file/no-includes route whose safety is
demonstrated independently of repository discovery; no opening include
targets. Handle case/quoting/whitespace and config-worktree semantics
fail-closed; refuse unsupported config redirection/layout. Preserve
ordinary legitimate Meta config and existing harmless hostile-helper
controls. Test valid/malformed/nonexistent external config and a
nonblocking harmless marker or controlled FIFO probe with strict
timeout only inside owned temp space; demonstrate the external target
was not opened, no sensitive data or external services.

## F-03: verify every intermediate selected tree

Audit reproduced replacing the loose object for projects,
projects/demo or projects/demo/00 while keeping object ID; CLI
returned a different claimed outcome under the original commit.
Do not assume object integrity on the selected path. Starting from
the verified commit/root tree, validate raw Git tree type and
content-addressed hash for every intermediate path segment BEFORE
using its entries to select descendants, including final whole.
Use the repo object format and canonical object header. Do not rely
on an unverified nested ls-tree lookup. Preserve current blob checks.
Refuse a tampered/missing/non-tree link and no partial stdout.
Add negative controls tampering each intermediate level and positive
correct nested lookup. Preserve existing provenance behavior; no
need to validate unrelated branches or whole repository history.

## F-04: bounded claim/output amplification

Measured: repeated labels in one 1 MiB report produced 61 MB JSON;
four files produced 245 MB and ~869 MB memory. This violates the
bounded-processing intent. Preserve all valid ordinary v1 output
but enforce these explicit deterministic limits:
- 128 extracted claims maximum per artifact, 4,096 claims per whole.
- 8,192 findings maximum per whole.
- 16 MiB maximum final canonical JSON bytes (including final newline).
- Keep existing per-claim, input-file, entry, whole-decoding, subprocess
  timeout and output limits; do not increase them.
- Detect limits while extracting/assembling, before unbounded list growth;
  use bounded incremental encoding or equivalent proven allocation
  bound before writing complete output. On exceed, return exit 3 with
  stable documented bounded error code, no partial stdout. Never silently
  truncate evidence or fabricate a complete result.
- Add boundary-at/above positive/negative controls and a synthetic
  collapsed/repeated-label amplification control. Assert deterministic
  safe refusal, not fragile RSS/timing thresholds. No real secrets.

## Validation and finish

Run focused tests first, then one full candidate suite each:
python3.12 -B -W error -m unittest discover -s tests -t .
python3.14 -B -W error -m unittest discover -s tests -t .
env APSKILLS_META_REPO=/Users/agile/meta python3.14 -B -W error -m unittest tests.test_pinned_meta

Direct pinned CLI output must preserve seven artifacts, three exchanges,
five expected findings and previous canonical JSON SHA-256
8fde192dc0e9c7436cbdbaa42ac865ebf1ce12560114a1bcbdb3ee22aef1f910.
Any justified genuine change to normal fixture output is a discrepancy
to surface, not silently approve. No hardcoded result.
Demonstrate old safe behavior and new negative controls, synthetic
source Git metadata unchanged, Meta HEAD/index/status unchanged
(concurrent owner edits inconclusive). Check deterministic output;
no CachyOS claim absent observed test. Strict doctor PASS, original
HEAD/index unchanged, git diff --check and exact changed-path scope.
No staging or commits. Preserve useful candidate state if a gate fails.
Do not perform second automatic correction or expand audit scope.

External trace disposition: configured
Trace discovery: https://github.com/cisarik/meta
Trace project key: apskills
Trace logical-whole projection identity: 00/02-apskills-meta-evidence-ingestion
Trace authority: historical-evidence-only
Trace archival owner: COOPERATOR
Trace visibility: public
Trace companion outcome: report
Trace self-granted status: none
Cooperator delivery / trace destination: configured
Downloadable prompt filename: 03_correction_00.md
Destination path: projects/apskills/00/02-apskills-meta-evidence-ingestion/
Report filename: 03_report_00.md
Prompt persistence owner: COOPERATOR
Report persistence owner: COOPERATOR
Git publication owner: COOPERATOR
Archival: wait-for-report
Persistence basis: exact ORCHESTRATOR prompt and WORKER terminal
Markdown report through Cooperator manual relay. Archive pair together
after outcome, preserve predecessor records. No trace writes granted.
Trace Git authority: separate future COOPERATOR transaction only.

## Terminal report

Begin exactly:
### Report for ORCHESTRATOR_CHAT
Each exact coordinate on its own line; profile, phase, task, status,
phase-qualified result, start/end commit, uncommitted candidate hashes
for EVERY modified path/version, actual tests counts/skips, matrix
result and evidence for F-01 through F-04 separately, no-write evidence,
canonical fixture hash, worktree/index status, actual model/mode/session,
deviations, residual risks, resolved issues, pre-existing failures,
MEASURED/LEAD critique, report justification, smallest next step.
Report implementation-PASS only for full validated correction; otherwise
PARTIAL/BLOCKED. No claim of independent acceptance. Logical-whole closure:
not-closed. No stage/commit/push. Authority expires with terminal report.
Stop. One exact local correction commit and full fresh re-acceptance
require separate authorization; no publication until accepted.
