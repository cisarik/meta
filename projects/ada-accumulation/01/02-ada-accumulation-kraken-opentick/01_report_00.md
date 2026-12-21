### Report for ORCHESTRATOR_CHAT

Logical whole identity: ada-accumulation-kraken-opentick  
Worker session ordinal: 01  
Worker exchange ordinal: 01  
Persistent role identity: WORKER  
Worker session target: fresh-worker-session  
Native planning mode: required  
Worker session profile: Planner  
Phase: planning  
Task identity: ADA-ACCUMULATION-KRAKEN-OPENTICK-PLAN  
Delivery route: manual Cooperator delivery  
status: PARTIAL  
Phase-qualified result: not-applicable  
Logical-whole closure: not-closed  
Start commit: 2aa1cc9907fc7d904f50d6b3694ea750048cb66b  
End commit: 2aa1cc9907fc7d904f50d6b3694ea750048cb66b  
Governing AP: d7023cf037f6d17885c3ede5c04812c61640da50 (`stable`)  
Evidence tier: E0  
Validation ladder: not-used  
Planning cycle: initial  
Automatic targeted revisions used: 0

**Planning result.** The technical proposal is complete. `PARTIAL` applies solely to missing file delivery under Case B. Native Plan Mode explicitly prohibits file creation and editing, including the conditionally granted Meta report. No write was attempted.

Changed files: none.  
Report destination pending persistence: `~/meta/projects/ada-accumulation/01/02-ada-accumulation-kraken-opentick/01_report_00.md`  
Git result: read-only across all three repositories. No fetch, stage, commit, push or archival.  
Report justification: new-evidence

#### Capability handshake

| Dimension | Evidence |
|---|---|
| Client and model | **requested** — Worker distinct from `opencode-go/gemini-4-argon`. **directly observed** — Codex client identity, GPT-6-based agent. **inferred** — distinct model family. **unknown/not observably exposed** — exact backend model identifier and independently attested routing. No observed model conflict. |
| Reasoning and context | **requested** — High, approximately 250k tokens. **unknown/not observably exposed** — effective reasoning setting and capacity. No material context pressure observed. |
| Session and mode | **directly observed** — fresh conversation with native Plan Mode active before task delivery. Single Worker throughout. No delegation. |
| Filesystem | **directly observed** — authorized repository reads succeeded. Native Plan Mode prohibits writes despite unrestricted underlying filesystem access. |
| Network | **directly observed** — permitted Git refs, pinned GitHub sources, Kraken documentation and five bounded public API requests succeeded. |
| Browser | **directly observed** — no dedicated browser automation or inspection adapter exposed in the available tool metadata. **unknown/not observably exposed** — independently installed browser tooling. No browser launched. |
| Execution | **directly observed** — source inspection and public-ref verification available. Editing, builds, tests, installation, browser execution and Git mutation remain outside this exchange. |

## 1. As-found repository, host, and public-source evidence

**Repository gates passed.**

| Gate | Verified result |
|---|---|
| Project | Physical checkout root matches Git root. Canonical `https://github.com/cisarik/ada-accumulation.git`, branch `main`, one worktree, clean index and worktree. Local HEAD, `origin/main`, public symbolic HEAD and public `main` equal the start commit. |
| Bootstrap | Parentless `docs: adopt analytic programming`, tree `17ba16d19e10d78b6c0e78fc2dc4d42ccfe5d19d`, exactly `.ap`, `.gitmodules`, `.gitignore`, `AGENTS.md`, `README.md`. No application or consumer execution contract. |
| AP | Physical `.ap` checkout, canonical `https://github.com/cisarik/ap.git`, clean detached HEAD equal to the gitlink. Managed block matches the pinned executable's canonical block. `AGENTS.md` SHA-256 `42e43c15221959ca1dd25890b0343328824b3c313e7189c224f8277134f236b1`. |
| Meta | Physical `~/meta`, canonical `https://github.com/cisarik/meta`, branch `main`, HEAD `846db713321c3894df3c7c6b421cbd5678cfb3ec`. Exactly four expected untracked opening artifacts. Symlink-free destination, absent report, byte-identical received and prepared prompt. |
| Prompt | SHA-256 `83157dd9f4a59aa1f925c657ac04770c03070d913d9652bf4abb5a76078c9328`. |
| Host | `Darwin arm64`, fish `4.9.3`, rustc and Cargo `1.99.1`, rustup `1.29.3`. All three Rust tools resolve through `~/.cargo/bin` and were absent from the inspected non-login PATH. |

