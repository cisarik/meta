# Ada Accumulation 02 — Kraken EUR charts with OpenTick

Handout status: provisional
Capability profile: Orchestrator
Orchestrator session scope: logical-whole
Development run identity: ada-trading-daemon-poc
Logical whole identity: ada-accumulation-kraken-opentick
Phase: Restoration
Restoration readiness: PARTIAL
Author: development-run Master ChatOrchestrator, 2026-12-21
Delivery: fresh Cursor Orchestrator, manual Cooperator relay, no subagents
Persister: receiving Orchestrator under a separate current trace instruction, pending local readback
Handout destination: projects/ada-accumulation/01/02-ada-accumulation-kraken-opentick/00_handout.md
Run map: projects/ada-accumulation/01/00_RUN_MAP.md
Predecessor: projects/ada-accumulation/01/01-ada-accumulation-ap-bootstrap/01_closure.md
Supersession: no earlier decisions replaced. Current public archive evidence resolves the predecessor's pending-publication note.

## Evidence at handoff

The Master inspected the public GitHub project, root commit, project instructions, Meta commit and all ten bootstrap artifacts. The following are GitHub UI observations. Reconcile current local state and obtain direct public ref evidence before relying on branch equality.

- Project https://github.com/cisarik/ada-accumulation, main displayed 2aa1cc9907fc7d904f50d6b3694ea750048cb66b, a parentless five-entry bootstrap with no application yet.
- Governing .ap gitlink d7023cf037f6d17885c3ede5c04812c61640da50 at https://github.com/cisarik/ap. Preserve this pin and the managed block.
- Meta https://github.com/cisarik/meta, archive commit 846db713321c3894df3c7c6b421cbd5678cfb3ec. The prior Orchestrator recorded acceptance-PASS, closure, clean checkouts and strict doctor PASS. Fresh clone recovery was not exercised. The Master did not run local checks.
- Session 01/01 supplied the plan, 01/02 completed the missing report. The 01/03 companion repeats 01/02 and was rejected. Session 02/01 supplied the actual implementation result. Preserve these records. Their authority expired.
- No current Worker, grant or mutation is known. Local checkout state, client capabilities, network availability and possible concurrent work require verification.

## Product boundary

Michal wants to assess whether he can accumulate more ADA than comparable holding while tracking EUR drawdown. The first useful product outcome is a single local launch on his MacBook M1 that displays real ADA/EUR and BTC/EUR spot candlesticks with volume from Kraken using the OpenTick chart implementation. ADA is primary. BTC is context. Kraken is selected for public market data only. No account or keys. Native Rust is preferred. The architecture, dependencies and packaging await the Planner's evidence and a decision.

Proposed acceptance target: open locally, inspect both markets, switch 1D and 4H, refresh, identify the source and UTC cutoff, and distinguish finalized candles from unavailable data. Prefer a simple closed-candle view and manual refresh for this slice. No simulation or alternate market may replace Kraken. An outage must be explicit, including the age and source of any retained view. Prevent misleading price rounding and cross-market or cross-interval races. A real user should be able to inspect a candle and its volume.

## Questions the first Planner must resolve

1. What is the smallest viable way to reuse actual OpenTick chart code on Apple Silicon? Inspect https://github.com/RitOnchain/opentick at observed commit 5ca2a77fc4cc3e97cfd19509753653a6c237b265, especially web/terminal.src.html, web/engine.js and LICENSE. The upstream native target is Linux x86-64. The demo can automatically substitute simulated data and change its status badge. Explain provenance, MIT notice retention, how to isolate the renderer and how to prove demo network, generated prices, fake accounts and order controls cannot enter the delivered view.
2. How will public Kraken Spot pair identifiers, response keys, intervals, decimal precision, UTC boundaries, incomplete final candles, zero-trade periods, gaps and stale responses be verified? Check https://docs.kraken.com/api-reference/market-data/get-ohlc-data and https://support.kraken.com/articles/kraken-markets. Kraken documents intervals 240 and 1440 minutes and a final uncommitted entry. Avoid future leakage. Do not equate the last closed price with a current tick.
3. How will the local application start, stop and recover without a background service, private API or public network listener? Propose narrow dependency, build-output, data-lifecycle and rollback boundaries. Keep real quotes in memory and outside tracked files and public trace. Use only synthetic fixtures in tests and examples. No market payloads, real chart images, account data or personal paths in public evidence.
4. What evidence proves the two pairs and two intervals work on the M1, including browser inspection, real source agreement and synthetic tests for errors, stale data and delayed out-of-order responses? Verify visual legibility, ADA precision, volume, UTC labels, selection state and resizing. Make a successful real-data and browser check explicit before product acceptance. Record public-safe outcomes only.

## Scope and readiness

Defer portfolio ingestion, Seller Exhaustion, AI, prompt experiments, automated screenshots, paper trading, orders, signing, wallet access, scheduling, installation as a service and live execution. Avoid speculative infrastructure. Do not adopt a project-wide license or change AP.

Readiness review: public and historical evidence agree after resolving the obsolete Meta publication note. No unfinished bootstrap implementation is indicated. Local state and available browser and tool capabilities remain unobserved by the Master. No current mutation authority is inherited. Reconcile those limits in Restoration before opening planning. The next step is a fresh Planner 01/01 with Native Plan Mode ON, High reasoning for market-data correctness and third-party UI isolation, approximately 250k context, manually delivered to a different model selected by Michal.

This handout is historical guidance only. It grants no filesystem, Git, host, browser, network, external service, account, credential, implementation, publication, deployment, acceptance or closure authority.
