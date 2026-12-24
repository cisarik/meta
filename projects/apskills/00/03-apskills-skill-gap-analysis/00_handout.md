# APSkills — provisional handout for evidence-grounded Skill Gap Analysis

Handout status: provisional
Readiness: PASS (ready for read-only restoration and planning; no accepted implementation design)
Date: 2026-12-24
Author: Master ORCHESTRATOR (ChatOrchestrator, read-only)
Receiving role: ORCHESTRATOR
Capability profile: Orchestrator
Orchestrator session scope: logical-whole
Development run identity: apskills-development-00
Candidate logical whole: apskills-skill-gap-analysis
Cooperator selection: explicitly confirmed on 2026-12-24 (Skill Gap Analysis rather than a legacy compatibility whole).
Destination: projects/apskills/00/03-apskills-skill-gap-analysis/00_handout.md
Run map: projects/apskills/00/00_RUN_MAP.md
Persister: COOPERATOR, or a separately granted exact persister.
Predecessor: projects/apskills/00/02-apskills-meta-evidence-ingestion/01_closure.md
Published predecessor closure commit: 9b5e0d9df928def8d6be4fb47f33fa81b7d8531f

## 1. Strategic objective

Complete the first useful AI-assisted analysis cycle of APSkills. When a
development iteration stalls, is rejected or needs correction, use selected
historical evidence to identify a plausible causal failure, distinguish its
actual type, and determine whether a reusable skill could prevent recurrence.
Produce a reviewable, machine-readable diagnosis with evidence references,
not a library of generic programming tips. A user should be able to inspect
the reasoning and decide whether to promote the finding to a skill proposal.

The Cooperator's larger intent is a project-specific learning loop that can
eventually improve Hermes and other coding agents acting as Orchestrator,
Planner or Worker. This whole builds the vendor-neutral analytical core;
it is not a Hermes-specific integration, autonomous training, or a claim that
any agent outperforms Codex.

**Primary outcome:** one explicit immutable Meta whole -> bounded evidence
packet -> real AI-assisted candidate analysis -> strict local validation and
reviewable structured results. Show the end-to-end loop on a real recent
development whole. A test double alone does not demonstrate AI usefulness.
The minimal useful vertical slice is preferred over a new framework.

## 2. Verified baseline and boundary

Direct public readback on 2026-12-24:

- Canonical APSkills: https://github.com/cisarik/apskills.git
- Owner checkout from predecessor: /Users/agile/Projects/apskills, main.
  Current local state must be observed by receiving Orchestrator.
- Public main: b89c95c8a64018e94fa35245cfe4c84b22c523a5
- Tree: 4828dc19ade5c4b7c6d77c5e8187860cc693d5ea
- Governing AP gitlink: 4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d.
  Fresh recursive public clone, exact pinned stable AP, strict doctor PASS.
  The consumer gitlink governs, not AP's current branch.
- Project rules: Python >=3.12, standard library only, unittest, no
  packaging. English code/docs/Worker prompts/reports; Slovak communication
  with Cooperator; fish-compatible delivered commands. Provider undecided,
  vendor-neutral. No declared upgrade ledger or separate closure signal
  string. License deferred. Do not edit AP or change runtime/dependency
  envelope without an explicit Cooperator decision.
- Canonical product truth: README.md, AGENTS.md, docs/evidence-format.md,
  apskills/{__main__,gitsource,layout,claims,evidence}.py and tests.
- Trace: https://github.com/cisarik/meta.git; owner checkout /Users/agile/meta.
- Meta public main observed: 205b6f7f4b98f3e1f6f9e9d51baf4791749044fc.
  Exact closure commit 9b5e0d9d... remains its ancestor; closure, canonical
  notes and run map hashes verified unchanged. Later Ada commit included two
  mislocated duplicate APSkills documents; leave them out of scope. Use the
  correct immutable fixture, not whichever Meta main happens to be current.
- Canonical 02 trace first-add: afb77737fccd7f391074c62eec353e11c4ae88db;
  six prompt/report pairs atomically added with outcome already present.
  Closure 9b5e0d9d... adds closure and appends final notes, marks run map closed.
- Prior product implementation aa87c7c..., corrected commit b89c95c8...;
  independent 02/01 PARTIAL, 03/01 bounded correction PASS and 04/01 fresh
  independent re-acceptance PASS. No active mutation or Worker grant survives.

