# AP_DEFECTS.md — measured defects of the Analytic Programming protocol

Artifact class: **defect report against the protocol itself. Evidence and analysis, not
authority.** It grants nothing. It exists to be consumed by a protocol-update task that fixes
`AP.md` and its projections.

```text
Written           2026-09-04 09:55, twelve defects (D-01..D-12)
Revised           2026-09-04, same day, same session, twice, after things the first writing could
                  not have seen. (a) The C1a fresh independent acceptance returned at 10:51.
                  (b) Revision 3 of this whole's continuation handout found NINE DEFECTS IN ITSELF.
                  (c) A final verification pass over that handout's sections 2, 4 and 7 found a FALSE
                  ABSENCE CLAIM about production code and a stale product doc.
                  ⇒ FOUR NEW DEFECTS — D-13 · D-14 · D-15 · D-16 — one sharpening, D-03b, and a
                  SECOND WITNESS for D-01 and D-04 from a Worker that was never told the rule it
                  honoured. One correction was made INSIDE the original twelve: D-08's Danish
                  evidence described the code from memory and the code says something more precise.
                  ⛔ Nothing else in D-01..D-12 was rewritten. They were true when written and the
                  archive keeps them as they were (AP.md:322-336).
Revised           2026-11-08, D-17b, D-19, D-20 and D-21 added by the ORCHESTRATOR of
                  Kronika era 01, from a different consumer and AP pin
                  (73e20ef80b88700d5fcbc397cd8edd4fc425869f).
                  The original eighteen entries are unchanged; the new entries are
                  measured additions, not rewrites of the Libre Tiles evidence.
Revised           2026-11-08, after AP d7023cf037f6d17885c3ede5c04812c61640da50 (ADR-0026)
                  was published: the §0.0 restart sentence was corrected and §7, the
                  disposition record of every entry, was appended. The D-01..D-21, D-03b
                  and D-17b bodies are unchanged.
Revised           2026-12-21, D-22 and D-23 added by the ORCHESTRATOR of Ada Accumulation
                  (`ada-accumulation-ap-bootstrap`) from AP pin
                  d7023cf037f6d17885c3ede5c04812c61640da50 and the direct Meta trace
                  implementation of that bootstrap. The earlier entries and §7
                  disposition are unchanged.
Defect count      TWENTY-THREE, plus D-03b and D-17b.
Written by        the ORCHESTRATOR of Libre Tiles logical wholes 13/00 and 15/00
Governing AP pin  9c5cc44f8b6c92dd56ad2427d13223d7d59c5656   (.ap gitlink of /home/agile/Projects/libretiles)
Evidence scope    Measured inside Libre Tiles logical wholes 13/00 and 15/00;
                  D-17b, D-19, D-20 and D-21 measured inside Kronika era 01
                  (2026-11-07..08), AP pin 73e20ef. D-22 and D-23 measured in
                  Ada Accumulation `ada-accumulation-ap-bootstrap`
                  (2026-12-20..21), AP pin d7023cf.
Consumer          a future Orchestrator or Cooperator running an AP protocol-update task
Retention         until each defect is either fixed in AP or explicitly rejected with a reason
Cleanup owner     the COOPERATOR
```

## 0.0 Standing instruction to every Orchestrator

This section is addressed to every Orchestrator that restores an AP-integrated
project. It is a governance instruction for the **consumer** of this file, not
a new AP rule and not task authority.

**AP is a living protocol, maintained in parallel with normal project work.**
Protocol maintenance is not a separate logical whole and does not need a new
product objective. Every Orchestrator is expected to:

1. read `AP_DEFECTS.md` and `AP_DESTILLED.md` during restoration, before the
   first exchange of a logical whole;
2. capture measured protocol friction during normal work, with file/heading
   evidence, and append it here rather than losing it in chat;
3. keep the distinction between protocol evidence and task authority: this
   file never grants a Worker, a deployment, or a product change;
4. hand an AP-update Orchestrator a complete, prioritized backlog, not a
   request to re-explain past lessons.

**The AP-update Orchestrator must process every open entry.** For each entry:
accept it into AP, reject it with a stated reason, or carry it forward with an
explicit owner. It must update `AP_DESTILLED.md` in the same task and must not
silently drop an entry because it is old. The Cooperator must never have to
explain a defect that is already recorded here.

**The report-persistence rule is mandatory in every AP update.** The Worker
writes its own terminal report to the exact trace path named in the prompt
before its terminal notice. The Orchestrator reads the report from the trace;
the Cooperator is never a copy-paste courier. This is D-17, D-17b, and D-20.
A prompt that says "report in session only" is an exceptional Cooperator
choice, not the default.

**The trace-repository autonomy rule (D-22/D-23).** When an external trace is
activated, the Orchestrator and assigned Workers should be the normal direct
persisters of trace artifacts and, under an exact trace-repository Git grant,
of their paired archival. The Cooperator should not be a file or Git courier by
default. File persistence and trace Git archival remain separate, bounded
authorities; neither grants project repository publication, deployment,
credentials, or standing authority. Until this is adopted into AP, record the
exact file and trace Git grants in each delivery record and record any
intentional Cooperator courier choice.

**The prompt-satisfiability check is mandatory in every prompt.** D-19 names
the four comparisons: validation versus positive authority, routing completeness,
persistence authority, and durable spelling. A validation command that the
prompt's own negative authority forbids is a prompt defect, not a Worker
failure.

**The blocked-first-exchange rule is part of the trace contract.** When a first
`01/01` exchange is blocked by a prompt defect and its artifacts are withdrawn,
the coordinates are still consumed. The next fresh session is `02/01`; the
Cooperator may expect `01_planning_00.md` and must be told why the file is
`02_planning_00.md`. A new logical-whole identity is lawful only for a
materially changed objective; it is not a coordinate-reset mechanism, and
renaming a whole to regain `01/01` for the same objective is invalid
(`AP.md#consumed-coordinates` at AP `d7023cf`; corrected 2026-11-08).

Read `AP_DESTILLED.md` for the operating shape and this file for the measured
cost of not following it. The governing AP remains the only semantic authority.

## 0. How to use this file without reading the Meta archive

⛔ **Do not read `/home/agile/meta` to verify this.** It is tens of thousands of lines. Every
claim below cites its evidence by `file:line`, and the citations are all inside **one directory**:

```text
/home/agile/meta/projects/libretiles/13/00-multilingual-expansion-campaign/
    00_notes.md                the Orchestrator decision record. Every prompt defect I caused is
                               written up there with its measurement. This is the primary evidence.
                               ⭐ §32 · §32.1 · §32.2 are the acceptance; §33 is D-14's evidence;
                               §34 · §34.1 are D-13's, and they are the most self-incriminating
                               section in the archive.
    03_report_00.md            Worker BLOCKED report — four prompt defects, zero mutation
    04_report_00.md            Worker BLOCKED report — a forced logical contradiction
    05_report_00.md            Worker PASS report — two more guard spellings my inventory missed
    06_report_00.md            ⭐ NEW. The FRESH INDEPENDENT acceptance of the E3 slice. Its
                               :293-315 required field is D-01's and D-04's second witness, and its
                               :330-333 context-pressure note is D-02 and D-09 charging me for my
                               own prompt.
    92_c1_design.md            an Orchestrator-direct design record, written instead of a planner
    93_orchestrator-handout.md ⭐ NEW as evidence rather than as output: its §0b, §6.0 and §9
                               `coordinate review` row exist because of D-13, and are the shape of
                               D-13's and D-15's proposed fix already in use.
```

⚠ **Staleness rule, inherited from `AP_DESTILLED.md:62-65` and it applies to this file too.** Before
trusting a line number here, check that `00_notes.md` still contains the quoted heading text.
**Headings are the durable key; line numbers are not.** Every citation below therefore names the
heading, not only the number.

## 1. Where this came from, and the one word that changed it

The Cooperator's instruction on 2026-09-03, mid-session, after two exchanges had produced a great
deal of protocol ceremony and no product:

> *Na trivialne ulohy nepotrebujes Workerov, si Agent Orchestrator a mas write pristup … vela vela
> vela zbytocnych tokenov. **Chceme uderny vyvoj.***

**Measured effect of that one word.** Before it, in this same whole: two exchanges, each a full
Worker session, each reading ~145 KB of protocol, each running the complete eight-gate ladder,
producing **five documentation lines and two tests**. After it: **eight new playable languages
committed directly by the Orchestrator**, each with a reproducible pinned build, a licence read
before a byte was written, and byte-exact `--check` reproduction —
`00_notes.md` sections 13 through 25.

⇒ That contrast is the source of most of what follows. **The protocol was not wrong about rigor. It
was wrong about cost.**

---

## 2. The defect index

```text
⭐ IF YOU READ FOUR   D-01 (make the Worker critique your prompt) · D-09 (price cost, not only rigor)
                     · D-13 (verify the handout you hand on) · D-14 (a one-word reply never selects
                     a scope). Those four cost almost nothing and they caused, or would have
                     prevented, everything expensive in this whole.

⭐ FOR THE NEXT AP UPDATE, READ FIVE MORE
   §0.0 standing instruction · D-17b (the Worker writes the report; the Cooperator is never a
   courier) · D-19 (prompt satisfiability) · D-20 (repository, host and trace are three different
   "read-only" axes) · D-21 (AP maintenance is a standing Orchestrator duty, not a separate whole).

D-01  the Worker never critiques the Orchestrator — AP's most productive mechanism is not in AP
D-02  report volume is unbounded and unpriced
D-03  a project rule can turn AP's own anti-pattern into a mandatory tax
D-04  the Orchestrator is asked to self-check for omissions it structurally cannot see
D-05  the three-role model cannot name what an executing Orchestrator is
D-06  sub-agents are prohibited-by-default, which is backwards for everything except independence
D-07  no per-role reading floor, so the safe default is "read the whole protocol"
D-08  the name and ceremony of "Analytic Programming" bias toward analysis as the deliverable
D-09  rigor is selected by consequence; COST is never selected at all
D-10  independence is binary, so the only way to get any is the most expensive one
D-11  a prompt defect has no in-band repair — the only remedies are block or reissue
D-12  the evidence tier drives validation but not report shape, so E1 work files E3-shaped reports
D-13  a PROMPT gets a twenty-two-check readiness review; the HANDOUT it is derived from gets none
D-14  a terse Cooperator affirmation has no authority contract, so `Pokracuj` can start a scope
D-15  several handouts per whole are lawful, and there is no naming or precedence rule for them
D-16  one tier is selected per EXCHANGE, so the cheap half of a mixed grant is paid at the E3 rate
D-17  the human courier trap — forcing the Cooperator to manually copy-paste reports between files and chats
D-17b second witness, Kronika era 01: the trap recurred because the fix was never adopted
D-18  sunk-cost dev-data preservation — over-engineering complex backward shims for unneeded alpha/dev data
D-19  prompt readiness has no mechanical satisfiability or completeness gate — a prompt can
      require a command its own negative authority forbids, or carry an unresolved routing
      placeholder, and still be issued as authoritative
D-20  "read-only" conflates repository, host, and trace authority; a read-only Worker is still
      required to write its terminal report to the trace
D-21  AP maintenance has no standing owner or bootstrap instruction; the defect backlog is
      optional, so the same lesson is re-explained across projects
D-22  trace persistence stops at the report file; Orchestrator prompts, notes, handouts,
      revalidation, closure and acceptance artifacts still have no direct-persistence default
D-23  trace Git archival and bounded Worker Git autonomy have no default lane separate from
      project publication; trace repositories drift and the Cooperator remains a Git courier
```

⚠ **My intuition about which of these matter most**, stated plainly and separately from the
evidence, because the Cooperator asked for it:

```text
BIGGEST      D-01. Everything good in this session came through a report field AP does not require.
             If exactly one thing is fixed, fix this one.
SECOND       D-09 with D-02 and D-12. They are one defect wearing three faces: AP prices rigor and
             never prices anything else, so the ceremony grows without limit and nobody is wrong.
THIRD        D-04 with D-11. Three consecutive exchanges failed on MY enumeration, and AP's only
             answer was "the Orchestrator should have reviewed its own omissions". That is not a
             mechanism, it is a wish.
UNDERRATED   D-05. The naming problem looks cosmetic and is not: because AP has no word for an
             executing Orchestrator, the project had to invent a local grant with a permanent
             evidence penalty, and two different informal names now compete for it.
ADDED LATER  D-13, and I would now put it THIRD, above D-04/D-11. Everything AP verifies, it verifies
             on the way DOWN — prompt, work, report. Nothing verifies the artifact a successor
             inherits, and that artifact is where a whole session's measurements are compressed by
             the one participant who can no longer be cross-examined. I found nine defects in my own
             handout on a third reading. ⛔ The first two readings had already declared it PASS.
```

---

## D-01 · The Worker never critiques the Orchestrator, and AP's most productive mechanism is not in AP

### The defect

AP models the Worker as an executor that returns evidence and stops. `AP.md:80-81`: *"executes ONE
bounded task under ONE complete prompt, validates, returns evidence, stops."* The report's compact
core (`PROMPT_CONTRACTS.md:22-36`) has eleven items, and **not one of them asks the Worker whether
the prompt was any good, whether the approach was sound, or whether the Orchestrator's plan can
reach the stated goal.** Item 8 is "deviations, risks, missing evidence" — about the WORK. Item 9 is
"one smallest next step" — about the FUTURE. Neither is a critique of the ORCHESTRATION.

### The evidence — twelve Orchestrator defects, all caught by a non-required report field

Every prompt I issued ended with a field AP does not define:

```text
⚠ WHAT YOU CAN STILL SEE THAT THIS PROMPT DID NOT ANTICIPATE
   Two separate labelled lists: MEASURED and LEAD.
```

What it returned, in one whole:

```text
00_notes.md  "### 9.2 🐞 PROMPT DEFECT E1-D1 — mine, caught by the Worker"          (line ~498)
    I asserted backend/.env.example was ASCII-only. It carries three U+2014 em dashes. A premise
    stated as measured that was never measured.
00_notes.md  "### 28.1 🐞 PROMPT DEFECT E1-D2 — an absence claim short by two sites"  (line ~1532)
    I wrote "eight guard sites" from a hand list. Two more existed IN THE SAME FUNCTION, spelled as
    regexes. Removing the ones I named would have been a COMPLETE NO-OP while eight gates went green.
00_notes.md  "### 28.2 🐞 PROMPT DEFECT E1-D3 — a stage gate that could not be satisfied" (~1558)
    I required a client-side test to pass before commit and allowlisted no file the test runner
    collects.
00_notes.md  "### 28.3 🐞 PROMPT DEFECT E1-D4 — two file paths that do not exist"      (~1569)
00_notes.md  "### 28.4 🐞 PROMPT DEFECT E1-D5 — section 6 undercounted..."             (~1582)
00_notes.md  "### 28.5 ⛔ THE FINDING — the AI's own board view is worse than the wire" (~1598)
    A whole class of corruption I had missed: a digraph makes an AI-facing board row sixteen
    characters and silently shifts every column. The human would see the board correctly and the
    MODEL would see a wrong one.
00_notes.md  "### 29.1 🐞 C-7 — an assertion that CANNOT coexist with the requirement" (~1697)
    A test asserted the serializer rejects "CH"; "CH" is structurally identical to "SZ", which the
    task required accepting. Arithmetically un-completable, and the file was off my allowlist.
00_notes.md  "### 29.2 🐞 C-8 — my predicate vocabulary accepts a DIGIT as a tile letter" (~1721)
00_notes.md  "### 29.3 🐞 MEASURED-2 — an EIGHTH guard, spelled differently"           (~1736)
00_notes.md  "### 30.2 ⛔ A SEVENTH AND EIGHTH SPELLING"                               (~1883)
    "ABCDEFGHIJKLMNOPQRSTUVWXYZ".split("") — a blank can never be assigned a digraph FROM THE
    PRODUCT. Unreachable by any pattern I had written.
00_notes.md  "### 30.3 The other findings, dispositioned"                              (~1918)
    My assertion count was short by five, and I attributed a line to the wrong file AGAIN.
```

⇒ **Twelve defects. Every one mine. Every one surfaced by a field the protocol does not require.**
Two Workers returned `BLOCKED` with **zero mutation** rather than execute a defective grant —
`03_report_00.md` and `04_report_00.md` — and both were right.

### ⭐ SECOND WITNESS, added after the first writing, and it is the strongest evidence in this file

