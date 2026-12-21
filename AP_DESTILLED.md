# AP distilled — an operating manual for a fresh Orchestrator

Artifact class: **explanatory projection, evidence, not authority.** This file
teaches AP in the order an Orchestrator actually needs it, and points at exact
lines in the governing AP so nothing here has to be trusted. It is not a second
semantic owner. If this file and the governing AP disagree, **the governing AP
wins and this file needs correcting** (`AP.md:18-62`, Semantic Authority).

Read this once. Then work from the line references, not from memory. The single
most expensive failure recorded in this archive is an Orchestrator recalling a
closed enum instead of reading it (`PROJECT_CONTEXT.md` lesson 17).

⭐ **READ THIS FILE SECOND, NOT FIRST.** `/home/agile/meta/AP_DEFECTS.md` (about
2,000 lines) was written after this one, by the Orchestrator of `13/00`, and it
records **twenty-one MEASURED defects plus D-03b and D-17b.** It does not
contradict the pin — it says where the pin is expensive, where it is silent, and
what to do instead. Its **section 3** is the working shape that produced twelve
shipped languages in one whole, its **section 4** is a priority order, and its
**§0.0** is a standing instruction to every Orchestrator. D-17b, D-19, D-20 and
D-21 are measured additions from Kronika era 01; §17 below records the practical
checks they imply and, since AP `d7023cf` adopted them, points to the governing
AP rules. `AP_DEFECTS.md` **§7** records the disposition of every entry at that
AP commit.

```text
WHAT THIS FILE IS      the protocol, faithfully, with line numbers you can check.
WHAT AP_DEFECTS IS     where the protocol costs more than it returns, measured, with fixes.
⛔ IF THEY DISAGREE    the governing AP wins over BOTH, and you stop and report the conflict
                       rather than resolving it yourself (`AP.md:18-62`).
⚠ THE FOUR THAT CHANGE YOUR FIRST HOUR
   D-07  grant AP to a Worker BY CITATION — line ranges, not documents, plus a fail-closed
         "AP wins, stop and report" clause. This file's §2 reading floor is for YOU, not for a Worker.
   D-01  require the Worker to critique your PROMPT and your APPROACH, in two labelled lists,
         MEASURED and LEAD. Twelve Orchestrator defects in one whole arrived this way and not one
         through self-review.
   D-09  select an OVERHEAD BUDGET the way you select an evidence tier — by consequence. AP prices
         rigor and prices nothing else, so "more" is always the safe answer and that is the root
         of D-02, D-03, D-07 and D-12.
   D-14  a one-word Cooperator reply — `Pokracuj`, `ano`, `A` — CONTINUES a scope and never SELECTS
         one. Measured: it was read as authority to implement and a session's work was reverted.
⚠ THE ONE THAT CHANGES YOUR FIRST EXCHANGE
   D-17b/D-20  the Worker writes its own report file by default; "read-only" is
               three axes — repository, host, trace — not one. The Cooperator is
               never a copy-paste courier. Read §17.3 and §17.6 before issuing a
               read-only prompt.
⭐ ADOPTED INTO AP d7023cf (ADR-0026, 2026-11-08)
   D-17/D-17b, D-19, D-20, D-21 and run-scoped orchestration are governing AP rules
   now, not Meta advice: the direct-write report default, the three mutation axes,
   the prompt satisfiability check, consumed coordinates, standing ledger
   maintenance, run maps and provisional handouts. §0.1 lists the AP anchors, §17
   points to them, §18 summarizes the run scope. Where this box and AP differ, AP wins.
```

---

## 0. Which AP this file indexes, and why that question is not pedantic

Every line number below was counted by me on **2026-09-03** in:

```text
/home/agile/Projects/libretiles/.ap        gitlink 9c5cc44f8b6c92dd56ad2427d13223d7d59c5656
```

That checkout is the **governing** protocol for Libre Tiles, because RF-15 and
`AP.md:496-547` require exactly one immutable pin per consumer, and
`PROJECT_CONTEXT.md:300` records the pin plus "do not upgrade AP".

⛔ **The sibling checkout `/home/agile/Projects/ap` is a DIFFERENT, NEWER commit
`7ef45da756ed3cc14808e89bf25d0a9f9aba5d26`, and its line numbers do not
transfer.** Measured file-by-file:

```text
file                            pin 9c5cc44   sibling 7ef45da
AP.md                              2591 lines      2745 lines
AP_ORCHESTRATOR.md                  464            554
AP_WORKER.md                        300            316
PROMPT_CONTRACTS.md                2219           2260
PROMPT_ENGINEERING_PATTERNS.md     1265           1318
ARTIFACT_LIFECYCLE.md               219            233
GLOSSARY.md                         191            196
INFOSEC.md                          identical      identical
INTUITION.md                        ABSENT         152 lines
```

Three divergences are **material**, not cosmetic:

```text
1  The pin contains NO "Agent Orchestrator", NO "capability profile", and NO
   "dispatch" vocabulary at all. Verified: `grep -rn "Agent Orchestrator" *.md`
   and `grep -rn "dispatch" *.md` in the pin return ZERO lines. The newer
   sibling formalizes default subagent dispatch in RF-02, AP §3, and INTUITION
   §4. Under the pin, subagent delivery is governed only by the sub-agent rows
   at `AP.md:1249-1252` and `PROMPT_CONTRACTS.md:845, :868, :949`, which say
   sub-agents and internal delegation are **not-used unless explicitly
   authorized** and **never create independent audit**.
2  The pin has no "Per-Role Minimum-Reading Spine" and no "Rule Detectability
   Classes". Section 2 below therefore states a reading floor as ADVICE, clearly
   labelled, not as an AP requirement.
3  The pin has no P19 (Dense Grant by Citation) and no Companion Integrity
   Invariant. The pattern index stops at P18 (`PROMPT_ENGINEERING_PATTERNS.md:99-121`).
```

**Staleness rule.** Before quoting any line number from this file, run
`git -C /home/agile/Projects/libretiles rev-parse HEAD:.ap`. If it is not
`9c5cc44`, the numbers are stale — use the **heading text** as the durable key
and re-count. Headings survive renumbering; line numbers do not.

### 0.1 Measured after the pin — AP `d7023cf` (2026-11-08)

Everything above and in §1–§15 stays indexed to `9c5cc44` and remains the
historical record for that pin. This subsection only names what changed later.
Measured on 2026-11-08 in:

```text
/Users/agile/Projects/ap           HEAD    d7023cf037f6d17885c3ede5c04812c61640da50 (= public main)
/Users/agile/Projects/kronika/.ap  gitlink d7023cf… since Kronika 246c9f86b72e652cd36ed0d9f4e19e77f972df91
```

AP `d7023cf` adopted D-17/D-17b, D-19, D-20, D-21 and run-scoped orchestration
under ADR-0026. The changed anchors are listed below; the anchor or heading is
the durable key, and the line is the heading line at `d7023cf`:

```text
anchor or heading                              owner                       line  adopts
AP.md#consumed-coordinates                     RF-19                        427  D-19 (blocked first exchange)
AP.md#direct-write-report-persistence          RF-19                        495  D-17, D-17b
AP.md Planning Budget and Expiry               Finite Convergence Contract  581  D-19 (sentence at 593-597)
AP.md#orchestrator-session-scope               §3                           923  run-scoped orchestration
AP.md#mutation-axes                            §5                          1384  D-20, D-17b
AP.md#prompt-satisfiability-check              §7                          1813  D-19
AP.md#standing-ledger-maintenance              §13                         2761  D-21
AP.md#run-level-handouts                       §14                         2901  run maps, provisional handouts, D-13

PROMPT_CONTRACTS.md  Mutation Axes Record                              441
PROMPT_CONTRACTS.md  Blocked First Exchange Example                    699
PROMPT_CONTRACTS.md  Cooperator Delivery and Trace Destination Record  872  (P1-P5 at 902-908)
PROMPT_CONTRACTS.md  Run Map Record                                   2645
PROMPT_CONTRACTS.md  Provisional Handout Marker                       2662
PROMPT_CONTRACTS.md  Handout Revalidation Record                      2674
AP_ORCHESTRATOR.md   Run-Scoped Orchestration                          544
docs/adr/0026-run-scoped-orchestration-mutation-axes-and-direct-write-reports.md
```

File sizes at `d7023cf`: `AP.md` 3272 lines, `AP_ORCHESTRATOR.md` 594,
`AP_WORKER.md` 341, `PROMPT_CONTRACTS.md` 2759. The same staleness rule applies:
before quoting a line above, check `git -C <consumer> rev-parse HEAD:.ap`; if it
is not `d7023cf`, use the anchor or heading and re-count.

### 0.2 Measured after the pin — AP candidate `4adae51b` (2026-12-21)

§1–§18 stay indexed to `9c5cc44`, `73e20ef` and `d7023cf` and remain the
historical record for those pins. This subsection and §19 name one **local,
unpublished AP candidate**. It is not independently accepted, published or
adopted, and it governs no exchange. AP `d7023cf` governs until a consumer pins
an accepted successor. Measured on 2026-12-21 in the AP checkout:

```text
cisarik/ap  local main  4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d  docs: make project commits conditional on explicit authority
                        fbae565a6899e4aa81a9961924506e6d6a402973  docs: separate trace persistence and bounded Git authority
                        d7023cf037f6d17885c3ede5c04812c61640da50  governing pin; local origin/main unchanged
```

The candidate changes 14 AP paths: 13 modifications and the new ADR-0027,
status *Implementation candidate*. Its heading outlines are identical to the
governing pin apart from one new FAQ question, so every heading cited in
§1–§18 still resolves. The anchor or heading is the durable key; the line is
its line at `4adae51b`:

```text
anchor or heading                              owner                       line  subject
AP.md#direct-persistence-of-trace-artifacts    RF-19                        561  a capable Orchestrator persists its own trace artifacts
AP.md#trace-git-authority                      RF-19                        590  trace Git grant, ordered transaction, separate receipt
AP.md#worker-archival-exception                RF-19                        652  the narrow Worker archival exception and its exclusions
AP.md#mutation-axes                            AP §5                       1491  three axes; project and trace Git grants never transfer
AP.md 5. Task Authority                        AP §5                       1427  project Git stages named individually; stopping point
AP.md#prompt-satisfiability-check              AP §7                       1938  four comparisons cover executors, repositories, archival routes
AP.md 9. Git and Remote Safety                 AP §9                       2061  each Git grant binds one repository
AP.md 15. Fresh-Slice Implementation           AP §15                      3144  a slice ends at its last granted stage
PROMPT_CONTRACTS.md  Mutation Axes Record                                   446  project versus trace Git scope
PROMPT_CONTRACTS.md  Cooperator Delivery and Trace Destination Record
                                                                            887  three activated rows: Persistence basis, Trace Git authority,
                                                                                 Trace Git receipt
docs/adr/0027-trace-persistence-and-bounded-git-authority.md
```

File sizes at `4adae51b`: `AP.md` 3438 lines, `AP_ORCHESTRATOR.md` 609,
`AP_WORKER.md` 357, `PROMPT_CONTRACTS.md` 2823. The §0.1 staleness rule applies:
before quoting a line above, check the consumer's `.ap` pin; if it is not
`4adae51b`, use the anchor or heading and re-count.

**Where the older text below no longer applies.** Nothing is rewritten. Read
the owner instead, and note which revision made the change:

```text
READ HERE          IT DESCRIBES                        READ INSTEAD
§5.2, §9           the 9c5cc44 fallback for the       AP §3 Orchestration Planning and Implementation Planning,
                   initial Planner: without native     already governing at d7023cf. A new whole starts with a
                   Plan mode, reissue as not-used      Planner in session 01 and native planning enabled. An
                   with prompt-level read-only         unavailable mode needs a suitable client, not a
                   planning authority                  prompt-level substitute
§9                 eleven report items                 PROMPT_CONTRACTS.md Worker Report Header, already governing
                                                      at d7023cf: twelve items. The twelfth is the Orchestration
                                                      critique
§5.3               trace filenames                    unchanged at both revisions: the RF-19 grammar and the
                                                      Meta README
§5.4, §16,         the d7023cf default: the Worker    The default stands at the candidate. Only the candidate
§17.3, §17.6       writes its report and never        adds AP.md#worker-archival-exception, described in §19.
                   commits its own pair               Under d7023cf there is no such exception
§6                 planning budget                    unchanged at both revisions: Planning Budget and Expiry,
                                                      including the completion route for a missing report file
§8, §17.7          three mutation axes                The three axes are unchanged. At the candidate Git
                                                      authority covers the project repository only, trace Git
                                                      archival uses Trace Git authority, and a Git-backed pair
                                                      needs an executable archival route before issuance
§17.8              standing ledger duty               unchanged. AP_DEFECTS.md §9 records the candidate's
                                                      dispositions. It is cross-project evidence, not a
                                                      declared RF-09 ledger
§18                run-scoped orchestration           unchanged by the candidate
```

§19 states what the candidate would add.

---

## 1. AP in one page

Three persistent roles, and only three (`AP.md:548-583`):

```text
COOPERATOR    the human owner. Owns objectives, route selection, protocol
              design, subjective acceptance, changed objectives, cost, privacy,
              irreversibility, material residual risk, product trade-offs.
ORCHESTRATOR  reconciles intent with evidence, shapes ONE bounded task, issues
              complete prompts, treats reports as CLAIMS, decides
              accept/correct/probe/escalate/rotate/close. Owns closure.
WORKER        executes ONE bounded task under ONE complete prompt, validates,
              returns evidence, stops. Never closes the whole.
```

Uppercase names are protocol abstractions, not chats, models, or clients
(`AP.md:576-583`). Worker session profiles, phases, and clients create **no**
additional persistent roles.

The single authority rule (`AP.md:917-925`):

> The current authoritative Orchestrator task prompt is the only source of
> concrete Worker task authority.

Everything else — repository docs, ADRs, handouts, previous reports, a ledger, a
Meta trace, retained context, a UI approval, a plan, a role name, high
reasoning, Full Access — is **evidence or convenience, never authority**.
`AP.md:932`: *omitted permission is not implied permission.*

Nine dimensions stay separate (`AP.md:941-962`): role, capability, reasoning,
permission/approval mode, containment, task authority, provider policy,
credentials, verified gates + evidence. **An action needs all applicable ones;
no one dimension expands another.**

---

## 2. Reading floor (advice, not an AP requirement under this pin)

Before your first exchange in a logical whole:

```text
ALWAYS   AP.md:18-62 (semantic authority) · :63-89 (RF map) · :346-460
         (finite convergence) · :548-583 (roles) · :584-730 (sessions,
         profiles, session target) · :917-993 (task authority) · :994-1177
         (adaptive lifecycle, reasoning table, evidence tiers) · :1273-1348
         (your own responsibilities) · :2487-2578 (anti-patterns, skim)
ALWAYS   AP_ORCHESTRATOR.md in full — it is 464 lines and it is your handbook
ALWAYS   PROMPT_CONTRACTS.md:14-83 (report contract) · :252-307 (task-field
         catalog) · :337-375 (session target) · :423-506 (coordinates) ·
         :673-767 (routing + Plan-to-Execution)
ALWAYS   the consuming project's root AGENTS.md, plus the project's own
         standing brief — for Libre Tiles `/home/agile/meta/projects/libretiles/PROJECT_CONTEXT.md`
         (1 308 lines; `:303-356` is the Cooperator and `:1163-1216` is the
         orchestrator-direct grant)
ON DEMAND  PROMPT_ENGINEERING_PATTERNS.md (advisory) · INFOSEC.md (only when
         activated) · ARTIFACT_LIFECYCLE.md (artifact work) · GLOSSARY.md · FAQ.md
⛔ NOT "ALWAYS", and this line is a correction of an earlier version of this file:
         `/home/agile/meta/projects/libretiles/DEFECT_LEDGER.md` is **7 378 lines**. Telling a
         fresh Orchestrator to read it before its first exchange is AP_DEFECTS D-07 reproduced
         inside the file that documents D-07. ⇒ CITE IT, never read it. Look a defect up when a
         specific one is named; the campaign handouts quote the ranges that matter.
```

⚠ **This floor is for the ORCHESTRATOR. It is NOT a Worker's reading list.** A Worker gets line
ranges for the rules its task touches, plus one sentence: *"you are NOT required to read the rest of
AP; if this prompt and AP disagree, AP wins — stop and report the conflict rather than resolving
it."* That escape clause is what makes a reading shortcut fail closed. `AP_DEFECTS.md` D-07.

---

## 3. The nineteen rule families, one line each

Canonical owner map: `AP.md:63-89`. Bodies: `AP.md:91-345`.

```text
RF-01  :93-100    Cooperator sovereignty. Material human decisions are HIS. But
                  deterministic steps inside an approved envelope need no
                  microapproval — asking for it is itself an anti-pattern.
RF-02  :101-110   Your authority: routing recommendation, evidence
                  reconciliation, accept/correct/escalate, closure. You may NOT
                  substitute your judgement for a material human decision.
RF-03  :111-117   A Worker's authority dies at its terminal report. Retained
                  context and technical ability are not continuing authority.
RF-04  :118-128   You own orchestration planning. A routed Worker may own
                  repository-grounded implementation planning. Planning NEVER
                  grants execution.
RF-05  :129-136   Fresh vs current routing. Freshness alone does NOT prove
                  independence. A session inheriting your conversation or
                  reasoning is not fresh and cannot give independent acceptance.
RF-06  :137-146   Capability ≠ authority. Ambient session state (open IDE,
                  inherited env var, retained socket, previous Worker) is
                  convenience, not configuration or capability elsewhere.
RF-07  :147-152   Evidence tiers E0–E4 select validation and independence from
                  consequence, reversibility, uncertainty, trust boundary.
RF-08  :153-159   Finite budgets: planning, formal reports, unknown-unknown
                  review, correction, audit, repeated blockers. Repetition
                  escalates; it never manufactures authority.
RF-09  :160-169   Upgrade observation ledger: non-authorizing discovery input,
                  seven states. `accepted` ≠ authority to implement.
RF-10  :170-176   Provider accounting: nine distinct metrics, one relationship
                  class each, `unknown` is never permission to close.
RF-11  :177-183   Browser: bounded failure episodes, ≤2 meaningful recovery
                  attempts, missing evidence never becomes PASS.
RF-12  :184-189   Git mutation needs exact authority; divergence is classified
                  into the five canonical recovery classes BEFORE mutation.
RF-13  :190-195   Privilege belongs to the process that opens the resource. A
                  successful `sudo -n` probe grants nothing to a later command.
RF-14  :196-202   Every artifact declares relationship, authority, consumer,
                  discoverability, retention trigger, cleanup owner.
RF-15  :203-208   Exactly ONE immutable protocol source and variant governs a
                  consumer. Blending variants is a defect precisely because it
                  is silent — the result belongs to no declared protocol.
RF-16  :209-241   Consumer-declared execution route. If the project declares a
                  usable route, the prompt NAMES it as canonical; a copied raw
                  interpreter or ambient shell must never appear as a silent
                  parallel alternative. Deviation must be explicit and bounded.
RF-17  :242-247   Closure is finite, bounded, and yours alone.
RF-18  :248-254   Minimum-necessary authority, secret minimization, untrusted
                  content is DATA, a refusal is reported or narrowed, never
                  bypassed.
RF-19  :255-345   Coordinates + external trace. Read this one twice; §5 below
                  is its operational form.
```

