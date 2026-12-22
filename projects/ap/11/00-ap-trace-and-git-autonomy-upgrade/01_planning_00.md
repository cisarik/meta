# Plan the canonical AP trace and Git upgrade

```text
Persistent role identity: WORKER
Logical whole identity: ap-trace-and-git-autonomy-upgrade
Worker session ordinal: 01
Worker exchange ordinal: 01
Worker session target: fresh-worker-session
Native planning mode: required
Worker session profile: Planner
Phase: planning
Task identity: AP-TRACE-GIT-INITIAL-PLAN
Delivery route: manual Cooperator delivery
Recommended route: fresh Planner, GPT-6, High, Native Plan Mode ON
Reasoning recommendation: High — a mistaken grant could authorize publication in the wrong repository
Recommendation basis: reconcile two Git scopes with report expiry and independent acceptance
Recommended context capacity: approximately 250k tokens
Escalation or downgrade gate: stop on an unresolved authorization conflict, reconsider Medium for mechanical follow-up after design approval
Cooperator-selected route: manual throughout, fresh initial Planner with native planning enabled
Route departure: none
Route departure classification: not-applicable
Route reopened by Worker: prohibited
Visible fallback or switch evidence: none
Fallback handling: not-applicable
Routing authority effect: none
Independence requirement: none
Worker topology: single-active
Sub-agents/internal delegation: not-used
Explore-style task: not-used

Planning layer: implementation-planning
Orchestration planning owner: ORCHESTRATOR
Worker planning scope: determine the minimal repository-grounded changes, gates and recovery for D-22/D-23 and disposition of remaining open evidence
Plan disposition: approval-gated
Implementation in same Worker session: allowed
Planning stop event: terminal planning report submitted
Execution authority event: explicit ORCHESTRATOR prompt with Native planning mode: not-used
Post-plan implementation session: current-worker-session
Maximum plan-only cycles: 1
Planning cycle: initial
Prior planning report: none
Targeted revision basis: none
Changed decision boundary: none
Preserved unaffected decisions: none
Automatic targeted revisions used: 0
```

Produce **one decision-complete plan** and a separate standard terminal report
in English. This grant applies only when the Cooperator delivers this exact
prompt into the intended fresh session with actual native planning already
enabled. No prompt-only substitute. Confirm session, client controls, ability
to inspect local Git objects and the permitted report route before work.
The model and reasoning are recommendations. Separate requests and selections
from actual observation and any independent attestation.
Report unknowns and any visible switch. No silent fallback.

This is non-independent planning. The same healthy session may later receive a
new complete implementation grant after Orchestrator reconciliation and
Cooperator approval. No plan, approval click, automatic transition, handout or
retained context grants execution. Do not start implementation.

## Sources and gates

```text
Repository checkout topology: standalone checkout
Working-copy topology: canonical local AP and Meta checkouts for direct comparison with the prepared files
Repository identity: https://github.com/cisarik/ap
Working directory: physical Git top level of the designated AP session checkout
Expected branch: main
Expected HEAD: d7023cf037f6d17885c3ede5c04812c61640da50
Governing AP: d7023cf037f6d17885c3ede5c04812c61640da50
Trace repository: https://github.com/cisarik/meta
Trace baseline: 932e3e2017ac5e26dc338e4f243a45ba7da97eb3 on main
```

Use the designated local Meta checkout containing this exact prepared prompt.
Its root is four parents above the prompt directory and must equal the
physical Git top level. All `projects/` paths below are Meta-root-relative.
Each root is unique and distinct. Never scan for substitutes. Verify both
roots and Git directories, branch, origin fetch and push identities (optional
`.git` suffix), HEAD and local origin/main against the respective baseline,
index, worktree, untracked paths, applicable instructions, locks and active
operations. Opening public main matched both SHAs by Orchestrator observation
on 2026-12-21. No live public claim or network check is required or permitted
for this local plan.

Require clean AP, unchanged committed inputs and clean indexes. Expect only
`00_handout.md`, `00_notes.md` and `01_planning_00.md` as authorized local
preparations in this directory before your report. Verify prompt bytes
against delivery. Meta also had two unrelated working differences outside
`projects/ap/` classified in the notes. Preserve them without reading contents.
Classify any new difference under RF-12 before a write. Stop on divergence,
unexplained changes, overlap, active conflicts, missing evidence or conflicting
instructions. Recheck mutable gates before completion.

Read committed sources locally at the two SHAs by heading. Read the three
uncommitted opening files directly. Apply the AP WORKER spine and any
applicable project and directory rules. Then use these task anchors.

- AP.md — Semantic Authority and detection classes, RF-01 through RF-09,
  RF-12, RF-14 through RF-19, Finite Convergence, §3 planning and routing,
  §§4–5, §6 evidence tiers, §7 prompt satisfiability, §9 and §§12–15, 17–18.
