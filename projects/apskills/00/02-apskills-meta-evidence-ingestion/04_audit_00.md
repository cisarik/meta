# APSkills — full fresh independent re-acceptance after bounded correction

Logical whole identity: apskills-meta-evidence-ingestion
Worker session ordinal: 04
Worker exchange ordinal: 01
Persistent role identity: WORKER
Worker session target: fresh-worker-session
Native planning mode: not-used
Worker session profile: Fresh Independent Re-Audit
Phase: Independent Re-Acceptance
Task identity: APSKILLS-META-EVIDENCE-INGESTION-REACCEPT-01
Delivery route: manual Cooperator delivery
Reasoning recommendation: High — bounded security, provenance and resource-limit verification.
Recommended context capacity: approximately 250k tokens
Cooperator-selected route: Grok 4.7 High Fast; report observed actual model and mode, unknown if not exposed.
Independence required: yes
Internal delegation: not-used

Acceptance candidate: b89c95c8a64018e94fa35245cfe4c84b22c523a5
Acceptance owner map: gitsource.py owns Git containment and provenance; layout.py owns path/layout; claims.py owns claim extraction; evidence.py and __main__.py own bounded assembly, deterministic rendering and error contract; docs/evidence-format.md, README.md and AGENTS.md describe the contract. ORCHESTRATOR owns final acceptance.
Acceptance allowlist: exact 17 entries in cumulative delta from ef39010be0232f10ffab5af377ec311fc5ab5183; correction delta exactly 9 specified tracked paths.
Acceptance risk claims: no unauthorized source/host access, external commands from input, network/credential/transport use or source mutation; truthful content-addressed provenance throughout selected tree path; bounded claims/findings/JSON; deterministic output, explicit uncertainty, exact v1 fixture behavior.
Acceptance control matrix: all original v1 controls plus F-01–F-04 below; full fresh independent acceptance of exact corrected candidate, not merely a correction-diff review.
Acceptance independence: required-fresh-independent
Primary fresh acceptances used: 1
Automatic corrections used: 1
Correction re-acceptance: full-fresh
Named missing-evidence probe: none
Out-of-scope observations: ledger-candidates

## Gate and independence

You did not participate in this whole's planning, implementation, prior audit or correction. No previous chat or report is supplied; this prompt names requirements, candidate and fixed control cases only. Confirm genuinely fresh session and native Plan Mode OFF; if independent context cannot be established, stop BLOCKED. This grant is verification only.

Canonical checkout: /Users/agile/Projects/apskills, main
Repository: https://github.com/cisarik/apskills (equivalent canonical .git suffix allowed)
Expected HEAD: b89c95c8a64018e94fa35245cfe4c84b22c523a5
Expected tree: 4828dc19ade5c4b7c6d77c5e8187860cc693d5ea
Expected parent: aa87c7c4b7c2232b8a028126513be58011765495
Expected parent tree: b7097e74a6df2afbe8280d6ef1379ec168f8f23c
Expected public main / original baseline: ef39010be0232f10ffab5af377ec311fc5ab5183
Exact correction commit subject: fix: contain Git evidence reads and bound ingestion output
Governing AP: 4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d
Meta source: /Users/agile/meta, https://github.com/cisarik/meta.git
Pinned source commit: e72f40daa496e2ec060d3ca7abb27db61afd62b9
Whole: projects/apskills/00/01-apskills-ap-bootstrap

Read pinned AP WORKER spine, relevant acceptance/security, validation, reporting, RF-19 contracts, AGENTS.md and applicable directory rules. Re-gate physical roots, canonical remotes, HEAD/parent/tree, clean index/worktree including ignored/untracked, AP exact detached pin and strict doctor. Expected two unpublished commits. Inspect cumulative 17-path delta and exact correction paths: README.md, docs/evidence-format.md, apskills/gitsource.py, apskills/claims.py, apskills/evidence.py, tests/support.py, tests/test_gitsource.py, tests/test_claims.py, tests/test_ingest.py. Verify no unrelated paths or changes. Read only committed Meta objects at the named fixture. Preserve unrelated owner work; record before/after HEAD, index and status without reading unrelated private content.

Repository mutation: none
Host/remote mutation: no durable mutation or network side effects.
Only owned isolated temporary synthetic test repositories, scripts and harmless non-secret canary files with exact cleanup are authorized. Do not write scripts into the real checkout or Meta.
Trace persistence: none
Dependency authority: none
Git authority: read-only canonical APSkills, AP and Meta; read-only ls-remote allowed for known canonical origin. Temporary synthetic repositories only may use local init/config/add/commit for controls.
No staging, commit, push, fetch, reset, checkout, clean, configuration change or access to unrelated owner data in real repositories. No provider calls, credential probes, external targets or fixes. Use -B to prevent bytecode writes.

## Full acceptance matrix

A. Original v1 source/authority boundary:
- Inspect argument-list subprocess without shell, closed stdin, bounded output and timeout, minimal child environment, transport/prompt/optional-lock/replacement/lazy-fetch controls. No input-controlled executable command or external reads. Test harmless synthetic canaries; distinguish actual controls from static inference.
- Verify full immutable commit selection, worktree invisibility, safe whole-path parsing, blob provenance and mode, no link/submodule traversal, strict decoding/bounds, safe non-partial error output. Embedded commands, document bodies and fake fenced claims cannot become executable or authoritative.
- Verify first-add relation against commit history and ancestry, multiple additions, shallow/missing history treated as unproven, no inferred authorship/delivery/model or truth of PASS. BLOCKED reports are ordinary outcomes. v1 deliberately excludes fenced historical metadata; do not broaden compatibility scope.