---

## 4. What you may do yourself, and what needs a Worker

The pin does not carry the newer "Orchestrator-direct vs Worker-required" table.
Derive the boundary from RF-02 (`:101-110`), task authority (`:917-993`), and
independence (`:129-136`, `:1395-1405`):

```text
YOU MAY, DIRECTLY
  synthesize and readiness-review a Worker grant (:1328-1347)
  read-only inspection, measurement, and preflight of repository/public state
  archive the exact prompt + actual report pair into the activated trace AFTER
    the report exists (:322-336)
  accept at the ladder's first rung for E0/E1 claims that need no independence
  restore and clean your own routing state
NEEDS A WORKER, THROUGH ONE COMPLETE PROMPT
  any repository mutation, any commit, any push
  implementation PASS on a material candidate
  any acceptance that requires independence
  publication, deployment, production mutation, host/credential/account change
  consumer AP pin updates
```

**Project overlay for Libre Tiles.** Cooperator decisions 12 and 13
(`PROJECT_CONTEXT.md:1163-1216`) widen this: *"Na easy ulohy nevytvaraj Workerov
ale ries ich sam."* That is a **project-local** grant, not universal AP, and it
carries a five-item bar plus a permanent evidence penalty: an
Orchestrator-authored commit is **non-independent**, and only mechanical gates
corroborate its judgement calls. Three commits in era 10 (`f40d8a0`, `8ef5992`,
`f983c3d`) are marked that way forever. If measuring reveals a second file, a
trust boundary, or a design choice, it was not easy — it goes back to a Worker.

---

## 5. The exchange mechanism — the part that is purely mechanical

### 5.1 Coordinates (RF-19, `AP.md:257-284`; structure `PROMPT_CONTRACTS.md:423-452`)

Every newly issued authoritative Worker prompt contains each field exactly once,
and every terminal report echoes the same three values unchanged
(`PROMPT_CONTRACTS.md:38-41`):

```text
Logical whole identity: <lowercase-kebab-case>
Worker session ordinal: <NN>
Worker exchange ordinal: <NN>
```

`NN` is exactly two digits, `01`–`99`, contiguous. Rules:

```text
new logical whole            session 01, exchange 01
genuinely fresh session      next session ordinal, exchange RESET to 01
complete renewal to the
  exact healthy same session  session unchanged, exchange +1
materially changed objective new logical-whole identity, both ordinals to 01
```

Missing, duplicate, malformed, zero, one-digit, three-digit, skipped, regressed,
reused, or route-contradictory coordinates **fail the structure before action**.
A worked transition example is `PROMPT_CONTRACTS.md:453-506`.

### 5.2 The two mandatory routing fields (`PROMPT_CONTRACTS.md:673-706`)

```text
Worker session target: fresh-worker-session | current-worker-session
Native planning mode: required | not-used
```

An issued prompt contains **one value**, never the literal alternatives. The
four-way delivery table is `PROMPT_CONTRACTS.md:686-693`.

`required` means the client must have native Plan mode **enabled before
delivery**; if it cannot, the prompt **must not be pasted** and you reissue a
complete `not-used` prompt with explicit prompt-level read-only planning
authority (`PROMPT_CONTRACTS.md:695-700`). This exact rule has been invented
wrongly before — read the lines.

`current-worker-session` additionally requires ten things
(`PROMPT_CONTRACTS.md:359-365`): continuity anchor · prior-authority expiry
statement · complete new bounded grant · reuse rationale · preserved WORKER role
· repository and environment re-gating · retained context classified as
**convenience not authority** · non-independent evidence posture · stop on
conflict with current repository evidence · a new terminal report.

Invalid combinations are listed at `PROMPT_CONTRACTS.md:416-422`. The one that
matters: `current-worker-session` + independent certification is contradictory
and invalid.

### 5.3 Filenames in the activated trace (`AP.md:312-320`, `PROMPT_CONTRACTS.md:534-562`)

Interoperable AP grammar:

```text
exchange 01   NN_<phase>.md       + NN_report.md
exchange 02+  NN_<phase>_XX.md    + NN_report_XX.md
```

`_01` is invalid. `<phase>` is lowercase kebab-case and never `report`,
`interruption`, or `handout`. One exchange has exactly one prompt and exactly
one mutually exclusive `report` **or** `interruption` companion.

Meta's local grammar (`/home/agile/meta/README.md:25-39`) is an AP-sanctioned
trace-local projection, printed verbatim in the pin at
`PROMPT_CONTRACTS.md:658-671`:

```text
meta_exchange_index = Worker exchange ordinal - 1
AP session 01 / exchange 01 -> 01_<phase>_00.md + 01_report_00.md
AP session 01 / exchange 02 -> 01_<phase>_01.md + 01_report_01.md
00_handout.md is RESERVED for the Orchestrator handout and is NOT an exchange
Worker-session ordinals are ONE-BASED two-digit keys
```

So the first planning prompt of a whole is `01_planning_00.md`, not
`00_planning_00.md`. Local grammar is storage, never AP meaning.

### 5.4 Archival discipline (`AP.md:322-336`)

```text
archive the prompt and its ACTUAL outcome TOGETHER, only after the outcome exists
in Git both files share one unique first-add commit
the Worker WRITES its own report file by default — governing AP since d7023cf:
  AP.md#direct-write-report-persistence (RF-19, :495-508); the pin above is silent;
  "the Worker never self-archives" means the Git first-add, not the file write
an interruption companion is lawful ONLY when no terminal report exists, is
  written by an authorized non-Worker owner from safely known facts, and never
  impersonates the Worker
a late or contradictory report requires explicit reconciliation and PROSPECTIVE
  correction; nothing is silently replaced or rewritten
historical artifacts stay interpretable under THEIR governing pin and are never
  retroactively renamed or renumbered
```

Add one check the pin does not name but era 10 needed anyway: a file called
`*_report_*.md` must actually begin `### Report for ORCHESTRATOR_CHAT` and must
never be a byte-copy of the prompt.

---

## 6. Planning — a finite budget, not a habit

Two layers (`AP.md:731-767`). You own orchestration planning always. Route a
Worker to *implementation* planning only when repository reconnaissance or
unresolved architecture, migration, security, rollback, or cross-layer impact
**materially affects safe implementation** (`PROMPT_CONTRACTS.md:707-713`).
`AP.md:740-746`: do not use Plan mode merely because a task is large or called
complex, and never to repeat a decision-complete Orchestrator prompt.

Plan-only prompt field block, copied byte-for-byte from
`PROMPT_CONTRACTS.md:718-728` — bare strings are **literals**, `a | b` is an
enum, `<angle brackets>` is a fill-in:

```text
Planning layer: implementation-planning
Orchestration planning owner: ORCHESTRATOR
Worker planning scope: <repository-grounded technical planning scope>
Plan disposition: advisory | approval-gated
Implementation in same Worker session: allowed | prohibited
Planning stop event: terminal planning report submitted
Execution authority event: explicit ORCHESTRATOR prompt with Native planning mode: not-used
Post-plan implementation session: current-worker-session | fresh-worker-session | none
Maximum plan-only cycles: 1
```

Planning Record, initial (`PROMPT_CONTRACTS.md:89-101`):

```text
Planning cycle: initial
Prior planning report: none
Targeted revision basis: none
Changed decision boundary: none
Preserved unaffected decisions: none
Automatic targeted revisions used: 0
```

The **one** authorized targeted revision (`PROMPT_CONTRACTS.md:102-111`) needs a
permitted basis: `new-repository-or-external-evidence` |
`newly-identified-material-risk` | `specifically-rejected-assumption`. There is
no second automatic revision (`AP.md:352-378`). Unresolved repetition returns
exactly:

```text
Escalation disposition: NEEDS_ORCHESTRATOR_DECISION
```

**Plan-to-Execution Gate** (`AP.md:768-818`, `PROMPT_CONTRACTS.md:707-767`).
`Approve`, `Yes`, `Build`, `Continue`, an automatic mode transition, an accepted
plan, a role label, retained session, or editing capability grant **no**
implementation authority. Implementation needs a separate complete prompt with
`Native planning mode: not-used`, explicit implementation authority, exact
baseline, allowlist, and positive/negative boundaries
(`PROMPT_CONTRACTS.md:156-178`).

If a healthy planning exchange froze a decision-complete client planner artifact
but produced no terminal report, that is **not** planning PASS. Use the exact
repair block at `PROMPT_CONTRACTS.md:123-155` — next exchange ordinal, same
session, report-rendering-only authority, `Frozen plan changes: prohibited`,
`Planning cycle effect: none`. It does not consume a planning cycle.

---

## 7. Evidence, tiers, independence

Reasoning table `AP.md:1074-1080`. Medium is the default for ordinary bounded
work; High needs a **named** risk; Extra High is exceptional; client maximum or
enhanced mode is never inferred and never recommended merely because it exists.
Higher reasoning is never broader authority.

Evidence ladder as a **selection guide, not a pipeline** (`AP.md:1097-1110`):

```text
direct Orchestrator acceptance -> implementation evidence review ->
diagnostic closeout -> fresh evidence probe -> fresh independent audit ->
bounded correction -> fresh independent re-audit
```

Tier table `AP.md:1112-1119`; structural fields `PROMPT_CONTRACTS.md:1020-1053`.

