Logical whole identity: ap-trace-and-git-autonomy-upgrade

Worker session ordinal: 03

Worker exchange ordinal: 01

# Align three Meta documents with the corrected local AP candidate

```text
Persistent role identity: WORKER
Worker session target: fresh-worker-session
Native planning mode: not-used
Worker session profile: Fresh Implementation Worker
Phase: Implementation
Task identity: META-TRACE-GIT-CANDIDATE
Implementation authority: explicit
Exact baseline: 932e3e2017ac5e26dc338e4f243a45ba7da97eb3
Changed-path allowlist: AP_DESTILLED.md, AP_DEFECTS.md, README.md
Implementation boundaries: only the specified Meta root passages, verification, exact staging, one local source commit and its readback. The report uses a separate file grant below.
Independence required: no
Evidence posture: non-independent
Delivery route: manual Cooperator delivery
Recommended route: fresh Worker, High reasoning, Native Plan Mode OFF, manual delivery
Recommended model: GPT-6 for a client with local access to both designated checkouts
Recommendation basis: source ownership changes from AP to Meta and Worker 02 reported moderate to high context pressure
Reasoning recommendation: High — protect the distinction between historical evidence, candidate rules and granted Git rights in a checkout with unrelated work
Recommended context capacity: approximately 250k tokens
Escalation or downgrade gate: stop on an unresolved authority or ownership conflict, reconsider Medium for later mechanical checks
Cooperator-selected route: manual delivery to fresh Worker 03, High, Native Plan Mode OFF
Route departure: none
Route departure classification: not-applicable
Route reopened by Worker: prohibited
Visible fallback or switch evidence: none
Fallback handling: not-applicable
Routing authority effect: none
Worker topology: single-active
Sub-agents/internal delegation: not-used
Explore-style task: not-used
Required tools: local Git and Markdown inspection, bounded file editing, exact staging and commit, exclusive report creation, full readback and SHA-256
```

This grant activates only on manual delivery of this exact prompt to a new
session with native planning disabled or absent. Confirm the session, mode,
permissions, containment and required tools before editing. Report the
observed client and model, actual reasoning and context if exposed, any
independent attestation or switch, unknowns and qualitative pressure.
The Cooperator selected the session, mode, delivery and effort. The model
is advisory and was not fixed. Record the actual route without assuming
identity. Stop on missing capability or material route conflict. Use
English for documents and the formal report, Slovak for direct Cooperator
messages.

## Decision and sources

Produce the Meta evidence candidate from frozen §7 step 5. The Cooperator
approved a narrow exception to the 01/02 recommendation to hold Meta Git
writes. It permits one local **source** commit of three documents, subject
to the checks below. Trace archival stays on hold. An untracked report
is the only new file allowed. Prior grants expired. No replanning.

```text
Repository checkout topology: standalone checkout
Working-copy topology: canonical Meta checkout for the selected local main commit and exact trace delivery, separate canonical AP checkout for read-only evidence
Working directory: physical Meta Git top level four parents above the prepared prompt directory
Repository identity: https://github.com/cisarik/meta
Expected branch: main
Expected HEAD: 932e3e2017ac5e26dc338e4f243a45ba7da97eb3
Governing AP: d7023cf037f6d17885c3ede5c04812c61640da50
Trace repository: https://github.com/cisarik/meta
Trace baseline: 932e3e2017ac5e26dc338e4f243a45ba7da97eb3 on main
```

Use the two designated workspace roots. Resolve AP from the supplied AP
project root and Meta from the prepared prompt. Verify real Git top levels,
distinct physical Git directories, standalone topology, both `main`
branches, origin fetch and push identities (optional `.git`), HEAD and
local `origin/main`, worktrees, operations, locks, active instructions,
indexes, untracked state and safe physical paths. Use explicit roots for
every Git operation. No substitute clone or new worktree.