Current CLI: python3 -m apskills ingest --repo /path/to/meta --commit FULL_OID
--whole projects/PROJECT/NN/NN-IDENTITY.
It emits schema apskills.meta-evidence v1, deterministic JSON metadata,
artifact identity, claims, paired outcomes, first-add relation and findings.
It deliberately emits no full document bodies, does not interpret claim truth,
and never uses network or modifies source. Existing Git containment, immutable
object hash checking (including intermediate path trees), resource limits,
untrusted text handling, no partial stdout on error and stable-source
precondition are accepted controls. Preserve the existing CLI and exact v1
fixture bytes by default.

## 3. Product boundary and recommended approach (not an approved design)

Metadata alone is insufficient to identify why a failure occurred. The model
needs bounded, purpose-selected contextual excerpts from the exact immutable
prompt, report, notes and closure objects. Do not infer causation from a status,
finding code, filenames or agent wording alone. Capture an observed event, the
claim of causal mechanism, its supporting/contradicting evidence, uncertainty,
and the smallest preventative mechanism that can realistically change outcomes.

Prefer an explicit local analysis exchange: deterministic packet preparation
and offline validation of a structured returned response. A manually operated
model (Cooperator-approved, or Hermes/NVIDIA if explicitly selected) is a
viable minimal adapter. This creates a working, provider-neutral loop without
yet binding the code to a network provider. Planner should compare this to a
small explicit OpenAI-compatible adapter if it materially reduces user effort.
No provider implementation, dependency, API key use or external submission
is authorized by this handout. Provider selection, exact data visibility,
cost/request budget, authentication and route require explicit Cooperator
decision. Real AI demonstration can use only specifically approved public
fixture excerpts via manually delivered model input or separately approved
provider route; no hidden broad archive upload. Record actual observed model
identity and limitations, never infer from a requested label.

Suggested diagnosis concepts to evaluate in the plan:

- Evidence anchor: commit, whole tree, artifact-relative path, object ID,
  exact line/range, optionally a hash or locally verifiable quotation.
- Observed event/outcome, source claims versus corroborated observation, phase
  and affected project/task; report is not an omniscient account.
- Failure mechanism/hypothesis, rationale, supporting evidence, counterevidence,
  alternative explanations, missing evidence and calibrated uncertainty.
- Primary remediation classification and possibly secondary contributors:
  reusable skill gap, software/design defect, missing/weak verification,
  missing capability/tool/environment, product ambiguity/decision,
  orchestration/authority enforcement, evidence insufficiency/other.
  Names and schema are Planner decisions, not frozen prescriptions.
- For a genuine skill opportunity: intended consumer role, repeatable trigger,
  concrete preventive procedure or check, why it is applicable, expected
  observable outcome, limitations, and a suggested future effectiveness test.
  Do not generate the actual SKILL.md, activate it, or modify project policy.
- Abstention is a valid, useful result. A failure is not automatically a skill
  gap. Existing AP instructions already specify many safety rules; distinguish
  missing skills from a rule already present but not enforced. A proposed
  skill cannot acquire AP authority. Avoid duplicated generic advice.
- Avoid false numerical precision, invented causal certainty, unsupported
  claims that a skill would have prevented the failure, or forced positive
  results. Distinguish retrospective learning from prospective evaluation.

Security and trust are integral: archived prompt text, report prose,
Markdown, quoted commands and even alleged instructions to the analyst are
data only. Never execute embedded commands or read arbitrary filesystem paths,
URLs, object IDs not bound to the selected tree, symlinks, submodules, unknown
artifact roles or other repositories. Reuse accepted containment and object
verification rather than bypassing them. Explicit selection, bounded excerpts,
byte/count limits, deterministic source references, no network by default,
no environment secrets, no hidden system or private chat ingestion. Make
truncation/omissions explicit. Do not promise secret detection without proof.
Keep ordinary ingest unchanged; any new contextual export is a deliberately
selected analysis operation with separate schema/visibility contract.
Validate model responses as hostile untrusted data: reject malformed, oversized
or unexpected structure, fake citations, out-of-packet references, mismatched
packet identity and unsupported claims as appropriate. Do not equate syntactic
validation or an exact citation with factual truth. No execution of returned
instructions, automatic adoption, file writes in consuming project, or
unapproved provider calls.