The E3 slice's **fresh independent acceptance** returned at 10:51 — a session that did not design,
implement or author the candidate, and was not my subagent. `06_report_00.md:293-315`. I had put one
extra obligation in its prompt as a REQUIRED FIELD: *name any place a letter is still assumed to be one
code point, including files this prompt declares out of scope.* It returned **nineteen items, seven of
which I did not have**, and then it wrote this about its own answer, unprompted:

> *"it is a search, not a proof of absence."*

⇒ **That is my own rule R-J, honoured verbatim by a Worker that was never told the rule exists.** An
enumeration is a hypothesis. It reached that conclusion from the shape of the task, not from my prompt.
`00_notes.md` §32.2.

⚠ **And the same report contains the counter-evidence about MY orchestration, in its own last line:**
*"Context pressure: HIGH. Full backend suite, full frontend suite, production build, serializer
interpreter controls, and a multi-pattern remaining-guard search all sat in one exchange."*
`06_report_00.md:330-333`. I asked for the controls and the inventory in one grant. **That is D-02 and
D-09 charging me for my own prompt, reported by the Worker, in the field D-01 says AP should require.**

### Why AP permits this

AP's anti-pattern list warns the Orchestrator against *its own* errors
(`AP.md:2487-2578`, and `AP_DESTILLED.md:752-794` distils twelve of them). Its readiness review
(`AP.md:1328-1347`) asks the Orchestrator to perform *"contradiction and omission review"* — **on
itself, before issuing.** So the protocol's entire defence against Orchestrator error is
Orchestrator self-review. `AP_DESTILLED.md:791-793` records the useful field as project folklore —
*"Keep the report field that asks what the Worker can still see"* — explicitly as one project's
lesson, not as a protocol requirement.

### ⭐ Proposed fix

**Add a required compact-core item: `Orchestration critique`.** Not optional, not an annex, not
project folklore.

```text
Orchestration critique: none | <findings>
  Two labelled lists, MEASURED and LEAD.
  MEASURED — you ran something and it produced that result.
  LEAD     — you suspect it and have not proved it.
  Scope: the PROMPT, the APPROACH, the SEQUENCING and the STATED GOAL — not only the code.
  ⛔ `none` is permitted but must be a considered answer, not a default.
```

And add, as a Worker responsibility in `AP.md:1406-1441`:

> The Worker analyses the grant before executing it and the approach after executing it. Finding a
> defect in the Orchestrator's prompt, plan or sequencing is **part of the task**, not a courtesy.
> A Worker that executes a defective grant faithfully has failed.

⚠ **And keep it punchy.** The value came from the two labels and the strict MEASURED/LEAD
separation, not from length. A defect I once acted on arrived as an unlabelled LEAD and became a
production error — `00_notes.md` records it as prompt defect D2 of the previous era. **The labels
are the mechanism; the prose is not.**

---

## D-02 · Report volume is unbounded and unpriced

### The defect

`PROMPT_CONTRACTS.md:63-64` says *"Summarize command execution. Include full output only for
failures, unexpected state, safety-critical evidence, or explicit Orchestrator request."* That last
clause is the hole: **the Orchestrator may request anything, and nothing limits how much.** Combined
with an eleven-item compact core, two conditional sections, and any activated annexes, a report has
no ceiling.

### The evidence

```text
04_report_00.md   237 lines, and that is AFTER I condensed it
05_report_00.md   663 lines, condensed — the Orchestrator note at its head says so explicitly
```

My own prompt for exchange 05/01 required, verbatim:

> *the output of ALL SIX section-3 commands, BEFORE and AFTER, verbatim*

⇒ Twelve command outputs quoted in full, in a report about a change whose whole diff is
`+483 −99`. And the delivery mechanism broke on it: the Cooperator hit
`Received message_start for message … while message … is still open` **twice**, once on a subagent's
report and once on my own output. `00_notes.md` section 30 records the first; the Cooperator reported
the second directly and instructed me to write in small appends.

⚠ **The failure was not cosmetic. It cost a whole dispatch.** `00_notes.md` section 30 records that
I had to verify nothing had begun and re-deliver the same exchange ordinal.

### Why AP permits it

AP prices exactly one thing: reasoning. `AP.md:1074-1080` gives a reasoning table with *"Medium is
the default … High needs a named risk … Extra High is exceptional."* **There is no equivalent table
for evidence volume, report volume or reading volume.** So "more evidence" is always defensible and
"less evidence" always needs a justification — a one-way ratchet.

### ⭐ Proposed fix

**Tie report shape to the evidence tier, in `PROMPT_CONTRACTS.md` beside the compact core:**

```text
E0 / E1   the compact core only. No quoted command output unless a gate FAILED.
E2        the compact core plus the specific evidence the named decision risk requires.
E3 / E4   structured and unbounded, but each quoted block must name WHICH risk claim it decides.
⛔ An Orchestrator request for full output must name the risk claim it settles. A request that
   cannot name one is over-collection and the Worker should say so under `Orchestration critique`.
```

⚠ And a hard mechanical rule earned by this session: **write long artifacts in appends against a
sentinel, never as one generation.** The Cooperator diagnosed this in a previous era and it held for
nine exchanges; I violated it and reproduced the failure twice.

---

## D-03 · A project rule can turn AP's own anti-pattern into a mandatory tax

### The defect

`AP.md:1112-1119` (E2) says a broad or full suite is used *"ONLY on a project rule or a named
decision risk"*. `AP.md:2487-2578` lists as an anti-pattern: *"treating a full or repository-wide
suite as an automatic Worker tax."* **Those two sentences are in tension, and the project rule wins
silently.** Libre Tiles declares "all eight standing gates green on every slice", so the anti-pattern
is unreachable: every exchange pays the full tax, by rule, with AP's blessing.

### The evidence

```text
03_report_00.md   ran the complete eight-gate ladder — including a ~4.5-minute pytest and a full
                  Next.js production build — and returned BLOCKED with ZERO mutation.
04_report_00.md   ran the complete eight-gate ladder again. BLOCKED again. ZERO mutation again.
```

⇒ **Two full validation ladders to produce no product change.** Both reports state it plainly:
`04_report_00.md` calls its run *"a baseline attestation, not validation of a change (there is
none)"*. That is the protocol paying for evidence about a tree nobody touched.

### ⭐ Proposed fix

**A validation-proportionality rule, keyed to what the exchange actually did:**

```text
zero mutation (BLOCKED, probe, audit, reconnaissance)
    -> the REPOSITORY GATE only. ⛔ A gate ladder over an unmodified tree proves nothing about the
       exchange; it re-proves the baseline, which the previous exchange already proved.
mutation confined to documentation or one test file
    -> the gates that can possibly move, named in the prompt with a why
mutation touching runtime code, an asset, or a shared surface
    -> the project's full standing set
```

And a sentence for `AP.md` beside the E2 row:

> A project rule that mandates a broad suite applies to exchanges that MUTATE. An exchange that
> ends without mutation satisfies it by reporting the repository gate and the reason no mutation
> occurred.

### ⭐ D-03b, the sharper half, measured later: a project rule has no DECLARED SCOPE

`RF-14` (`AP.md:196-202`) requires every artifact to declare relationship, authority, consumer,
discoverability, retention trigger and cleanup owner. **A standing condition inside such an artifact
declares none of those about ITSELF, and in particular it never declares WHICH CLASS OF WORK IT
GOVERNS.** So it silently governs everything, forever, including work written after it.

```text
MEASURED, this whole. `00_handout.md` §8 condition 6: "all eight standing gates green, pytest summary
quoted verbatim, ELEVEN dynamic routes and ZERO static." It was written for LANGUAGE BATCHES, which
touch backend assets, manifests, the Django suite and the route table. The whole's next objective is
eight `messages.XX.ts` files, which touch NO backend file and cannot move the Django suite.
⇒ Two readings, both defensible, and the rule itself cannot arbitrate because it never said what it
  was about. The successor learns of the conflict only by being accused of breaking a rule it was
  never shown — which is also D-15.
```

⇒ **Fix: one required clause on every standing condition.**

```text
Applies to: <exact class of work>          e.g. "any exchange that mutates backend/ or an asset"
⛔ A standing condition with no `Applies to:` clause is read at its NARROWEST defensible scope, not
   its widest. That inverts the current default, and the current default is what makes an
   over-broad rule free to write and expensive to obey.
```

---

## D-04 · The Orchestrator is asked to self-check for omissions it structurally cannot see

### The defect

`AP.md:1328-1347`, the prompt-synthesis readiness review, ends with *"contradiction and omission
review"*. **An omission review performed by the author of the omission is not a control.** You cannot
grep for the spelling you did not think of.

### The evidence — three consecutive exchanges, the same root cause, each time a different spelling

```text
attempt 1  I enumerated "eight guard sites" from a hand list.
           MISSED: two `^…$`-anchored \p{L} regexes in the same function. Removing the sites I named
           would have been a NO-OP.                          00_notes.md "### 28.1" (~1532)
attempt 2  I fixed it by DERIVING the count from a search — and my pattern was still too narrow.
           MISSED: a DRF `max_length=1`, invisible to a search for `len(x) == 1`. That guard sits on
           the exchange endpoint, so the slice would have shipped with digraph exchange still
           returning HTTP 400.                               00_notes.md "### 29.3" (~1736)
attempt 3  I fixed THAT by enumerating a six-spelling space, running all six repo-wide, and
           classifying all twenty-seven hits.
           MISSED: `"ABCDEFGHIJKLMNOPQRSTUVWXYZ".split("")` in the blank-picker UI — no `len`, no
           `.length`, no `max_length`, no `\p{L}`, no `charAt`. A blank can therefore never be
           assigned a digraph FROM THE PRODUCT, however correct the wire, serializer and engine are.
                                                             00_notes.md "### 30.2" (~1883)
```

⇒ **Three iterations of the same control, each stronger, each still incomplete.** My own rule went
through three versions (`00_notes.md` R-J at ~1752 and ~1911) before arriving at the only formulation
that survives contact:

> **An enumeration handed to a Worker is a HYPOTHESIS, not a specification.**

⭐ **And attempt 4 confirmed it twice more, after this file was first written.** The independent
acceptance found **seven more sites** — including `legality.py:143`, where the CHECK is correct set
membership and the ERROR COPY still says "A-Z", a class no code search for a guard would ever surface.
Then revision 3 of the continuation handout found that my own retyping of that nineteen-item list had
**silently dropped four items**, one of them `diagnostics.py:782` — `len(ch) == 1 and "A" <= ch <= "Z"`,
a RANGE test invisible to every one of the six spellings I had enumerated. `00_notes.md` §34.1.
⇒ **Four consecutive attempts. Four new spellings. The fifth will find a fifth.**

### ⭐ Proposed fix

**Give an enumeration a protocol status, and make widening it a Worker obligation rather than an
Orchestrator aspiration.** Add to the prompt-construction contract:

```text
Enumeration status: hypothesis | exhaustive-by-construction
  `hypothesis` is the DEFAULT and the honest value for any list of sites, files, call sites or
  spellings that the Orchestrator produced by searching.
  The prompt must carry THE COMMAND that produced it, so the Worker can re-run and disagree.
  `exhaustive-by-construction` is claimable only when the set is closed by the language or the
  type system — e.g. every member of an enum, every field of a dataclass — and the prompt must
  say which construction closes it.
```

Paired with a required report field:

```text
Enumeration widened: none | <sites the prompt's own commands could not reach>
```

⚠ **The asymmetry is the point.** An Orchestrator reviewing its own omissions is checking a set
against itself. A Worker widening the pattern is checking the set against the repository. Only the
second can find a spelling nobody thought of — and it found one on all three attempts.

---

## D-05 · The three-role model cannot name what an executing Orchestrator is

### The defect

`AP.md:548-583` fixes three persistent roles and states that *"Worker session profiles, phases, and
clients create no additional persistent roles."* But this session's productive mode was an
Orchestrator that **executes** — twelve languages, eleven build scripts, and every commit but one
authored directly, with no Worker involved.

AP's only accommodation is a project-local escape hatch. `AP_DESTILLED.md:205-213`:

> *Project overlay for Libre Tiles. Cooperator decisions 12 and 13 widen this … That is a
> **project-local** grant, not universal AP, and it carries a five-item bar plus a permanent evidence
> penalty.*

⇒ So the thing that produced almost all of this session's output exists in AP only as **a
non-standard local exception with a permanent penalty attached.**

### The evidence — the naming has already forked twice, informally

```text
"Agent Orchestrator"    the COOPERATOR's term for me, used throughout this session.
                        ⛔ MEASURED ABSENT from the governing pin: AP_DESTILLED.md:47-48 records
                        that `grep -rn "Agent Orchestrator" *.md` in the pin returns ZERO lines.
"Worker Orchestrator"   the term the previous era's handout used for an experimental profile.
                        Also absent from the pin.
```

The Cooperator's own diagnosis, and I agree with it:

> *"Agent Orchestrator" nefunguje pretoze z nazvu vyplyva proste ze je to Orchestrator ktory deleguje
> Workerov. Prosim toto moze byt moj defekt — problematicke nazvoslovie.*

⚠ **It is not his defect. It is AP's.** Two informal names competing for one real thing is what
happens when the model has no word for it.

### ⭐ Proposed fix

**Do not add a fourth role — that would break `AP.md:548-583` for a naming problem.** Add an
**execution mode of the Orchestrator role**, and name it after what it does rather than after which
agent runs it:

```text
Execution mode: orchestrator-direct | worker-delegated
  `orchestrator-direct` — the ORCHESTRATOR performs the mutation itself under its own prompt-equivalent
  written into the trace. It is still the ORCHESTRATOR role; no new persistent role exists.
  ⛔ Its evidence is PERMANENTLY non-independent and every artifact it produces says so.
  ⛔ It is unavailable for anything requiring independence, and for E3/E4 mutation.
  It is the DEFAULT for E0/E1 work whose blast radius is one file and whose failure is reversible.
```

And retire both informal names in `GLOSSARY.md`:

```text
"Agent Orchestrator"   deprecated. Says nothing the role name does not, and implies delegation.
"Worker Orchestrator"  deprecated. Reads as a fourth role and is not one.
                       -> use: ORCHESTRATOR in `orchestrator-direct` execution mode.
```

⚠ And record the honest cost, because this session paid it: **twelve commits of language work carry
a permanent non-independence mark.** That is the correct price and it should be visible, not hidden
behind a name that sounds like delegation happened.

---

## D-06 · Sub-agents are prohibited-by-default, which is backwards for everything except independence

### The defect

`AP_DESTILLED.md:455-462`, quoting the pin at `AP.md:1249-1252` and
`PROMPT_CONTRACTS.md:845, :868, :949`:

> *sub-agents, internal delegation, Explore-style tasks, and parallel topology are `not-used` unless
> explicitly authorized; internal delegation remains one accountable WORKER and never establishes
> independent audit.*

**Two different rules are welded into one prohibition, and only one of them is right.**

```text
RIGHT   internal delegation never establishes INDEPENDENT AUDIT. Keep this. It is load-bearing and
        this session depends on it: C1 is E3 and its acceptance cannot be my subagent.
WRONG   sub-agents are `not-used unless explicitly authorized` as a DELIVERY MECHANISM. That makes
        the thing that works require a boilerplate authorization line in every prompt.
```

### The evidence

Every prompt I issued carried the same ceremonial line, because the pin requires it:

```text
Sub-agents/internal delegation: bounded authority — delivery route only; you remain the one
accountable Worker and must not delegate further
```

⇒ Nine prompts, nine identical authorizations of a mechanism that is the *normal* route in this
environment. Meanwhile the pin's own author already moved: `AP_DESTILLED.md:47-54` records that the
newer sibling **formalizes default subagent dispatch in RF-02, AP §3 and INTUITION §4**, while the
governing pin *"has no 'default dispatch' rule"*. **The pin is behind the practice, and a consumer
that follows the pin pays a boilerplate tax to do the ordinary thing.**

### ⭐ Proposed fix

**Split the sentence.**

```text
Delivery route: the ORCHESTRATOR selects it and it grants nothing. Subagent delivery needs no
    special authorization, because delivery is not authority — the PROMPT is (AP.md:917-925).
Independence: internal delegation, subagent delivery, and any session inheriting the Orchestrator's
    context NEVER establish independent audit. Unchanged, and it must stay unchanged.
```