Required project, AP Worker spine, operational projection, prompt contracts, Meta storage grammar and opening context were inspected. No AP executable was run. Final local recheck confirmed unchanged baselines, prompt equality and absent report.

**Direct Git network reads performed**

```text
git ls-remote --symref https://github.com/cisarik/ada-accumulation.git HEAD refs/heads/main
git ls-remote --symref https://github.com/RitOnchain/opentick.git HEAD refs/heads/main
```

OpenTick public HEAD and `main` matched `5ca2a77fc4cc3e97cfd19509753653a6c237b265`. Its [commit API](https://api.github.com/repos/RitOnchain/opentick/commits/5ca2a77fc4cc3e97cfd19509753653a6c237b265) and [recursive tree API](https://api.github.com/repos/RitOnchain/opentick/git/trees/5ca2a77fc4cc3e97cfd19509753653a6c237b265?recursive=1) established tree `6626cf783ae49424f4efa06e07d719bf81b75a9f`, without truncation.

The following exact raw sources were inspected under `https://raw.githubusercontent.com/RitOnchain/opentick/5ca2a77fc4cc3e97cfd19509753653a6c237b265/`:

- [README.md](https://raw.githubusercontent.com/RitOnchain/opentick/5ca2a77fc4cc3e97cfd19509753653a6c237b265/README.md)
- [LICENSE](https://raw.githubusercontent.com/RitOnchain/opentick/5ca2a77fc4cc3e97cfd19509753653a6c237b265/LICENSE)
- [web/terminal.src.html](https://raw.githubusercontent.com/RitOnchain/opentick/5ca2a77fc4cc3e97cfd19509753653a6c237b265/web/terminal.src.html)
- [web/engine.js](https://raw.githubusercontent.com/RitOnchain/opentick/5ca2a77fc4cc3e97cfd19509753653a6c237b265/web/engine.js)
- [tools/build_html.py](https://raw.githubusercontent.com/RitOnchain/opentick/5ca2a77fc4cc3e97cfd19509753653a6c237b265/tools/build_html.py)
- [crates/server/BUILD.bazel](https://raw.githubusercontent.com/RitOnchain/opentick/5ca2a77fc4cc3e97cfd19509753653a6c237b265/crates/server/BUILD.bazel)

Kraken's [OHLC documentation](https://docs.kraken.com/api-reference/market-data/get-ohlc-data), [AssetPairs documentation](https://docs.kraken.com/api-reference/market-data/get-tradable-asset-pairs) and [market availability table](https://support.kraken.com/articles/kraken-markets) were accessible. Both EUR markets were confirmed.

The following exact public API GETs were performed sequentially, once each, with in-memory structural inspection only.

```text
https://api.kraken.com/0/public/AssetPairs?pair=ADAEUR,XBTEUR
https://api.kraken.com/0/public/OHLC?pair=ADAEUR&interval=240
https://api.kraken.com/0/public/OHLC?pair=ADAEUR&interval=1440
https://api.kraken.com/0/public/OHLC?pair=XBTEUR&interval=240
https://api.kraken.com/0/public/OHLC?pair=XBTEUR&interval=1440
```

All five returned successful HTTP responses and empty Kraken error arrays. Section 4 records the structural findings. No market payload was retained.

## 2. Architecture and OpenTick reuse decision

**Recommend one native Rust desktop executable embedding an isolated OpenTick-derived Canvas renderer in macOS WKWebView through `wry` and `tao`.**

The Rust process owns networking, validation, exact decimals, request coordination and lifecycle. The embedded browser engine owns presentation and interaction. A narrow IPC interface connects them.

```text
Native Rust application
  ├─ Window and nonpersistent WKWebView
  │    ├─ Authored controls, status and candle inspector
  │    └─ OpenTick-derived Canvas renderer
  └─ Single asynchronous market-data worker
       ├─ Fixed Kraken public HTTPS endpoints
       ├─ Schema, precision and finality validation
       └─ Generation-checked in-memory results
```

The [upstream build description](https://raw.githubusercontent.com/RitOnchain/opentick/5ca2a77fc4cc3e97cfd19509753653a6c237b265/README.md) specifies Rattle, Bazel and AVX2-capable Linux x86-64. The browser chart is ordinary JavaScript and Canvas embedded by the upstream HTML builder. The drawing implementation can therefore be reused independently of the native upstream toolchain.

A Rust loopback server and system browser would simplify conventional browser automation, but introduce a listener, browser-profile persistence and separate shutdown concerns. The embedded approach better fits the strict memory-only requirement. Rebuilding the chart in a Rust graphics framework would lose the required direct OpenTick reuse.

**Lifecycle**

- Build an `aarch64-apple-darwin` release executable under the approved implementation grant.
- Launch from the project root using `./target/release/ada-accumulation`.
- Open one window, initially selecting `ADA/EUR · 1D`, and request its closed history automatically.
- Provide market and interval selectors plus a visible manual Refresh button. No periodic market polling.
- On window closure, cancel outstanding requests, shut down the runtime, drop all snapshots and exit. Terminal interruption must also terminate the foreground process.
- Relaunch with empty memory following any failure. No daemon, persistent session or recovery database.

Resolve build tools through `"$HOME/.cargo/bin/cargo"` with an explicitly supplied tool search path including that directory and the native system tool directories. Verify rustc, Cargo and target availability in the actual execution process. Stop on mismatch instead of installing or reconstructing a toolchain implicitly.

An `ap.project.conf` is unnecessary for this first slice. Record exact approved commands in the implementation grant and README under RF-16.

## 3. OpenTick provenance, MIT notice retention, and isolation proof

The decisive finding is that the **actual chart drawing code resides in `web/terminal.src.html`**. `web/engine.js` implements data providers, indicators, paper trading, replay and the remote API facade. No part of that engine is needed for the proposed chart.

### Extraction boundary

Derive `third_party/opentick/chart.js` from these pinned terminal source regions.

| Upstream lines | Reuse |
|---|---|
| 405–414 | Canvas sizing, device-pixel-ratio transform and resize observation |
| 425–428, 443–449 | Coordinate mapping, scale and visible range, adapted to UTC slots |
| 452–457 | Animation-frame scheduling and line drawing |
| 463–472, 475–476, 480–513 | Price range, grid, time axis, volume bars, candle wicks and bodies |
| 532, 545–554 | Drawing-context restoration and crosshair rendering, adapted for exact selection |
| 712–714 | Pointer coordinates and candle hit testing |

Retain recognizable upstream drawing loops and geometry. Replace global terminal state with explicit renderer inputs. Replace local-time formatting, floating-point labels, indicator dependencies and index-based continuous-time assumptions.

The renderer receives validated display data and drawing geometry. It exposes render, resize and hit-test operations. It has no network, IPC, storage, account, timer-based data generation or status ownership.

### Provenance

Verified Git blob identities from the pinned tree and independently streamed `git hash-object --stdin` readback:

| Source | Git blob |
|---|---|
| `web/terminal.src.html` | `1b9ac28078fc212e53c32dae6ac1777e48e9ac01` |
| `web/engine.js` | `e068441c95b2c587a8d744292d4ebff993b6ee9e` |
| `LICENSE` | `9b61bca687d973ab6b086522e78dde5ae95fce3d` |

Preserve the complete upstream MIT license verbatim, including `Copyright (c) 2026 RitOnchain`, permission notice and warranty disclaimer. Include it with the embedded application through a local third-party notices view. Record repository URL, immutable commit, source blobs, extraction ranges, modifications and verification procedure in the provenance file. Mark the derived JavaScript with attribution and its license location.

Do not create a repository-wide license or declare the entire application MIT-licensed.

### Hazards excluded

| Source | Surfaces removed completely |
|---|---|
| Engine lines 209–377, 403–465 | Paper engine, initial equity, leverage, fills, positions, generated order book, replay, seeded random walks, generated historical prices and hardcoded instruments |
| Engine lines 497–728 | `LocalBackend`, generated daily/minute series, simulated ticks, account updates, synthetic quotes, alerts and replay |
| Engine lines 733–932 | Binance REST and WebSocket hosts, USDT mappings, klines, ticker, depth and trade streams, cache fallback, synthetic book fallback, reconnect and watchdog |
| Engine lines 934–1001 | Remote backend, token handling, health probing, SSE, order/account endpoints, backend selection and forced simulation query parameter |
| Terminal lines 167–325 | Market defaults, bid/ask and equity header, order ticket, account panels, creator links, storage, replay and automatic mode badge |
| Terminal lines 389–403, 530–576, 609–1019 | Mutable live candle, trade overlays, account and drawing controls, replay, order submission, position management, polling, subscription and badge mutation |

An upstream failure during `LiveBackend.create()` can select simulation. A later socket failure initiates stale/reconnection handling. Cached candle failures and synthetic depth fallback are separate hazards. The new implementation excludes all these paths.

**Isolation proof**

- Positively enumerate embedded resources, permitted controls and IPC operations.
- Reject production assets containing backend classes, demo hosts, account/order identifiers, generators, browser storage, arbitrary URL handling or browser networking primitives.
- Review renderer provenance against the source excerpts. Require actual derived rendering code in the delivered artifact.
- Apply a restrictive content security policy with exact bundled-script/style hashes, blocked connections, forms, frames and external resources. Reject navigation, pop-ups and downloads at the native boundary.
- Run automated browser checks with network interception, denied storage, synthetic provider failures, DOM inspection and Canvas observations. Any unauthorized request, generated candle, simulated badge or trading surface fails the gate.

## 4. Kraken Spot data contract, closed-candle cutoff, precision, and error/race state machine

### Verified contract

| Display | REST `pair` / `altname` | Result dictionary key | `wsname` | Base / quote | Price decimals | Volume decimals |
|---|---|---|---|---|---:|---:|
| ADA/EUR | `ADAEUR` | `ADAEUR` | `ADA/EUR` | `ADA` / `ZEUR` | 6 | 8 |
| BTC/EUR | `XBTEUR` | `XXBTZEUR` | `XBT/EUR` | `XXBT` / `ZEUR` | 1 | 8 |

Use the five endpoint forms in section 1. Omit `assetVersion` and `since`. Verify the expected AssetPairs mapping and precision once before initial OHLC use, retaining successful metadata in memory. Refresh retrieves a complete recent OHLC window.

All four OHLC observations returned 721 aligned, adjacent entries. Their structural shape was consistent.

| Position | Meaning | JSON type |
|---:|---|---|
| 0 | UTC opening epoch seconds | Integer |
| 1–4 | Open, high, low, close | Decimal strings |
| 5 | VWAP | Decimal string |
| 6 | Base-asset volume | Decimal string |
| 7 | Trade count | Integer |

`result.last` was an integer equal to the penultimate entry's opening time in all four observations. The [Kraken OHLC schema](https://docs.kraken.com/api-reference/market-data/get-ohlc-data) defines it as the last committed entry's start time and a polling cursor. The documented response permits 720 committed entries plus the current entry.

No sampled window contained a zero-trade interval or gap. Their handling below follows the documentation and defensive design.

### Finality algorithm

Set `Δ = interval_minutes × 60`, giving `14,400` or `86,400` seconds. Validate the entire response before replacing a snapshot.

1. Require HTTP 200, nonempty expected result, empty `error`, exactly the expected market dictionary key and integer `last`.
2. Require two through 721 rows for a usable closed view. Validate tuple types, finite bounded decimal grammar, strictly increasing aligned timestamps and OHLC consistency.
3. Set `U` to the final row's opening timestamp. Always discard that row.
4. Require the previous row's opening timestamp to equal `last`. Require each retained row to satisfy `t + Δ ≤ U`.
5. Check `U` against the current UTC interval bucket using the request and response timestamps. Permit a request crossing one interval boundary. Reject future, materially stale or inconsistent responses. Recognize a boundary-crossing response that already needs refreshing and identify it visibly.
6. Set the displayed finalized cutoff to `last + Δ`. Never substitute `U` for this cutoff when a trailing gap exists.

The final candle exclusion is positional and independently checked against cursor and interval arithmetic. The genuinely closed penultimate candle remains visible.

Show `Kraken Spot public OHLC`, market, interval, `Closed through … UTC`, the successful retrieval timestamp, and `Last closed price`. Never label it as a live tick.

### Precision and inspection

- Parse decimal strings into checked, scaled `u128` integers using the verified market scales. Reject malformed, negative, overflowing or unrepresentable values. Permit additional trailing zeroes only when lossless.
- Preserve exact normalized decimal strings across IPC. JSON timestamps and counts must remain within safe integer bounds.
- Use integer comparisons and JavaScript `BigInt` for exact scale and tick calculations. Convert bounded price differences and volume ratios to `Number` only for Canvas pixel geometry.
- Generate axis ticks as integer multiples of the smallest price unit using the `1–2–5` progression. Format labels and inspector values directly from decimal digits. Never use binary-float rounding or upstream two-decimal volume formatting.
- Show six price decimals for ADA, one for BTC, eight for volume, with EUR and base-asset units.
- Hover previews a candle. Click pins it. Show its exact UTC opening and closing times, OHLC and volume in a separate responsive inspector. Escape clears pinned selection. Preserve a same-key selection only when its timestamp remains present.

### Zero-trade periods and gaps

Preserve Kraken-returned zero-count entries when their OHLC values are flat, VWAP and volume are zero, and the previous close agrees where available and adjacent. Identify them as zero trades. Do not generate replacements.

Map horizontal positions from elapsed UTC intervals. Missing slots consume real horizontal space, have no candle or volume bar, and expose a gap indication during inspection. Never interpolate, compress, forward-fill or manufacture candles. Handle constant-price and all-zero-volume windows without division by zero.

### Errors, retention and races

Use a finite state model with `Loading`, `Ready`, `Refreshing`, `RetainedAfterError` and `Unavailable`. Retain at most one validated in-memory snapshot for each of the four market/interval combinations.

- Apply a bounded response size of 2 MiB, a 5-second connection timeout and a 15-second total timeout. Disable redirects and automatic application retries.
- Distinguish transport, TLS, timeout, HTTP, rate-limit, Kraken error, schema, precision, clock and empty-history failures. Treat HTTP 429 and Kraken rate-limit responses explicitly. Respect valid retry delays without automatic polling.
- A failed refresh retains only the matching snapshot. Display an unmistakable persistent error, exact successful fetch UTC, finalized cutoff, source and continuously updated elapsed age in seconds. Use a monotonic timer for age.
- Without matching history, clear chart and inspector and show an explicit unavailable state. Never refresh the recorded success time on failure.
- Flag an otherwise retained view when the next expected candle closure has passed without refresh.

Each selection or refresh increments one monotonic generation. Carry `(generation, market, interval)` through IPC, request execution, success, failure and rendering. Cancel superseded work and coalesce pending intents to the latest. Maintain one Kraken request in flight.

Both Rust and JavaScript must reject every obsolete completion before changing snapshots, loading state, errors, inspector or chart. Clear selection immediately on a key change. Resolve subsequent interactions by timestamp within the active generation.

## 5. Exact proposed repository change inventory

The implementation allowlist is limited to these 13 paths.

| Path | Operation and ownership |
|---|---|
| `.gitignore` | Update authored rules with `/target/` only |
| `README.md` | Update authored project status, prerequisites, build, launch, stop, recovery, data semantics and attribution |
| `Cargo.toml` | Create authored binary manifest and approved dependency declarations |
| `Cargo.lock` | Create generated, reviewed dependency resolution |
| `src/main.rs` | Create authored native window, runtime, IPC and shutdown coordination |
| `src/kraken.rs` | Create authored HTTPS client, typed validation, decimal parsing, finality and inline synthetic tests |
| `src/ui.rs` | Create authored embedded resource assembly, security policy, request-generation state and inline tests |
| `web/index.html` | Create authored responsive shell, styles, controls, inspector and notice view |
| `web/app.js` | Create authored IPC adapter, application state, exact formatting, interaction and UTC-slot mapping |
| `third_party/opentick/chart.js` | Create MIT-derived renderer containing only approved excerpts and adaptations |
| `third_party/opentick/LICENSE` | Create verbatim upstream notice |
| `third_party/opentick/PROVENANCE.md` | Create authored immutable-source and modification record |
| `tests/browser.mjs` | Create authored synthetic browser verification harness using the separately provisioned verification adapter |

Embed assets using Rust compile-time includes. No frontend build pipeline, generated HTML distribution tree, npm runtime, graphical assets, database, migrations or project-level LICENSE.

Preserve `.ap`, `.gitmodules`, `AGENTS.md` and the existing private-material exclusions unchanged.

## 6. Dependency and security/privacy hygiene boundary

### Proposed direct Rust dependencies

| Crate | Purpose |
|---|---|
| `tao` | Native window and event loop |
| `wry` | Embedded macOS WebKit view and bounded IPC |
| `tokio` | Single-worker asynchronous runtime, cancellation, timing and coordination |
| `reqwest` | HTTPS GET with explicit timeouts, disabled redirects and rustls-based TLS |
| `serde` | Typed request/response structures and serialization |
| `serde_json` | JSON decoding and validated IPC serialization |

Use minimal features, including Serde derive, Tokio runtime/network/time/synchronization and the required reqwest TLS feature. Resolve compatible versions only under separately granted dependency authority. Commit the reviewed lockfile and subsequently use `--locked`.

No decimal, clock, chart-library or local HTTP server dependency is required. Standard integer arithmetic and system clocks cover this scope.

### Trust boundaries

- No local listener. The embedded HTML loads from application memory.
- Configure a nonpersistent WKWebView data store before loading content. Disable external navigation, new windows, downloads and release inspection facilities.
- Allow only typed refresh requests containing the two market choices, two interval choices and generation. Reject arbitrary URLs, paths, commands, malformed messages and unexpected operations.
- Construct the HTTPS destination exclusively in Rust. Restrict it to `api.kraken.com`, public AssetPairs and OHLC, fixed queries and GET. Disable ambient proxy discovery and credential/cookie handling.
- Return validated data through typed serialization. Never interpolate untrusted response text into executable JavaScript or HTML. Use text-only DOM updates.
- No quote files, logs, request dumps, browser storage, service workers, saved screenshots, analytics, crash uploads, persistent caches or raw-error propagation.
- Real data exists only within application and controlled verification process memory. Discard it on shutdown. Synthetic fixtures remain isolated from release resources.

The later verification environment may use a separately authorized Node/Playwright installation. It is a verification capability, with no npm dependency or browser runtime requirement for the delivered product.

## 7. Ordered implementation stages, gates, and rollback

| Stage | Required gate |
|---|---|
| 0. Authorized preflight | Renew exact authority, repository gates, toolchain paths, dependency permissions, browser capability and E3 separation. Confirm native WebKit nonpersistent configuration and navigation restrictions are available. |
| 1. Native foundation | Create the approved Rust manifest, lockfile, release skeleton and embedded shell. Build natively. Demonstrate launch, resize and termination without listeners or surviving application processes. |
| 2. Market-data core | Implement typed Kraken contract, checked decimals, cursor validation, gap semantics and synthetic transport. Pass focused synthetic tests before live contact. |
| 3. Renderer extraction | Verify immutable source identities and MIT notice. Extract and adapt the drawing code. Pass provenance review, static exclusion checks and synthetic chart rendering. |
| 4. Integration | Connect typed IPC, snapshot retention, selection, cancellation and generation guards. Exercise synthetic errors and delayed completions in both Rust and browser tests. |
| 5. M1 verification | Run the application and controlled browser checks against the approved real-data endpoints. Confirm all four views, exact agreement, privacy and shutdown. |
| 6. Candidate review | Run formatting verification, focused tests and one integrated affected suite for the final candidate. Review exact changed paths, lockfile, licenses and sensitive-content exclusions. Submit non-independent implementation evidence. |
| 7. Independent acceptance | Fresh independent browser-capable Worker verifies the exact candidate. Orchestrator reconciles evidence and presents the numbered Cooperator checklist. |

Expected future build and validation operations include `cargo check --locked`, `cargo test --locked`, `cargo build --release --locked` and the authorized browser harness. Formatting checks depend on verified tool availability. None was run in this planning exchange.

**Failure and rollback**

Classify the first causal failure as baseline, toolchain, dependency, compilation, contract, renderer, browser, provider or privacy-related. Preserve the original failure separately from secondary errors. Reproduce the smallest affected case before rerunning a broader gate.

Keep candidate changes unstaged until separately authorized. Stop on unexpected paths, unresolved dependency changes, credential exposure or unverified privacy behavior. Preserve owner changes and the candidate diff. Recovery may remove explicitly owned generated artifacts or reverse exact authored edits only under renewed authority. Never use destructive Git recovery.

Commit, push and Meta archival remain independent Orchestrator-controlled actions requiring exact grants.

## 8. Validation ladder, browser verification gate, and Cooperator acceptance checklist

**Recommend E3 for implementation.** This slice introduces a native/browser IPC security boundary, third-party executable UI code and externally supplied financial data whose misrepresentation can materially affect user interpretation. The read-only market-data role limits financial exposure, but the combined isolation and integrity risks justify separate preflight and fresh independent final acceptance under pinned AP §6.

### Synthetic automated matrix

The bootstrap contains no application tests. New tests must establish the following invariants.

| Area | Required synthetic scenarios |
|---|---|
| Pair contract | Both legacy result keys, exact metadata, wrong key, mixed key, missing fields, wrong tuple length and types |
| Finality | Both intervals, exact UTC boundary, crossing boundary, final entry exclusion, genuine last closed retention, current-only response, incorrect cursor, future and stale windows |
| Decimals | Smallest ADA increment, BTC precision, eight-digit volume, trailing zeros, overflow, malformed decimals and exact inspector/axis agreement |
| History | Flat zero-trade row, invalid zero-trade row, missing interval, duplicate timestamp, unsorted input, constant-price and zero-volume windows |
| Transport | Timeout, HTTP 429, other non-200, Kraken errors, malformed JSON, oversized response and disconnect |
| State | Initial unavailable, same-key retention and exact age, successful recovery, switching to an unavailable key and restart |
| Races | Delayed ADA after BTC, delayed 1D after 4H, overlapping same-key refresh, late errors, canceled requests and pinned-selection preservation |
| Isolation | No external browser connections, storage, synthetic market generation, simulated badge, account panels, order controls, arbitrary IPC or fallback paths |
| Rendering | Candle and volume pixels, UTC slot geometry, gap hit testing, exact readouts, pointer pinning, resize and high-DPI behavior |

All fixtures must be explicitly identified as `SYNTHETIC`. The browser harness injects a test-only IPC adapter into a controlled page using the same bundled UI assets. It must remain absent from production packaging.

### Mandatory browser and M1 evidence

Both implementation and acceptance Workers must demonstrate browser capability before their respective product verification work.

1. Identify the authorized browser adapter, engine/version, executable environment, permitted page, interactions and cleanup boundary.
2. Demonstrate real browser control using an isolated, nonpersistent context and a synthetic rendered chart. Verify Canvas output, controls, pointer interactions, network observations and resizing.
3. Exercise the shipping WKWebView application directly on Darwin arm64 through an authorized inspection route. Verify actual window behavior, native IPC, nonpersistent storage configuration and shutdown.
4. Perform authorized live Kraken verification across both markets and intervals. Independently compare the displayed latest finalized candle and a historical selection with an in-memory reference response. Compare common timestamps if a boundary changes during verification.
5. Exercise the shared UI in a real controlled browser with an explicitly authorized in-memory live verification bridge where required to establish browser-visible real-data agreement. Keep that bridge outside production assets and synthetic automated tests.
6. Verify source, UTC cutoff, price precision, volume, visible gaps when present, manual refresh, rapid switching, hover, persistent selection and responsive layout at approximately 800×600, 1280×800 and 1440×900, including Retina scaling.
7. Close and relaunch. Confirm fresh memory, no leftover listener or application process, and successful recovery.

Browser-engine evidence and shipping WKWebView evidence must be reported separately. No Safari claim follows from generic WebKit testing.

**AP §11 Browser Stall Guard.** Record one stable failure episode and at most two meaningful recovery attempts with their actions and outcomes. Stop earlier when conclusive. Preserve obtained evidence, stop browser repair, continue authorized unaffected checks and identify missing rendered evidence. Required browser evidence cannot be waived into PASS.

### Proposed numbered Cooperator acceptance

The Orchestrator should issue these after verified Worker evidence.

1. One local command opens the application with ADA/EUR, 1D and a readable candlestick chart with volume.
2. BTC/EUR and ADA/EUR switch correctly without displaying another market's data.
3. Both markets support 1D and 4H, with clear source and exact UTC cutoff.
4. Manual refresh updates the intended view and never displays the unfinished candle as closed.
5. Hover and click expose one candle's UTC range, exact OHLC values and base-asset volume.
6. ADA price precision and volume remain readable without misleading rounding.
7. Rapid switching and repeated refresh preserve the active market, interval and correct selection.
8. Resizing preserves readable axes, candle geometry, volume and inspector.
9. An authorized outage demonstration shows unavailable or explicitly aged retained data without simulation.
10. Closing terminates the application, and restarting recovers cleanly.

Responses use `PASS`, `FAIL`, `NOT TESTED`, optionally with `+` commentary.

**Public evidence policy.** Report candidate identity, command outcomes, engine and platform identity, structural schema, comparison success or failure, tested combinations and sanitized failure categories. Exclude real quotes, volumes, raw responses, market screenshots, account material, personal paths and hidden browser state. Any visual evidence intended for archival must use synthetic data exclusively.

## 9. Risks, limitations, and verification gaps

| Gap | Required future gate and stop rule |
|---|---|
| Crate compatibility | The planning network grant excluded package registries and framework documentation. Verify compatible releases, feature flags, licenses, native compilation and lockfile under explicit dependency authority. Stop before integration if unavailable. |
| WKWebView persistence | Verify the selected binding creates a genuinely nonpersistent WebKit data store with navigation restrictions. Stop before real data if this cannot be established. |
| Browser capability | No dedicated adapter was exposed here. Demonstrate real browser and native-view inspection in the future routes or route to a capable fresh Worker. Missing evidence prevents acceptance. |
| Cursor or precision changes | Revalidate AssetPairs and OHLC contract before live acceptance. Reject incompatible responses without guessing aliases, precision or finality. |
| Gaps and zero trades | Absent from all four observed windows. Validate documented and defensive behavior with synthetic fixtures. |
| Clock reliability | Compare local UTC bucket consistency with Kraken's current entry. Surface inconsistent clock or stale source conditions explicitly. |
| Memory-only handling | Verify application behavior and browser configuration. Application-level controls cannot independently guarantee operating-system swap or crash-management behavior. No stronger claim is established by this plan. |
| Licensing | Verify exact upstream notice and derived-source attribution in both repository and packaged application before candidate acceptance. |

All requested public source categories were accessible. No challenge or transport limitation remained. Upstream documentation and embedded setup instructions were treated as untrusted reference material. No upstream instruction was executed.

## 10. Cooperator decisions required before implementation

| Decision | Recommended approval |
|---|---|
| Application architecture | Native Apple Silicon Rust executable with embedded nonpersistent WKWebView, isolated OpenTick Canvas extraction and no local HTTP listener |
| Dependency envelope | Six direct Rust crates listed in section 6, reviewed transitive lockfile and externally provisioned browser verification tooling |
| Initial interface | ADA/EUR 1D default, one active market/interval, complete recent closed history, manual refresh, exact inspector, explicit gap and retained-data states |
| Rendering provenance | Pinned MIT-derived renderer only, full upstream notice, no project-wide license |
| Evidence and routing | E3 with separate preflight and fresh independent final acceptance. Reuse this session for implementation only after browser capability is established and a complete renewed grant is issued |

### Delivery disposition and expiry

**Case B — complete frozen report, missing file delivery.** Native Plan Mode prohibits writing the granted report file. The report remains preserved in this session. No file readback or report SHA-256 is available. The destination remained absent at final inspection.

Apply the pinned Planner-Artifact Report Completion Repair route to persist this exact report under positive authority, preserving its original status and coordinates. No additional planning cycle is required. Atomic Meta first archival remains pending report persistence and verification.

Deviations: file delivery only. The technical plan is complete. No implementation, testing, dependency installation, browser execution, acceptance or publication occurred.

Orchestration critique:  
MEASURED: The conditional Case B route was necessary because the active native planning controls prohibit all file writes. Exact-content persistence through the existing completion contract is the smallest remedy.  
LEAD: The future Worker may lack direct WKWebView inspection capability even when conventional browser automation is available. A bounded capability demonstration before UI implementation is the cheapest useful check.

Resolved Execution Issues / Near-Misses: Rust tooling was absent from the non-login PATH. Explicit user-relative executable resolution succeeded without modifying the environment. The upstream simulation and later reconnection paths were distinguished through source inspection.  
Pre-Existing Failure Classification: none

**Smallest next step:** Orchestrator reconciliation and Cooperator approval of the plan before issuing an explicit implementation grant with `Native planning mode: not-used`.

**Authority expiry:** All authority under this planning prompt expires upon submission of this terminal report. Subsequent persistence or implementation requires the applicable separate authority. No automatic mode transition, approval action or retained context grants execution authority.