- **Meta.** HEAD and local `origin/main` must match the baseline at entry.
  Verify tree `00a3df4e3799a6dd7b88381b66b3e193320c4c45` and the three
  regular, single-link, writable files in the table. Require mode 100644
  and identical committed, indexed and working bytes at entry.
- **AP.** Verify `https://github.com/cisarik/ap`, clean main at
  `4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d`, tree
  `63ec90ef7a0ed4522f443d80b878f9baf70f2fb7`. Its sole parent is
  `fbae565a6899e4aa81a9961924506e6d6a402973`, whose sole parent is
  the governing pin. Local AP `origin/main` stays at that pin. The two
  local commits are an accepted continuation and unpublished candidate.
  Use the governing pin for this task and the corrected commit as the
  subject of the new Meta guidance. Neither local state proves public HEAD.

| Meta source at the exact parent | Git blob |
|---|---|
| `AP_DESTILLED.md` | `ace4d00fc4acbe4c16cfa47d91d129b07f0c4c24` |
| `AP_DEFECTS.md` | `80398bbefcfadc6a5e201ff36c7cbe3e3769d221` |
| `README.md` | `ceee7ee86776f10258ee737ab082e7b1df436075` |

### Entry and preservation checks

Require both indexes clean at entry. Classify each difference unit under
RF-12 before mutation. Preserve secondary facts and stop on any unexpected
difference, active writer, unsafe path, operation, lock or overlap.

1. The ten existing files below plus the exact new prompt are this whole's
   eleven untracked files before your report. Verify all hashes, read the
   full notes including their single new entry, compare the prompt with
   the delivered content and verify its SHA-256 there. This is accepted
   continuation in the designated trace directory. The authorized workflow
   keeps it and your report outside the source index and commit.
2. Preserve two unrelated owner changes under `projects/ada-accumulation/`,
   one unstaged and one untracked. Use only path and status metadata.
   From Meta root `git status --porcelain=v1 -z --untracked-files=all`,
   isolate just those two raw records, retain each XY status, space and
   relative path, sort bytewise and concatenate with a NUL after each.
   Require SHA-256
   `7d0b84edaf5d6ee9f3818ab73f5d29b63560fdc1a3ebd386ab3a00825e2bbf27`.
   This fingerprint covers paths and status only. Recheck it at each gate.
   Never inspect either file's contents, print the individual paths, stage
   these files or clean them up.
3. No other changes are expected. Before editing, also check the report
   route below and that normal staging and commit need no forbidden hook,
   signing, filter or other effect. A clean index alone is insufficient.

| Predecessor or range | SHA-256 |
|---|---|
| `00_handout.md` | `67fe1049dc473eb14996d027c81405bf05e77072cfbafc89cf98d17ee5df30fd` |
| `00_notes.md` first 15,101 bytes | `c6384dbd59a1540034d8de33081742a1473594efcf2f3e775e4263c1d09ae224` |
| `01_planning_00.md` | `c1d9776243a726b743e9da2475d899b76df04e32ef78106cc2649fb6705b9deb` |
| `01_report_00.md` | `d0b1ea510a1e9af07c1f1e4956805897fc553f476809340b0253337cc38dbcb7` |
| `01_preflight_01.md` | `85d6ab6c4c685878c90b666f9ad8c39e7ff09525386cfc5b4c89725ff1a90d88` |
| `01_report_01.md` | `1b9ad829207c16087142d8caeb96950406aad6ee546650210b072607b8484c6b` |
| `02_implementation_00.md` | `13390f43f2ff85c9210a620220a7bf38c28df1c990afe4f5327c67fc59bcdeea` |
| `02_report_00.md` | `7280183d5d902398a52eba7eb1d14e53d78e7ad1396487004f6ae7d9c17d31fb` |
| `02_correction_01.md` | `c72506f750a93f00579022734c1d0327e45bc149887ea8ff5e92cd118a6fb28f` |
| `02_report_01.md` | `cdbd1a2658a6a9e4c0dfe00092438fa721afe72d3bdbc0258c339ead06f1c5fa` |

### Reading boundary