⚠ The Cooperator's own framing supports exactly this split: *"moze ich by vela kedze uz nesluzim ako
poslicek"* — many of them, because he is no longer the messenger. **The bottleneck AP was protecting
against was a human courier, and that bottleneck is gone.** What remains worth protecting is
independence, and that is a separate sentence.

---

## D-07 · No per-role reading floor, so the safe default is "read the whole protocol"

### The defect

`AP_DESTILLED.md:55-57` records the gap explicitly:

> *The pin has no "Per-Role Minimum-Reading Spine" and no "Rule Detectability Classes". Section 2
> below therefore states a reading floor as ADVICE, clearly labelled, not as an AP requirement.*

⇒ With no floor, the only defensible instruction is "read it all". So every prompt I wrote said:

```text
Mandatory reading:
    /home/agile/Projects/libretiles/.ap/AP.md          the governing pinned protocol
    /home/agile/Projects/libretiles/.ap/AP_WORKER.md   your operational projection
```

### The evidence

`AP.md` at this pin is **2591 lines / ~145 KB** (`AP_DESTILLED.md:33`). A Worker whose entire task
was correcting five documentation lines in a product spec read all of it. The measured cost of that
first exchange is in `00_notes.md` section 13:

> *each spawned a fresh Worker that read `AP.md` (145 KB), `AP_WORKER.md`, `AGENTS.md` and a 400-line
> prompt, ran the full four-minute suite, and then **I re-ran all eight gates again myself** —
> duplicate verification producing zero additional information on a five-line documentation edit.*

### ⭐ Proposed fix

**Grant by citation, not by document.** The Orchestrator already knows which rules the task touches;
it should hand over the line ranges and nothing else. The newer sibling calls this P19 "Dense Grant
by Citation" and the pin lacks it (`AP_DESTILLED.md:58-59`).

```text
AP lines you need for THIS task:
    AP.md:917-932       task authority, and that omitted permission is not implied
    AP.md:2466-2486     your stopping conditions
    AP_WORKER.md:147-163 before mutation
    PROMPT_CONTRACTS.md:14-36  the report contract you must satisfy
⛔ You are NOT required to read the rest of AP. If this prompt and AP disagree, AP wins — stop and
   report the conflict rather than resolving it.
```

⚠ **The escape clause is what makes the citation safe.** A Worker given four line ranges cannot know
what it was not shown, so the prompt must make "AP wins, stop and report" explicit. That single
sentence converts a reading shortcut into a fail-closed one.

⚠ **And `AP_DESTILLED.md` is itself the proof the technique works.** It was 942 lines when this was
written — 1 026 after its own same-day revision — replacing ~6 000 lines of protocol reading for a
fresh Orchestrator by citing rather than recopying. The same move has simply never been made for the
Worker.
⚠ **AND IT REPRODUCED THE DEFECT IT DOCUMENTS.** Its own reading floor said `ALWAYS … DEFECT_LEDGER.md`
— a **7 378-line** file — for the Orchestrator's first exchange. Corrected in the revision to
`CITE IT, never read it`, with the floor relabelled as the ORCHESTRATOR's and not a Worker's.
⇒ **A distillation is not immune to the defect it distils.** That is the same finding as D-13.

---

## D-08 · The name and the ceremony bias toward analysis as the deliverable

### The defect

The protocol is called **Analytic** Programming, and its structure rewards analysis: nineteen rule
families, five PASS results none of which closes anything (`AP.md:445-460`), a readiness review with
twenty-two checks (`AP.md:1328-1347`), a report with eleven mandatory items. AP does contain the
correct instinct — `AP.md:1366-1370`: *"more analysis" is not a closure decision* — but it appears
once, as a closure rule, while the ceremony pulls the other way on every exchange.

### The evidence

The Cooperator did not ask for less rigor. He asked for a different *target*, and named it:

> *teraz klucove slovo bolo "uderne" to zmenilo vyvoj na smerovanie k cielu namiesto vela zbytocneho
> kodu, privela pisania testov a privela testovania*

Measured, in one whole:

```text
BEFORE the word    2 exchanges · 2 full gate ladders · ~290 KB of protocol read · 5 documentation
                   lines and 2 tests shipped
AFTER the word     8 languages shipped playable, each with a pinned reproducible build and a licence
                   read before any byte was written — 00_notes.md sections 15, 17, 19, 21, 23, 25
```

⚠ **And rigor went UP, not down.** In the punchy phase the guards caught more, not less:

```text
Swedish   I first folded Ü and it was WRONG — it would have made `müsli` playable as MUSLI, a rule
          that edition does not have. Caught by reading the source BEFORE writing the script, and
          then asserted in two places.                        00_notes.md "### 25.1"
Danish    a PER-LINE decode on Python's strict default refused eleven lines the expander had
          truncated mid-character. My own exploratory pass had used `errors="replace"` and SAW
          NOTHING.                                                             00_notes.md "### 23.2"
          ⚠ PRECISION CORRECTION, measured 2026-09-04 while revising this file: the script passes no
          `errors=` keyword at all — it relies on the strict default inside a per-line
          `try/except UnicodeDecodeError` (`build_danish_lexicon.py:397-403`), and the literal
          `errors="strict"` appears only at `:92` as a REJECTED whole-stream alternative. It also
          bounds rather than pins: `MAX_UNDECODABLE_LINES = 100` at `:100`; eleven is the measured
          value quoted in the comment at `:86`. ⇒ The finding stands; my description of it did not.
          ⛔ THAT IS THE POINT OF R-I AND OF D-13. I wrote a byte-level claim from memory of a design
          decision instead of from the code, inside the document that tells other people not to.
French    BLOCKED and not shipped: the expander yields ~77 000 playable words against an official
          lexicon of order 400 000. A variant that rejects most valid French words is a defect that
          looks like a feature.                                00_notes.md "### 19.3"
Norwegian BLOCKED on licence clarity: the one explicit licence statement in the directory grants for
          the HYPHENATION files, not the word list.            00_notes.md "### 23.3"
```

⇒ **Punchy did not mean loose.** It meant the evidence was spent on the thing that could actually be
wrong, instead of on re-attesting a baseline.

### ⭐ Proposed fix

Two changes, one to the text and one to the vocabulary.

```text
1  State the deliverable in AP's own opening. Something like:
     "The deliverable of an AP exchange is a LANDED, VERIFIED CHANGE — or an explicit, evidenced
      decision not to make one. Analysis is the means. An exchange that produces neither has
      produced nothing, however complete its record."
   ⚠ This is not a new rule. It is AP.md:1366-1370 promoted from a closure footnote to a premise.

2  Make PUNCHINESS a first-class, named property of a prompt, with a definition:
     "A punchy prompt states one outcome, the smallest authority that reaches it, and the smallest
      evidence that would falsify it. It cites rather than recopies. It asks for no attestation
      about a thing it did not change."
   -> add it to the readiness review at AP.md:1328-1347 as a check, not a virtue.
```

⚠ **On renaming the protocol: I recommend against it.** "AP" is pinned into a submodule, a managed
`AGENTS.md` block, and every historical artifact; a rename is a large migration for a framing
problem that two paragraphs of text can fix. **Fix the framing, keep the name.**

---

## D-09 · Rigor is selected by consequence; COST is never selected at all

### The defect

This is D-02, D-03, D-07 and D-12 seen from one place, and I believe it is the root.

AP selects rigor beautifully. `AP.md:1112-1123`: pick the **highest triggered** tier by consequence,
not by file count. `AP.md:1074-1080`: lowest sufficient reasoning, High needs a named risk.

**But nothing selects cost.** There is no "lowest sufficient evidence volume", no "lowest sufficient
reading", no "lowest sufficient report", and no rule anywhere that an exchange's overhead should bear
any relation to its blast radius. So every cost question has exactly one safe answer — *more* — and
the person who says "less" carries the whole burden of proof.

### The evidence

```text
· two full gate ladders spent on exchanges that changed nothing            03_report_00.md, 04_report_00.md
· 145 KB of protocol read to correct five documentation lines              00_notes.md section 13
· a report so large it broke the delivery channel, twice                   00_notes.md section 30
· in the PREVIOUS era, two dispatch failures on an account balance —
  recorded in that era's handout as "prefer fewer, larger grants", which is
  a workaround for a cost the protocol never modelled
```

⇒ And the correction, when it came, came from the Cooperator as a **product** instruction rather than
from AP as a **protocol** rule. That is the defect in one sentence: **AP made the expensive choice
the default and left the cheap choice to be authorized by a human.**

### ⭐ Proposed fix

**Add a cost dimension beside the evidence tier, selected the same way — by consequence.**

```text
Overhead budget: minimal | proportionate | full
  minimal        E0/E1, reversible, one file. Repository gate + the gates that can move. Compact-core
                 report only. AP by citation. No attestation about untouched surfaces.
  proportionate  E2. The named decision risk drives which evidence is collected, and the prompt says
                 which risk each item settles.
  full           E3/E4. Everything AP requires, and the report says why each block was needed.
⛔ Selected by CONSEQUENCE, exactly like the evidence tier — never by how important the task feels.
⛔ An Orchestrator that cannot name what a piece of evidence would falsify is over-collecting, and
   the Worker should say so under `Orchestration critique` (D-01).
```

⚠ **This is the one fix I would make first if D-01 were already done.** D-01 makes defects visible;
D-09 stops the protocol from manufacturing them.

---

## D-10 · Independence is binary, so the only way to get any is the most expensive one

### The defect

`AP_DESTILLED.md:433-438` states it as a hard partition:

```text
same-session self-review, tests, diff reading, diagnostics  = USEFUL, NON-INDEPENDENT
a new profile label in the same session                     = NOT independence
internal delegation inside one Worker run                   = NOT independence
a session inheriting your conversation or reasoning         = NOT FRESH at all
```

⇒ Everything an Orchestrator can reach on its own is on the wrong side of the line. **So the first
unit of independent signal available costs a human copy-paste into a session the Orchestrator cannot
open.** There is nothing cheaper, and therefore nothing earlier.

### The evidence

C1 is E3. Its acceptance prompt is `06_acceptance_00.md`, and it is the **only artifact in this whole
session that I had to hand to the Cooperator to execute.** Everything else — twelve languages, three
C1a attempts, every commit — ran without him. `00_notes.md` section 30.1 states the position:

> *⛔ And that is ALL it is. C1 is E3. The fresh independent acceptance is still owed, it must come
> from a session that did not implement this, and it cannot be my subagent … That is the one thing in
> this whole campaign I can neither execute nor delegate.*

⚠ **The binary rule is CORRECT and I am not asking to weaken it.** A subagent I spawn inherits my
framing whether or not it inherits my transcript, and calling that independent would be a lie. The
defect is that AP names only the two endpoints, so an Orchestrator has no way to buy a *little*
scrutiny early and cheaply.

### ⭐ Proposed fix

**Name the middle, and forbid it from ever substituting for the endpoint.**

```text
Scrutiny class, and it is NOT the same axis as independence:
  self-review              same session. Zero scrutiny value beyond catching slips.
  context-isolated review   a delivery session given the CANDIDATE and the ACCEPTANCE CRITERIA and
                            explicitly NOT the design rationale, the prompt history, or the
                            Orchestrator's reasoning. Cheap, available immediately, and it does find
                            things — because it cannot see what the author was thinking.
                            ⛔ NOT independence. NEVER satisfies an E3/E4 acceptance requirement.
                            ⛔ Must be labelled `context-isolated, non-independent` in every artifact.
  fresh independent audit   a session the Orchestrator did not create and cannot see into.
                            The ONLY thing that satisfies E3/E4. Unchanged.
```

⚠ **The evidence that the middle class has value is in this session, by accident.** My three C1a
Workers were subagents — non-independent by rule — and they found twelve of my defects anyway,
precisely because each was given the prompt and not my reasoning. **AP currently has no name for
what those exchanges produced, so it has no way to ask for it deliberately.**

---

## D-11 · A prompt defect has no in-band repair

### The defect

`AP.md:917-925` makes the prompt the sole source of Worker authority, and `AP.md:932` adds *"omitted
permission is not implied permission."* Correct, and together they mean a defective prompt has exactly
two lawful outcomes: **the Worker blocks, or the Worker improvises (forbidden).**

AP nearly has the instrument. `PROMPT_CONTRACTS.md:68-82`, the repeated-blocker capsule, contains:

```text
Smallest authority expansion needed: <minimum or none>
```

⇒ **But it appears only on the SECOND consecutive block, and it is a report FIELD, not a grant
MECHANISM.** Even with the answer written down, the Orchestrator must regenerate a complete prompt.

### The evidence

```text
03/01  BLOCKED. Needed: one more allowlisted path (a test host) and two more guard sites named.
04/01  BLOCKED. Needed: one more allowlisted path (a test file) and one predicate clause.
05/01  PASS.
```

⇒ **Three full prompts — roughly 1200 lines of authored authority — to land one commit.** Two of the
three blocks were resolved by adding **one path and one clause**. And each reissue was a fresh
generation, per the standing rule that a prompt must never be string-patched
(`AP_DESTILLED.md:762-764`) — a rule that exists for a real reason and here multiplied the cost.

⚠ Note what did NOT go wrong: the Workers were right both times, and blocking was the correct
behaviour. **The defect is the repair path, not the block.**

### ⭐ Proposed fix

**A bounded amendment instrument, small enough to be safe.**

```text
AMENDMENT — issued against an existing exchange, does NOT open a new one
  Amends exchange: <logical whole · session · exchange>
  Amendment basis: worker-identified-missing-authority | orchestrator-identified-defect
  Adds to allowlist: <zero or more exact paths>
  Adds to authority: <zero or more exact sentences>
  Removes: nothing. ⛔ An amendment may only ADD. Any removal or change of meaning requires a
           complete reissue, because a Worker may already have acted on what is there.
  Everything else in the amended prompt stands unchanged.
  Coordinates: UNCHANGED. An amendment is not an exchange and consumes no ordinal.
  ⛔ At most ONE amendment per exchange. A second means the prompt is wrong in kind, not in
     extent, and it must be reissued whole.
```

⚠ **Why "may only ADD" is the safety property.** A Worker that has already read the prompt cannot be
made to un-read a permission. An additive amendment cannot invalidate work already done, so it needs
no re-gate; a subtractive one could, and therefore must not exist.

⚠ And it preserves the rule that matters: **the amendment is still authored by the Orchestrator and
still explicit.** The Worker asks; it never assumes.

---

## D-12 · The evidence tier drives validation but not report shape

### The defect

`AP.md:1112-1119` maps E0–E4 to *validation*. Nothing maps a tier to the **report**. So the
eleven-item compact core, both conditional sections, and every activated annex apply identically to a
five-line documentation fix and to a wire-format change over live multiplayer.

### The evidence

```text
exchange 01/01   tier E1. Two documentation files and one grep-shaped test.
                 Report: the full compact core, both conditional sections, four grep counts, two
                 exact diffs, a manifest reading, a test table with class-B captures, eight gate
                 lines, a git sequence, and a MEASURED/LEAD critique.
exchange 05/01   tier E3. A wire-format change over twelve languages and live multiplayer.
                 Report: the same shape, plus twelve verbatim command outputs.
```

⇒ **The E1 report and the E3 report have the same skeleton.** One of those two is wrong, and it is
not the E3 one.

### ⭐ Proposed fix

Already stated as the report half of **D-02**, and it belongs beside the tier table rather than beside
the report contract, so that one table decides validation *and* report shape together. Merging the two
is the actual fix: **one tier selection, two consequences.**

---

## D-13 · A prompt gets a twenty-two-check readiness review. The handout it is derived from gets none.

### The defect

`AP.md:1328-1347` gives **prompt synthesis** a readiness review with twenty-two checks, ending in
*"contradiction and omission review"*. `AP.md:2229-2328` governs session rotation and
`AP_ORCHESTRATOR.md:436-444` says *"rotation transfers information, never authority"*. And
`PROMPT_CONTRACTS.md:2129-2159` supplies a **Fresh Orchestrator restoration** contract — but that is a
contract for the SUCCESSOR'S PROMPT, not a verification of the handout the successor reads.

⇒ **So the artifact that a fresh Orchestrator's entire understanding is derived from is the one
artifact in AP with no verification contract at all.** Everything AP checks, it checks on the way
down: prompt → work → report. Nothing checks what is handed sideways.

### The evidence — nine defects in a handout that had already been declared PASS twice

`00_notes.md` "### 34.1 ⭐ Nine defects in revision 2, all measured, all mine". Revision 1 and revision
2 of `93_orchestrator-handout.md` each carried a **`RESTORATION CLASSIFICATION: PASS`** with a
contradiction review and an omission review. Revision 3 re-measured and found:

```text
FOUR WRONG COORDINATES, one of them a wrong DIRECTORY
    state.py:48 is `blanks=blanks,` — the join is at :49
    services.py:862 and :1649 are both off by four (866, 1653)
    backend/game/variant_store.py DOES NOT EXIST; the module is backend/gamecore/variant_store.py
    ⇒ cost to find all four: about sixty seconds of `sed -n`. The handout's OWN rule R-G says never
      copy a file:line from a handout. The handout broke it four times.
AN ENUMERATION PARAPHRASED FROM NINETEEN DOWN TO FIFTEEN PLUS ONE PHANTOM
    The authoritative list is `06_report_00.md:296-315`. Revision 2 retyped it instead of quoting it
    and silently dropped four items — including `diagnostics.py:782`, whose spelling is
    `len(ch) == 1 and "A" <= ch <= "Z"`, a RANGE test that no `\p{L}`, `len ==`, `max_length` or
    `.split("")` search reaches. It also carried a phantom site that measurement shows is a row-COUNT
    guard, not a code-point assumption.
    ⛔ THIS IS D-04 REPRODUCING ITSELF INSIDE THE DOCUMENT THAT DOCUMENTS D-04.
NO PRECEDENCE STATEMENT AT ALL — see D-15
```

⚠ **And the omission that mattered most was not a coordinate.** The handout never mentioned its own
predecessor, so that predecessor's **nine standing conditions, eleven closure conditions and governing
objective were invisible to the successor** — including a standing condition that contradicts the
handout's own validation advice. A successor would have discovered the conflict by being accused of
violating a rule it was never shown.

### Why AP permits it

Three reasons, and the third is the interesting one.

```text
1  The readiness review is scoped to PROMPT SYNTHESIS by its own heading. A handout is not a prompt.
2  `AP.md:322-336` protects archived prompt/report pairs from retroactive rewriting — correctly — but
   a handout is a LIVING artifact, and AP gives living Orchestrator artifacts no integrity contract.
   `RF-14` (`AP.md:196-202`) requires every artifact to declare relationship, authority, consumer,
   discoverability, retention trigger and cleanup owner — SIX METADATA FIELDS AND NOT ONE ACCURACY
   FIELD.
3  ⛔ The author of a handout is the only participant who cannot be cross-examined about it. A Worker's
   claim gets re-measured by the Orchestrator (`AP.md:1273-1327`). An Orchestrator's claim to its
   SUCCESSOR gets re-measured by nobody, because the successor has no independent access to what the
   predecessor measured — that is the whole reason the handout exists.
```

### ⭐ Proposed fix

**A Handout Integrity Record, in the same spirit as the compact records at
`PROMPT_CONTRACTS.md:563-657`, required in every handout and restoration synthesis.** Six rows, and
five of them are cheap:

```text
Handout Integrity Record
  Supersedes: <earlier handout paths> | none
  Sections of the superseded handout that remain LIVE: <exact list> | none
    ⛔ "later wins" is useless if the reader cannot tell what the earlier file still owns. See D-15.
  Coordinate review: <sections re-measured, and against which commit> | none
    ⛔ `none` is a permitted and honest value. A handout that says "I did not re-measure sections 4,
       7 and 8" is SAFER than one that implies whole-file freshness, because the reader then knows to
       re-measure. Silence is the defect, not staleness.
  Enumeration fidelity: quoted-exactly-from <artifact:lines> | paraphrased
    ⛔ `paraphrased` is a DEFECT DECLARATION, not a style choice. An inventory a successor will act on
       must be QUOTED from its source with the citation, never retyped. Retyping lost four of
       nineteen items here and the loss was invisible.
  Numbers not re-measured: <exact list> | none
  Known-stale-by-design: <what the successor MUST re-measure before quoting> | none
```

And one sentence for `AP.md` beside the rotation rules at `:2229-2328`:

> A handout is evidence a successor cannot re-derive, so it carries the same contradiction and
> omission review as a prompt, plus an explicit statement of what was **not** re-measured. A handout
> that implies uniform freshness it does not have is a defect even when every claim in it is true.

⚠ **Measured proof the fix works, from this session:** revision 3's readiness review added exactly one
row — `coordinate review: PARTIAL, DELIBERATELY. sections 5 and 6 re-measured, 4, 7 and 8 NOT` — and
that single row converts an unknowable staleness into a bounded one. It cost one line.

---

## D-14 · A terse Cooperator affirmation has no authority contract, so one word can start a scope

### The defect

`AP.md:917-925` fixes **Worker** authority to the prompt, and `AP.md:932` adds *"omitted permission is
not implied permission."* Both are right and neither is about the Orchestrator. For the Orchestrator's
own authority to begin work, AP relies on `AP.md:2329-2365` and `AP_ORCHESTRATOR.md:15-60`: Stage 2 is
*"the Cooperator explicitly selects exactly one bounded next logical whole."*

⛔ **Nothing anywhere defines what counts as EXPLICIT.** And AP simultaneously discourages checking:
`AP.md:433-444` and `AP_ORCHESTRATOR.md:71-76` name *microapproval of deterministic steps inside an
approved envelope* as an anti-pattern. **So the Orchestrator is told not to ask, and given no rule for
deciding whether a one-word reply selected a scope.**

### The evidence — one word, one session's work, reverted

`00_notes.md` §33. The Cooperator's continuation handout had priced a product decision in three
options and explicitly reserved it for him. He answered `A`. Then, one turn later, he wrote:

```text
Pokracuj
```

⇒ I read that as authority to implement, and began slice 1 — a plural-rules module with eight new
CLDR functions. He corrected it in seven words: **`PREKLADY MA ROBIT FRESH ORCHESTRATOR`** — the
translations are a fresh Orchestrator's work. The tree was reverted to `529e691`, porcelain verified
empty, and the session's implementation output was zero.

⚠ **And it had happened before in the same whole, cheaper only by luck.** `00_notes.md` §10: he wrote
`sowpods.txt vymazane`, which is ambiguous in Slovak between *"it is deleted"* and *"delete it"*. **One
`git log` answered it.** Two instances, one root cause: a terse affirmation was treated as a scope
selection.

```text
⭐ AND THE POSITIVE MEASUREMENT, because the fix is not "ask more":
   A COSTED MULTIPLE-CHOICE question got a one-token answer in ONE TURN. Three options with the
   trade-off stated per option → "A". No paragraph, no delay, no ambiguity.
   ⇒ The problem is not that he is terse. It is that AP has no rule for reading terseness.
```

### ⭐ Proposed fix

**A Selection Echo, and it is one line of output, not a ceremony.**

```text
A terse Cooperator affirmation — `ano`, `suhlas`, `Pokracuj`, `A`, `ok` — CONTINUES the scope already
selected. ⛔ It NEVER SELECTS a new one.

If the next action would BEGIN a scope that has not been named and bounded, the ORCHESTRATOR emits
exactly one line naming what it is about to start, and acts on the NEXT reply:

    SELECTION ECHO: I am about to <one bounded outcome>, touching <paths>, as <execution mode>. Confirm?

⛔ At most ONE echo per selection. A second means the objective is unclear in kind and belongs back
   with the Cooperator as a costed choice, not as a question.
⭐ PREFER THE COSTED CHOICE OVER THE QUESTION. Where a material decision is his, present two to four
   options, each with its cost stated BEFORE its benefit, and take the answer. Measured: one turn.
```

⚠ **The tension with `AP.md:433-444` is real and this is how it resolves.** That anti-pattern forbids
microapproval of **deterministic steps INSIDE an approved envelope**. Establishing where the envelope
ENDS is not a deterministic step inside it — it is the boundary itself. One line that names a boundary
is not microapproval; eight hundred lines of reverted work is not autonomy.

⚠ **And it composes with the autonomy grant rather than weakening it.** His grant says *"AK MI BUDES
CHCIET DAT OTAZKY PROSTE POUZI ODPOVEDE KTORE DOPORUCUJES"* — if you want to ask, use the answers you
recommend. A Selection Echo satisfies that literally: it states the recommended action and needs only
a yes.

---

## D-15 · Several handouts per whole are lawful, and there is no naming or precedence rule for them

### The defect

The pin does **not** say one handout per logical whole. `AP.md:2229-2328` governs rotation and
`AP_ORCHESTRATOR.md:436-444` says to rotate at a coherent boundary *"when context integrity,
qualitative pressure, capability fit, policy, cost, or independence requires it"* with **no numeric
threshold**. Meta's storage contract reserves `00_handout.md` and is printed in the pin at
`PROMPT_CONTRACTS.md:658-671`.

⇒ **So a whole may lawfully accumulate several handouts, and AP supplies no grammar, no precedence
rule and no reconciliation requirement for them — while `AP.md:18-62` forbids two semantic owners.**
Two unreconciled handouts for one whole are exactly two semantic owners.

### The evidence

```text
MEASURED, this whole:  `00_handout.md` (753 lines, the opening handout, written by the PREVIOUS
                       whole's Orchestrator as its closing act) AND `93_orchestrator-handout.md`
                       (1 067 lines at revision 3). ⛔ BOTH LIVE. The opening one owns the governing
                       objective, NINE standing conditions and ELEVEN closure conditions. The
                       continuation one owns the current state.
MEASURED, era 10:      `10/00-ui-internationalization/00_handout.md` 34 365 B AND
                       `.../93_orchestrator-handout.md` 41 783 B — a second handout for the SAME
                       whole, mid-whole, at the Cooperator's explicit request.
                       (`BRAINSTORMING.md` §2.1 measures both.)
THE DEFECT FIRING:     revisions 1 and 2 of this whole's continuation handout NEVER MENTIONED
                       `00_handout.md`. ⇒ A successor would not have known that standing condition 6
                       requires all eight gates on every batch while the handout it was reading
                       advised the frontend four — and would have discovered the conflict by being
                       accused of breaking a rule it was never shown. `00_notes.md` §34.1 defect 4.
```

⚠ **Era 10 already invented the fix locally and it was never promoted.** `PROJECT_CONTEXT.md:799-829`
records the rule that whole used: *"where it and `00_handout.md` disagree, `93_` is later and wins, and
every disagreement is named in its section 4."* **That rule worked, it is eleven months of practice
old, and it is still project folklore rather than protocol** — the same failure shape as D-01.

### ⭐ Proposed fix

**Promote `BRAINSTORMING.md` §2.2 D1-D5 into the protocol as written — they are already measured — and
add one row I found missing while applying them.**

```text
D1  FILENAME. `00_handout.md` stays reserved for the whole's OPENING handout. Every later one is an
    Orchestrator artifact in the `9N_` band: `9N_orchestrator-handout-<ordinal>.md`. It is NOT an
    exchange and never consumes a Worker exchange ordinal.
D2  PRECEDENCE, STATED IN THE FILE ITSELF. Later wins, and EVERY disagreement with an earlier handout
    is named explicitly, in one place, as a list.
D3  IT IS A CONTINUATION, NOT A RESTART. It does not re-derive the objective; re-deriving it is
    RF-19's changed-objective case (`AP.md:255-262`) and starts a NEW logical whole instead.
D4  IT GRANTS NOTHING, said as plainly as the opening handout says it.
D5  WRITTEN AT A COHERENT BOUNDARY — after a report is archived, before the next prompt is issued,
    never with a Worker in flight, because then `Active mutation` is not `none` and the successor
    cannot verify state.
⭐ D6, MINE, and it is the row that makes D2 usable: SECTIONS OF THE EARLIER HANDOUT THAT REMAIN LIVE.
    "Later wins" tells a reader which of two contradictions to believe. It does NOT tell them that the
    earlier file still solely owns nine standing conditions and eleven closure conditions. Without D6
    a successor rationally stops reading the earlier file — which is precisely what happened here.
```

⚠ **The honest cost, and `BRAINSTORMING.md` §2.3 states it first:** each continuation handout is
25-45 KB of writing, so rotating too early spends more than it saves. The trigger is qualitative by
design and the practical form is good: **rotate when you notice you are re-reading your own earlier
measurements instead of remembering them.**

---

## D-16 · One tier is selected per EXCHANGE, so the cheap half of a mixed grant is paid at the expensive rate

### The defect

`AP.md:1112-1123` says select the **highest triggered** tier by consequence, not by file count. That
rule is right and I am not asking to weaken it. **But the tier is selected once, for the whole
exchange**, and `AP.md:1112-1119` then binds validation to it — while `PROMPT_CONTRACTS.md:22-36`
binds the report shape to nothing at all (D-12).

⇒ **So a grant that contains an E3 deliverable and an E0 deliverable pays E3 for both.** The
Orchestrator's only lawful alternatives are to split the exchange or to over-collect, and AP gives no
rule that says which — so the default is the one that cannot be criticised, which is over-collection.

### The evidence

The E3 acceptance of this whole's wire-format slice, `06_report_00.md`. Its grant contained two
things of very different consequence:

```text
E3, genuinely     six risk claims R1-R6, five positive controls P1-P5, six NEGATIVE controls N1-N6
                  that must FAIL, over a wire format on live multiplayer. Separate preflight,
                  negative paths, fresh independent audit. Every bit of that ceremony was earned.
E0/E1, bundled    "name any place a letter is still assumed to be one code point, including files
                  this prompt declares out of scope" — a multi-pattern repository SEARCH. Read-only.
                  No mutation. No trust boundary. Its output is a list.
```

The Worker's own last line, `06_report_00.md:330-333`:

> *"Context pressure: HIGH. Full backend suite, full frontend suite, production build, serializer
> interpreter controls, and a multi-pattern remaining-guard search all sat in one exchange."*

⇒ **The most valuable single artifact this campaign produced — a nineteen-item inventory that found
seven sites I did not have — was generated under HIGH context pressure caused by being stapled to an
E3 control battery.** `00_notes.md` §32.2 records my own conclusion: *"A cheaper acceptance would have
split the controls from the inventory."*

⚠ **And the cost was not only tokens.** A high-pressure exchange is where an inventory gets truncated,
and D-13 measured what happens next: the list was then retyped into a handout and lost four of its
nineteen items. **The expensive grant produced the fragile artifact that the cheap process then
damaged.**

### Why AP permits it

Because "one bounded task" and "one tier" are the same sentence. `AP.md:994-1073` shapes ONE bounded
task per exchange; the tier attaches to the exchange. There is no vocabulary for *"this grant has two
deliverables and they are not equally consequential."* The nearest instrument, the Material Phase Gate
(`PROMPT_CONTRACTS.md:1129-1147`), separates PHASES in time — it does not price two deliverables
inside one phase.

### ⭐ Proposed fix

**Do not add per-deliverable tiers — that would let an Orchestrator launder E3 work as E1.** Add a
split obligation instead, which is cheaper to police because it is a one-way test.

```text
Deliverable tier spread: none | <the lowest-tier deliverable and its tier>
  Declared on every prompt whose grant contains more than one deliverable.
⛔ IF THE SPREAD IS TWO TIERS OR MORE, THE EXCHANGE MUST BE SPLIT. The low-tier deliverable becomes
   its own exchange at its own tier, and it may be issued FIRST — a read-only inventory is often the
   thing that would have improved the expensive prompt.
⚠ The Orchestrator may refuse to split ONLY by naming the coupling: an exact reason the low-tier
   deliverable cannot be measured except from inside the high-tier work. "It was convenient" is not a
   coupling.
```

⚠ **Why FIRST and not last.** In this whole the bundled inventory found seven sites the E3 prompt
itself should have covered. Had it been a separate, cheap, read-only exchange run BEFORE the
acceptance, its output would have improved the acceptance prompt instead of arriving stapled to its
report. **A cheap probe that changes an expensive prompt is the highest-leverage exchange there is,
and AP's tier rule currently discourages issuing it separately.**

⇒ Composes with D-09: `Overhead budget` prices the exchange; `Deliverable tier spread` decides
whether it should have been one exchange at all.

---

## D-17 · The human courier trap — forcing the Cooperator to manually copy-paste reports between files and chats

### The defect

AP strictly states: *"Your output is your REPORT, not a file"* (`PROMPT_CONTRACTS.md:50`) and forbids
Workers from mutating files outside the task allowlist. Consequently, when a Worker finishes, the
Cooperator is forced to act as a mechanical courier: manually copying hundreds of lines of report
markdown from the Worker chat, opening an editor, saving it to `meta/.../xx_report_xx.md`, and then
pasting the path or text back to the Orchestrator.