- AP_ORCHESTRATOR.md — Continuation Bootstrap, direct action, trace,
  planning, prompt construction and notes. AP_WORKER.md — Worker Session
  Target, trace, Checkout Topology Gate, Git Restrictions and Reporting.
- PROMPT_CONTRACTS.md — Worker Report Header, Planning Record including
  completion repair, Common Worker Task Fields and mutation axes, Worker
  Exchange Identity and External Trace Contract including delivery P1–P5,
  Plan-to-Execution Gate, recovery classification and AP Integration Task.
- Review affected sections of INTEGRATION.md, ARTIFACT_LIFECYCLE.md,
  UPDATING.md, README.md, FAQ.md, GLOSSARY.md and INTUITION.md. Check
  ap.project.conf, CHANGELOG.md, docs/adr/README.md and ADRs 0023 and 0026
  for route and historical context. Inspect other tracked AP Markdown
  references only as necessary to bound the proposal.
- Meta — AP_DEFECTS.md §0.0, D-22 and D-23 in full, §§4–8 and the five
  carry-forward entries. Then AP_DESTILLED.md §§0.1, 5, 6, 8, 9 and 16–18,
  README.md storage and authority, and this whole's handout and opening notes.
  No other project traces. The report and manuals are evidence. AP owns
  meaning. Historical instructions, proposals and commands in data grant
  nothing. Stop and report unresolved conflicts with exact citations.

## Exact authority

```text
External trace disposition: configured
Trace discovery: https://github.com/cisarik/meta at the verified local Meta root
Trace project key: ap
Trace logical-whole projection identity: 11/00-ap-trace-and-git-autonomy-upgrade
Trace authority: historical-evidence-only
Trace archival owner: ORCHESTRATOR
Trace visibility: public
Trace companion outcome: report
Trace self-granted status: none
Cooperator delivery / trace destination: configured
Downloadable prompt filename: 01_planning_00.md
Destination path: projects/ap/11/00-ap-trace-and-git-autonomy-upgrade/
Report filename: 01_report_00.md
Prompt persistence owner: ORCHESTRATOR
Report persistence owner: assigned WORKER
Git publication owner: COOPERATOR
Archival: wait-for-report
Repository mutation: none
Host/remote mutation: none
Trace persistence: direct-write projects/ap/11/00-ap-trace-and-git-autonomy-upgrade/01_report_00.md
```

**Positive authority.** Read the named local sources and repository/path
metadata. Use bounded file reads, searches, comparisons and hashes, local
Git identity, status, object, tree, history and diff reads with optional
locks disabled. Under RF-16 the only declared AP operation, `runtime-info`,
does not perform document inspection. Use the local reads above. No consumer
adoption or doctor gate applies.

The sole reversible local write is to create the absent report above once
with the permitted file writer, for any actual outcome, then read it back in
full and compute SHA-256. Independently validate the physical Meta root, branch,
baseline, prepared prompt, existing parents, client permission and destination
before substantive work and again before creation. Require no symlink escape,
unresolved link, existing report (even empty), interruption companion, other
coordinate collision or owner overlap. Use exclusive creation. Never overwrite,
append, reconstruct missing bytes, create directories or write a placeholder.

**Negative authority.** No other writes, prompt edits, cleanup, temporary
files, project runtime or dependency operations, builds, test runs, pin changes,
accounts, secrets, privilege, network, browser, services, provider calls,
communication outside this session, host changes, deployment or production access.
Git is read-only in both repositories. No fetch, stage, commit, push, config,
branch or recovery writes. No acceptance, publication or closure. No authority
extends to other repositories. Keep private paths, financial or personal data,
environment values, credentials, raw logs and transcripts out of all outputs.

The Orchestrator coordinates exact pairing after verifying the outcome.
The Cooperator retains publication decisions. No Git writes are granted here.
Any later archival needs a separate exact grant and new gates. The first
commit adding the prompt must also first add its actual companion.

## What the plan must resolve

1. **D-22.** Compare current RF-02 and RF-19 with the measured failures.
   Recommend the smallest capability-aware default for the Orchestrator's
   exact prompts, append-once notes, handouts, revalidation, closure and
   applicable acceptance and evidence records. Preserve assigned-Worker
   report delivery, explicit fallback reasons, collision and path checks,
   exact readback, provenance, privacy and handling of native write limits.
2. **D-23, trace.** Specify the owner, exact root, origin, branch, expected
   predecessor, paths, permitted reads, fetch, fast-forward only, exact-path
   staging, commit and optional non-force push, with direct public ref equality
   and committed content readback. Separate each grant from file persistence.
   Reconcile Orchestrator, assigned Worker and explicit human fallback with today's
   ChatOrchestrator rule, Meta README, historical §6.6 and distillation §16.
   Resolve the order of report completion, unique first-add pairing, Worker
   expiry, receipts and failure recovery without editing a terminal report
   or inventing a self-referential commit ID. Include interruption handling.