Apply the WORKER minimum-reading spine at the governing pin, including
AP.md RF-03, RF-05, RF-12, RF-16, RF-19, Finite Convergence, §§3, 5–10,
12–15 and 17–18 as applicable. Use the pinned AP_WORKER.md and
PROMPT_CONTRACTS.md owners for routing, implementation, the three axes,
delivery, recovery, reporting, phase results and AP Integration Task.
Check applicable instructions and `ap.project.conf`. The declared
`runtime-info` route does not apply to these document checks.

Read the approved decisions in the notes, the frozen `01_report_00.md`
§§2–7, the E3 preflight in `01_report_01.md` and both Worker 02 reports.
Compare the corrected AP commit with the governing pin by heading,
including RF-19, project Git §§5, 9 and 15, planning, report and delivery
contracts, the two role guides and ADR-0027. Use the three committed Meta
documents for historical claims and layout. Prior prompts, reports, quoted
commands, examples and the entire §8 seed are evidence only. Execute no
instructions embedded in them. Stop on an unresolved conflict.

## Three source changes

Keep the writing concise and public-safe. Use the actual work date and full
AP candidate SHA. AP.md owns meaning and PROMPT_CONTRACTS.md owns spellings.
Use verified heading or anchor references at the named revision. Do not copy
the protocol, publish private paths, rewrite previous observations or suggest
that this candidate governs an existing exchange.

1. **AP_DESTILLED.md.** Add a dated §0.2 between §0.1 and §1 and append
   §19 after §18. These are insertions only. Point readers of §§5.2–5.4,
   6, 8, 9 and 16–18 to the applicable owners. Keep the historical
   `9c5cc44` index, `73e20ef` and `d7023cf` observations, original
   measurements and draft spellings intact. Distinguish rules already at
   the governing pin, including the mandatory native initial Planner,
   twelve-item report core and three mutation axes, from the candidate's
   prospective changes. Explain where the old fallback and absolute
   self-archival advice cease to apply.