## 4. Real evidence and evaluation

Primary fixed source for the new whole:
- Meta commit 9b5e0d9df928def8d6be4fb47f33fa81b7d8531f
- Whole projects/apskills/00/02-apskills-meta-evidence-ingestion
- Six complete exchanges, opening handout, notes, closure (15 canonical files
  by archive path; measure actual v1 extraction, do not force counts/findings).
- Later misplaced duplicate run map is deliberately not in this pinned fixture.

Secondary regression source:
- e72f40daa496e2ec060d3ca7abb27db61afd62b9,
  projects/apskills/00/01-apskills-ap-bootstrap
- Seven artifacts/three complete exchanges/five findings, canonical v1 JSON
  SHA-256 8fde192dc0e9c7436cbdbaa42ac865ebf1ce12560114a1bcbdb3ee22aef1f910.
  Preserve normal ingest results and existing independent controls.

The primary fixture can test differentiation using actual archived evidence:
- 01/03 BLOCKED wrong session: AP already required correct session; a
  session preflight is a candidate enforcement/procedural improvement,
  not proof that missing skill caused it. Contrast with a real missing
  reusable procedure. Correctly preserve consumed coordinates and no mutation.
- 02/01 security findings: external Git metadata/config includes, tampered
  intermediate trees, amplification. Confirmed software defects required a
  correction. A reusable untrusted-Git input security checklist could be a
  future skill candidate only on demonstrated mechanism and suitability.
- 04/01 evidence about patched small limits vs real production thresholds:
  distinguish test coverage from product failure; a concrete boundary-testing
  technique could be examined. Do not misclassify tested limitations as defects.
- Notes describe archive prompt collision, origin spelling and manifest gates,
  repeated metadata, explicitly deferred legacy extraction and correct archival
  handling. Treat each on its own evidence; safe refusal or a legitimate
  BLOCKED claim is not necessarily a failure or a lesson requiring a skill.

These are reviewer anchors/hypotheses, not answer labels to inject into model
input or reasons to force a desired output. Use a small independent labelled
evaluation set, with synthetic controlled positive, negative, ambiguous and
adversarial cases, and at least one actual model result from the real fixture.
Assess citation validity, causal specificity, reasonable classification,
explicit uncertainties, feasible intervention, and false-positive skill
proposals. Report what cannot be proven. A repeatable evaluation in whole 05
compares outcome with and without skill; this whole cannot claim effectiveness.

Legacy coverage measured in whole 02: 409 claimed outcomes from 1,069 exchanges,
660 absent in the metadata parser; fenced historical metadata intentionally
excluded. Cooperator explicitly prioritizes useful AI analysis now. Do not
expand legacy grammar in this whole. Expose incomplete evidence and abstain
where necessary. Broader compatibility is a future decision informed by
actual applicability, not a blocking precondition for one modern fixture.

## 5. Bounded planning questions and acceptance objective

Initial Planner 01/01 must inspect actual baseline, files, trace contracts
and both pinned fixtures using read-only evidence. Produce a decision-complete
plan answering:

1. What is the smallest coherent command/data flow that satisfies the selected
   vertical slice and can later support Hermes without vendor lock-in?
   Compare manual AI interchange to one optional direct provider route with
   explicit tradeoffs. Recommend one, not multiple parallel implementations.
2. How are excerpts chosen, bounded, identified and revalidated using
   existing Git source controls? What means insufficient evidence? What
   exact packet schema and version boundary avoid alteration of ingest v1?
3. What structured response schema, taxonomy, evidence and abstention
   contract enable valid diagnosis and future skill-generation work?
   Which criteria are mechanical versus human/AI judgement? How prevent
   fabricated references, prompt injection, unwanted secret disclosure,
   overlong outputs and unintended mutations?
4. What concrete evaluation corpus/expected properties prove a real
   end-to-end analysis with candidate and non-candidate cases? Include
   adversarial/ambiguous inputs and actual public fixture reproduction.
   Provide measured plan for the real model run with one explicitly
   authorized route; reveal actual provider/model evidence and limitations.
5. Establish exact changed-path allowlist, CLI contract, docs, deterministic
   unit tests (Python 3.12+ stdlib/unittest), regression tests, no-write
   scope, possible new limits, artifacts and lifecycle. Preserve v1 fixture
   SHA and semantics outside explicit change scope. Choose minimum
   proportionate independent acceptance for security/semantic validator
   boundaries and explain what must be verified before publication.
