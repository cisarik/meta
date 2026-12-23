### Report for ORCHESTRATOR_CHAT

Logical whole identity: ada-accumulation-kraken-opentick
Worker session ordinal: 12
Worker exchange ordinal: 01
Persistent role identity: WORKER
Worker session target: fresh-worker-session
Native planning mode: not-used
Worker session profile: Bounded Correction Worker
Phase: correction
Task identity: ADA-ACCUMULATION-KRAKEN-OPENTICK-OFFLINE-SCENARIO-ISOLATION-CORRECTION
Delivery route: manual Cooperator delivery
status: PASS
Phase-qualified result: implementation-PASS
Result artifact or commit: unstaged successor of baseline 227826c5489b6bd63d72d5a8961429e8f055388d identified by the thirteen SHA-256 values below
Result evidence: Stage 0 preflight, pre-repair reproductions of A and B, repaired focused rechecks, three harness mutants, and one passing run of every final offline gate
Logical-whole closure: not-closed
Start commit: 227826c5489b6bd63d72d5a8961429e8f055388d
End commit: 227826c5489b6bd63d72d5a8961429e8f055388d
Start AP pin: 4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d
End AP pin: 4adae51bfc9e1aaf12a8b1f14e0a69db306c2f8d
Start Meta HEAD: e72f40daa496e2ec060d3ca7abb27db61afd62b9
End Meta HEAD: e72f40daa496e2ec060d3ca7abb27db61afd62b9
Prompt SHA-256: 4f41c24bc04dcd2a45095492d7c984b277f7885849a1c83d12f50f329651cd37
Notes SHA-256: b3df425a802b2cfae71e016d87d2d4971810c2928fb1d8692ef62950681133fb
Report justification: new-mutation
Evidence posture: non-independent
Independence required: no
Escalation disposition: none; no finding survived the correction

#### Deviations the Orchestrator should see first

1. Route. The prompt names Grok 4.7 in Cursor. Michal explicitly chose Claude Opus 5.6 in chat on 2026-12-23. Before that decision this session had only read the prompt and `AP_WORKER.md` and stopped in chat without a report, so the same exchange continued.
2. Meta working tree. The Stage 0 check recorded only the permitted unrelated `01_closure.md`. Final review found three more untracked files under `projects/apskills/00/` that the prompt does not permit. The Worker stopped before persistence and asked. Michal first dismissed the question form, then answered the written follow-up with one word, "ignoruj" (ignore). The Worker read this as: ignore the APSkills files as unrelated work and write the report. The next gate check stopped on two further untracked files in the same subtree. The Worker applied the same decision to them and limited the exception to untracked paths under `projects/apskills/`. RF-12 class: unrelated-owner-work. File contents were not read or changed. Meta HEAD and the committed Ada subtree did not move.

Untracked APSkills paths beyond the permitted one, relative to `projects/apskills/00/`: `00_RUN_MAP.md`, `00_handout(20261223-212102).md`, and `00_RUN_MAP.md`, `00_handout.md`, `00_notes.md` in `02-apskills-meta-evidence-ingestion/`.

#### Capability handshake

| Dimension | Evidence |
|---|---|
| Client and model | requested by prompt: Grok 4.7 in Cursor. requested by Cooperator: Claude Opus 5.6. directly observed: session instructions identify Claude Opus 5.6 in Grok Build. Model identity attestation: not independently attested. |
| Reasoning and context | requested: Extra High, about 250k tokens. unknown/not observably exposed: effective setting and capacity. directly observed: earlier context was condensed into a summary once, during Stage 0; the grant's operative sections were read again before the report. |
| Planning and permissions | directly observed: no native plan mode was used and no permission dialog blocked an authorized action. |
| Containment | directly observed: edits only in `tests/browser.mjs`, one owned scratch tree and this exclusively created report. |
| Tools | directly observed: Darwin arm64, rustc/cargo 1.99.1, Node v22.23.3, Apple clang 21.0.0, macOS SDK 27.3, Chrome 157.0.8103.39. |
| Provider limits | Provider call authority: none. Actual external call count this exchange: 0. |