```text
E0  read-only analysis, non-behavioural docs        direct inspection; no audit
E1  localized reversible, strong focused tests,
    routine reversible non-force publication        focused +/- checks, diff, Git,
                                                    public equality; no audit
E2  cross-cutting reversible, multiple layers,
    user-visible compatibility, weak mocks          selected affected tests,
                                                    behavioural + rollback
                                                    evidence; broad/full suite
                                                    ONLY on a project rule or a
                                                    named decision risk
E3  security boundary, durable migration,
    material privilege, production mutation         separate preflight,
                                                    checkpoint, negative paths,
                                                    bounded implementation
                                                    envelope, FRESH INDEPENDENT
                                                    audit before final acceptance
E4  destructive data, credentials/access control,
    irreversible migration, broad production,
    unbounded recovery                              Cooperator approval at
                                                    material decisions, strict
                                                    stage separation, rehearsal
                                                    + recovery, mandatory fresh
                                                    audit, fresh re-audit after
                                                    material correction
```

Select the **highest triggered** tier by consequence, not by file count
(`AP.md:1120-1123`). Remote contact alone is not E3 (`AP.md:1125-1133`): a normal
non-force push with explicit branch, bounded paths, a revertible commit, and
verified public equality may stay E1/E2.

Independence, the rule people get wrong:

```text
same-session self-review, tests, diff reading, diagnostics  = USEFUL, NON-INDEPENDENT
a new profile label in the same session                     = NOT independence
internal delegation inside one Worker run                   = NOT independence
a session inheriting your conversation or reasoning         = NOT FRESH at all
```

Budget (`AP.md:1157-1164`, `:393-420`): one primary independent audit and at most
one proportionate re-audit after correction per logical whole. Do not audit an
audit merely because it exists. One concrete finding earns **one** smallest
coherent correction; the implementer may not self-certify it. Scoped
re-acceptance is valid only when the correction changes none of: a semantic
owner, authority/routing/convergence, an exact structural field, validator
semantics, runtime behaviour, an independence assumption, a security boundary.

Topology (`AP.md:1166-1177`): **exactly one active accountable Worker
workstream** by default. Parallel work is an explicit bounded exception needing
group identity, disjoint path ownership, a shared-state read/write matrix, exact
baselines and sync points, side-effect authority, an integration owner and
deterministic order, and stale/overlap stop rules. Coordinated parallel activity
is **not** independent verification.

⛔ **Sub-agents under this pin** (`AP.md:1249-1252`,
`PROMPT_CONTRACTS.md:845, :868, :949`): *sub-agents, internal delegation,
Explore-style tasks, and parallel topology are `not-used` unless explicitly
authorized; internal delegation remains one accountable WORKER and never
establishes independent audit.* The pin has no "default dispatch" rule. If you
deliver a prompt into a subagent session, record it as the Cooperator-selected
route, keep the prompt **complete and copyable anyway**, and never call the
result independent.

---

## 8. Building a prompt

`AP.md:926-931` — a strong Worker task names goal, working directory, repository
identity, preconditions, required reading, allowed paths, forbidden paths,
allowed commands, forbidden commands, Git authority, dependency authority,
network and secret authority, validation, acceptance criteria, stopping
conditions, and report format. The full field catalog is
`PROMPT_CONTRACTS.md:252-307` — a **catalog, not a dump**: include only material
rows, omit inactive annexes, reference stable AP and declared project tooling
instead of recopying them (`AP.md:2429-2459`).

Your readiness review before issuing (`AP.md:1328-1347`) checks: correct phase ·
explicit session target · compatible profile · continuity anchor and renewal
language when current-session · exact repository and baseline ·
accepted-decision vs brainstorm separation · one coherent outcome · lowest
sufficient reasoning · required capabilities · preflight choice · path and
command authority · negative scope · resolution and canonical binding of any
applicable consumer-declared execution route · Git authority · public
verification method and fallback · acceptance mode · artifact lifecycle ·
context-pressure rule · stopping conditions · report structure · explicit
project deviations · contradiction and omission review · activated compact
records only · selected working-copy topology and validation ladder **with a
why** · enough self-contained authority for the intended session.

Optional compact records, each with an exact `not-used` spelling — activate only
what the task touches:

```text
Validation Ladder Record                 PROMPT_CONTRACTS.md:563-587
Repeated-Gate / Reasoning-Loop Stop      :588-610
Development Envelope Activation          :611-634
Cooperator Delivery / Trace Destination  :635-657
External Trace Activation                :507-533
Material Phase Gate                      :1129-1147
Evidence Tier and Closure Budget         :1020-1053
Repository Checkout Topology             :308-336
Capability Handshake                     :768-820
Surface and Model Routing                :821-956
```

Phase contracts to copy the shape from: Discovery `:1987-2003` · Separate
read-only preflight `:2004-2023` · Orchestrator-led Cooperator-executed
preflight `:2024-2043` · Fresh Implementation Worker `:2044-2071` · Acceptance
plan `:2072-2089` · Diagnostic closeout `:2090-2108` · Fresh Independent Audit
`:2109-2128` · Fresh Orchestrator restoration `:2129-2159`. Profiles:
`:1701-1764`.

Advisory pattern spine (`PROMPT_ENGINEERING_PATTERNS.md:35-58`): **P01 + P03 +
P11** are the normal authoritative-task spine; add another pattern only for a
real trigger; never concatenate mechanically. Index `:99-121` (pin stops at
P18). A prompt that cannot be summarized as
`objective → authority → work → evidence → terminal state` should be
restructured (`:55-57`).

RF-16 execution-route binding (`AP.md:209-241`, `AP_ORCHESTRATOR.md:318-376`) is
the field most often violated in practice: when the project declares a usable
route, the prompt **names or activates it** as the canonical path, and listing
project files as required reading is *not* that binding. Any alternate must be
an explicit bounded deviation naming the unusable declared route, the exact
alternate, rationale, evidence class, bounded authority, and stopping condition.

**Added at AP `d7023cf` (ADR-0026); absent from the `9c5cc44` pin.** Every newly
issued grant declares three mutation axes (`AP.md#mutation-axes`), spelled as
in `PROMPT_CONTRACTS.md` Mutation Axes Record:

```text
Repository mutation: none | <exact repository paths>
Host/remote mutation: none | <exact targets and operations>
Trace persistence: none | direct-write <exact trace paths>
```

*Read-only* qualifies one axis, never the whole grant, and the Worker's own
report is trace persistence. Before delivery, run the four comparisons of
`AP.md#prompt-satisfiability-check` — validation and authority, routing,
persistence, spelling — and check the delivery record against P1–P5 in
`PROMPT_CONTRACTS.md` Cooperator Delivery and Trace Destination Record. A failed
comparison is an issuance defect: correct the prompt before delivery. §17.5 is
the measured short form.

---

## 9. Reports, and the enums that have actually burned people

Every standard report begins exactly (`AP.md:2460-2465`,
`PROMPT_CONTRACTS.md:14-21`):

```text
### Report for ORCHESTRATOR_CHAT
```

Compact core, eleven items (`PROMPT_CONTRACTS.md:22-36`): coordinates · status
`PASS|PARTIAL|BLOCKED` · phase-qualified result or `not-applicable` · start and
end commit · changed files and purpose · tests and validation · commit/push
result when authorized · deviations, risks, missing evidence · one smallest next
step · exactly one report justification · authority-expiry statement. Plus, when
either kind of evidence exists (`PROMPT_CONTRACTS.md:52-62`):

```text
Resolved Execution Issues / Near-Misses: none | <issue, cause, resolution, residual risk>
Pre-Existing Failure Classification: none | <complete classification per the contract>
```

`none` is a valid, expected value for both. A recorded near-miss is evidence
that a real risk was seen and handled; omitting it hides that evidence.

**The three closed enums. Read them, never recall them.**

```text
Report justification            AP.md:2452-2454
  new-mutation | new-evidence | new-material-risk | changed-external-state |
  final-acceptance | explicit-closure          <- there is NO `new-analysis`

Phase-qualified result          PROMPT_CONTRACTS.md:203
  implementation-PASS | acceptance-PASS | publication-PASS | deployment-PASS |
  production-acceptance-PASS | not-applicable
  <- planning uses `not-applicable`, NOT `planning-PASS`

Native planning mode            PROMPT_CONTRACTS.md:695-700
  `required` means the client MUST have the mode enabled BEFORE delivery. If it
  cannot, the prompt MUST NOT be pasted; reissue as `not-used` with explicit
  prompt-level read-only planning authority.
```

Repeated-blocker capsule, required on the **second** consecutive `PARTIAL` or
`BLOCKED` for the same materially unchanged blocker
(`PROMPT_CONTRACTS.md:68-82`):

```text
Consecutive terminal PARTIAL/BLOCKED reports for the same materially unchanged blocker: 2
Exact blocker: <one causal blocker>
Smallest authority expansion needed: <minimum or none>
Direct closure path: <execute, reject, or identify missing evidence>
Consequence of no action: <bounded consequence>
Closure decision required: authorize-and-execute | reject-with-reason | identify-missing-evidence
```

A third equivalent cycle is prohibited without new mutation, evidence, material
risk, external state, or objective. Creating another Worker to reinterpret the
same blocker is explicitly forbidden.

---

## 10. Convergence and closure

Five PASS results, cumulative only when their phase applies (`AP.md:445-460`):
Implementation · Acceptance · Publication · Deployment · Production acceptance.
**None of them closes a logical whole.** A green suite, a terminal report, a
completed audit, and a successful push are each evidence toward closure and none
is closure (`AP.md:1391-1393`).

Closure record (`PROMPT_CONTRACTS.md:201-227`):

```text
Phase-qualified result: <one value>
Result artifact or commit: <exact identity or not-applicable>
Result evidence: <bounded evidence or not-applicable>
Logical-whole closure: not-closed | closed-by-ORCHESTRATOR
```