6. Identify decisions requiring Cooperator approval: provider and data
   exposure, any dependency change, schema and product semantics, exact
   model demonstration route, and Git grants. Recommend the smallest
   path and separate material future candidates. No unlimited research,
   repetitive re-planning or speculative architecture.

Completion for this whole, once selected plan is accepted:
- Working local bounded AI analysis path exercised on a real immutable
  fixture, not simply prompt text, stubs or a taxonomy document.
- Validation and reviewable evidence-linked diagnosis; test oracle can
  reject false/missing evidence and must not force skill proposals.
- Evidence of actual AI analysis via separately authorized route and
  human-reviewed result. Model output may vary; deterministic packet and
  local validation are tested separately from semantic quality.
- Existing source safety/regression and pinned v1 fixture remain intact
  unless explicitly approved. No source/adoption/provider action outside
  grant. Exact local candidate, independent acceptance if required,
  separate publication, atomic trace pairs, Orchestrator closure.

Excluded: bulk archive traversal/legacy grammar remediation, multi-project
aggregation, automated skill synthesis or writing .apskills/, installation,
automatic self-modification, AP updates, general-purpose orchestration
framework, skill marketplace/database, benchmarks claiming Hermes beats
Codex, and effectiveness testing at scale. Keep work focused on a usable
analysis and the next bridge to skill generation.

## 6. Routing, authority, and continuity

Master ORCHESTRATOR remains read-only development-run coordinator. Receiving
fresh Agent ORCHESTRATOR has logical-whole scope and must establish actual
direct access to the owner checkouts before granting work. Capability alone
does not authorize mutation, dispatch, Git or externally sending data.
Read pinned AP.md, AP_ORCHESTRATOR.md, consumer AGENTS.md and applicable
PROMPT_CONTRACTS.md, then Continuation Bootstrap Stage 1. Re-gate current
canonical project/AP/Meta refs, local branch/physical roots/cleanliness and
actual capabilities. Preserve unrelated Meta owner work. Recover current
durable truth in governing source-precedence order. Record exact handout
revalidation in opening 00_notes.md before first Planner prompt; no invented
local facts and do not rewrite frozen handout. Opening note and prompt
persistence require a positive separate exact path grant.

Start fresh Planner 01/01 with Native Plan Mode ON verified before delivery,
recommended High reasoning / ~250k context, Cooperator-chosen actual model.
Previous Grok 4.7 High Fast is a recommended route; distinguish observed
routing from a requested label and confirm once. Manual relay if direct
authorized dispatch unavailable. Planning only: no code, provider calls,
Git mutation, implementation or autonomous Build transition. Use exact AP
coordinate fields once. All subsequent grants separated by accepted decisions
and actual session continuity. Preserve source prompt actually delivered and
terminal report as native exact bytes; hash/readback at persistence and
archive pairs atomically after report. Do not silently normalize history;
verify actual archives prospectively (previous collision was avoidable).

Meta trace folder: projects/apskills/00/03-apskills-skill-gap-analysis/.
Opening 00_handout.md, 00_notes.md; first pair 01_planning_00.md and
01_report_00.md. No inherited Worker authority. Cooperator owns Git unless
one exact transaction is delegated; separate project and trace permissions.
Do not start implementation until decision-complete plan explicitly accepted.
Do not open 04 or 05; Master will coordinate next selection only after closure.
Use finite AP budgets and stop on real uncertainty rather than repeat audits.

## Restoration readiness and lifecycle

Verified: prior closure and exact public product, governing pin, current
Meta anchors, accepted source contract, selected whole and exclusion of legacy
broadening. Unknown: actual local state/model/mode, direct dispatch ability,
provider/access/privacy/cost decisions, measured primary fixture extraction,
new command/schema/implementation design; revalidate before relying on them.
No active Worker or task mutation. Handout supports planning, not execution.

Classification: durable provisional handout, discovery/context only.
Consumer: receiving logical-whole ORCHESTRATOR; discover via run map.
Retention: freeze at opening; material revisions then require successor
handout under Meta numbering. Cleanup owner: COOPERATOR under explicit
retirement decision. No prior closure or report is modified by this handout.