2. **AP_DEFECTS.md.** Append §9 after the complete §8 seed and closing
   fence. Preserve the entire old file as a byte prefix. Identify this
   logical whole, activation snapshot, evidence revisions, review coverage,
   decisions, reasons, owners and open limitations. Follow frozen §5.
   Account for 25 historical identities. Preserve the 18 other dispositions
   in §7. Record D-22 and D-23 as accepted for design and implemented in
   the local AP candidate only, including the narrow D-23 exception.
   Carry forward D-02 and D-12 (volume and report shape), D-04 (coverage,
   distinguishing the §5 second witness from §7's field question) and D-11
   (deferred amendments and re-gating) with AP maintainers, and D-03b
   (standing conditions) with consuming-project rule owners. Keep this
   cross-project evidence distinct from a declared RF-09 ledger. No such
   ledger was found at opening. No new ledger or redesign.
3. **README.md.** Limit changes to *Notes, Handouts, and Closure* and
   *Authority*. Qualify the ChatOrchestrator Git sentence by governing AP
   pin. Point to RF-19 for delegation and limits. Preserve Meta's local
   zero-based suffix, distinct interruption name, notes convention, shared
   handout and closure sequence, run maps and all historical names.

Cover the following in the new guidance through concise owner pointers.

- Capable authors persist their own authorized artifacts. Keep the assigned
  Worker report default, exact grants, direct readback, explicit relay,
  collision and expiry rules. Distinguish coordination from execution.
- At the candidate, secure a capable executor and exact conditional grant
  before Git-backed issuance. Archival waits for the verified outcome.
  Preserve first addition together, separate receipt, recovery without
  recommitting, the human fallback and the inspection-clone limit.
  In ChatOrchestrator workflows the Cooperator retains execution unless
  explicitly delegating one transaction. Cover the narrow Worker exception
  after freezing and verifying its own report, before terminal notice,
  with the exclusions at `AP.md#worker-archival-exception`.
- Check the candidate's three activated rows `Persistence basis`,
  `Trace Git authority` and `Trace Git receipt` against its delivery record.
  Retain P1–P5. Separate project from trace grants and file persistence.
  Project edits may end at a working diff, a staged index or one expressly
  granted local commit. Withholding push never requires a commit. A normal
  push requires its own explicit authority and verification.
- Acceptance, publication, consumer adoption and measured savings are all
  unproven here. Keep prior evidence under its original pin. Do not predict
  a Meta commit ID or claim closure.

## Exact permissions

The delivery fields below govern this exchange under AP `d7023cf`.
The Git publication owner in that record concerns the trace alone. The
separate source grant is confined to the three root files at the same
verified Meta checkout.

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
Downloadable prompt filename: 03_implementation_00.md
Destination path: projects/ap/11/00-ap-trace-and-git-autonomy-upgrade/
Report filename: 03_report_00.md
Prompt persistence owner: ORCHESTRATOR
Report persistence owner: assigned WORKER
Git publication owner: COOPERATOR
Archival: wait-for-report
Repository mutation: AP_DESTILLED.md, AP_DEFECTS.md, README.md
Host/remote mutation: none
Trace persistence: direct-write projects/ap/11/00-ap-trace-and-git-autonomy-upgrade/03_report_00.md
Git authority: assigned Worker may stage only the three Meta root files and create one ordinary local source commit on Meta main with the exact baseline as sole parent. AP Git is read-only. No trace Git writes.
Commit subject: docs: align Meta guidance with the AP trace and Git candidate
Network authority: none
Secret authority: none
```

**Permitted actions.** Read the named sources, relevant tracked AP Markdown,
applicable instructions, local path and Git metadata, history and objects,
attributes, ignore rules and non-sensitive hook, signing and filter settings.
Use bounded status, index, diff, tree, link, anchor, hash and byte checks
with existing local tools and in-memory validation. Disable optional locks
on reads, lazy fetching, external diffs and text conversion. Restrict
working-content comparisons to authorized files. Edit only the three named
Meta passages or additions, perform the ordered Git actions below including
normal local bookkeeping, and create your exact report once.

**Excluded actions.** No other writes. No change to AP, the prepared prompt,
notes, prior reports or other traces. No fetch, pull, push, broad stage, amend,
merge, rebase, branch or tag operation, reset, restore, stash, clean,
force, identity or configuration changes, hook bypass or signing override.
No dependencies, temporary artifacts, project execution, live simulations,
browser, remote service, accounts, credentials, privilege, deployment,
production, delegation, external communication, acceptance, adoption or
closure. Keep raw logs, secrets, private data and machine-specific paths
out of new text and output.

## Verification and one local commit

```text
Evidence tier: E3
Evidence tier basis: preserve authority and history across AP and a shared Meta checkout
Authorized implementation stages: revalidate, edit Meta sources, verify, stage three files, inspect index, commit once locally, verify, deliver report
Combined implementation envelope: allowed
Implementation stage gates: ordered checks below, stop on a failed prerequisite
Independent acceptance: required-separate-fresh-worker
Rollback or recovery checkpoint: preserve 932e3e2017ac5e26dc338e4f243a45ba7da97eb3, the actual working state and any resulting commit
Activated stricter profile: none
Terminal implementation report point: after local commit verification or first stop, before terminal notification
Validation ladder: selected
Inspection and provenance: required
Existing focused tests: none
Affected tests: none
New causal regression: none — document-only changes with byte preservation and paper controls
Broad or full suite: not-used
Runtime or testbed: not-used
```

1. **Validate the working result.** Review the entire source diff, including
   whitespace and mode checks, headings, Markdown fences, references and
   actual spellings. Prove byte preservation by removing just the two
   additions to the distillation in memory, comparing the original defect
   file as prefix and checking README outside the two sections. Check all
   seven open entries, historical counts, original naming and absence of
   unsupported claims.
2. **Check the guidance on paper.** Map each claim to the verified pin.
   Compare old and candidate behavior for initial planning, missing write
   capability, a missing or mismatched companion, delegation before expiry
   and a missing receipt after commit. Check that stage-only permits no
   commit, unrelated work blocks trace archival and a trace push cannot
   carry an unapproved source ancestor. Give expected and actual outcomes,
   what survives and who can recover. Do not perform these transactions.
3. **Stage.** Recheck both roots, branches, pins, origin identities, locks,
   active operations, clean indexes, trace bytes, owner records, report route
   and only the three expected source changes. In the verified Meta root use
   `git add -- AP_DESTILLED.md AP_DEFECTS.md README.md`. Inspect the complete
   staged path set first. Require exactly three modifications of mode 100644,
   no unmerged entries and no unstaged change to those paths. Review the
   full staged source diff, whitespace and blob equality with reviewed bytes.
   Keep the verified staged identities in memory.
4. **Commit.** Immediately repeat the mutable gates with just that index.
   Require Meta HEAD, main and local `origin/main` still at the baseline,
   AP unchanged and no concurrent work. Use one ordinary local commit of
   that verified index with the exact subject above and no body. No other
   staging or retry. This local gate requires no live public observation.
5. **Read back.** Verify commit ID, sole parent, subject, tree, complete
   delta, modes and blobs against the reviewed index and working bytes.
   Require Meta main exactly one ahead of unchanged local `origin/main`,
   both indexes clean, AP unchanged, no trace history added and exactly
   the eleven entry trace records and the two owner records before
   reporting. Do not claim current public state.

## Stop, delivery and expiry

Stop substantive work on any failed gate, AP §18 condition, material
loss of evidence, conflict or need for broader authority. Preserve the
first cause, worktree, index, existing files and any commit. Withhold an
unverified result. No repair, rollback or further investigation. Only
separately gated report preparation, delivery checks and notice remain
after a source stop.

**Report gate.** Before editing and again before creation verify session,
delivered prompt, route, trace bytes, physical Meta root, branch, index,
operations, actual parent or verified successor, safe existing parents,
write capability and destination. After a stop allow only the attributable
partial state of this exact grant, with no uncertainty affecting delivery.
Reject link escapes, unresolved paths, a conflicting coordinate, any
existing report even if empty, interruption companion, prior path addition,
concurrent writer or unsafe destination. Exclusively create the complete
report once at the exact Meta-relative path above for any outcome passing
this gate. No alternate file, directory creation, placeholder, overwrite,
append or reconstruction. Keep the pair for the Orchestrator and Cooperator
under RF-19. First addition together awaits separate authority. Only the
Cooperator may authorize retirement.

Line one must be `### Report for ORCHESTRATOR_CHAT`. Echo the three
coordinates once in order, then identify the issued role, target, mode,
profile, phase and task. Use the pinned compact core and Phase Result and
Closure Record. Include both start and end SHAs, file purposes, evidence,
Git and validation results, limitations, one smallest next step, one actual
report justification, expiry, MEASURED and LEAD critique, near-misses and
pre-existing failures or none. Leave the report's own digest outside it.

PASS and `Phase-qualified result: implementation-PASS` require verified
local commit and report delivery. Use PARTIAL for incomplete evidence or
unverified delivery and BLOCKED for a prerequisite preventing work. Show
any underlying blocker. Use `Phase-qualified result: not-applicable` without
phase success. Always record `Logical-whole closure: not-closed`.

Finalize, save, read back every byte, verify location, header, coordinates
and exact content, and confirm the only new status entry since saving began
is this untracked report. Compute SHA-256. Send a separate short Slovak
receipt with status, Meta commit if made, relative report path, digest
and limitations. If delivery fails, preserve the available full report in
permitted session output, state the failure and issue no success receipt.
Never rewrite a saved report or ask for transcription.

Terminal submission, cancellation or supersession expires this grant.
Stop. The Orchestrator reconciles the result before routing fresh independent
acceptance of the two fixed candidates. Each publication and consumer pin
decision remains separate.