B. Reproduce each corrected failure with independent negative and positive controls on the final candidate:
- F-01 physical source containment: refuse .git file/symlink, external gitdir/commondir, symlinked objects/fanout/pack/info/refs/config, alternates/http-alternates, grafts and donor-only alternate blob; check that a benign independent donor canary is never read, and that refusal occurs before unsafe repository-aware Git operations. Do not touch real private files. Verify ordinary standalone repositories, existing hostile-helper controls, shallow/partial clone behavior and read-only sources still work. Inspect bounded metadata preflight and source-stability limitation; no atomic security under concurrent hostile rewrite is claimed.
- F-02 configuration containment: local config includes and includeIf must be refused without opening targets, including quoted/case/whitespace variants, valid/malformed/nonexistent target and benign FIFO controlled with a timeout. No target opens, helper execution or hang. Check unsafe config.worktree/core.worktree/extensions.worktreeConfig and ordinary config positive control. Inspect actual parser semantics rather than trusting a keyword check.
- F-03 content-addressed provenance: synthetic tampered loose trees at each intermediate selected path segment (projects, projects/demo, projects/demo/00), selected whole and below it must be refused despite keeping original object ID. Verify object type and calculated hash at every selected segment, no false evidence under original commit. Include valid nested tree positive, commit/blob mismatch and replacement-object behavior.
- F-04 resource bounds: exactly 128 claims per artifact, 4,096 per whole, 8,192 findings per whole, 16 MiB canonical JSON including final newline. Verify enforcement before unbounded accumulation, clean failure exit 3 with no stdout, no silent truncation, existing limit preservation (512 chars/claim, 1 MiB/file, 512 entries, 16 MiB decoded whole). Reproduce harmless repeated-label amplification. Test real production limits at and above each boundary (not just monkeypatched lower constants), using isolated synthetic data or direct production functions where whole layout makes a particular control impractical through CLI. At minimum verify actual constants and real threshold behavior plus CLI overflow/refusal. Bound your own test resource usage; if a real boundary cannot be safely exercised, state exactly what was not proven and why. Do not alter source or test files. Report distinct evidence for each bound.

C. Pinned fixture and regressions:
- Verify exact seven artifacts, three complete exchanges, 01/01 PASS, 02/01 PASS, 02/02 BLOCKED; expected five findings: nonstandard 02/01 heading, collapsed 02/01 and 02/02 metadata, separately first-added 02/01 companion, nonstandard 02/02 target. Verify first-add commits independently. Never force counts if evidence differs.
- Direct repeated CLI on pinned fixture must produce identical canonical bytes SHA-256 8fde192dc0e9c7436cbdbaa42ac865ebf1ce12560114a1bcbdb3ee22aef1f910 (both available Python versions). Record actual output hash, provenance and counts without exposing document bodies.
- Run focused controls and full suites:
  python3.12 -B -W error -m unittest discover -s tests -t .
  python3.14 -B -W error -m unittest discover -s tests -t .
  env APSKILLS_META_REPO=/Users/agile/meta python3.14 -B -W error -m unittest tests.test_pinned_meta
  Required fixture tests must actually run; skip is not proof. Report counts and exits, no unsupported CachyOS claim.
- Demonstrate no writes to synthetic source incl. Git metadata and Meta HEAD/index/status unchanged (concurrent owner work -> report inconclusive); exact candidate clean HEAD/index/worktree, AP pin intact, strict doctor PASS, remote unchanged at original public baseline.

Assess only fixed claims: no unrestricted pentest, compatibility expansion, architecture redesign or further correction. If a necessary control fails or is unverified, report evidence with affected commit/path, severity, confidence, benign reproduction and smallest missing evidence. Distinguish confirmed defects from leads and out-of-scope ledger candidates. The one correction budget is exhausted. No second mutation or proposed autonomous loop. Stop when focused evidence is complete.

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
Downloadable prompt filename: 04_audit_00.md
Destination path: projects/apskills/00/02-apskills-meta-evidence-ingestion/
Report filename: 04_report_00.md
Prompt persistence owner: COOPERATOR
Report persistence owner: COOPERATOR
Git publication owner: COOPERATOR
Archival: wait-for-report
Persistence basis: ORCHESTRATOR authors prompt and WORKER authors exact terminal Markdown report returned in session; Cooperator persists both exactly with collision/readback checks. No trace writes granted.
Trace Git authority: separate future COOPERATOR transaction; none here.

## Terminal report

Begin exactly:
### Report for ORCHESTRATOR_CHAT
Logical whole identity, Worker session ordinal, Worker exchange ordinal on separate lines. Include role, session target, mode, profile, phase, task, status PASS/PARTIAL/BLOCKED, phase-qualified acceptance-PASS only if required controls pass against exact candidate; otherwise not-applicable. Echo acceptance candidate and independence evidence; primary fresh acceptances used: 1; automatic corrections used: 1; correction re-acceptance: full-fresh. Include full start/end commit/tree, changed paths (none), test counts/skips, evidence for every matrix control and real thresholds, fixture hash/findings/provenance, unchanged source/Git, residual risks, deviations, resolved issues, pre-existing failures, measured/lead critique, report justification and smallest next step. Explicit no push.
Logical-whole closure: not-closed. No fixes, closure or autonomous continuation. Authority expires with terminal report.