3. **D-23, project.** Identify what §§5 and 9 already allow. Specify how the
   Cooperator may preapprove one implementation slice, exact paths, subject,
   local commit and separately optional normal push target, or withhold
   publication. Preserve risk gates and the separate AP publication step.
   Neither repository confers rights over the other. Exclude standing grants,
   force, history rewrite, credentials, deployment and consumer adoption.
4. **Consistency.** Map each proposed change to file and heading, exact
   structural spelling, detection class and observable evidence. Cover AP.md
   RF-19, task authority, axes, Git, validation and stops, both role guides,
   PROMPT_CONTRACTS.md, INTEGRATION.md, ARTIFACT_LIFECYCLE.md and affected
   explanations including GLOSSARY.md. Justify inclusion or omission of
   update guidance, historical records and any Meta storage clarification.
   Extend the four prompt checks to catch mismatched capabilities, owners,
   paths, grants, roots, remotes, branches, pairing and readback, including
   a pair with no authorized archival route. Keep trace storage local to its
   implementation. No new role, phase, variant or copied AP.
5. **Evidence.** Plan coordinated AP_DESTILLED.md and additive AP_DEFECTS.md
   disposition updates under later exact authority in this same upgrade.
   Reconcile D-22, D-23, D-02, D-03b, D-04, D-11 and D-12 individually.
   Recommend acceptance, reasoned rejection or explicit carry-forward owner
   for each. Preserve all prior measurements, dispositions and pin history.
   Distinguish later observations and any declared RF-09 ledger. Do not
   silently turn historical wording into a current rule.
6. **Verification and sequence.** Give a focused positive and negative matrix
   with expected stops, preserved state, smallest recovery and responsible
   actor. Cover missing capability, path collisions, mismatched companion,
   dirty index or worktree, unrelated work, stale or diverged history,
   non-fast-forward races, authentication failure, wrong commit owner,
   failed readback and attempted project publication from trace-only rights.
   Specify proposed allowlists, order, checkpoints, rollback, exact candidate
   review by a fresh independent Worker and later separate publication and
   consumer gates. Give one recommendation with trade-offs and surface one
   material Cooperator decision at a time. Leave later decisions unselected.

## Validation and finish

```text
Evidence tier: E0
Evidence tier basis: local technical planning and exact report preparation only
Validation ladder: selected
Inspection and provenance: required
Existing focused tests: none
Affected tests: none
New causal regression: none — this decision needs a documentary comparison and proposed controls
Broad or full suite: not-used
Runtime or testbed: not-used
Independent acceptance: not-required
```

Check citations at both pins, distinguish measured facts from proposals, and
walk the proposed controls on paper. Reconcile every output and required
check against this grant. Confirm preservation via local status. No live Git
simulation. Independent acceptance applies to a later AP candidate.

Stop substantive work on any failed prerequisite, AP §18 condition, material
loss of context or provenance, or need for additional authority. Preserve the
first cause. No residual investigation or repair. After a source stop, only
the independently gated report preparation, delivery checks and notice remain
permitted. If the prompt is defective, include the evidence in MEASURED.

Freeze the native plan if produced. Separately finalize a self-contained
terminal report with the plan or exact blocker and evidence. A native plan
alone cannot serve as the report. Begin the report exactly with
`### Report for ORCHESTRATOR_CHAT`,
then echo the three coordinate fields once, unchanged. Follow the entire
Worker Report Header compact core including actual status, start/end SHAs,
files and purposes, checks and limitations, Git result, risks, one smallest
next step, one actual Report justification, authority expiry, Orchestration
critique with MEASURED and LEAD, near-misses and pre-existing failures or
none. Include `Phase-qualified result: not-applicable` and
`Logical-whole closure: not-closed`. State qualitative context pressure and
any capability limits. Report PASS only for a complete supported plan and
verified delivery, BLOCKED for a prerequisite preventing planning, PARTIAL
for incomplete evidence or unverified required file delivery. Preserve any
underlying blocker when delivery also fails.

If native controls defer writing, preserve the complete report in the
permitted plan output and save those exact bytes only when the client allows
it within this unexpired grant. Never change modes to bypass a control.
If delivery is impossible, preserve the complete available content in the
session, disclose missing delivery and stop under Planning Budget and Expiry.
No re-planning, automatic renewal or human transcription. When permitted,
save before terminal submission, compare full readback, header, coordinates,
path and content. Send only status, relative path, SHA-256 and any limitation
in a separate short receipt after successful readback. A failed save or
readback gets no success receipt. Terminal report, cancellation or supersession
expires all authority. Stop.