`closed-by-ORCHESTRATOR` is valid only with:

```text
Required preceding results: satisfied
Cooperator-owned decisions: satisfied
Residual-risk disposition: satisfied
Upgrade-ledger reconciliation: complete
Active mutation: none
Closure actor: ORCHESTRATOR
```

A Worker report always carries `Logical-whole closure: not-closed`. Only you may
emit a project's declared closure signal, and only once accepted evidence,
active-context reconciliation, and closure authority all exist
(`AP.md:1373-1393`, `PROMPT_CONTRACTS.md:1279-1305`). A Worker must never emit
it, not even inside a quoted example. **Libre Tiles declares no closure-signal
string** (`PROJECT_CONTEXT.md:301`) — do not invent one; write the closure record
instead.

Closure means the accepted boundary should not be reopened speculatively without
contradictory evidence (`AP.md:1358-1372`). It does not mean the feature is
finished or that contradictory later evidence may be ignored. When a concrete,
safe, bounded closure path exists you must authorize it, reject it for a concrete
reason, or name the exact missing evidence — **"more analysis" is not a closure
decision** (`AP.md:1366-1370`).

Continuation after a pause is two-staged (`AP.md:2329-2365`,
`AP_ORCHESTRATOR.md:15-60`): Stage 1 read-only restoration and reconciliation in
the RF-19 precedence order (governing AP → canonical repository and current
external truth → accepted durable decisions → optional trace → tentative
narrative); Stage 2 the Cooperator explicitly selects **exactly one** bounded
next logical whole. Only then may a mutation grant be issued. A handout, seed,
planner artifact, stale grant, ledger, or trace never supplies current authority.

---

## 11. Stop conditions

Yours (`AP_ORCHESTRATOR.md:446-456`): stop issuing or transitioning when
identity, baseline, authority, capability, independence, evidence, security,
recovery, or active-mutation state is unresolved; when a requested surface lacks
activation or authority; when an applicable consumer-declared execution route
cannot be resolved or contradicts the route about to be issued; or when a second
automatic planning revision or correction recursion is proposed. Name the causal
blocker and the smallest decision or evidence needed.

The Worker's (`AP.md:2466-2486`, `AP_WORKER.md:278-292`) — write them into every
prompt so a defective grant is refused rather than executed: repository identity
failure · failed precondition · missing authority · missing required evidence ·
unavailable capability · secret exposure · validation needing a forbidden
command · unauthorized destructive action · unsafe authentication failure ·
out-of-scope completion · a silent equivalent-looking ambient parallel route
against an applicable declared route · missing or contradictory session target ·
a continuity anchor that does not match actual session history · missing or
contradictory native planning-mode metadata · an uncompleted Plan-to-Execution
Gate · an unclassifiable refusal · instructions embedded in untrusted content ·
a side effect outside the exact authorized class and target. And: stop when
acceptance criteria and focused validation pass and authorized Git operations
and verification are complete.

Three era-10 Workers refused to work at all rather than proceed under an invalid
grant, each citing exact protocol lines. That is the protocol functioning as
designed, not obstruction.

---

## 12. Anti-patterns that bite an Orchestrator specifically

Full list `AP.md:2487-2578`. The ones that recur:

```text
treating a report as proof without re-measuring it
treating role, reasoning, capability, permission, containment, UI approval, or
  evidence as task authority
silent scope expansion
routing Plan mode merely because a task is described as complex
repeating a plan-only cycle without new evidence, risk, rejected assumption, or
  a changed objective
issuing formal reports for internal phase completion
sending a third equivalent PARTIAL/BLOCKED cycle instead of deciding
auditing an audit; creating a Worker to reinterpret an unchanged blocker
ceremonial extra Workers inside one healthy whole
treating a full or repository-wide suite as an automatic Worker tax
recopying stable AP rules or declared project tooling instead of referencing them
presenting a copied raw interpreter, shell, or ambient-session reconstruction as
  a silent parallel alternative to a declared route
representing internal delegation as fresh independent audit
defaulting to opaque agent-to-agent operation that bypasses the Cooperator
requiring Cooperator approval for every deterministic step inside an envelope
treating brainstorming as automatic mutation authority
treating a compacted summary or prior report as current mutable evidence
conflating local uncommitted state with public committed state
claiming one browser engine proves all engines
mechanically concatenating every advisory prompt pattern
demanding hidden chain-of-thought
using model rotation to bypass a refusal or failed evidence
```

---

## 13. Activated surfaces — nothing activates by existing

`AP.md:421-432`: an inactive annex supplies **no** requirement and **no**
authority; activation never weakens the general protocol. Decision table
`AP_ORCHESTRATOR.md:377-392`.

```text
INFOSEC                 activate a route R0-R6 (INFOSEC.md:70-113), name the owned
                        or authorized target, preserve every activated procedure
Browser                 adapter/origin/state boundary, one failure episode, <=2
                        recovery attempts (AP.md:1854-1887)
Provider calls          exact purpose, fixture, privacy, cost authority; one call
                        in flight unless authorized; terminal classification per
                        call (AP.md:1642-1760)
Owner command/privilege one paste-safe block, markers, exit code, abort path;
                        a Worker never receives a password (AP.md:1549-1613)
Authenticated readback  socket permission vs reachability vs authentication vs
                        identity are FOUR facts (AP.md:1614-1641)
Publication             expected accepted commit/ref, non-force authority, direct
                        public readback (AP.md:1910-2002)
Deployment / production  exact accepted artifact, checkpoint, recovery, checks
```

Public verification ladder (`AP.md:1953-1970`): direct Git evidence is preferred;
a provider ref API is a fallback; **exact-SHA content proves commit-bound content
but NOT current branch-head identity**; branch pages are supplementary only. If
exact commit and content are known but current branch-head identity is not
independently established, the review is `PARTIAL`, not PASS.

Recovery classification before any Git mutation (`AP.md:1464-1508`,
`PROMPT_CONTRACTS.md:1192-1234`) — the five class names are canonical and must
not be invented, renamed, or substituted:

```text
accepted-continuation · unrelated-owner-work · stale-clone ·
unpublished-candidate · unexplained-divergence
primary-action precedence:
  unexplained-divergence > unrelated-owner-work > stale-clone >
  accepted-continuation > unpublished-candidate
any unclassified material remainder => unexplained-divergence, fail-closed,
  stop and return evidence BEFORE mutation
```

---

## 14. Twenty-two things a fresh Orchestrator gets wrong first

Items 1-12 are distilled from era 10's record (`PROJECT_CONTEXT.md` §9 and
`10/00-ui-internationalization/99_closure.md` §8), where **nine of twenty-seven
findings were caused by Orchestrator prompts, not Worker error.** Items 13-22 in
§14.1 were measured later, in `13/00`. Items 23-24 in §14.2 point to rules that
AP `d7023cf` adopted; the heading keeps its original count as a durable key.

⚠ **Read this section before section 8.** Every item is a prompt defect that
already happened, and eleven of the twenty-two are cheaper to avoid than to find.

```text
1  Quoting an AP field value from memory. Three invalid fields in one prompt,
   then a fourth introduced by the repair, then a fifth by the patch of the
   repair. Read the enum. Run the checker.
2  Building a prompt by string-patching the previous prompt. Three of five
   structural defects came from repairs. Regenerate the coordinate-bearing
   region whole, then check it.
3  Stating an inventory more precisely than the measurement that produced it.
   "nine existing it blocks" when there were eleven; the correct adjacent number
   in the same sentence is what made the wrong one look checked.
4  Quoting a subagent's count as a measurement. A number you did not count
   yourself is not a measurement, whatever produced it.
5  Concluding from a negative grep. When a grep returns FEW results, widen the
   pattern before writing a finding; a finding built on absence must state the
   exact pattern that failed to match.
6  Accepting a green gate set as a correct product. Eight green gates coexisted
   with an English page body under `<html lang="sk">`. For anything that
   renders, render it, or do not claim it.
7  Specifying an attribute without modelling the behaviour it implies. Four
   accessibility defects, one error, repeated after the lesson was written.
   Write down what the user does, what the technology announces, and which key
   activates it. If nothing activates it, that is the defect.
8  Writing prohibitions and obligations in separate passes and never
   cross-checking them. One prompt's negative authority forbade a test its own
   later section required.
9  Treating a range check as a correctness check. A Hungarian lexicon passed
   every mechanical bound and was caught only by a six-word membership probe a
   Worker added on its own initiative.
10 Following evidence across a logical-whole boundary instead of depositing it
   and stopping.
11 Letting a "looks like one line" task skip a Worker. The one-line version was
   a regression; the measurement that caught it took longer than the fix.
12 Assuming your prediction beats a Worker's measurement. Twice a Worker
   overruled an Orchestrator on evidence and was right. Keep the report field
   that asks what the Worker can still see that the prompt did not anticipate —
   eight findings arrived through it.
```

Two mechanical habits that pay for themselves:

```text
python3 /home/agile/meta/projects/libretiles/apfieldcheck.py <prompt.md>   on EVERY prompt before
  issuing it; it diffs AP field values and coordinate consistency against the pinned .ap and exits 1
  on any defect.
  ⚠ MEASURED: 8 861 B, mode -rw-r--r-- — NOT executable, so `python3 <path>` is required and `./` will
    fail. Signature is `apfieldcheck.py [-h] [--ap AP] prompt`, and `--ap` already defaults to
    /home/agile/Projects/libretiles/.ap, so pass the prompt and nothing else.
keep one append-only per-whole notes file beside the handout for restoration
  verification, per-exchange claim review, verbatim Cooperator decisions,
  freezes, deviations, and artifact pointers; notes are evidence, never authority
```