This violates the core spirit of Analytic Programming: the human Cooperator owns **subjective direction,
architecture, strategic feedback, and brainstorming** — NOT mechanical file plumbing between AI agents.

### The evidence

Measured directly in Whole 15 (Slice 1 Planning):
The Cooperator stated plainly:

> *"PROSIM nech dalsi Workeri okrem Planner workera proste ZAPISUJU xx_report_xx.md AUTOMATICKY aby som
> ja nemusel manualne vytvarat report subor a manualne robit copy->paste.. Toto uz ma nudi. Proste ked
> Worker dokonci pracu chcem mat ja = Cooperator len priestor na brainstorming. Komentar. Zasah ako teraz
> ze netreba zachovavat stare zaznamy o hrach.. Chcem aby si si ty potom sam uz vedel, ze mas precitat
> dany xx_report_xx.md subor bez toho aby som ti to musel uvadzat. Proste posledny subor v repe a format
> xx_report_xx.md je vzdy rovnaky. Nechapem preco by som mal stale robit zbytocne ulohy."*

⇒ The friction is palpable and unproductive. The human is reduced to an error-prone buffer between two
autonomous CLI agents that both have full read/write access to `/home/agile/meta/`.

### Why AP permits it

AP's origin assumed a web chat interface where sub-agents or separate CLI instances had disjoint sandboxes
or where allowing a Worker to write to `meta/` was considered an unauthorized repository side-effect.
In practice, Meta lives *outside* the application workspace, and archiving the report is an audit
obligation, not application mutation.

### ⭐ Proposed fix

**Add an explicit Meta-Report Writing Obligation to the Worker Contract:**

```text
Report delivery: direct-write to meta archive
  The Worker is authorized and REQUIRED to write its terminal report to:
  `/home/agile/meta/projects/<project>/<whole>/<ordinal>_report_<exchange>.md`
  before emitting its concluding message.
  The Orchestrator reads the report directly from the meta directory; the Cooperator is NEVER
  a file courier.
```

The Cooperator's role is restored to high-value interaction: commenting, brainstorming, choosing
directions, or simply acknowledging.

### ⭐ D-17b — second witness, Kronika era 01 (2026-11-08)

The fix above was recorded in the Libre Tiles era but never adopted into AP.
It recurred in Kronika era 01, with the same human cost.

**Measured.** The Planner prompt `02_planning_00.md` said:

> Report destination: return the complete terminal report as one Markdown
> message in this session. Do not create, write, edit, or delete any file,
> including `02_report_00.md`.

The Cooperator had to direct the Planner to write `02_report_00.md` after the
plan was complete. The audit prompt `03_audit_00.md` repeated the same default;
the Cooperator had to create `03_report_00.md` manually. That manually created
file also began with a Cooperator sentence before the required
`### Report for ORCHESTRATOR_CHAT` header: the manual ferry introduced an
artifact-quality defect, not only a time cost. His instruction was explicit:

> *"03_report_00.md som musel vytvorit manualne, dalsim workerom prosim
> vysvetli, ze je to ich uloha aby som nemusel riesit copy->paste."*

**Root cause — a category error, not a Worker failure.** The prompts said
"read-only" and "no file writes" while the audit's actual repository authority
was `Repository mutation: none`. The Worker was read-only for the repository
and host, but the report is a **trace artifact**, not an application mutation.
The prompt collapsed three different authorities into one word, so the only
lawful report path was the chat and the Cooperator became the courier.

**The correct default.** A read-only Worker writes its terminal report to the
exact Meta trace path named in the prompt, before its terminal notice. That
write is authorized by the prompt's `Trace persistence` field, not by the
repository allowlist. The Worker writes no other file. The Orchestrator reads
the report from the trace and verifies it; the Cooperator or the authorized
Git owner commits the prompt/report pair. "Report in session only" remains
lawful only when the Cooperator explicitly chooses it, for example when the
Worker has no trace-write capability.

**What the AP update must add.** A `Report persistence: direct-write <path> |
in-session-only` field to the Cooperator Delivery and Trace Destination
Record; the same distinction in `AP_WORKER.md` reporting and `AP.md` §13/RF-19;
a prompt-readiness check that the exact path is granted; and the direct-write
default in `AP_DESTILLED.md` §5.4, §16 and §17. Do not add a new role. The
Worker writes; the Orchestrator verifies; the Cooperator commits.

---

## D-18 · Sunk-cost dev-data preservation — over-engineering complex backward shims for unneeded alpha/dev data

### The defect

When designing new features requiring expanded data models (such as dual-rack tracking, full replay
timelines, or fine-grained AI telemetry), Planners and Workers instinctively default to the enterprise
production assumption: *every existing historical database record must be preserved and reverse-engineered
at all costs.*

This leads to massive planning overhead and brittle legacy code: Workers design elaborate forensic
heuristics to deduce missing past data (e.g., trying to reconstruct unrecorded tile exchanges by
differential bag simulation), invent complex migration fallbacks, and introduce multi-path conditionals
into clean new code.

### The evidence

Measured in Whole 15 Slice 1 Planning:
The Planner Worker produced a sprawling 588-line technical design attempting to bridge old game records
that never captured exchanged tiles or dual racks, introducing forensic seed deduction, fallback state
modes, and complex migration tiers.
The Cooperator resolved the entire artificial dilemma in one sentence:

> *"Planner Worker mimochodom riesil ako nachadzat s existujucimi datami v DB a teda co so starymi hrami,
> pretoze nemaju ulozene data na replay v admin rozhrani. PROSIM JEDNODUCHO ZMAZAT VSETKY ZAZNAMY A HOTOVO
> NETREBA ZIADNU MIGRACIU PROSTE NEPOTREBUJEME STARE HRY JEDNOZNACNE."*

⇒ 80% of the planner's edge-case complexity was spent solving a problem that does not exist: preserving
throwaway development games.

### Why AP permits it

AP treats all repository and database state with uniform enterprise-grade conservatism. It lacks a
**Lifecycle Phase Classification** that distinguishes between:
1. `production-live`: zero data loss, strict schema migrations, forward/backward compatibility required.
2. `active-development / alpha`: schema agility, discardable test data, clean slates preferred over tech debt.

### ⭐ Proposed fix

**Add a "Clean Slate vs Migration" Decision Rule in Implementation Planning:**

```text
Data lifecycle posture: clean-slate-permitted | production-preservation-required
  Default in development/prototype phases is `clean-slate-permitted`.
  When a new feature requires data that legacy records did not capture:
  - Do NOT invent lossy, complex reconstruction heuristics or backward-compatibility shims.
  - Provide a one-line administrative purge (`manage.py purge_legacy_games` or DB reset).
  - Keep models, services, and queries 100% clean, lean, and targeted at the new authoritative schema.
```

---

## D-19 · Prompt readiness has no mechanical satisfiability or completeness gate

### The defect

AP requires the Orchestrator to perform a "contradiction and omission review"
before issuing a prompt. That review is prose self-review. A prompt can contain
two explicit fields that cannot both be satisfied — a validation command that
the negative authority forbids, or a report-persistence owner that contradicts
the no-write instruction — and still look complete. The Worker's only lawful
response is AP §18's stop, so the destructive result is a consumed exchange and
a false start, not a caught error.

### The evidence — one prompt, one causal pair and four further defects, one BLOCKED report

Kronika era 01, 2026-11-07, logical whole
`ux-refresh-acceptance-and-promotion`, AP pin `73e20ef`. The first Planner
prompt was stored as
`projects/kronika/01/00-ux-refresh-acceptance-and-promotion/01_planning_00.md`
(Meta commit `5c9b95c`; withdrawn in `16c46d6`). Its terminal report
`01_report_00.md` was `BLOCKED` with
`Escalation disposition: NEEDS_ORCHESTRATOR_DECISION`. The report's first
sentence names the causal pair:

> The planning exchange stopped because mandatory validation requires an
> explicitly forbidden command.

The prompt's negative authority said "any NUC contact, including SSH, the NUC
worker gate, and `deploy/ubuntu/kronika-release` in every mode." Its validation
section required re-verifying NUC status through `kronika-release status`.
AP §18 ("Stopping Conditions") requires a Worker to stop when validation
requires a forbidden command. The Worker stopped correctly and produced no
plan.

The same prompt contained four further readiness defects that did not by
themselves block, but prove the gate is not mechanical:

1. `Validation ladder` appeared twice, once `selected` and once `not-used`.
2. The delivery annex assigned `Report persistence owner: assigned WORKER`
   while Finishing said the Orchestrator stores the report and the Worker
   writes no file.
3. `Delivery route: <select: direct session dispatch by default; manual
   copy-paste on Cooperator opt-out>` was issued with the placeholder intact.
4. The infrastructure annex spelled the CPython root `/opt/fragenest/`; the
   project's authoritative spelling is `/opt/framenest/`.

None of these is a subtle semantic question. They are field-level
satisfiability and completeness failures, and the previous prompt's own Worker
found them all without executing the plan.

### Why AP permits it

The readiness owner says the Orchestrator must review "contradiction and
omission" before issuing, but AP defines no artifact or check that compares:

- each validation command against the positive authority that permits it;
- each identity/routing field against the "exactly one value" rule;
- each persistence owner against the Worker's write authority;
- each project path or tool spelling against its durable owner.

This is adjacent to D-04 (self-check for omissions) and D-11 (no in-band
prompt repair) but distinct: the contradiction is between two explicit fields,
not an unstated omission, and the Worker can see it before executing. The cost
is one consumed exchange plus the Cooperator's attention, and the protocol
currently records it as a Worker BLOCKED report rather than an Orchestrator
readiness failure.

### ⭐ Proposed fix

Add one compact **Prompt Satisfiability Check** to the readiness review. It is
four questions, each answerable from the prompt itself:

```text
1 VALIDATION–AUTHORITY
  For every required validation command or observation, name the positive
  authority that permits it. If none exists, either grant it explicitly or
  delete the validation. A validation that requires a forbidden command is a
  prompt defect, not a Worker failure.

2 ROUTING COMPLETENESS
  Every identity/routing field contains exactly one concrete value. No
  `<select: ...>`, `<selected route>`, `TBD`, or unresolved skeleton
  placeholder survives into an issued prompt. Command templates such as
  `<sha>` and `<pytest-args>` are allowed only in prose, never in a routing
  field.

3 PERSISTENCE–AUTHORITY
  Split the delivery record into `Report author` and `Report persister` (or
  define `report-delivery: in-session`). A read-only Worker may author a
  report in-session; the Orchestrator may persist it. The two owners must not
  contradict the Worker's write authority.

4 DURABLE SPELLING
  Every project path, tool path, env var, and command name in the prompt is
  copied from its durable owner, not from memory or a previous handout. The
  `/opt/framenest` vs `/opt/fragenest` error is the measured example.
```

A single BLOCKED report is the most expensive possible feedback for a
four-line check. The check belongs to the Orchestrator's readiness review, not
to the Worker's task.

### Honest limits

One consumer, one prompt, one pin. The contradiction was real and measurable;
the proposed check is small enough to be adopted without a new protocol role.
The deeper point is D-04's: an Orchestrator cannot reliably self-review by
prose, so the check must name the specific comparison, not repeat "review for
contradictions."

---

## D-20 · "Read-only" conflates repository, host, and trace authority

### The defect

AP uses one phrase, "read-only", for three independent authority axes:

1. canonical repository mutation;
2. host or remote mutation;
3. trace/report artifact persistence.

A Worker can be read-only for the repository and host and still be required to
write its terminal report to the trace. When a prompt says "read-only, no file
writes" without decomposing the axes, the Worker is forced to return the report
in chat and the Cooperator becomes the courier (D-17/D-17b). The same collapse
can also forbid a legitimate trace artifact in an audit, or grant a repository
write because "the report must be persisted".

### Evidence

Kronika era 01: `02_planning_00.md` and `03_audit_00.md` both used "read-only"
and "do not write any file". The Planner's only file write happened after a
Cooperator direction; the audit report `03_report_00.md` was created manually
by the Cooperator. The audit report itself says "The report was returned in
this session and was not persisted." The report is a trace artifact; the
repository gate was clean. The confusion is measurable in the prompt and in
the manual file creation.

### Why AP permits it

The Common Worker Task Fields separate `Positive authority`, `Negative
authority`, `Side-effect authority`, and `Git authority`, but none of them
names trace persistence. The report contract says the Worker's output is the
report, not a file; the Meta storage contract says the prompt/report pair is
committed after the report exists, but it does not assign the file write. The
delivery record has a `Report persistence owner` but no `Report persistence:
direct-write | in-session-only` mode. The word "read-only" is doing three
jobs.

### Proposed fix

Add three explicit authority fields to every prompt and to the delivery record:

```text
Repository mutation: none | <exact paths>
Host/remote mutation: none | <exact commands>
Trace persistence: none | direct-write <exact trace path> | in-session-only
```

Defaults:

- read-only audit: repository none, host none, trace direct-write;
- read-only source review: repository none, host none, trace direct-write;
- current-session continuation: repository exact allowlist, host none, trace
  direct-write;
- in-session-only: only when the Cooperator explicitly selects it or the Worker
  has no trace-write capability.

The Worker writes only the exact report path; the Orchestrator reads it; the
Cooperator or authorized Git owner commits. This is a clarification, not a new
role or a new phase.

### Honest limits

One consumer, one era. The three-axis wording is a proposal; the governing AP
still wins. The key measured fact is that a prompt can be internally consistent
as prose and still force the wrong actor to do the file write.

---

## D-21 · AP maintenance has no standing owner or bootstrap instruction

### The defect

AP is a living protocol, but no role is instructed to read AP_DEFECTS.md,
capture defects during normal work, or process the backlog in an AP update. The
Cooperator has to re-explain the same lesson across projects. D-17 was recorded
in the Libre Tiles era and recurred in Kronika because it was not part of the
Orchestrator bootstrap or the AP update. The protocol-update task is treated as
a separate project, so the backlog is optional.

### Evidence

Kronika era 01: the Cooperator explicitly asked that the report-writing lesson
be written into AP_DEFECTS.md so he does not have to explain it to future
Orchestrators. The same courier trap was already D-17. AP_DESTILLED.md's top
note says "read this file second", but AP_DEFECTS.md is not in the per-role
reading spine or the continuation bootstrap. The current file's own header says
it exists "to be consumed by a protocol-update task"; nothing assigns that task
to any Orchestrator or makes it part of normal work.

### Why AP permits it

AP's bootstrap reads AGENTS.md and the pinned AP documents; AP_DEFECTS.md is a
consumer-owned meta artifact, not an AP document. There is no standing
instruction to read it or maintain it. The protocol-update task is treated as a
separate project, so the backlog can wait indefinitely.

### Proposed fix

Add the standing instruction in §0.0 of this file to the Orchestrator
restoration path:

- every Orchestrator reads AP_DEFECTS.md and AP_DESTILLED.md at restoration;
- every Orchestrator captures measured defects during normal work;
- AP maintenance is part of normal project work, not a separate logical whole;
- the AP-update Orchestrator processes every open entry, preserves accepted
  decisions, updates AP_DESTILLED.md, and records rejections with a reason;
- the Cooperator never re-explains a recorded defect.

Add a project-owned pointer in AGENTS.md (outside the AP managed block) so the
instruction survives consumer changes. Do not make AP_DEFECTS.md task
authority; it remains evidence for the update.

### Honest limits

The standing instruction is consumer policy, not AP semantics. It can be
adopted without a new AP release. The protocol-update Orchestrator still needs
the Cooperator's authority to change the canonical AP repository.

---

## D-22 · Trace persistence stops at the report file — Orchestrator-authored trace artifacts still lack a direct-persistence default

### The defect

AP `d7023cf` adopted the direct-write default for the **Worker terminal
report**. It did not complete the same reasoning for the rest of the activated
trace. In normal AP work the Orchestrator must persist:

- the exact issued Worker prompt;
- per-whole `00_notes.md` entries and handout revalidation records;
- opening/closing handouts and `xx_closure.md`;
- acceptance, phase-result, and disposition evidence when trace-local storage
  is activated;
- the exact pairing context needed to archive a prompt with its outcome.

Under the current workflow these are often shown in chat or declared as
"downloadable" and then left for the Cooperator to save into the trace
repository. The Cooperator becomes a file courier for Orchestrator-authored
artifacts even when the Worker writes its own report. The result is delayed
trace creation, missing opening notes, inconsistent filenames, and
project-owned rules that have to reinvent the trace workflow per consumer.