Visible fallback or switch evidence: none
Route departure: recorded
Route departure classification: accepted-cooperator-decision
Route reopened by Worker: prohibited
Sub-agents/internal delegation: not-used

#### Stage 0

Delivery check passed. Project HEAD, main and origin/main equalled the baseline, tree `f7f7a85a442c5db496ff1e7101e12ad51780a3be`, parent `cc5d04fed87437534a04432b7cc9fb2d61b10075`. One worktree, clean index, six modified tracked files plus untracked `tests/browser.mjs`. All thirteen input hashes matched. RF-12 class: accepted-continuation. `.ap` was clean, detached and equal to its gitlink. `AGENTS.md` matched its digest. Meta was at the anchor.

Strict doctor passed. Locked offline metadata resolved 148 packages with six direct crates. The LICENSE blob matched `9b61bca687d973ab6b086522e78dde5ae95fce3d`. The upstream terminal and engine blobs are recorded identifiers and were not refetched.

The isolated Chrome preflight read SYNTHETIC pixel `[22,199,132,255]`, activated one control, saw pointer movement at `40,20`, resized to 800x600, had its external fetch probe blocked and recorded no page request. Chrome exited 0 and profile `ada-browser-lG3z6C` was removed.

Owned scratch: `$TMP/ada12.CEt9eI`, mode 0700, with `checkpoint/`, `drv/`, `out/` and `target/`. The checkpoint copy matched input SHA-256 `3bb9b93eac40298161fba23cde03638454c605888b23a3452787b06dd27b2c15`.

#### Finding A. Price-to-volume transition

Original failure (11/01, not rerun as a broad suite here): `volume` once reported `last closed mismatch` instead of `same-time volume mismatch`.

Measured before repair, using the harness's real functions, production page, pre-load shim and Rust bridge:

| Observation | Result |
|---|---|
| `price` | failed with `same-time close mismatch`; candidate close 0.579155, displayed 0.579155 |
| Sentinel set in the price realm, read after the page reload | still present; same document object |
| Application timers registered in that window | two 1000 ms timers, one from each page instance |
| Real timer period on the new page before it received any snapshot | after 84 ms the display changed to 0.579155 and the banner to Ready |
| `volume`, with the retained price callback invoked in its still-live realm | failed with `last closed mismatch`; its own candidate close 0.579154, displayed 0.579155 |

The volume frame, IPC generation 1, ADA 1D selection and response identity were correct. The close shown belonged to the price case. The driver never set the displayed value itself.

Inference: `Page.setDocumentContent` kept the window realm, so the earlier page's timer wrote into its replacement. The 11/01 failure fits a tick landing between delivery and the inspector read. That exact historical timing was not captured. The same mechanism may explain the 06/01 banner failure, which was not tested.

Correction: every comparison scenario now gets its own browser context and target, isolated before any document load, and disposal is confirmed afterwards (`tests/browser.mjs:854-912`, `1264-1290`). One page still serves the four views of a scenario. The Rust budget, comparison routine, price assertion, case order and application timers are unchanged.

Measured after repair:

| Observation | Result |
|---|---|
| `price` | only `same-time close mismatch`; displayed 0.579155 equals its own close |
| Old target after disposal | unreachable |
| Real timer period on the undelivered volume page | zero writes; display empty; status Loading |
| `volume` | only `same-time volume mismatch`; displayed 0.579154 equals its own close |
| Held after each scenario and after a SYNTHETIC open failure | 0 listeners, 0 extra contexts, only Chrome's initial page |
| SYNTHETIC disposal failure during the `price` negative | rejected as an unexpected `page` cleanup failure |

Default-suite regression: each scenario marks its realm and rejects a mark left by another scenario, independent of price. `runRealmReuseControl` (`tests/browser.mjs:1304`) reloads in place and requires that rejection. A scratch mutant restoring the shared page lifetime was rejected by the suite with `scenario realm retained from stable`.

#### Finding B. Cleanup errors during expected faults

Before repair, results of three real fault children plus plain stand-ins for the other two went through the actual `runFaultControls`. Only the cleanup evidence was altered, with SYNTHETIC errors:

| Case | Before | After |
|---|---|---|
| expected-only | accepted | accepted, with all five real children |
| first-cleanup-fails plus an unexpected Chrome error | accepted | rejected: unexpected |
| body-and-cleanup where Chrome really fails | accepted | rejected: missing and unexpected |
| body-and-cleanup without bridge evidence | accepted | rejected: missing |
| cleanup-only plus an unexpected bridge error | accepted | not repeated as a separate case; same decision |
| failed launch, then owned bridge exits 1 | evidence recorded but not rejected, then overwritten by later cleanup | rejected; both causes retained |

Correction:

- `failureProblems` and `faultChildProblems` (`tests/browser.mjs:1534-1578`) are the single pure decision. They return deviations and do not change the process exit status.
- They require an ordinary failing exit, no signal, the exact primary, zero success records, the exact cleanup list and the expected attempt evidence.
- `withCleanupEvidence` and `settleCleanup` (`tests/browser.mjs:60-74`) append evidence instead of overwriting it.
- The default suite also rejects duplicate, wrong-resource, unattempted, second-primary, success-record and zero-exit alterations (`tests/browser.mjs:1818`).
- The SIGKILL child and the misplaced phrase use the same decision. The fabricated error check was replaced by a real failed acquisition followed by a real bridge exit 1.

Two scratch mutants were rejected: one ignored unexpected cleanup errors, one overwrote earlier evidence.

Identical repeated primary lines count as one cause, because `fail()` and the CLI handler can both print it. A different second primary is rejected.

Final-run fault children, each exit 1, signal null, zero success records:

| Fault | Primary | Cleanup evidence |
|---|---|---|
| late-comparison | injected late comparison failure | none |
| cleanup-only | injected chrome cleanup failure | chrome |
| body-and-cleanup | injected body failure | bridge, chrome |
| first-cleanup-fails | injected bridge cleanup failure | bridge |
| attach-timeout | attachment timeout | none |

#### Changed paths

Only `tests/browser.mjs`, 350 insertions and 212 deletions against the checkpoint: page lifetime and release, realm guard and control, cleanup evidence merging, the shared fault decision and its controls. The six modified tracked files are inherited work. The twelve frozen files are byte-identical to the input.

`liveBridge` was changed only to use `settleCleanup`. That path was not executed.

#### Candidate SHA-256:

```
.gitignore 6e6a69df0184005aba4d4a078d0752951f5a3854544fa9ee321ab735c5fb6355
README.md 6cf18baade9fc5fdf86df112c6ab3cd7a124c5d4985fe0c3c2e1747db0312dc8
Cargo.toml 2ef9ea3bb381aee3bdf0732b320f18f248b5d7efb0b185e9dc99c76a39843736
Cargo.lock f36ff4e40e44c88658682010ae84de4a0dfaf8100cd2094a0fc43bc5e6122ef8
src/main.rs 7faf512df4561dbc6ff98cb55f5d013660d541937705e6af85a4d37748bba50d
src/kraken.rs 8293e8b756e3da0eca1d16beea9b5b55e09b8f94c3df4cfce80604fbfa5b72f9
src/ui.rs b3cef73e5effd0a60fefeea05cc5a4ec4c9427b43fe961f73d84da62cf98a769
web/index.html 2a7e03fcc9178b107f80c18294aa88a2bfc22cc78299aaa0a153374f0d940908
web/app.js 841a50fc49d3b690d711d7ba4a2706518fe927fa9f96d55dd171da6863e47c00
third_party/opentick/chart.js 222bd5e1fd3f315bd4ca4996118195fe21130dd1e85d3591182886fbe1d2ac05
third_party/opentick/LICENSE 00013dc787d411062d33823dbb0a9d2da17237b4691d5cadd81a5fab70af2a87
third_party/opentick/PROVENANCE.md 07d813b87486415f9d461bc816a5f3cf95b9034a1e6c4ba163a8aed96f1f4578
tests/browser.mjs ef870fb3a0fe8900dc2ada4469d84f49475bb9b171d1735e2bd8689425ee6423
```

#### Validation

Each gate ran once on the final candidate:

```
"$HOME/.cargo/bin/cargo" fmt --check                                      exit 0
"$HOME/.cargo/bin/cargo" clippy --all-targets --locked -- -D warnings     exit 0
"$HOME/.cargo/bin/cargo" test --locked                                    exit 0; 36 passed, 0 failed, 0 ignored, 0 filtered
"$HOME/.cargo/bin/cargo" build --release --locked                         exit 0
node tests/browser.mjs                                                   exit 0
./.ap/ap doctor                                                          exit 0; PASS
file "$CARGO_TARGET_DIR/release/ada-accumulation"                         Mach-O 64-bit executable arm64; not launched
```

The browser run emitted four progress records (child-status 10, fault-controls 5, production-page, comparison 32) and exactly one terminal success. Stable, refahead, moved and gap each completed 8. All nine negatives gave their exact expected reason. Simulated counts were 10 attempted, 10 confirmed, 10 succeeded. Allowance 9 was rejected and the excess send blocked. Provider calls: 0.

The release binary contained none of the scanned test markers, including the three `ADA_BROWSER_*` names, `ADA_BUDGET_EVIDENCE`, `ADA_HARNESS_FAULT`, `CountingFake`, `test_request_hook`, `browser_bridge_session`, `MODE LIVE` and `SYNTHETIC`. The same scan did find the expected provider host string.

#### Browser Stall Guard

Failure episode identity: comparison-volume-last-closed-mismatch
Prior episode identity: comparison-volume-last-closed-mismatch from 11/01
Episode relationship: continuation
Symptom continuity evidence: the same message was reproduced deliberately before repair by the focused challenge
Recovery attempts: 1 carried from 11/01; 0 added here
Verification succeeded: yes; focused recheck and one full run after a material correction
Repeated failure remains unresolved: no
Stall guard: not-triggered
Evidence preserved: yes
Absent verification: shipping WKWebView, live Kraken views and Michal's ten visual checks
Cooperator acceptance required: yes
Result claimed from missing evidence: none

The 05/01 post-load shim was not used. The 06/01 and 08/01 episodes remain historical and were not reopened.

#### Failure-preserving automation

First causal operation and error: pre-repair `volume` reported `last closed mismatch` from the earlier page's callback
Transport status: loopback CDP only; no transport failure observed
Bounded body capture: memory and owned scratch only
Parser precondition and result: startup IPC accepted by the production parser in the final run
Exact cleanup paths and owner: `$TMP/ada12.CEt9eI`, this Worker
Cleanup outcome: removed; no owned process or browser profile remained
Final result source: the single final gate run

#### Git disposition

Read-only for project, `.ap` and Meta. Indexes clean, `git diff --check` clean, nothing staged, committed, fetched or pushed. `git diff --check` does not cover the untracked harness; a separate search found no trailing whitespace there.

#### Limitations

- This is offline Chromium evidence, not evidence for the shipping WKWebView.
- The exact timing of the 11/01 failure remains inferred.
- The production-page matrix still uses one page load in its own browser and was not redesigned.
- If disposal of a scenario page fails, that context lives until the owned Chrome shuts down; the run is rejected.
- This correction is non-independent and does not certify itself.

#### Next step

Fresh independent browser-capable re-acceptance of this exact thirteen-file candidate. Live and shipping WKWebView checks remain separately authorized.

Orchestration critique:
MEASURED: the prompt permits one named unrelated Meta file, so parallel work by its owner stopped report delivery twice.
LEAD: permit unrelated work by path prefix outside the Ada subtree in future file-only grants.

Resolved Execution Issues / Near-Misses:
- The Worker first said an amended prompt was needed for the changed model. That was wrong under AP and was corrected in chat.
- A broad process listing during Stage 0 printed unrelated process titles. No secret content was seen. Later checks were narrowed to owned processes.
- The first draft of the B driver pointed at a nonexistent scratch copy. It was corrected before its first run.
- The shared-page mutant printed its result but did not exit, most likely because the mutation disabled release of its request pump. The owned process was identified by parent and working directory and stopped with SIGTERM. The candidate itself exited normally.
Pre-Existing Failure Classification: both findings existed in the 11/01 harness; no application defect was demonstrated.

Actual external call count this exchange: 0
Authority expiry: this terminal report ends the grant; no autonomous continuation.