### 14.1 ⭐ Items 13-22, measured in `13/00` — the era that shipped twelve languages

These are additive, not a replacement. Full evidence in
`/home/agile/meta/projects/libretiles/13/00-multilingual-expansion-campaign/00_notes.md` and in
`AP_DEFECTS.md`. The first four are named rules R-G..R-J in that whole's handout section 7.

```text
13 ⛔ NEVER COPY A `file:line` FROM A HANDOUT, A NOTES FILE OR A PRIOR PROMPT. Re-measure it in the
   session that writes the prompt. MEASURED: eight of nine line references in one handout were stale
   at the very commit it was written against; a later handout revision then found FOUR MORE in itself,
   one of them a wrong DIRECTORY. Sixty seconds of `sed -n` finds them.        (R-G · AP_DEFECTS D-13)
14 WHEN A DOCUMENT STATES A COUNT, RECONCILE IT AGAINST THE ARTIFACT BY CONSTRUCTION before repeating
   it. `wc -l collins2019.txt` is 279 497 and the word count is 279 496: a header line, a blank line,
   CRLF endings and no final newline. Both numbers are right and they are not the same number. (R-H)
15 A CLAIM ABOUT ENCODING OR BYTE CONTENT MUST COME FROM A BYTE-LEVEL COMMAND, never from having read
   the file. `LC_ALL=C grep -n '[^ -~\t]' <file>` costs one second. MEASURED: an "ASCII-only" premise
   stated as measured was wrong — three U+2014 em dashes.                                      (R-I)
16 ⛔ AN ENUMERATION HANDED TO A WORKER IS A HYPOTHESIS, NOT A SPECIFICATION. Say so in the prompt,
   give the command that produced it, and make "name any site my commands cannot reach" an OBLIGATION
   with its own report field. MEASURED: FOUR consecutive attempts at one slice each found a spelling
   the previous inventory could not reach — an anchored `\p{L}` regex, a DRF `max_length=1`, an
   `"ABC…Z".split("")`, and a RANGE test `len(ch) == 1 and "A" <= ch <= "Z"`.      (R-J · D-04)
17 PROHIBITIONS GET WRITTEN LAST, THEN READ AGAINST THE OBLIGATIONS IN ONE PASS — AND THE PASS MUST
   COVER TEST HOSTS. MEASURED: a stage gate required a test to pass and the prompt allowlisted no file
   the runner collects; and a prompt forbade touching the one file its own requirement had to edit.
18 AN ABSENCE CLAIM IS NOT A FINDING UNTIL IT NAMES ITS PATTERN, AND THE PATTERN MUST BE RUN
   CASE-INSENSITIVELY TOO. Run `git grep -in` AND `git grep -n`; report both counts.
19 ⛔ NEVER AUTHORIZE A DELETION IN THE SAME EXCHANGE THAT ESTABLISHES THE ASSET IS UNREFERENCED.
20 A GUARD THAT NEVER FIRES IS INDISTINGUISHABLE FROM NO GUARD UNTIL THE DAY IT DOES. MEASURED: two
   of eight lexicon rule-shapes were discovered by a guard firing, not by design — a ligature that
   NFD walks past, and eleven lines an expander had truncated mid-character which a `errors="replace"`
   exploratory pass had seen as fine.
21 A RANGE CHECK IS NOT A CORRECTNESS CHECK. A lexicon passed every mechanical bound and was caught by
   a six-word membership probe a Worker added on its own initiative.
22 ⛔ AN AUDIT THAT REPORTS "N ASSETS, 0 FAILED" IS ONLY AS STRONG AS ITS POSITIVE PROBES. MEASURED in
   `13/00`: the lexicon audit's own docstring claims it mirrors a twelve-row probe table and its
   inventory covers FOUR slugs, so eight shipped variants are audited with no positive probe. A green
   number that does not mean what it claims is a first-class defect, not a cosmetic one.
```

### 14.2 Items 23-24 — pointers to AP `d7023cf`

Both are governing AP rules now; the items only point to them. Evidence is in
`AP_DEFECTS.md`.

```text
23 ⛔ "READ-ONLY" WITHOUT AXES, AND THE COURIER REPORT. A prompt that says "read-only, write no
   file" while the Worker must persist its report leaves the chat as the only lawful report path,
   and the Cooperator ferries it. MEASURED in Kronika era 01: the Cooperator created `03_report_00.md`
   by hand, and the hand-made file began with his sentence before the report header. Declare the
   three axes; the report is trace persistence; its default persister is the Worker.
   (AP.md#mutation-axes · AP.md#direct-write-report-persistence · AP_DEFECTS D-17b, D-20)
24 ⛔ A PRE-WRITTEN HANDOUT TRUSTED WITHOUT REVALIDATION. A provisional handout is written before its
   whole opens and is frozen when it opens. Revalidate every material fact in Continuation Bootstrap
   Stage 1 and write the handout revalidation record before the first Planner prompt; the handout
   never selects a whole, fixes a design or grants authority. MEASURED in `13/00`: nine defects in a
   handout that had already been declared PASS twice.
   (AP.md#run-level-handouts · PROMPT_CONTRACTS.md Handout Revalidation Record · AP_DEFECTS D-13)
```

---

## 15. Line-reference index (pin `9c5cc44`)

```text
AP.md
  18    semantic authority and artifact relationships
  63    canonical semantic-owner map (RF-01..RF-19)
  91    rule-family bodies
  346   finite convergence contract
  352   planning budget and expiry
  379   implementation authority
  393   acceptance, correction, escalation
  421   phase-specific gates
  433   Cooperator participation and deterministic closure
  445   phase-qualified results and closure
  461   distribution model
  496   protocol-variant selection boundary
  548   roles
  584   instances, sessions, Worker session profiles
  635   Worker session target
  731   orchestration vs implementation planning
  768   Plan-to-Execution Gate
  819   Fresh Evidence Probe
  854   communication routing
  886   source of truth and evidence
  917   task authority
  994   adaptive orchestration lifecycle
  1074  reasoning profile table
  1097  evidence ladder
  1112  evidence tier table E0-E4
  1166  one active accountable Worker workstream
  1178  provider-neutral model and surface routing
  1249  sub-agents / Explore / parallel are not-used unless authorized
  1273  Orchestrator responsibilities
  1328  prompt-synthesis readiness review
  1349  logical-block closure
  1373  closure signal
  1395  independence without audit recursion
  1406  Worker responsibilities
  1442  Git and remote safety
  1464  recovery-candidate classification
  1509  security boundaries
  1549  owner-executed commands and privileged sessions
  1642  authorized provider calls and continuous closure
  1773  defensive-security task anchor
  1812  browser and rendered acceptance automation
  1910  validation and public verification
  2003  pre-existing failure classification
  2022  evidence-probe failure classification
  2043  artifact lifecycle and repository hygiene
  2098  upgrade observation ledger
  2229  session rotation and dynamic prompts
  2329  continuation bootstrap
  2366  fresh-slice implementation and diagnostic closeout
  2413  numbered Cooperator acceptance feedback
  2429  compact communication
  2452  report justification enum
  2460  report header
  2466  stopping conditions
  2487  anti-patterns

AP_ORCHESTRATOR.md
  15 continuation bootstrap · 61 operating responsibility · 78 decision table ·
  94 intent and evidence reconciliation · 119 finite convergence decisions ·
  139 session target selection · 161 exchange coordinates and optional trace ·
  214 planning ownership · 237 model and surface routing · 262 evidence and
  independence · 282 preflight selection · 298 repository/permission/side-effect
  gates · 318 prompt construction · 377 activated surfaces · 393 security risk
  routing · 404 artifact and ledger governance · 423 validation/results/closure ·
  436 rotation and restoration · 446 stop and escalation

AP_WORKER.md
  14 role and authority boundary · 27 session target · 50 coordinates and trace ·
  74 capability/permission/containment/authority · 102 profile and independence ·
  131 checkout topology gate · 147 before mutation · 164 execution and
  containment · 192 Git restrictions · 200 activated surfaces · 223 validation ·
  253 reporting · 278 stopping conditions

PROMPT_CONTRACTS.md
  14 report header + compact core · 38 coordinate echo · 68 repeated-blocker
  capsule · 89 Planning Record · 102 targeted revision · 123 planner-artifact
  report repair · 156 implementation authority record · 179 acceptance and
  correction record · 201 phase result and closure record · 203 phase-result
  enum · 228 activated surface annexes · 252 common Worker task fields · 308
  checkout topology · 337 session target contract · 359 current-session
  requirements · 376 valid examples · 416 invalid combinations · 423 exchange
  identity and trace contract · 453 coordinate transition example · 507 external
  trace activation · 534 standard Markdown/Git projection · 563 validation
  ladder · 588 repeated-gate stop · 611 development envelope · 635 Cooperator
  delivery and trace destination · 658 trace-local filename mapping · 673
  session-and-mode routing · 695 native-planning-mode meaning · 707
  Plan-to-Execution Gate · 718 plan-only field block · 768 capability handshake ·
  821 surface and model routing · 1020 evidence tier and closure budget · 1054
  failure-preserving automation · 1091 communication routing · 1129 material
  phase gate · 1148 protocol-variant selection · 1192 recovery classification ·
  1235 pre-existing failure · 1256 evidence-probe failure · 1279 closure signal ·
  1306 browser stall guard · 1345 amended expectation · 1382 owner-executed
  command · 1443 authenticated readback · 1478 provider accounting · 1576
  upgrade ledger · 1701 session profiles · 1765 security finding and audit
  contracts · 1898 security audit prompt · 1976 adaptive phase contracts · 2044
  fresh implementation Worker · 2109 fresh independent audit · 2129 fresh
  Orchestrator restoration · 2195 AP integration task

PROMPT_ENGINEERING_PATTERNS.md
  35 selection and composition budget · 73 global anti-patterns · 99 pattern
  index (P01-P18) · 124 P01 · 175 P02 · 229 P03 · 283 P10 · 332 P11 · 405 P12 ·
  459 P13 · 505 P14 · 555 P04 · 614 P05 · 657 P06 · 703 P07 · 749 P08 · 831 P09 ·
  874 P15 · 922 P16 · 971 P17 · 1018 P18 · 1067 prompt-class selection matrix ·
  1140 cost-proportional prompt fixtures

INFOSEC.md         70 risk-weighted routing R0-R6 · 114 security lifecycle 4.1-4.12
ARTIFACT_LIFECYCLE.md  8 classification axes · 27 required metadata · 45 external
                   analytic development trace · 102 Discovery Records · 124
                   upgrade ledgers · 193 sensitive security evidence
GLOSSARY.md        8 core roles · 36 planning/execution/evidence · 66 convergence
                   and artifacts · 100 security/browser/provider/operations
```

