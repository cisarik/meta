# APSkills — independent acceptance of Git ingestion boundary

Logical whole identity: apskills-meta-evidence-ingestion
Worker session ordinal: 02
Worker exchange ordinal: 01
Persistent role identity: WORKER
Worker session target: fresh-worker-session
Native planning mode: not-used
Worker session profile: Fresh Independent Audit
Phase: Independent Audit
Task identity: APSKILLS-META-EVIDENCE-INGESTION-ACCEPT-01
Delivery route: manual Cooperator delivery
Reasoning recommendation: High — bounded security and provenance verification.
Recommended context capacity: approximately 250k tokens
Cooperator-selected route: confirm actual Claude Opus 5.6 High or explicitly selected alternative before delivery.
Independence required: yes
Internal delegation: not-used

Acceptance candidate: aa87c7c4b7c2232b8a028126513be58011765495
Acceptance owner map: APSkills Git source boundary (apskills/gitsource.py), layout (layout.py), claim extraction (claims.py), evidence/CLI (evidence.py and __main__.py); governing behavior documented in docs/evidence-format.md and project README/AGENTS.md. ORCHESTRATOR owns final acceptance.
Acceptance allowlist: exact 17 entries changed by candidate relative to ef39010be0232f10ffab5af377ec311fc5ab5183; inspect all changed paths, then focus on Git isolation, untrusted claims, provenance, CLI errors and evidence/no-writes tests.
Acceptance risk claims: no unauthorized source/host access, no external commands from input, no network/credential/transport use, no mutation of selected source, bounded processing, truthful provenance and uncertainty, deterministic output, correct v1 fixture behavior.
Acceptance control matrix: synthetic positive and negative controls and exact pinned fixture below.
Acceptance independence: required-fresh-independent
Primary fresh acceptances used: 0
Automatic corrections used: 0
Correction re-acceptance: not-applicable
Named missing-evidence probe: none
Out-of-scope observations: ledger-candidates

## Gate and independence

You did not participate in planning or implementation of this candidate.
You receive the named immutable candidate, requirements and test matrix,
not the implementation transcript or prior conclusions. Confirm actual fresh
session and client mode OFF; if independent context cannot be established,
stop BLOCKED. This task grants verification only, not implementation.

Canonical checkout: /Users/agile/Projects/apskills, main
Repository: https://github.com/cisarik/apskills.git
Expected HEAD: aa87c7c4b7c2232b8a028126513be58011765495
Expected parent and public main: ef39010be0232f10ffab5af377ec311fc5ab5183
Governing AP: 4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d
Exact local commit subject: feat: ingest one Meta logical whole as structured evidence
Meta source: /Users/agile/meta, https://github.com/cisarik/meta.git
Pinned source commit: e72f40daa496e2ec060d3ca7abb27db61afd62b9
Whole: projects/apskills/00/01-apskills-ap-bootstrap

Read pinned AP WORKER spine, applicable acceptance/security, validation,
reporting and RF-19 contracts, project AGENTS.md and applicable directory
rules. Re-gate physical roots, canonical remotes, HEAD/parent/tree,
clean index/worktree, AP exact detached pin and strict doctor. Remote
project main must remain the parent; unpublished local candidate expected.
Read only committed Meta objects at the named fixture. Meta may contain
unrelated owner work: preserve it. Check capability, actual model and mode;
unknown values remain unknown.

Repository mutation: none
Host/remote mutation: no durable mutation or network side effects.
Only isolated temporary test repositories and synthetic non-secret canary
files with exact cleanup are authorized.
Trace persistence: none
Dependency authority: none
Git authority: read-only canonical APSkills, AP and Meta; temporary
synthetic test repositories only may use local init/config/add/commit
for controls. No staging, commit, push, fetch, reset, checkout, cleaning,
configuration change or access to unrelated owner data in real repositories.
No provider calls, credential probes or external targets. No fixes.

## Required focused controls