### Evidence — Ada Accumulation bootstrap (`ada-accumulation-ap-bootstrap`)

Measured at AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`:

1. The Orchestrator prepared the initial `01_planning_00.md` prompt, the
   revalidation record, and the later implementation prompt, but the initial
   workflow assigned prompt persistence to the Cooperator. The Cooperator
   manually saved prompt and report files into the local Meta checkout.
2. `00_notes.md` was not persisted before the first Planner prompt. It was
   later authored by the Orchestrator and supplied as exact text, leaving a
   recorded opening-notes gap.
3. Manual file plumbing produced observable artifact-quality defects:
   - `01_report_00.md` stored a plan narrative rather than the required
     standard terminal report;
   - `01_implementation_02.md` stored a chat wrapper with fenced prompt text
     instead of the exact issued prompt;
   - `01_report_02.md` was a byte-identical duplicate of the earlier completion
     report (`01_report_01.md`) with coordinates `01/02`, not the required
     `01/03` implementation report.
4. After the Cooperator explicitly instructed direct Meta persistence, the
   Orchestrator wrote `00_notes.md` and `02_implementation_00.md` directly, and
   the assigned Worker in fresh session `02/01` direct-wrote the exact
   `02_report_00.md` successfully. The Worker report was valid, hashed, and
   read back, with no Cooperator file copy needed.
5. The approved project-owned `AGENTS.md` rules had to be rewritten during the
   bootstrap to say that the Orchestrator persists prompts/notes and the
   assigned Worker persists its terminal report. That consumer-local amendment
   is evidence of a missing universal workflow rule, not a product decision.

### Why AP permits this

RF-19's direct-write default is explicitly scoped to the **assigned Worker's
terminal report** and to a Planner preparing its exact received prompt. It does
not state that an Orchestrator with trace-checkout access directly persists
its own prompts, notes, handouts, revalidation, closure, or acceptance records.
The common delivery record can name persistence owners, but there is no default
that makes the Orchestrator the normal persister of Orchestrator-authored trace
artifacts. Without that default, "prepared as a downloadable file" is
indistinguishable from "persisted in the trace", and the Cooperator is again
the fallback courier.

The gap is especially costly in Cooperator-mediated workflows: the Cooperator
may be the only actor with the trace checkout open, yet the artifact was
authored by the Orchestrator. Copying it is mechanical plumbing, not a material
human decision.

### Proposed fix

1. **Complete the direct-write default for all trace artifacts.** When an
   external trace is activated and the Orchestrator has access to the trace
   working copy, default to:
   - Orchestrator persists the exact issued prompt, notes entries, revalidation
     records, handouts, closure, and applicable Orchestrator-authored evidence;
   - assigned Worker persists the exact terminal report (existing `d7023cf`
     rule);
   - Cooperator manual relay remains an explicit fallback for missing
     capability or explicit Cooperator selection, not the default.
2. **Make the delivery record authoritative and complete.** Every prompt
   delivery record names:
   - the exact prompt and report destinations;
   - `Prompt persistence owner` and `Report persistence owner`;
   - whether the Orchestrator or Worker has direct-write capability;
   - any relay basis, exact path, and collision/readback checks.
3. **Apply the same RF-19 safety invariants to Orchestrator writes.** Exact
   path authority, no symlink escape, no overwrite of existing artifacts, no
   reconstruction of unavailable bytes, readback before relying on persistence,
   public-safe content, and preservation of historical provenance.
4. **Keep Orchestrator trace persistence separate from task authority.** Writing
   `00_notes.md` or a prompt does not grant the Orchestrator project, Git,
   publication, or closure authority beyond its current role and grant.
5. **Consumer rules need only point to the activated trace grammar.** A project
   should not need to invent a sentence such as "Orchestrator persists prompts;
   Worker persists reports" in every `AGENTS.md`; it should be the AP/Meta
   default once trace persistence is activated.

### Honest limits

- One bootstrap witness shows the friction most clearly; the same pattern is
  present in earlier Meta traces previously recorded under D-17/D-17b/D-20.
- A Client that cannot write the trace must still be allowed to return exact
  content for a named capable persister. The default must be capability-aware.
- Orchestrator trace writes remain historical evidence and never become AP or
  project authority.
- This does not authorize arbitrary filesystem writes; the trace path and
  lifecycle remain bounded.

---

## D-23 · Trace Git archival and bounded Worker Git autonomy have no default lane separate from project publication

### The defect

Even after D-17/D-20/D-22 make the files land in the trace directory, AP has no
complete, autonomous **trace-repository Git lane**. The Cooperator remains the
default Git actor for the trace repository, while the project repository has
separate exact Git rules aimed at source/publication. This creates three
recurring costs:

1. **Unarchived trace pairs.** A prompt and report exist as working-tree files,
   but the required first-add-together commit is left for the Cooperator. The
   trace can stay untracked or dirty for a whole logical whole.
2. **Stale or diverged trace checkouts.** A long-lived local trace clone can be
   behind a public trace branch. In this bootstrap the local Meta checkout was
   at `bb274bdd179e1038da0d3679fea214dd81128fe4`, while the observed public
   `cisarik/meta` `main` was
   `139ba143cfb3490289290749625a9661eff76f9e`, 30 commits ahead. Without an
   authorized fetch/fast-forward/commit/push lane, the Orchestrator could only
   write files into the stale checkout and leave archival unresolved.
3. **A needless human Git hop for Workers.** Workers can lawfully be granted
   exact Git authority, but ordinary implementation envelopes and trace
   deliveries still default to "Worker stages, Cooperator commits". The
   Cooperator spends attention on mechanical Git steps instead of direction,
   review, and material decisions. The user's explicit request in Ada
   Accumulation was for Workers to have the same bounded Meta/Git autonomy so
   development is not slowed by manual plumbing.

### Evidence — Ada Accumulation bootstrap and the wider Meta archive

- The accepted Worker session `02/01` was authorized to stage five project
  paths but explicitly prohibited from commit/push; the local root commit was
  then performed by the Cooperator as a separate manual hop. The commit itself
  is valid and public equality was later observed, but the workflow is slower
  and produces an extra authority boundary for every bootstrap.
- The assigned Worker direct-wrote `02_report_00.md` to the exact local Meta
  destination and the Orchestrator wrote `02_implementation_00.md` and notes,
  yet all Meta artifacts remained untracked because no trace Git grant existed.
- The local Meta branch was 30 commits behind the public branch. Without
  fetch/fast-forward/commit/push authority, autonomous file persistence cannot
  satisfy the Meta requirement that prompt/report pairs be first-added together
  in one commit after the report exists.
- Earlier D-17/D-17b evidence already measured the Cooperator's manual courier
  burden. The Ada bootstrap shows the next layer: even correct direct-written
  files require an unassigned Git step, so the human remains the courier at the
  repository boundary.
- The Cooperator's explicit instruction in this whole was: "ukladaj
  automaticky do meta repa ... nech riesia meta repo autonomne" — the intended
  outcome is autonomous trace file and Git work by Orchestrators/Workers, not
  merely better chat text.

### Why AP permits this

- AP's Git rules are conservative and correct: every Git write needs exact
  task-specific authority, and publication remains distinct from
  implementation. But the protocol does not provide a separate, explicit
  **trace-repository Git authority** record, nor a default owner for the
  prompt/report first-add commit.
- Meta's own README says that in ChatOrchestrator workflows Meta Git operations
  belong to the Cooperator. That convention protects the trace, but it also
  makes the Cooperator a permanent Git courier whenever the trace is active.
- The existing `Git publication owner` field in the delivery record names an
  actor; it does not define the operations, repository boundary, divergence
  handling, or which actor may fetch/fast-forward/commit/push a trace pair
  without granting project publication.
- Generic project Git authority and trace Git authority are not distinguished:
  a Worker may be allowed to commit project files but not touch the trace, or
  allowed to write a trace report but not archive it. The axes are entangled.

### Proposed fix

1. **Add a first-class trace Git authority lane**, separate from project
   repository/publication authority. Every activated trace delivery record
   names an exact `Trace Git publication owner` (and the exact trace repo root,
   remote, branch, and allowed operations).
2. **Default the trace archive owner to a capable direct participant**:
   - Orchestrator owns archival of Orchestrator-authored prompts, notes,
     revalidation, closure, and completed prompt/report pairs when it has the
     trace checkout and exact Git grant;
   - assigned Worker may be granted exact pairing/commit/push for its own
     completed pair after the report exists when its client permits and the
     prompt states the exact paths;
   - Cooperator is the fallback when neither capable actor has the grant or
     when the Cooperator explicitly chooses to retain Git control.
3. **Define the safe trace Git operations**:
   - read/status/remote verification;
   - fetch plus fast-forward-only integration of the trace branch (never reset,
     merge with unreviewed changes, rebase published history, or force);
   - path-scoped `git add -- <exact prompt/report/notes paths>` (no `git add .` or
     `-A`);
   - one commit after the outcome exists, first-adding prompt and report
     together in the same commit;
   - normal non-force push to the declared trace branch when authorized;
   - direct public readback of commit/ref equality.
4. **Fail closed on trace divergence**: dirty unrelated owner work, untracked
   path collisions, non-fast-forward public state, authentication failure,
   missing credentials, or unknown remote stops archival without rewriting
   history or selecting a guessed path.
5. **Allow bounded project Git preauthorization for implementation Workers**
   as a first-class optional envelope:
   - when the Cooperator has already approved the exact implementation slice,
     commit subject, and (optionally) non-force push target, the Worker may
     perform the local commit and, if explicitly authorized, the normal push
     after all gates and public readback;
   - no force push, history rewrite, tag, configuration change, or widening of
     the path allowlist;
   - the Cooperator retains authority to withhold or require separate
     publication approval where the material risk demands it.
6. **Update prompt satisfiability** to compare:
   - project mutation allowlist;
   - trace file persistence paths/owners;
   - trace Git owner and exact operations;
   - project Git owner/commit/push authority;
   - remote/root/branch identity and readback requirements.
   A prompt must never leave the pair unarchivable because no actor owns the
   trace commit.
7. **Keep constants explicit and public-safe**: no secrets, personal data, or
   private paths in trace commits; trace visibility remains declared.

### Honest limits

- Trace repositories are optional and can be private or hosted differently; the
  lane must be configuration-driven, not a hardcoded path or vendor.
- Granting a Worker trace Git authority is still an exact bounded grant; it
  does not create standing authority, credentials, or project publication
  rights. Destructive history operations and force pushes remain prohibited.
- Local trace clones may be behind or have unrelated uncommitted work; the
  correct behavior is safe fast-forward plus path-scoped archival or a stop,
  not automatic repair or guessed recovery.
- Some clients cannot access the trace repository or Git credentials. The
  fallback to a named capable persister remains valid and must be stated
  explicitly in the delivery record.
- This does not erase the Cooperator's ownership of material publication,
  production, accounts, credentials, or security decisions; it removes only
  routine file and trace-Git plumbing from the Cooperator path.

---

## 3. The workflow this session converged on, as a candidate AP shape

⚠ This section is **not** a defect. It is the positive form of D-01, D-06, D-07 and D-09, written out
so a protocol-update task has something to adopt rather than only things to remove. It is the
Cooperator's brainstorming plus what I measured executing it.

```text
1  ORCHESTRATOR reads the protocol once, in distilled form, and owns the problem domain.
   ⇒ It is the only participant that should ever read AP end to end.
2  TRIVIAL work is done ORCHESTRATOR-DIRECT. No Worker, no prompt file, no duplicate verification.
   Gates proportional to blast radius. Evidence permanently marked non-independent.
   ⇒ D-05 names the mode; D-09 prices it.
3  REAL work goes to a Worker as a COMPACT prompt: one outcome, the smallest authority that reaches
   it, AP by CITATION with line ranges, and an explicit "AP wins — stop and report" clause.
   ⇒ D-07. Many small Workers are fine; delivery is not authority.
4  The WORKER analyses the grant BEFORE executing, executes, verifies BASIC correctness, and then
   analyses the APPROACH — returning defects in the Orchestrator's prompt, plan and sequencing.
   ⛔ It does not write long prose. It does not run every suite. It verifies what could be wrong.
   ⇒ D-01 makes this required; D-02 and D-12 keep it short.
5  The ORCHESTRATOR treats every report as a CLAIM, re-measures what matters, and — this is the part
   that produced everything good here — CORRECTS ITS OWN ORCHESTRATION from the critique.
6  TESTS are their own punchy exchange, commissioned only after step 5 has decided what is worth
   asserting. ⇒ this is how "nezmyselne testy" stop being written and stop being run.
7  INDEPENDENCE is bought exactly once, at the tier that requires it, and it is the one thing the
   Cooperator must route by hand. ⇒ D-10 keeps this intact and names the cheap middle.
```

⚠ **The one thing I would tell a protocol author about step 4.** It works because of the two labels,
not because of the volume. MEASURED and LEAD, kept strictly apart, with the Worker forbidden to leave
an item unlabelled. In the previous era an unlabelled LEAD was acted on as a measurement and became a
production defect. **The labels are the entire mechanism.**

---

## 4. What to change first

```text
1  D-01  add `Orchestration critique` to the report's compact core, with MEASURED/LEAD labels, and
         state in AP.md:1406-1441 that critiquing the grant is part of the task.
         ⇒ cheapest change, largest measured effect. Twelve defects in one whole came through an
           unofficial version of it.
2  D-09  add `Overhead budget: minimal | proportionate | full`, selected by consequence, and merge
         the report-shape consequence into the tier table (D-02, D-12).
         ⇒ stops the protocol manufacturing the work D-01 then has to catch.
3  D-04  give an enumeration a declared status and make widening it a Worker obligation.
         ⇒ three consecutive exchanges in this whole failed on exactly this.
4  D-07  per-role reading by citation, with a fail-closed "AP wins, stop and report" clause.
5  D-11  the additive-only amendment instrument.
6  D-06  split the subagent sentence: delivery is free, independence is not.
7  D-05  `Execution mode: orchestrator-direct | worker-delegated`, and deprecate both informal names.
8  D-10  name the context-isolated middle class, forbid it from satisfying E3/E4.
9  D-03  validation proportionality: a zero-mutation exchange owes the repository gate and nothing more.
10 D-08  promote AP.md:1366-1370 to a premise; add punchiness to the readiness review. Keep the name.
```

⭐ **REVISED ORDERING after D-13, D-14 and D-15 were measured.** Insert them like this, and the reason
is that two of the three are nearly free:

```text
after D-01, before D-09
   D-13  the Handout Integrity Record. ⇒ SIX ROWS, and the one that matters — `Coordinate review` —
         is one line. It converts unknowable staleness into bounded staleness, and this whole proved
         the need by shipping a handout that passed its own review twice and was wrong nine times.
after D-13
   D-15  promote era 10's own precedence rule plus the `sections that remain LIVE` row. ⇒ ZERO design
         work: `BRAINSTORMING.md` §2.2 already contains D1-D5 and eleven months of practice back it.
anywhere, it is independent of the rest
   D-14  the Selection Echo. ⇒ ONE LINE OF OUTPUT, and it is the only defect in this file whose
         measured cost is a session's work thrown away rather than tokens spent.
with D-09, because they are the same table
   D-16  `Deliverable tier spread`, with a split obligation at two tiers or more. ⇒ It is the reason
         this whole's single best artifact — a nineteen-item inventory that found seven sites the
         Orchestrator did not have — was produced under HIGH context pressure and then truncated.
before any multi-worker whole starts
   D-17  autonomous Worker report archiving: direct write to `meta/.../xx_report_xx.md` to eliminate
         the human courier bottleneck.
   D-18  clean-slate data policy in dev/alpha: purge discardable historical state rather than spending
         80% of planning tokens inventing brittle backwards-compatibility shims.
```

⛔ **AND ONE THING TO CHANGE FIRST THAT IS NOT A PROTOCOL EDIT.** D-03b: require every project
standing condition to carry an `Applies to:` clause, and read a condition without one at its
NARROWEST defensible scope. That is a consuming-project change, it needs no AP release, and it removes
the class of conflict where a successor is accused of breaking a rule that was never about its work.

⭐ **FOR THE NEXT AP UPDATE, before any other change:**

```text
D-17b/D-20  make report direct-write the default; separate repository, host and
            trace authority. This is the cheapest fix for the most repeated
            human cost, and it is the Cooperator's explicit instruction.