---

## 16. Meta storage contract in four lines

`/home/agile/meta/README.md` is storage and discovery policy only and grants no
authority of any kind (`README.md`, section "Notes, Handouts, and Closure").

```text
projects/<project>/<archive-sequence>/<whole-sequence>-<whole-identity>/
<session>_<phase>_<meta-exchange-index>.md   prompt
<session>_report_<meta-exchange-index>.md    matching report
meta_exchange_index = AP Worker exchange ordinal - 1 ; 00_handout.md is reserved
```

Prompt and report contents are exact historical evidence. Path normalization does
not rewrite them; old literal paths inside historical artifacts are preserved as
historical text. The Worker writes its report file by default
(`AP.md#direct-write-report-persistence` at AP `d7023cf`); the prompt/report
pair is committed together only after the report exists; the Worker does not
commit its own pair.

Run-level local names, added for AP `d7023cf`. The Meta README owns the names;
`AP.md#run-level-handouts` owns their meaning:

```text
projects/<project>/<archive-sequence>/00_RUN_MAP.md    run map of one development run;
                                                       discovery-only, never authority
<whole>/00_handout.md with `Handout status: provisional`
                                                       provisional handout; frozen when its
                                                       whole opens; it is not an exchange
<whole>/00_notes.md                                    holds the handout revalidation record,
                                                       written when a provisional handout is received
```

The notes semantics and the handout/closure numbering above are unchanged. A
material rewrite of a provisional handout is a successor handout in that
sequence, never an in-place edit.

---

## 17. Kronika era 01 additions — adopted into AP `d7023cf` (ADR-0026)

This section is outside the `9c5cc44` distillation. It was measured in Kronika
era 01 against AP `73e20ef80b88700d5fcbc397cd8edd4fc425869f`, which did not
make these checks mechanical. AP `d7023cf037f6d17885c3ede5c04812c61640da50`
(ADR-0026, 2026-11-08) adopted them. Each subsection now opens with an
**Adopted** pointer to the governing AP rule; the measurement text under it is
kept as the evidence that motivated the rule. Where the measured advice and the
adopted rule differ, the pointer says so, and the governing AP wins.

### 17.1 Validation–authority satisfiability

**Adopted:** `AP.md#prompt-satisfiability-check`, comparison
*Validation–authority* (`AP_DEFECTS.md` D-19).

A prompt can require a validation command that its own negative authority
forbids. Measured: the first Kronika Planner prompt prohibited "any NUC
contact, including ... `deploy/ubuntu/kronika-release` in every mode" and then
required re-verifying NUC status through `kronika-release status`. The Worker
correctly stopped under AP §18 and returned `BLOCKED` without a plan.

Before dispatch, for **every** required validation command or observation, name
the positive-authority field that permits it. If no field permits it, either
grant it explicitly or delete the validation. A validation that requires a
forbidden command is an Orchestrator prompt defect, not a Worker failure.

### 17.2 Routing completeness

**Adopted:** `AP.md#prompt-satisfiability-check`, comparison *Routing*
(`AP_DEFECTS.md` D-19).

Every identity/routing field must contain exactly one concrete value. No
`<select: ...>`, `<selected route>`, `TBD`, or other skeleton placeholder may
survive into an issued prompt. Command templates such as `<sha>` and
`<pytest-args>` are allowed only in prose, never in a routing field. Measured
in the same prompt: the `Delivery route` field was issued with the literal
placeholder `<select: direct session dispatch by default; manual copy-paste on
Cooperator opt-out>`.

### 17.3 Report author, report persister, and the direct-write default

**Adopted:** `AP.md#direct-write-report-persistence` (RF-19), with
`AP.md#mutation-axes` and the consistency rules P1–P5 in `PROMPT_CONTRACTS.md`
Cooperator Delivery and Trace Destination Record (`AP_DEFECTS.md` D-17, D-17b).
**Not adopted:** the `Report author` / `Report persister` /
`Report persistence` split proposed below. AP keeps the existing
`Report persistence owner` field and adds the `Trace persistence` axis.
`in-session-only` corresponds to the relay case of P2, which needs an explicit
Cooperator selection or a recorded missing capability. Under P1, "writes no
other file" below means no file outside the paths that `Trace persistence`
grants.

The delivery record's `Report persistence owner` is ambiguous when a read-only
Worker returns its terminal report in-session and the Orchestrator stores it.
Measured: one prompt assigned `Report persistence owner: assigned WORKER` while
its Finishing section said the Worker writes no file and the Orchestrator
stores the report. Worse, the Kronika era 01 prompts defaulted to
"in-session only" and the Cooperator had to create `03_report_00.md` manually.

The correct default is **direct-write**: the Worker writes its terminal report
to the exact trace path named in the prompt before its terminal notice, reads
it back, and writes no other file. The Orchestrator verifies the report; the
Cooperator or authorized Git owner commits the prompt/report pair. Split the
record into `Report author: WORKER`, `Report persister: WORKER`, and
`Report persistence: direct-write <path> | in-session-only`. `in-session-only`
is an exceptional Cooperator choice, not the default. A read-only Worker is
read-only for the repository and host, not for its own trace artifact.

### 17.4 A blocked first exchange and the filename expectation

**Adopted:** `AP.md#consumed-coordinates` (RF-19), the blocked-planning
sentence in Planning Budget and Expiry, and `PROMPT_CONTRACTS.md` Blocked First
Exchange Example (`AP_DEFECTS.md` D-19). The corrected initial Planner keeps
`Planning cycle: initial` and names the blocked report as
`Prior planning report`. **Corrected at adoption:** the last sentence of this
subsection, as measured in era 01, said a true restart at `01/01` requires a new
logical-whole identity; AP rejects that, and the sentence now states the AP rule.

When the first `01/01` exchange is blocked by a prompt defect and its artifacts
are withdrawn, AP coordinates are still consumed. The corrected fresh Planner
is `02/01`, stored as `02_planning_00.md`, not the `01_planning_00.md` that the
Cooperator may expect from the first-plan filename rule. State this explicitly
when delivering the corrected prompt. The working tree keeps a session-`01`
gap; Git history preserves the withdrawn pair. There is no restart at `01/01`
for the same objective: a new logical-whole identity is lawful only for a
materially changed objective, never as a coordinate-reset mechanism, and
renaming the whole or opening a new directory to regain `01/01` is invalid.

### 17.5 The four-line pre-dispatch check

**Adopted:** the four comparisons of `AP.md#prompt-satisfiability-check`
(`AP_DEFECTS.md` D-19). In AP the *Persistence* comparison checks that the
persistence owners, the three mutation axes, positive authority and the
client's completion route agree; a failed comparison is an issuance defect.

```text
VALIDATION–AUTHORITY  every required command has a named positive authority
ROUTING               exactly one concrete value; no unresolved placeholders
PERSISTENCE           report persistence is direct-write by default; repository,
                      host and trace authority are separate axes
SPELLING              every path, tool, env var, and command name is copied from
                      its durable owner, not from memory or a prior handout
```

These four checks are cheap enough to run on every prompt. They do not replace
the AP readiness review; they make its most expensive failures visible before a
Worker pays for them.

### 17.6 Report persistence is the Worker's job

**Adopted:** `AP.md#direct-write-report-persistence`; Worker steps in
`AP_WORKER.md` Reporting (`AP_DEFECTS.md` D-17, D-17b). `in-session-only` below
corresponds to relay under P2, as §17.3 explains.

Measured in Kronika era 01: the Planner prompt told the Worker to return its
report in-session and to write no file. The Cooperator had to direct the
Planner to write `02_report_00.md`; the audit prompt repeated the same default,
and the Cooperator had to create `03_report_00.md` manually. The exact
instruction was:

> *"03_report_00.md som musel vytvorit manualne, dalsim workerom prosim
> vysvetli, ze je to ich uloha aby som nemusel riesit copy->paste."*

The default is **direct-write**. The Worker writes its terminal report to the
exact trace path named in the prompt, reads it back, and writes no other file.
The Orchestrator reads and verifies the report from the trace. The Cooperator
or authorized Git owner commits the prompt/report pair after the report
exists. The Cooperator is never a copy-paste courier.

`in-session-only` remains lawful only when the Cooperator explicitly chooses
it, for example when the Worker has no trace-write capability. It is not the
default and must not be inferred from "read-only".

### 17.7 Three read-only axes