1. Inspect actual source isolation implementation and tests. Verify
   argument-list subprocess without shell, closed stdin, bounded output
   and timeout, minimal child environment, transport/prompt/optional-lock/
   replacement/lazy-fetch controls. Check Git data containment,
   symlinks, external gitdir/common-dir, alternates, grafts and unsafe
   configuration includes. Use synthetic harmless canaries only to prove
   the intended isolation/refusal; do not test against private files or
   external services. Separate directly tested behavior from static
   reasoning. A safety switch alone is not proof.
2. Verify immutable full commit selection; worktree content/dirty state
   invisible, safe whole-path parsing, blob provenance and mode, no link/
   submodule traversal, strict decoding/bounds, safe non-partial error
   output; no embedded commands, body instructions or fake fenced claims
   become executable or authoritative.
3. Verify first-add relation against commit history and ancestry, multiple
   additions, shallow/missing history treated as unproven, no inferred
   authorship/delivery/model or truth of PASS. A BLOCKED report is an
   ordinary outcome, not a parser error. v1 deliberately does NOT extract
   fenced metadata from older reports. Do not treat this deferred v1
   compatibility choice as a defect.
4. Verify exact pinned bootstrap fixture: seven artifacts, three complete
   exchanges, 01/01 PASS, 02/01 PASS, 02/02 BLOCKED. Expected findings:
   nonstandard 02/01 heading, collapsed 02/01 and 02/02 metadata,
   separately first-added 02/01 companion, nonstandard 02/02 target.
   Verify first-add commits independently. If a genuine additional
   finding exists, report actual evidence, never force expected count.
5. Run focused existing tests and full available suite once per candidate:
   python3.12 -B -W error -m unittest discover -s tests -t .
   python3.14 -B -W error -m unittest discover -s tests -t .
   env APSKILLS_META_REPO=/Users/agile/meta python3.14 -B -W error -m unittest tests.test_pinned_meta
   Run direct CLI on pinned fixture; compare repeated byte hashes and
   actual provenance. No skip counts as proof of required fixture.
   Demonstrate no writes to synthetic source incl. Git metadata and
   Meta HEAD/index/status unchanged (concurrent owner work -> inconclusive).
   Verify exact candidate HEAD, clean index/worktree, AP pin intact,
   strict doctor PASS, remote unchanged at original parent. No CachyOS
   support claim absent direct test.

Assess evidence against the fixed claims; not an unrestricted pentest,
architecture redesign or compatibility expansion. No correction in this
session. If a required control is unverified, report exactly why and
minimum evidence; if a defect is confirmed, give affected commit/path,
severity, confidence, reproducible harmless evidence and smallest
correction boundary. Record out-of-scope observations separately as
ledger candidates. Stop when focused evidence is complete.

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
Downloadable prompt filename: 02_audit_00.md
Destination path: projects/apskills/00/02-apskills-meta-evidence-ingestion/
Report filename: 02_report_00.md
Prompt persistence owner: COOPERATOR
Report persistence owner: COOPERATOR
Git publication owner: COOPERATOR
Archival: wait-for-report
Persistence basis: ORCHESTRATOR authors prompt and WORKER authors exact
terminal Markdown report returned in session; Cooperator persists both
exactly with collision/readback checks. No trace writes granted.
Trace Git authority: separate future COOPERATOR transaction; none here.

## Terminal report

Begin exactly:
### Report for ORCHESTRATOR_CHAT
Each of the three exact coordinates on its own line. Include profile,
phase, task, status PASS/PARTIAL/BLOCKED, phase-qualified acceptance-PASS
only if all required controls pass against exact candidate; otherwise
not-applicable. Echo acceptance candidate and independence evidence;
report primary fresh acceptances used: 1. Include full start/end commit,
changed paths (none), tests counts/skips, evidence for each fixed control,
actual fixture findings and provenance, unchanged source/Git, residual
risks, deviations, resolved issues, pre-existing failures, measured/lead
critique, one justification and smallest next step. Explicit no push.
Logical-whole closure: not-closed. No fixes, closure or autonomous
continuation. Authority expires with terminal report.