D-19        add the four-line prompt satisfiability check to the readiness review.
D-21        add the standing AP-maintenance instruction to the Orchestrator
            bootstrap and to AP_DESTILLED.md.
D-22/D-23   complete trace persistence for Orchestrator-authored artifacts and
            add a bounded trace-Git + Worker-Git autonomy lane so the Cooperator
            is not a file/Git courier. Use the ready-to-use seed prompt in §8.
```

## 5. Honest limits of this document

```text
· ONE SESSION of evidence, one project, one Cooperator, one pin. Every defect is real here; none is
  proven general. A protocol-update task should look for a second witness before rewriting AP.
  ⭐ EXCEPTION, and it is the reason the revision was worth making: D-01 and D-04 NOW HAVE a second
  witness that is structurally independent of me — a fresh acceptance session, not my subagent, which
  honoured R-J without being told it and reported my own over-collection back to me. D-13 has three
  independent instances inside one artifact. D-15 has two eras.
· D-13, D-14 and D-15 were caused by ME as well, and later than the first twelve, which means the
  first twelve did not inoculate me against them. ⛔ That is worth stating plainly: writing a defect
  report about your own failure mode does not stop the failure mode. Only a mechanism does.
· I am not a neutral party. Twelve of the defects catalogued in D-01 are MINE, so a reader may
  reasonably suspect I am designing a protocol that forgives my own failure mode. The counter-evidence
  is that D-01's fix makes those failures MORE visible, not less.
· I have not measured what the fixes cost. `Orchestration critique` as a required field will produce
  false positives, and D-11's amendment instrument is exactly the kind of small convenience that
  erodes into an implicit grant if it is not policed.
· Nothing here touches the parts of AP that worked without complaint all session: the coordinate
  contract, the five recovery classes, fail-closed classification, the closure record, and the
  refusal of a Worker to execute a defective grant. ⛔ Those carried this session. Do not trade them
  for throughput.
```

---

## 6. How the AP-update Orchestrator should update AP_DESTILLED.md

This section is the handoff checklist. It is advice to the Orchestrator of the
next canonical AP update; it is not a second semantic owner. The governing AP
and the AP repository's own review decide the final wording.

### 6.1 Process the backlog, do not re-explain it

- Read this file and `AP_DESTILLED.md` before the update.
- For every open entry (including D-01..D-18, D-17b, D-19, D-20 and D-21):
  accept, reject with a reason, or carry forward with an owner.
- Do not silently drop an old entry because it is old.
- Do not ask the Cooperator to re-explain a recorded defect.
- Preserve accepted decisions and the existing AP pin semantics unless the
  entry explicitly changes them.
- Record the disposition in the AP update's own report or ledger.

### 6.2 The report-persistence changes (D-17b, D-20)

Add to `PROMPT_CONTRACTS.md`:

```text
Report author: WORKER
Report persister: WORKER | ORCHESTRATOR
Report persistence: direct-write <exact trace path> | in-session-only
Repository mutation: none | <exact paths>
Host/remote mutation: none | <exact commands>
Trace persistence: none | direct-write <exact trace path> | in-session-only
```

Default: direct-write. The Worker writes the exact report file before the
terminal notice and reads it back; it writes no other file. The Orchestrator
verifies the report and the Cooperator or authorized Git owner commits the
prompt/report pair. `in-session-only` is an exceptional Cooperator choice.

Add to `AP_WORKER.md` reporting:

- the Worker writes its own report file; "output is your report" means the
  content, not the delivery channel;
- readback and exact path;
- no other file.

Add to `AP.md` §13/RF-19:

- trace artifact persistence is not repository mutation;
- the report file is part of the trace, not the application allowlist.

### 6.3 The prompt-satisfiability changes (D-19)

Add the four-line pre-dispatch check:

```text
VALIDATION–AUTHORITY  every required command has a named positive authority
ROUTING               exactly one concrete value; no unresolved placeholders
PERSISTENCE           report author/persister and repository/host/trace axes are explicit
SPELLING              every path, tool, env var and command name comes from its durable owner
```

Add the blocked-first-exchange rule:

- a blocked `01/01` consumes the coordinates;
- the next fresh session is `02/01`;
- the trace filename is `02_planning_00.md`, not the Cooperator's expected
  `01_planning_00.md`;
- a true restart needs a new logical-whole identity.

### 6.4 The AP-maintenance changes (D-21)

Add the §0.0 standing instruction to:

- the Orchestrator restoration reading;
- the `AP_DESTILLED.md` reading floor;
- the project `AGENTS.md` AP block or a project-owned pointer outside the
  managed block;
- the AP-update Orchestrator's own checklist.

The instruction: AP is a living protocol; every Orchestrator reads
`AP_DEFECTS.md` and `AP_DESTILLED.md` at restoration, captures measured defects
during normal work, and treats AP maintenance as part of normal project work,
not a separate logical whole. The AP-update Orchestrator processes the backlog
and updates `AP_DESTILLED.md` in the same task.

### 6.5 What to update in AP_DESTILLED.md

- §5.4 Archival discipline: state that the Worker writes the report file; the
  Git first-add is separate and remains the authorized owner's act.
- §16 Meta storage contract: state that the Worker writes the report; the pair
  is committed after the report exists.
- §17.3: make direct-write the default; keep in-session-only exceptional.
- Add §17.6 Report persistence is the Worker's job.
- Add §17.7 Three read-only axes.
- Add §17.8 Standing AP-maintenance instruction.
- Add the four-line check to §8 Building a prompt and §14 fresh-Orchestrator
  errors.
- Keep the `9c5cc44` line references historical; add a measured-after-pin note.

### 6.6 Do not

- Do not make `AP_DEFECTS.md` task authority.
- Do not add a new persistent role or phase for report writing.
- Do not allow a Worker to commit its own report pair; authorship and Git
  publication stay separate.
- Do not turn "direct-write" into permission to write arbitrary files.
- Do not require a full suite or a browser for a report write.
- Do not let the Cooperator become the courier again.

---

## 7. Disposition record — AP d7023cf (ADR-0026)

```text
AP commit       d7023cf037f6d17885c3ede5c04812c61640da50 (public main; ADR-0026)
Acceptance      fresh independent re-audit 04/01, acceptance-PASS
Consumer pin    Kronika .ap gitlink d7023cf since Kronika 246c9f86b72e652cd36ed0d9f4e19e77f972df91
Source          the approved plan, section F, in
                projects/ap/10/00-master-orchestrator-and-report-persistence/01_report_00.md;
                AP owners re-measured at d7023cf on 2026-11-08
Entries         23: D-01..D-21 plus D-03b and D-17b; none dropped
```

This section is evidence, not task authority. It records how the AP update of
2026-11-08 disposed of every open entry, as §0.0 and §6.1 require. The bodies of
D-01..D-21, D-03b and D-17b above are unchanged: they remain the measurements as
written under their own pins. Where a body proposes a field or wording that AP
adopted in a different form, the entry below says so; the body is not
rewritten. Evidence names the AP owner at `73e20ef` (the plan's baseline) and,
for adopted entries, at `d7023cf`. Anchors and headings are the durable keys;
line numbers are at `d7023cf`.

```text
already-implemented  8   D-01 D-03 D-06 D-07 D-10 D-14 D-15 D-18
accept               6   D-13 D-17 D-17b D-19 D-20 D-21   (all adopted at d7023cf)
carry-forward        5   D-02 D-03b D-04 D-11 D-12
reject               3   D-08 D-09 D-16
superseded           1   D-05
total               23
```

- **D-01 — already-implemented.**
  - Owner: AP.
  - AP owner: §17 Compact Communication, "Every terminal report includes compact Orchestration critique" with MEASURED and LEAD (`AP.md:3086`; `PROMPT_CONTRACTS.md` Worker Report Header).
  - Evidence: present at `73e20ef` (ADR-0023); unchanged by ADR-0026.
  - Proposed change: none.
- **D-02 — carry-forward.**
  - Owner: a future AP whole selected by the Cooperator.
  - Reason: out of scope for this update; partial coverage exists.
  - Evidence: `PROMPT_CONTRACTS.md` "Summarize command execution. Include full output only for failures…"; ADR-0023 rejected a universal word cap (Alternatives and Dispositions).
  - Proposed change: none now.
- **D-03 — already-implemented.**
  - Owner: AP.
  - AP owner: §12 Validation, "Determine project-gate applicability before prompt issuance" and "Do not repeat a broad check without relevant candidate/environment change, failure, or a named unresolved concern" (`AP.md:2422-2426`).
  - Evidence: present at `73e20ef` (ADR-0017, ADR-0023).
  - Proposed change: none.
- **D-03b — carry-forward (consumer-owned).**
  - Owner: the consuming project's rules.
  - Reason: the scope of a project standing condition belongs to the project.
  - Evidence: §12 requires determining project-gate applicability (`AP.md:2422-2423`).
  - Proposed change: none in AP.
- **D-04 — carry-forward.**
  - Owner: a future AP whole.
  - Reason: the coverage rule exists; the proposed `Enumeration status` field has one witness so far.
  - Evidence: §14 "Copied inventories identify their coverage; a search pattern alone proves no universal absence" (`AP.md:2870-2871`); ADR-0023 "Historical search inventories establish their stated coverage, not universal absence".
  - Proposed change: none now.
- **D-05 — superseded.**
  - Owner: AP.
  - AP owner: §3 Orchestrator and ChatOrchestrator access profiles and RF-02's direct-versus-Worker boundary; at `d7023cf` also the session scope (`AP.md#orchestrator-session-scope`), which adds no role.
  - Evidence: access profiles at `73e20ef` (ADR-0020, ADR-0023).
  - Proposed change: none in AP. Kronika `AGENTS.md` still uses the historical label "Agent Orchestrator"; that is consumer lag carried forward to Kronika (plan MEASURED-9).
- **D-06 — already-implemented.**
  - Owner: AP.
  - AP owner: §3, the Cooperator selects manual delivery or subagent/session dispatch once around the first Planner; dispatch delivers one complete prompt into one concrete session, and inherited context never proves independence (`AP.md:941-959`).
  - Evidence: present at `73e20ef` (ADR-0019, ADR-0023, and ADR-0025 for full Orchestrators with authorized dispatch).
  - Proposed change: none.
- **D-07 — already-implemented.**
  - Owner: AP.
  - AP owner: the Per-Role Minimum-Reading Spine (`AP.md:63`); P19 Dense Grant by Citation (`PROMPT_ENGINEERING_PATTERNS.md`); Semantic Authority, where a conflict stops.
  - Evidence: present at `73e20ef` (ADR-0020, ADR-0021).
  - Proposed change: none.
- **D-08 — reject.**
  - Owner: AP.
  - Reason: ADR-0023 rejected a protocol rename, and the closure precedence already exists: "identification of exact missing evidence takes precedence over more analysis" (`AP.md:1124`).
  - Evidence: ADR-0023, Alternatives and Dispositions.
  - Proposed change: none.
- **D-09 — reject.**
  - Owner: AP.
  - Reason: ADR-0023 rejected a mandatory overhead record for lack of demonstrated need.
  - Evidence: ADR-0023, Alternatives and Dispositions.
  - Proposed change: none.
- **D-10 — already-implemented.**
  - Owner: AP.
  - AP owner: RF-05 (fresh is not independent); the Fresh Evidence Probe and Diagnostic profiles.
  - Evidence: ADR-0023 "Self-review remains useful without becoming independent acceptance".
  - Proposed change: none.
- **D-11 — carry-forward (deferred).**
  - Owner: ADR-0023's deferral.
  - Reason: concurrent effects and changed assumptions need safe re-gating; the satisfiability check at `d7023cf` reduces the need.
  - Evidence: ADR-0023 "A generic in-band additive amendment … is deferred … use a complete compact renewed grant to the healthy current Worker instead".
  - Proposed change: none.
- **D-12 — carry-forward.**
  - Owner: a future AP whole, together with D-02.
  - Reason: the same family as D-02.
  - Evidence: the tier owners in RF-07.
  - Proposed change: none now.
- **D-13 — accept (partially implemented at `73e20ef`); adopted at `d7023cf`.**
  - Owner: this whole, `00-master-orchestrator-and-report-persistence`; delivered into AP.
  - AP owner: §14 handout readiness, "Copied inventories identify their coverage" (`AP.md:2870`), plus the handout revalidation record of `AP.md#run-level-handouts` (`AP.md:2933-2941`) and its `Not revalidated` row (`PROMPT_CONTRACTS.md` Handout Revalidation Record).
  - Evidence: at `73e20ef`, §14 readiness only; at `d7023cf`, a provisional handout must be revalidated fact by fact before the first Planner prompt. The full Handout Integrity Record proposed in the body was not adopted.
  - Proposed change: implemented as the revalidation record with its `Not revalidated` row; no further change in this update.
- **D-14 — already-implemented.**
  - Owner: AP.
  - AP owner: §3 Communication Routing, "A response such as A may select a clearly bounded option in established context. Continue resumes a clearly established next step within existing authority; it neither renews an expired Worker grant nor creates unexpressed scope" (`AP.md:1250-1252`).
  - Evidence: ADR-0023 decision 13.
  - Proposed change: none.
- **D-15 — already-implemented (semantics).**
  - Owner: AP; local file naming belongs to the trace's own documentation (the Meta README handoff/closure sequence).
  - AP owner: §14 predecessors and supersession, "Newer time or filename never automatically supersedes accepted decisions" (`AP.md:2869`); at `d7023cf` a material rewrite of a provisional handout is a successor handout (`AP.md:2937-2939`).
  - Evidence: ADR-0023; ADR-0026 decision 3.
  - Proposed change: the run-level successor rule, implemented at `d7023cf`.
- **D-16 — reject.**
  - Owner: AP.
  - Reason: ADR-0023 rejected a numeric tier-spread split.
  - Evidence: ADR-0023, Alternatives and Dispositions.
  - Proposed change: none.
- **D-17 — accept; adopted at `d7023cf`.**
  - Owner: this whole; delivered into AP.
  - AP owner: RF-19 `AP.md#direct-write-report-persistence` (`AP.md:495-508`): when an activated delivery record names a report destination and the client permits the write, the default persister is `Report persistence owner: assigned WORKER` with matching `Trace persistence`; a relay needs an explicit Cooperator selection or a recorded missing capability. Worker steps: `AP_WORKER.md` Reporting.
  - Evidence: at `73e20ef`, RF-19 permitted capable persistence but set no default (ADR-0023 decisions 6 and 7).
  - Proposed change: the direct-write default, implemented. The body's Meta-specific path is adopted in consumer-neutral form: the destination comes from the delivery record.
- **D-17b — accept; adopted at `d7023cf`.**
  - Owner: this whole; delivered into AP.
  - AP owner: the RF-19 default plus §5 `AP.md#mutation-axes` (`AP.md:1384-1400`) and the consistency rules P1–P5 (`PROMPT_CONTRACTS.md` Cooperator Delivery and Trace Destination Record).
  - Evidence: as D-17.
  - Proposed change: the default plus the mutation axes, implemented. Not adopted: the body's `Report persistence: direct-write <path> | in-session-only` field. The existing `Report persistence owner` plus `Trace persistence` express it, and `in-session-only` corresponds to the relay case of P2.
- **D-18 — already-implemented.**
  - Owner: AP.
  - AP owner: the §5 data-decision check, "Development status alone authorizes no deletion" (`AP.md:1345`).
  - Evidence: ADR-0023 "Development status does not authorize data purging".
  - Proposed change: none. The body's `clean-slate-permitted` default is rejected; an accepted Cooperator purge decision is reused instead (`AP.md:1340-1343`).
- **D-19 — accept; adopted at `d7023cf`.**
  - Owner: this whole; delivered into AP.
  - AP owner: §7 `AP.md#prompt-satisfiability-check` (`AP.md:1813-1827`); the blocked-first-exchange part in RF-19 `AP.md#consumed-coordinates` (`AP.md:427-442`) and Planning Budget and Expiry (`AP.md:593-597`); example `PROMPT_CONTRACTS.md` Blocked First Exchange Example.
  - Evidence: at `73e20ef`, §7 "every action fits the grant" only (partial).
  - Proposed change: the four comparisons and consumed coordinates, implemented. Not adopted: the `Report author` / `Report persister` split in comparison 3 (the persistence owners, the mutation axes and the completion route are compared instead), and any attestation field or checker (ADR-0026, Rejected Alternatives).