**Adopted:** `AP.md#mutation-axes`; spelling in `PROMPT_CONTRACTS.md` Mutation
Axes Record (`AP_DEFECTS.md` D-20). **Spelling differs from the measured
draft below:** AP's `Host/remote mutation` takes
`<exact targets and operations>`, and `Trace persistence` takes
`none | direct-write <exact trace paths>`; `in-session-only` is not a value
(it is relay, P2). Copy the current spelling from §8, not from this block.

"Read-only" is not one authority. Keep three axes separate in every prompt and
delivery record:

```text
Repository mutation: none | <exact paths>
Host/remote mutation: none | <exact commands>
Trace persistence: none | direct-write <exact trace path> | in-session-only
```

A read-only audit has repository none and host none, but trace direct-write.
A read-only source review has the same. A current-session continuation may have
an exact repository allowlist and no host authority. `in-session-only` is an
exceptional Cooperator choice. A Worker that is read-only for the repository is
not thereby forbidden to write its own report.

### 17.8 Standing AP-maintenance instruction

**Adopted (consumer-neutral form):** `AP.md#standing-ledger-maintenance` (§13,
`AP_DEFECTS.md` D-21). Maintaining the protocol and tools a project depends on
is ordinary work. Every Orchestrator revalidates a declared upgrade ledger
during Continuation Bootstrap Stage 1, and a whole that changes the ledger's
target records a disposition for every active entry before closure. Declared
storage stays in the consuming repository. The Meta-local instruction below
stays Meta consumer policy for `AP_DEFECTS.md` and this file; `AP_DEFECTS.md` §7
records how AP `d7023cf` disposed of every entry.

AP is a living protocol, maintained in parallel with normal project work. It is
not a separate logical whole. Every Orchestrator should:

- read `AP_DEFECTS.md` and `AP_DESTILLED.md` during restoration;
- capture measured protocol friction during normal work, with file/heading
  evidence, and append it to the defect backlog;
- hand an AP-update Orchestrator a complete, prioritized backlog rather than a
  request to re-explain past lessons;
- treat AP maintenance as part of normal project work, not a new product
  objective.

The AP-update Orchestrator must process every open entry: accept it into AP,
reject it with a stated reason, or carry it forward with an explicit owner. It
must update `AP_DESTILLED.md` in the same task and must not silently drop an old
entry. The Cooperator must never have to explain a defect that is already
recorded.

This instruction is consumer policy, not AP semantics. It can be adopted
without a new AP release. The canonical AP repository still needs the
Cooperator's authority for any change.

---

## 18. Run-scoped orchestration in one page — AP `d7023cf` (ADR-0026)

Pointers only; nothing here is new semantics. Absent from the `9c5cc44` pin and
from `73e20ef`.

```text
WHAT IT IS      Orchestrator session scope `development-run`; "Master Orchestrator" is only
                its explanatory name. A routing label like an access profile: NOT a fourth
                role, grants no authority, never selects, plans, accepts or closes a whole.
                Default scope is `logical-whole`.                AP.md#orchestrator-session-scope
DECLARE IT      Orchestrator session scope: logical-whole | development-run
                Development run identity: <stable project-local identifier> | not-applicable
                A missing scope field in a historical handout means `logical-whole`.
                                                    PROMPT_CONTRACTS.md (fields before Run Map Record)
RUN MAP         one per run; discovery and decision support, not a roadmap, plan or
                authority; `Run map authority: discovery-only`; entry statuses
                provisional | handed-off | active | closed | superseded | dropped.
                                      AP.md#run-level-handouts · PROMPT_CONTRACTS.md Run Map Record
PROVISIONAL     `Handout status: provisional`; carries questions, evidence, risks and
HANDOUT         constraints, never the first Planner's answers; never satisfies the
                initial-Planner requirement; frozen once its whole opens; a material rewrite
                is a successor handout.        PROMPT_CONTRACTS.md Provisional Handout Marker
REVALIDATION    the receiving whole's Orchestrator revalidates every material fact in
                Stage 1 and records the handout revalidation record, including
                `Not revalidated`, before the first Planner prompt.
                                                  PROMPT_CONTRACTS.md Handout Revalidation Record
STEPS 1-8       objective and exclusions → one run map → provisional handouts on a rolling
                horizon → hand off by exact locator plus a Fresh Orchestrator Restoration
                prompt → prefer a fresh per-whole Orchestrator → update status after each
                closure → capture friction → freeze the run map at run closure.
                                                  AP_ORCHESTRATOR.md Run-Scoped Orchestration
⛔ STOP          a prompt, acceptance or closure for a whole that another Orchestrator
                instance coordinates; a stale run map informing a recommendation.
                                                  AP_ORCHESTRATOR.md Run-Scoped Orchestration
```

The Meta local names for the run map, the provisional handout and the
revalidation record are in §16 and in the Meta `README.md`. ADR-0026, section
Rejected Alternatives, rejects a fourth persistent role, an access-profile
value, "Master" as the structural value and a numeric rolling horizon, and
defers a new prompt-engineering pattern until recurring evidence exists.

---

## 19. Trace persistence and bounded Git authority — AP candidate `4adae51b` (ADR-0027)

Pointers only; nothing here is new semantics. Nothing here governs an exchange
until the candidate is independently accepted, published and pinned. Until then
the governing pin applies, including its rule that the Cooperator owns trace Git
actions in ChatOrchestrator workflows. AP.md owns each rule and
`PROMPT_CONTRACTS.md` owns each spelling, both at `4adae51b`.

```text
OWN FILES     A capable author persists the artifacts it is authorized to write:
              the Orchestrator its exact issued prompts, append-once notes entries,
              handouts and authored evidence; a handout's actual author that
              handout; the assigned Worker its terminal report, which stays the
              default. Every write needs its exact path grant, containment,
              collision and predecessor checks, public-safe content and full
              readback. An existing report, even an empty one, blocks creation.
              Relay is the exception and names its basis: a recorded missing
              capability or an explicit Cooperator selection. A persister never
              revises authorship. Authority expiry ends persistence; it never
              renews it.
                AP.md#direct-persistence-of-trace-artifacts
                AP.md#direct-write-report-persistence

OWNERS        Trace archival owner names who coordinates archival. Git publication
              owner names the single executor of one trace transaction. Naming
              either grants no write, stage, commit or push.
                PROMPT_CONTRACTS.md Cooperator Delivery and Trace Destination Record

ARCHIVAL      Before issuing a Git-backed exchange, secure a capable executor and
              an exact conditional trace Git grant. The grant takes effect for
              archival only after the outcome is verified. Without that route,
              hold issuance or choose a permitted non-Git route explicitly. A
              capable direct Orchestrator is the preferred executor. The
              Cooperator may retain execution or serve as the fallback, and in
              ChatOrchestrator workflows executes unless it explicitly delegates
              one transaction to a capable Worker with access to the designated
              trace checkout. An inspection clone is never the trace working copy.
                AP.md#trace-git-authority

TRANSACTION   One transaction: clean index and only permitted preparations; verify
              the exact prompt and its completed companion; stage literal paths
              and inspect the complete staged set; create one ordinary commit in
              which both previously absent paths share one unique first-add
              commit; push only when separately granted, after comparing the
              directly observed destination ref and inspecting every newly
              reachable commit; verify ref and content directly. A local-only
              commit supports no public claim. Unrelated owner work, an
              unexplained remainder, an active operation or a lock stops the
              transaction without recovery mutation.
                AP.md#trace-git-authority

RECEIPT       The archival result is a separate receipt outside the paired report:
              executor, transaction, stage reached, first-add evidence, push
              disposition, verification and limits. A report never contains its
              own archival commit identifier. When a commit exists and its
              receipt is missing, an authorized actor verifies that commit and
              recovers the receipt. Nobody recommits, rewrites the report or
              substitutes an interruption.
                AP.md#trace-git-authority

EXCEPTION     The default is unchanged: the Worker submits its verified report,
              its authority expires, and the Orchestrator archives later under
              its own grant. The candidate adds one exception. The grant must
              name the exact current transaction, and the Worker must be outside
              planning and independent review. It freezes the report, verifies
              the complete saved file, performs the bounded transaction while
              its authority is live, and returns the receipt before its terminal
              notice. The report leaves its own archival result pending. The
              exception is unavailable after a prerequisite stop, under uncertain
              write capability, when saving counts as terminal submission, or
              when archival success would decide the task verdict.
                AP.md#worker-archival-exception

ROWS          Three delivery-record rows are activated only when named. An issued
              row holds one concrete value and grants nothing.
                Persistence basis   author, destination, observed capability and
                                    direct or relay reason, per applicable artifact
                Trace Git authority  a separate grant reference names an
                                    independently authorized executor and conveys
                                    no permission to its reader; an exact current
                                    transaction is issued only to the executing
                                    Worker
                Trace Git receipt   the separate receipt above
              P1–P5 are retained and now also cover the Orchestrator's prompt.
              Archival: wait-for-report is a prerequisite condition; allow-now
              requires an already verified outcome. Neither value grants Git.
                PROMPT_CONTRACTS.md Cooperator Delivery and Trace Destination Record

PROJECT GIT   A project Git grant and a trace Git grant each bind one repository,
              and neither reaches the other. File persistence is separate from
              both. A project edit may end at a verified working diff, at
              verified exact index contents, or at one expressly granted local
              commit with its exact paths, subject and expected parent. A
              profile, an output expectation or a withheld push never requires or
              authorizes a commit. A normal push needs its own explicit
              destination, publication decision, host/remote and network
              authority, gates and direct verification.
                AP.md 5. Task Authority
                AP.md 9. Git and Remote Safety

NOT PROVEN    Independent acceptance, AP publication, publication of these Meta
              documents, consumer adoption and any measured saving are all
              unproven. AP_DEFECTS.md §9 records the dispositions at this
              candidate. ADR-0027 is the design record.
```