- **D-20 — accept; adopted at `d7023cf`.**
  - Owner: this whole; delivered into AP.
  - AP owner: §5 `AP.md#mutation-axes`; spelling `PROMPT_CONTRACTS.md` Mutation Axes Record.
  - Evidence: at `73e20ef`, side-effect classes and probe mutation domains only (partial).
  - Proposed change: the three axes with *read-only* per axis, implemented. The adopted `Trace persistence` values are `none | direct-write <exact trace paths>`; `in-session-only` is not a value (relay, P2).
- **D-21 — accept (consumer-neutral form); adopted at `d7023cf`.**
  - Owner: this whole; delivered into AP.
  - AP owner: §13 `AP.md#standing-ledger-maintenance` (`AP.md:2761-2777`), with the RF-09 capsule pointing to it.
  - Evidence: at `73e20ef`, the RF-09 ledger and Stage 1 discovery only (partial).
  - Proposed change: the standing duty, implemented. Declared ledger storage stays in the consuming repository (Cooperator decision CD-2, option K1). This file stays Cooperator-owned cross-project evidence that a task may cite; it never becomes AP authority. The body's project-owned `AGENTS.md` pointer is consumer work and was not part of this update.

The §6 checklist above is historical. Its §6.2 field block (`Report author`,
`Report persister`, `Report persistence`, `in-session-only`) was not adopted, as
D-17b and D-20 record, and its §6.3 restart bullet is superseded by the corrected
§0.0 sentence and `AP.md#consumed-coordinates`.

---

## 8. Ready-to-use seed prompt — self-generating handout for the AP trace and Git autonomy upgrade

This is a **proposed Cooperator seed prompt**, not AP authority and not a Worker
grant. It is written so the receiving Orchestrator creates its own opening
handout and notes from the current repositories and `AP_DEFECTS.md`, instead of
making the Cooperator pre-author a handout or re-explain D-22/D-23. Verify all
placeholders against current repository state before use.

````markdown
# AP Upgrade — Trace Repository Autonomy and Bounded Git Lane

You are the ORCHESTRATOR for the next canonical Analytic Programming upgrade
logical whole. This seed opens a fresh Orchestrator session; it grants no
implementation, repository, Meta Git, publication, deployment, credential, or
account authority. Begin read-only and preserve all current owner work.

Capability profile: Orchestrator
Orchestrator session scope: logical-whole
Logical whole identity: ap-trace-and-git-autonomy-upgrade
Development run identity: not-applicable
Phase: Restoration / Orchestrator opening

## 1. Required reading and source order

Read in this order and verify identities before relying on them:

1. The canonical AP repository `https://github.com/cisarik/ap` and its current
   governing revision, plus `AP.md`, `AP_ORCHESTRATOR.md`, `AP_WORKER.md`,
   `PROMPT_CONTRACTS.md`, `INTEGRATION.md`, `ARTIFACT_LIFECYCLE.md`,
   `UPDATING.md`, and `README.md` from that immutable revision.
2. `AP_DEFECTS.md` from the current verified `cisarik/meta` working copy:
   - §0.0 Standing instruction to every Orchestrator;
   - D-22 and D-23 in full;
   - §4, §5, §6 and §7;
   - this §8 seed as the opening instruction.
3. `AP_DESTILLED.md` from the same verified Meta source.
4. The `cisarik/meta/README.md` storage conventions, current local checkout
   state, public `main`, and collision conditions under `projects/ap/`.
5. Any applicable Cooperator instructions delivered with this prompt.

`AP_DEFECTS.md` is evidence, not AP authority. Current Cooperator decisions and
the governing AP remain authoritative. If sources conflict, stop and report the
exact conflict instead of guessing.

## 2. Opening sequence — generate your own handout and notes

Before issuing any Worker prompt:

1. **Verify repositories.** Record the physical roots, canonical remotes,
   branch/head/cleanliness, current AP and Meta commits, and any divergence.
   Preserve unrelated untracked work. Do not fetch, reset, clean, commit, or
   push unless a separate exact Git grant exists.
2. **Allocate the trace location.** Determine the next collision-free Meta
   archive-sequence and logical-whole-sequence under `projects/ap/` according
   to the Meta README and any existing run map. Use
   `projects/ap/<archive-sequence>/<logical-whole-sequence>-ap-trace-and-git-autonomy-upgrade/`.
   If allocation is ambiguous, an existing run map owns the order, or a
   collision occurs, stop and ask the Cooperator for the exact destination.
3. **Author your own opening handout.** Create the exact
   `00_handout.md` for this whole in that directory. It must be
   Orchestrator-authored, state its author and persistence owner, and include:
   - logical-whole identity, capability profile, session scope, phase, date;
   - the Cooperator-selected objective and exclusions;
   - the measured D-22/D-23 problem, evidence, and why the upgrade matters;
   - current verified repository/pin/Meta anchors and observation limits;
   - retained decisions, superseded claims with reasons, and open questions for
     the initial Planner;
   - exact scope of the AP-upgrade task, authority boundaries, and what is
     prohibited;
   - the trace-repository and Git-autonomy outcomes the Planner must design;
   - next bounded step and required client/native mode;
   - a clear statement that the handout is historical continuity, not task
     authority or an implementation plan.
   Do not mark it `provisional` unless the Cooperator explicitly chose
   run-level provisional handling. If an earlier handout exists at the chosen
   location, do not overwrite it; stop and reconcile.
4. **Open `00_notes.md`** in the same directory with a dated opening entry,
   selected delivery, authority state, persistence owner, and any handout
   revalidation required by AP/Meta.
5. **Prepare the initial Planner.** Issue one complete read-only initial Planner
   prompt for fresh Worker session `01`, exchange `01`, phase `planning`,
   `Native planning mode: required`, approval-gated, with a separate standard
   terminal report. It must require a repository-grounded implementation plan
   for the canonical AP update; it must not implement anything.
6. Present the visible delivery capsule to the Cooperator and stop. Do not
   deliver the Planner prompt yourself unless the current Cooperator instruction
   explicitly authorizes dispatch.

## 3. Required AP-upgrade planning scope

The Planner must design the smallest coherent canonical AP update that:

1. **Completes trace persistence.** Extend the direct-persistence default so
   Orchestrator-authored prompts, notes, handouts, handout revalidations,
   closure records, and applicable acceptance/evidence artifacts are persisted
   directly in the activated trace when the Orchestrator has trace access.
   Preserve capability-aware fallback and exact path/collision/readback rules.
2. **Adds bounded trace Git autonomy.** Define a trace-repository Git authority
   lane separate from project repository publication: exact trace repo, branch,
   paths, allowed fetch/fast-forward/commit/non-force push, first-add-together
   pairing after the report exists, direct public readback, fail-closed
   divergence/recovery, and named owner (Orchestrator, assigned Worker, or
   explicit Cooperator fallback). It must never imply project publication,
   deployment, credentials, force, or history rewrite.
3. **Supports bounded Worker Git autonomy.** Clarify how an implementation
   Worker may receive exact local commit and optionally normal non-force push
   authority inside a preapproved implementation envelope when the Cooperator
   has accepted the exact slice and publication boundary; preserve Cooperator
   authority to withhold or separate publication where risk requires it.
4. **Updates the semantic and structural owners consistently**:
   `AP.md` (RF-19, mutation axes, task authority, validation/stopping),
   `AP_ORCHESTRATOR.md`, `AP_WORKER.md`, `PROMPT_CONTRACTS.md`,
   `INTEGRATION.md`, `ARTIFACT_LIFECYCLE.md`, and applicable explanatory
   projections/GLOSSARY. Do not add a new persistent role or phase.
5. **Extends prompt satisfiability**: persistence owners, exact trace paths,
   trace Git grant, project Git grant, repository roots/remotes/branches, and
   public readback must agree. A prompt that creates trace artifacts but leaves
   no actor able to archive them is defective.
6. **Updates `AP_DESTILLED.md`** and the AP_DEFECTS disposition record in the
   same authorized upgrade task, preserving all historical entries. Process
   D-22 and D-23 as the primary entries; apply §0.0 to every other open entry
   or explicitly record its disposition instead of silently dropping it.
7. **Preserves privacy and public safety**: public trace content must remain
   public-safe; no secrets, personal financial data, private locations, or
   credentials. Trace repository authority must never expand access to
   unrelated repositories, accounts, or host resources.
8. **Includes focused validation and recovery**: verify fail-closed behavior
   for missing trace capability, path collisions, dirty/diverged trace checkout,
   non-fast-forward public state, unrelated owner work, failed authentication,
   and mistakes in commit ownership; verify that project publication cannot be
   inferred from trace Git authority.

## 4. Hard boundaries

- Do not implement, edit AP, edit Meta project traces, commit, push, deploy,
  install dependencies, access credentials, or contact external services in
  this Orchestrator-opening step.
- Do not treat this seed, your handout, `AP_DEFECTS.md`, or an old disposition
  record as current task authority.
- Do not create a new role, phase, protocol variant, or copied AP source.
- Do not ask the Cooperator to re-explain D-22/D-23 or to copy-paste files that
  the activated workflow can persist directly.
- If a planning question requires a Cooperator decision, surface one material
  decision at a time; do not silently select it.
- Stop on missing mandatory sources, repository divergence, trace collision,
  unresolved authority, or an instruction conflict.

## 5. Stop point

Stop after authoring the opening handout and notes, preparing the complete
initial Planner prompt, and presenting the visible capsule. Implementation
and AP mutation require the later complete implementation grant after Planner
reconciliation and Cooperator approval.
````

---

## 9. Disposition record — AP candidate `4adae51b` (ADR-0027)

```text
Logical whole    ap-trace-and-git-autonomy-upgrade, Meta projects/ap/11, first whole
Date             2026-12-21
AP candidate     4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d  local main of cisarik/ap; not published
Parent chain     4adae51b, sole parent fbae565a6899e4aa81a9961924506e6d6a402973, sole parent
                 d7023cf037f6d17885c3ede5c04812c61640da50, the governing pin
Acceptance       none; fresh independent acceptance of the exact candidate is pending
Publication      none; AP publication, Meta publication and consumer pins are separate decisions
Entries          25 historical identities: D-01..D-23 plus D-03b and D-17b; none dropped
```

This section is evidence, not task authority. It records how one AP upgrade
disposed of the seven entries still open after §7, as §0.0 and §6.1 require.
The bodies above and all of §7 are unchanged. Anchors and headings are the
durable keys; any line number is at `4adae51b`.

**Activation snapshot.** The whole opened on 2026-12-21 against AP
`d7023cf037f6d17885c3ede5c04812c61640da50` and Meta
`932e3e2017ac5e26dc338e4f243a45ba7da97eb3`. Its opening notes recorded D-22
and D-23 as the primary observations, the five §7 carry-forwards with their
owners, and no declared RF-09 ledger at the AP root.

**Evidence revisions.** A fresh Planner froze the design in that whole's
`01_report_00.md`, plan §§2–7. A separate E3 preflight, `01_report_01.md`,
fixed a 14-path allowlist. One Worker implemented it as local commit
`fbae565a` (`02_report_00.md`), then corrected one confirmed finding as local
commit `4adae51b` (`02_report_01.md`): §15 and the Fresh Implementation Worker
output had required a commit from a Worker granted staging only. The
Cooperator approved the design at three decisions: trace ownership, project
Git and archival readiness. All of this evidence is non-independent.

**Review coverage.** The candidate changes 14 AP paths: 13 modifications and
the new ADR-0027, status *Implementation candidate*. Heading outlines are
identical to the governing pin apart from one new FAQ question. AP.md owns the
meaning in RF-02, RF-03, RF-12, RF-19 and §§5, 7, 9, 13–15, 18 and 19.
`PROMPT_CONTRACTS.md` owns the spellings, including the three activated rows
`Persistence basis`, `Trace Git authority` and `Trace Git receipt`. The three
mutation axes, P1–P5, the report header, the coordinates and both `Archival`
values are unchanged. ADR-0022, ADR-0023 and ADR-0026 are untouched.

**Decisions and dispositions.**

```text
accept, implemented in the local candidate only     2   D-22 D-23
carry-forward                                      5   D-02 D-03b D-04 D-11 D-12
unchanged from §7                                 18   D-01 D-03 D-05 D-06 D-07 D-08 D-09 D-10 D-13
                                                      D-14 D-15 D-16 D-17 D-17b D-18 D-19 D-20 D-21
total                                             25
```

- **D-22 — accept; implemented in the local AP candidate only.**
  - Owner: AP maintainers.
  - AP owner: `AP.md#direct-persistence-of-trace-artifacts` (RF-19); `PROMPT_CONTRACTS.md` Cooperator Delivery and Trace Destination Record, row `Persistence basis`.
  - Evidence: at `d7023cf` the direct-write default covered only the Worker's report. At `4adae51b` a capable Orchestrator with an exact path grant directly persists its own prompts, notes entries, handouts and authored evidence. Relay needs a recorded missing capability or an explicit Cooperator selection.
  - Proposed change: the body's delivery-record additions are expressed by the activated row `Persistence basis`. The Worker report default is unchanged.
- **D-23 — accept with one bounded exception; implemented in the local AP candidate only.**
  - Owner: AP maintainers.
  - AP owner: `AP.md#trace-git-authority` and `AP.md#worker-archival-exception` (RF-19); `AP.md` 5. Task Authority; `AP.md` 9. Git and Remote Safety; `PROMPT_CONTRACTS.md` rows `Trace Git authority` and `Trace Git receipt`.
  - Evidence: at `d7023cf`, RF-19 assigned trace Git actions to the Cooperator in ChatOrchestrator workflows, and no lane separated trace Git from project Git. At `4adae51b` a Git-backed exchange needs a capable executor and an exact conditional grant before issuance; the Cooperator executes unless it delegates one transaction; a separate receipt reports the result; each Git grant binds one repository.
  - The exception: a separately granted capable Worker outside planning and independent review may archive its own completed pair after freezing and verifying its report and before its terminal notice. It is unavailable after a prerequisite stop, under uncertain write capability, when saving counts as terminal submission, or when archival success would decide the task verdict. The report never contains its own commit identifier.
  - Proposed change: the body's `Trace Git publication owner` field was not adopted. The existing `Git publication owner` names the executor, and the two activated rows carry the grant and the receipt. The body's item 5 is implemented so that a project slice ends at its last granted stage and a withheld push never requires a commit.
- **D-02 — carry-forward.**
  - Owner: AP maintainers.
  - Reason: report volume still needs comparison with real delivery failures. ADR-0023's rejection of a universal word cap stands. This whole produced no measurement.
  - Proposed change: none.
- **D-12 — carry-forward.**
  - Owner: AP maintainers, together with D-02.
  - Reason: tier-sensitive report shape remains unproven; this whole's reports kept the compact core.
  - Proposed change: none.
- **D-03b — carry-forward (consumer-owned).**
  - Owner: the consuming project's rule owners.
  - Reason: the scope of a project standing condition belongs to the project. No new evidence; AP §12 still requires the applicability review.
  - Proposed change: none.
- **D-04 — carry-forward.**
  - Owner: AP maintainers.
  - Reason: two different questions stay open. §5 above gives a second witness for the coverage rule, which §14 already provides. §7's narrower question, whether a mandatory enumeration field is justified, still has one witness; this whole's comparison added none.
  - Proposed change: none.
- **D-11 — carry-forward (deferred).**
  - Owner: AP maintainers, under ADR-0023's deferral.
  - Reason: the in-band amendment stays deferred. This whole corrected its one confirmed finding with a complete renewed grant to the current Worker, the route ADR-0023 names. Changed assumptions and concurrent effects still require re-gating.
  - Proposed change: none.

The 18 other §7 dispositions are unchanged and are not restated. This section
is cross-project evidence. It is not a declared RF-09 ledger, it creates none,
and any ledger a consumer later declares is reconciled through that
declaration before closure.

**Open limitations.**

- The candidate is a local, unpublished commit without independent acceptance.
  Acceptance, AP publication, Meta publication and each consumer pin remain
  separate decisions and grants.
- Nothing here governs an exchange issued under AP `d7023cf`. Historical
  artifacts keep their governing pin.
- Reduced manual file and Git work is unmeasured. No saving is claimed.
- Archival of the whole that produced this candidate was still on hold when
  this section was written.
- The Meta source change that added this section is unpublished history on its
  own branch. A later trace push from that branch would carry it among the
  newly reachable commits and needs its own approval.
