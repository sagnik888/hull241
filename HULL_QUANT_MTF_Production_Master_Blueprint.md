# HULL QUANT MTF — Production Master Blueprint

**End-to-end architecture, operating specification, current-state audit and production acceptance register**  
Reference baseline: HULL QUANT MTF v8.5.0 — Delay-Aware Fallback & Profile Recovery  
Target architecture: v9.0 Unified Adaptive Quant Intelligence & Trade Management Pro (proposed, not built or certified)  
Date: 4 December 2026 • Indian markets • Windows 11 local deployment

## 1. Executive summary and scope

The objective is a single local trading and quantitative research terminal covering the bundled 237 F&O stocks and four major Indian indices. It must acquire observations, build causal multi-timeframe candles, detect developing price pressure and confirmed opportunities, rank them, qualify entries, size positions, monitor the original trade thesis, maintain dynamic protection, reconcile orders and remember the complete lifecycle across mode changes and restarts. The user should be able to inspect the evidence behind every action. The system must work with an authenticated broker stream or, when no broker is available, with genuine delayed Yahoo Finance observations and explicit limitations.

This document separates three classes of capability: **BASELINE** means the v8.5 code contains the feature; **PARTIAL** means the existing feature is limited or not fully integrated; **TARGET** means a production requirement that must be implemented and accepted. A fixture pass is not live-market certification. The source ZIP was reopened and reviewed for this specification; the release's existing logs were inspected. No new executable release is delivered by this document. No live trade, current quote or positive profitability is claimed.

The v8.5 baseline is a guarded research/sandbox application, not a production order-management system. Its real-order lock is intentional. The final production goal requires closing the P0 acceptance gates in section 26, not merely changing a version label or enabling the Auto button.

## 2. Baseline architecture and boundaries

| Component | v8.5 actual state | Production target |
|---|---|---|
| Historical stock scanner | 1H/4H/1D, causal closed bars, 241 underlying symbols | Shared engine with all approved horizons |
| Broker data | Kite read-only bridge, sampled quotes, REST history | Authenticated source manager with verified recovery and entitlement |
| Delayed fallback | Yahoo hourly and 5m preview, no fills | Adaptive source-specific decision and market-data paper simulator |
| Lower timeframes | Eight sampled streaming TFs | Durable 1m history, exact completeness and versioned features |
| Decision policy | Shared hourly qualification; separate streaming previews | Unified evidence council with tested per-style rules |
| Index handling | Spot reference; futures candidates | Exact futures/options contract decisions and risk |
| Orders | Synthetic sandbox only | Certified idempotent OMS, broker reconciliation |
| Protection | Synthetic/closed-bar research; armed quote alerts | Persistent position-bound real broker protection |
| Memory | SQLite signals, orders, events, score journal | Atomic lifecycle, recovery checkpoints, durable stream evidence |
| Validation | Offline fixtures, holdout/calibration tools | Authentic data, portfolio replay, prospective paper acceptance |

Logical data path: provider adapters → event validation and time alignment → canonical instrument registry → shared OHLCV and feature store → independent evidence scanners → decision council → portfolio risk → approval/OMS → position and thesis manager → durable lifecycle journal → dashboard/notifications/replay. Existing open-position protection has precedence over discovering new entries. Market-data and order-execution health are separate: a quote subscription does not prove order permission.

## 3. Deployment and operating environment

BASELINE: Python backend, FastAPI, Uvicorn, plain HTML/CSS/JavaScript dashboard, Pandas/NumPy indicators and SQLite persistence. Launcher is a single state-owning process at `http://127.0.0.1:8080`, no reload or multiple Uvicorn workers; it checks port occupancy and waits for health before opening the browser. Windows scripts include `run.bat`, `start.ps1`, `install_live.bat`, `repair_yahoo.bat`, `verify.bat` and `verify_live_data.bat`.

Design hardware: Windows 11, Core i7 13th Gen, 10 cores/16 threads, up to 4.7 GHz; 16 GB DDR5, RTX 4060 8 GB, at least 70 GB free SSD, 60–100 Mbps connection. These are user-supplied constraints, not benchmark measurements. TARGET: one process owns state; separate bounded ingestion, protection, REST recovery, calculation and disk-writer lanes. Use small CPU worker pools only after profiling, cap BLAS/OMP oversubscription, avoid per-tick full Pandas rebuilds, and publish coalesced UI snapshots. The GPU is optional and not essential to rolling Hull/RSI/ADX calculations. Preserve an SSD reserve, monitor RSS, CPU, disk write latency and queue age. Do not use multiple uncontrolled launchers or competing process instances. Automatic Windows restart must default to safe entry lock until recovery; do not automatically authorize live orders.

## 4. Universe, segment and contract registry

BASELINE: bundled `data/nifty_fno.txt` contains the stock universe; index aliases are separately handled in `backend/universe.py`. The total offline scan covers 241 instruments. This is the bundled list, not a verified current NSE F&O eligibility list.

| Internal index | Yahoo reference ticker | Exchange/meaning |
|---|---|---|
| NIFTY | ^NSEI | NSE Nifty 50 |
| BANKNIFTY | ^NSEBANK | NSE Nifty Bank |
| SENSEX | ^BSESN | BSE Sensex |
| MIDCPNIFTY | NIFTY_MID_SELECT.NS | NSE Nifty Midcap Select |

TARGET: refresh dated, authoritative exchange and broker instrument masters; preserve stable IDs across symbol changes; track ISIN, exchange, underlying, instrument kind, token, tradingsymbol, expiry, strike, CE/PE, tick size, lot size, trading status, segment and product eligibility. Use separate keys for cash, futures, options and spot index. A spot index is a reference series, never an executable instrument, has no meaningful traded spot volume or bid/ask. Index price-only confidence must use a separate declared evidence-coverage model; do not inject fictitious volume to satisfy stock rules. Current hourly `_decision()` returns `INDEX_REFERENCE_ONLY`; the historical feature readiness/qualification still uses stock RVOL and positive volume. Thus index spot analysis is present but full equivalent entry qualification is not. Replace hardcoded frontend universe labels (e.g. the 237 badge) with the current registry count.

TARGET contract selection: compare liquid near/next expiries and strikes, expiry rules, executable bid/ask, displayed depth, spread in ticks and percent, freshness, OI/volume, futures basis, delta, IV, theta, gamma and realistic risk-adjusted premium movement. Derive Greeks only from validated inputs and disclose estimation uncertainty. Prefer reasonable liquid ATM/ITM candidates when configured; do not equate a stock SELL signal to a naked option short. Validate exact quantity as lot multiples, price as tick multiples and actual product permissions. Expired or ambiguous contracts fail closed. Spot signal risk is distinct from premium risk. No cash/futures/options double exposure without explicit portfolio allocation.

## 5. Market-data hub and source arbitration

BASELINE data environments: `yfinance_15m` (delayed historical), `yfinance_cached` (old source-isolated history), `synthetic` (frozen artificial test), authenticated Kite research/contract monitor, and separate `YAHOO_DELAYED_5M_RESEARCH`. Kite is not a complete trading adapter; Angel One, Upstox and Dhan order adapters are stubs. The active historical scanner provider is Yahoo or synthetic, not the Kite stream. The delayed preview worker runs when Yahoo is selected and enabled/current broker research is unavailable. The hourly Yahoo discovery can run independently even when broker previews are available. Do not claim seamless unified broker→Yahoo execution failover in v8.5.

TARGET source manager: per symbol and per field choose a healthy entitled source, retain source generation and coverage. Authenticate primary broker, validate instrument master and timestamps, subscribe in bounded batches, restore after reconnect. Optional tested backup adapters: Angel One, Upstox, Dhan and Zerodha; use one active order authority per account/position, with read-only cross-checks. If broker streaming is stale, mark execution degraded and allow Yahoo research fallback without using Yahoo to authorize or price real orders. On broker recovery, reconcile positions/orders and warm up before reopening entries. An open real position must never migrate silently to a different broker or synthetic ledger. Unavailable source is a state, not a price of zero.

Every observation should retain `instrument_id`, source, exchange event time, receipt time, availability time, generation, sequence if available, OHLC/quote fields, completeness, provenance and version. Distinguish exchange time, local receipt time, decision time, order time and fill time. Use timezone-aware IST for session logic, UTC for durable ordering, monotonic clock for elapsed local latency. Reject stale, future, out-of-order, duplicate or crossed/invalid quotes as applicable. Handle trade volume increments versus cumulative volume carefully; reset baselines only when justified. A sampled broker feed does not establish every exchange trade or aggressor identity. Missing information remains unknown.

## 6. Yahoo fallback — minimum 15-minute delay policy

BASELINE: hourly history normally acquired once per symbol (180-day request) and locally aggregated into 4H and daily. Cache TTL 300 seconds; serialized shared pacing 5.5 seconds per symbol, about 10.9 nominal SDK invocations/minute, not a verified provider HTTP quota. Empty/request failure cooldown normally 120 seconds; recognized HTTP 429 300 seconds. Progressive publication and genuine archived fallback are implemented. No fake data is substituted. Fresh acquisition without SDK or internet must show explicit status, not imply success.

New v8.5 delayed preview uses a 5-day, 5-minute history request alongside existing hourly history. At local time T, eligible 5m candle end must be <= T minus 15 minutes; also enforce actual data receipt and correct timestamps. Do not shift source bars twice. An incomplete candle or missing five-minute prefix is rejected. Prior confirmed history, current-session coverage, valid calendar and initialized Hull are required. The first usable snapshot bootstraps the preview watermark without retrospective alert spam. Watermark is process-local; persist it in production to distinguish genuine subsequent flips from restarts and same-timestamp corrections.

| Check | Broker earliest exchange time | Yahoo earliest theoretical local time |
|---|---|---|
| 1H early / stability | 09:20 / 09:25 | 09:35 / 09:40 |
| 4H early / stability | 09:30 / 09:35 | 09:45 / 09:50 |
| Daily early / stability | 09:45 / 10:15 | 10:00 / 10:30 |

Illustration assumes a 09:15 session start, exact timely receipt, complete history and persistent direction. Yahoo may be later, never guaranteed exactly 15 minutes delayed. Its preview lane waits 15 seconds per worker cycle and allows a per-symbol 5-minute recheck; two of three cycles prefer open Yahoo signals and indices, with an older eligible symbol in other cycles. Both discovery and preview share the paced request budget. At 241 symbols, one uncached request per symbol has a minimum spacing span of 240 × 5.5 = 1,320 seconds (22 minutes), before network/compute overhead; acquiring two independent requests per symbol could require about 44 minutes of serialized spacing before other demand. That is why a five-minute eligibility interval is not a full-universe five-minute service guarantee. TARGET: prioritize active trades and indices, allocate rate-budget capacity explicitly, adapt refresh cadence to observed delay and queue age, report coverage by time bucket. Never evade provider restrictions or promise a synchronized full market using Yahoo alone. Delayed research stops/targets are observed/model references, not protection guarantees.

## 7. Exchange sessions, freshness and recovery clocks

BASELINE: regular session 09:15–15:30 IST, bundled 2026 holiday list, unknown year and unconfigured special session blocked in relevant research gates. 1H sessions have a 15:15–15:30 closing stub; 4H buckets 09:15–13:15 and 13:15–15:30. Daily candle ends at session close. Only canonical, ordered, nonduplicate observations contribute to confirmed aggregation. The calendar is not automatically maintained and 2027 is imminent; this is a P0 deployment blocker. TARGET: authoritative, dated calendars per exchange and segment with holidays, special sessions, expiry changes, session boundary conventions, emergency halts and source verification. Define regular entry windows, exit-only windows and overnight permission separately by instrument/style; make them configurable and validate against broker permissions rather than impose an untested universal trading schedule. Any unknown calendar blocks new entries and does not abandon protection for already-open positions. Broker risk and position reconciliation still run outside discovery hours when supported.

## 8. Hierarchical candle construction

BASELINE: broker research constructs sampled 1m, 3m, 5m, 15m, 30m, 1H, 4H and daily bars from one subscription; higher periods are derived locally, not separately pinged per tick. Each minute records its observed open/high/low/close, sampled volume delta and coverage. Partial buckets and missing minutes are identified. Prior historical minute prefix can be reconstructed on reconnect. Yahoo constructs developing 1H/4H/D from eligible 5m bars and separate confirmed hourly history; cannot reconstruct actual 1m or tick trajectories from these bars. The automatic hourly entry scanner/backtester still operates on 1H/4H/D. The eight-TF stream is a separate research lane, not an eight-TF trading strategy.

TARGET: one canonical rolling bar store per source and instrument, revision-aware; aggregate only complete, contiguous child bars or mark partial coverage; apply session stubs, trading halts and zero-trade intervals explicitly; historical vs live handoff must be reproducible. Define closed, developing, revised, incomplete and recovered states. Maintain developing snapshots without committing their indicator state. Record input versions and availability time to avoid future information. A lower-TF price path can reveal observed sequence but not unknown trades between snapshots. Use verified trade/quote classification only where provider supplies necessary evidence.

## 9. Hull and momentum engine

BASELINE saved profile: Hma length 55, close source, both directions (`all`), STRICT_3TF. Configurable Hma/Ehma/Thma length 2–500 and close/open/high/low/HL2/HLC3/OHLC4. HMA uses weighted moving averages; EHMA is the application's local SMA-seeded EMA variant, exact TradingView seed parity remains unverified; THMA uses its weighted Hull variant. Main and shifted Hull lines provide trend, cross/flip age, spread and slope. RSI, ADX, +DI, -DI and ATR use rolling definitions; 14-period Wilder indicators are in the streaming engine, while the trajectory normalizer specifically uses a prior 14-bar rolling mean of true range. Do not confuse those two ATR calculations. Saved streaming/delayed formula synchronization added in v8.5, tested 21 mode/source combinations at length 55 across 220 bars (4,620 comparisons). Standalone benchmark retains legacy HMA21, not the default app profile. Long lengths and daily warm-up may require longer history than the 180-day source window.

TARGET: version the complete profile (Hull mode, length, price source, confluence policy, strategy direction, timeframe definitions, weights, risk and eligibility windows). Use same causal feature definitions for streaming, batch and replay; profile changes cannot mutate open trade's original policy without explicit migration. Compare numerical reference and actual TradingView export, including warm-up, closed/provisional behavior, split-adjustment convention and tolerances. Cache each indicator once, update rolling sums and Wilder recurrences on confirmed bar, project without committing on provisional bar. Do not mistake mathematical indicator parity for trading decision or fill parity.

## 10. Candle anatomy, trajectory and market structure

BASELINE quantitative features in `backend/indicators/trajectory.py`: body (C−O)/prior ATR; candle body return and close-to-close return percent; opening gap versus prior close; range/ATR; upper and lower wick percent of range; close location normalized from −1 to +1; prior anatomy, changes and expansion; resistance/support from prior 20-bar extrema; breakout/breakdown, failed break and retest candidates. The latest candle does not enter its own ATR, prior volume or prior structure reference.

| Absolute body / prior ATR | Category |
|---|---|
| <0.15 | Very small |
| 0.15–<0.35 | Small |
| 0.35–<0.75 | Normal |
| 0.75–<1.25 | Large |
| 1.25–<2 | Very large |
| ≥2 | Exceptional |

Base anatomy = clip[0.65 × clip(body/ATR, −2, 2)/2 + 0.35 × close location]. Local adjustment uses 80% anatomy, 15% lower-minus-upper wick pressure and 5% clipped gap/ATR. Trajectory uses mean signed normalized body impulse over 3, 5, 10, 20, 50 bars (35%, 20%, 15%, 10%, 5% weights) and 15% acceleration (latest 2-bar mean minus preceding 3-bar mean). Compression uses prior 3-bar true range relative to older 10-bar range. Prior 4-bar impulse and shrinking bodies followed by contrary expansion contribute to exhaustion/recovery classification. These are deterministic research heuristics, not observed trader psychology or guarantees.

Confirmed 1H/4H/D price-action features blend 50/30/20 where available. Local contradiction cannot be canceled simply by higher-timeframe strength. Examples: expanding bodies +0.1%, +0.4%, +1%, +2%, +3% support momentum; +3%, +2%, +1%, +0.2%, −4% suggest prior exhaustion and adverse expansion; shrinking candles then expansion suggest compression release; long upper wicks and failed resistance closes indicate rejection candidates; strong lower wick followed by acceptance above prior support suggests possible recovery. Compare candle magnitude with the instrument's own historical distribution, not a fixed absolute rupee threshold. TARGET: adaptive window and regime selection, support/resistance acceptance across subsequent bars, confirmed divergences, gap regime, multiple structural levels, normalized signed path acceleration and reversals, feature ablation and calibrated independent evidence. Future post-candle follow-through must be stored as a later event, not used to score an earlier entry retrospectively.

## 11. Participation, volatility, relative strength and derivatives

BASELINE: same session-slot RVOL for hourly bars, prior up to 20 observations with minimum 5; other frames use previous rolling observations. Participation = clipped anatomy × log(1 + min(RVOL,4))/log(3). Zero volume blocks stock entry; weak RVOL below 0.65 attenuates opportunity. ADR uses prior 20 daily range percentages relative to prior close (minimum 10); current session high-low range divided by ADR baseline yields range consumption. High range usage penalizes further expansion rather than asserting a hard reversal. RSI/ADX slope, normalized DMI spread and Hull slope contribute. Spot index volume unavailable must not be fabricated. OI and basis are separately displayed for mapped futures from sufficiently contemporaneous observations. Relative-strength and calibrated probabilities currently remain None in the online historical evidence. The offline benchmark/calibration tools do not automatically integrate them.

TARGET: synchronized market/sector benchmark return and relative-strength slope, same-session time-slot volume and intraday seasonality, expected remaining volatility conditional on regime, contract-specific liquidity, quote imbalance and OI change. Price up/OI up = long buildup candidate; price down/OI up = short buildup candidate; price up/OI down = short covering candidate; price down/OI down = long unwinding candidate. Require same contract, rollover-aware baseline, aligned timestamps, sufficient meaningful change and freshness. These are positioning interpretations, not proof of the initiating side. Use actual OI/Greeks/order-flow evidence only with entitled data; unknown fields lower coverage, not artificially zero or favorable values. Macro/sector/news evidence is an optional future integration, not implemented institutional intelligence in this baseline.

## 12. Scoring engine and decision hierarchy

The existing historical engine retains a legacy 60/20/20 Hull/ADX-DMI/RSI diagnostic but final scanner ranking uses adaptive trajectory evidence (`trajectory-v2`). Trend/momentum context weights 1H/4H/D = 20/35/45 in MTF mode. Price-action blending is separate. The signed score is weighted component sum, with conflict handling. The eight weights total 95; the missing five relative-strength points are reserved, not automatically awarded.

| Evidence family | Normal weight | Function |
|---|---:|---|
| Trend | 20 | Weighted Hull state |
| Anatomy | 15 | Body, close, wick, gap |
| Trajectory | 15 | Impulse/acceleration |
| Structure | 15 | Range location and breaks |
| Participation | 10 | Volume-conditioned pressure |
| Momentum | 10 | RSI, DMI, ADX and slope |
| Volatility | 5 | Body and ADR consumption |
| Location | 5 | Extension/chasing penalty |
| Reserved RS | 5 | Not online-integrated |

Choppy weighted ADX <18 changes trend/anatomy/structure to 15/17/18; strong ADX ≥30 changes them to 23/15/12. Other weights stay unchanged. These weights are candidate engineering defaults, not learned or optimized. A local adverse break, failed breakout or contradictory exhaustion can cap otherwise supportive directional score at 25. Opportunity is separately computed from signed score plus supporting-minus-opposing evidence, clipped to 0–100, attenuated without fresh trigger, set to zero for conflict/missing readiness/zero volume and attenuated for low RVOL. Eligible opportunity is zero unless the policy accepts the candidate. Display trend health, continuation quality, reversal evidence, exhaustion, readiness, supporting/opposing points and evidence family subtotals. Signed score and opportunity score are not win probabilities; correlated evidence can still double-count price movements.

Current `qualify()` checks ready/finite evidence, positive volume, fresh hourly Hull flip, allowed direction, confluence policy, adverse price action, DMI, RSI and ADX regime, and opportunity/support each ≥40. STRICT_3TF requires all three directions. HTF_2TF_TRIGGER requires hourly/daily alignment and rejects strongly opposing 4H (ADX ≥25). SINGLE_TF is hourly policy with separate historical backtest selection. For enabled ADX/RSI: 1H RSI long 50–76, short 24–50; higher-frame RSI guards; DMI aligned locally and not universally against direction on higher TFs; weighted daily/4H ADX (55/45) threshold 25 strict, 18 relaxed. Fully aligned strong MTF qualified signal classified POSITIONAL, otherwise SWING. Main scanner adds source, profile, warm-up, revision, freshness and consumed-trigger checks. Current v8.5 streaming preview does not use the full historical qualification policy and never authorizes an order.

TARGET council: separate directional strength, raw opportunity, actionable eligibility, data coverage, expected net payoff, risk, execution suitability and calibrated probability (only when qualified). Group correlated features, quantify marginal predictive value and ablate alternatives. Mandatory non-negotiable safety conditions (identity, data, session, exposure, margin, authorization, recovery) are vetoes; ordinary analytical evidence is weighted rather than requiring every indicator to agree. Use calibrated probabilities only on independent chronological holdout with sufficient sample and uncertainty; unknown is valid. A score of 85 is never automatically an 85% chance of winning.

## 13. Shared scanner hierarchy — target design

The following eight engines are a production modularization proposal, not eight independent implemented v8.5 scanners. All must read one consistent snapshot ID and shared feature cache, publish evidence and let the council arbitrate.

| Module | Role |
|---|---|
| S1 Early trend | Detect emerging bullish/bearish direction and Hull transition |
| S2 Momentum | Acceleration, deceleration, ADX/DMI/RSI and trajectory |
| S3 Breakout | Prior structure, expansion, acceptance and participation |
| S4 Pullback | Trend-consistent retest/reclaim and entry location |
| S5 Reversal | Exhaustion, failed breaks, wick rejection and invalidation |
| S6 Participation | RVOL, OI/basis, liquidity, spread, RS and data reliability |
| S7 Repaint monitor | Developing/confirmed disagreement, flip count and revisions |
| S8 Thesis manager | Existing-position hold, protect, trail, review/exit |

Each returns direction, magnitude, quality, evidence coverage, data clock, profile, uncertainty, reasons and invalidation. Distinguish continuation from reversal strategies; don't average incompatible hypotheses into a fake high-confidence consensus. Council state machine: NEUTRAL → LONG/SHORT_BUILDING → SETUP_DEVELOPING → CONFIRMATION_PENDING → ENTRY_QUALIFIED → APPROVAL/ORDER_PENDING → OPEN → HOLD/TRAIL/PROTECT → EXIT_PENDING → CLOSED, with WAIT/INVALIDATED/RECOVERY_PENDING side states. Only valid transitions occur. Existing protection is independent of discovery. TARGET strategies can use 1/3/5/15/30m context for intraday, 1H/4H/D for swing/positional; actual thresholds and holding policies require validation by strategy. Do not claim v8.5 supports automatic 1m entries.

## 14. Repainting and provisional signal intelligence

BASELINE 1H early/stability = 5/10 minutes, 4H = 15/20, daily = 30/60 elapsed exchange minutes. State requires contiguous observation coverage, initialized confirmed Hull, valid direction and not-yet-closed bucket; persistence across the window is required for STABLE_PREVIEW. Before higher frames enter preview windows, initialized confirmed direction may serve as context. Full developing alignment is a provisional warning only. Repeated flips retained by transition journal (not global deduplication by identical payload), while confirmed historical fingerprints detect changes over the recent 25-bar window. Hourly entries and Hull trailing are blocked on detected revision; hard protection remains independent.

On repaint of an existing signal, v8.5 checks usable 1H/4H/D directions: swing primary 1H, positional primary 4H. If primary aligns and ≥2 of 3 align, report REPAINT_HOLD_ALIGNMENT; if insufficient observations, REPAINT_RECHECK_PENDING; otherwise REPAINT_REVIEW_EXIT. Notifications are persistent and advisory. TARGET: persist lower-frame checkpoints and provisional watermark, occurrence sequence, previous/new state, bucket, profile, actual observation time, candle completion, revision lineage, and later confirmation. Keep no-lookahead causal replay. A stable preview can still repaint; quantify empirically the rate by regime/horizon and do not call stability probability without calibration. On confirmed deterioration use a tested exit policy; never automatically exit merely because a single unfinished lower-timeframe candle changes direction. Protect on hard stop regardless of provisional alignment. Do not invent missing tick path.

## 15. Entry plans, execution modes and routing

| Mode | v8.5 reality | Production requirement |
|---|---|---|
| MANUAL | Explicit synthetic ticket; delayed research tracking possible | Explicit validated live order intent only after certification |
| PAPER_AUTO | Synthetic prices and local sandbox fills | Separate market-data paper mode with modeled costs and fill uncertainty |
| SEMI_AUTO | Explicitly approved matching sandbox entry | Expiring approval bound to exact snapshot, contract, quantity and risk |
| LIVE_AUTO | Rejected and returns to MANUAL | Unlock only after P0 and signed acceptance |
| AUTO_RESEARCH | Yahoo hypothesis registration, not fill | Source-specific delayed research remains independent |

Paper mode is synthetic-only in the reference implementation. An authentic-market paper simulator is a separate missing feature, not a reason to permit Yahoo live orders. TARGET: allow genuine live-feed paper/shadow mode; delayed Yahoo paper simulation must label decisions at receipt time and must not backdate fills to unavailable historical quotes. Store order intent, immutable signal/decision identity, exact contract, expiry, bid/ask and age, entry zone, stop, target plan, max slippage, estimated cost, risk units, strategy version and approval state. No duplicate or stale trigger entry, no new entries during unresolved source recovery. Mode change affects authorization for new entries only. Original originating mode stays immutable. Recalculate developing plan until entry; actual confirmed fill price is immutable thereafter.

## 16. Portfolio, capital and margin risk

BASELINE configured defaults: initial paper capital INR 10,00,000; max open positions 5; 1 lot per trade; stop cap 2.5%; take profit 6%; daily loss halt 3%; margin utilization cap 80%; risk per trade 2%; Hull trailing and adaptive protection enabled. These are sandbox defaults and not recommended real-money settings. Paper broker uses simplified margin logic, not actual SPAN. Kite margin preview for an exact contract exists separately, with indicative available funds; it does not reserve capital or submit orders. Existing daily risk, kill and trigger history are persistent. Daily/weekly/monthly P&L and account state are distinct from actual broker statements.

TARGET: size based on risk budget / realistic stop distance including fees, gap and slippage allowance; for derivatives round down to exact lot and check broker margin, exposure/hedge benefit and liquidity; reject zero valid lots. Risk limits must consider realized + unrealized P&L, pending orders, reserved margin, all brokers/accounts/segments, net/gross underlying exposure, directional and sector/correlation concentration, option Greeks, overnight gap risk and loss scenario. Prevent overcommit by atomic reservation and transaction. Separate entry, position and portfolio limits. Position stop must not be loosened to satisfy a requested quantity. Configure strategy-specific holding/overnight rules, news or abnormal volatility buffers, risk halt and explicit controlled reset. Use conservative simulations, not guaranteed protection of account value.

## 17. Production OMS and broker reconciliation (critical missing layer)

BASELINE no live place/modify/cancel order route is authorized; Kite read-only quote/contract and margin paths do not implement an OMS. TARGET per-broker adapter with authentication lifecycle, order place/modify/cancel, status, trade book, position book, margin and capabilities. Idempotent client intent key; persist intent before network call; use unique broker mapping; on timeout mark ACK_UNKNOWN and query broker rather than blindly resubmit. State machine CREATED → VALIDATED → RESERVED → SUBMITTING → ACKNOWLEDGED/UNKNOWN → PARTIAL/FILLED/REJECTED/CANCELLED, plus reconciliation. Handle partial fills, rejected stops, order rejection, fill before acknowledgment, duplicates, stale reports, replace races, price gaps, market halts, session end and connection loss. Match broker execution reports to local intent with atomic quantities and reservations, no fictitious fill on quote touch. Use broker-side protective order when supported and verified, ensure remaining position quantity and protection quantity reconcile. OCO-like sibling cancellation must be proven safe; prevent over-exit and reversal. Risk kill blocks entry immediately, then cancels/handles outstanding intents and performs authorized protective reduction with reconciliation; it cannot promise instant market fill. Require user-authorized account, appropriate broker/API entitlements, verified exchange/segment permissions and applicable current trading rules before any real execution. Have the operator verify obligations with broker/exchange for actual deployment.

## 18. Dynamic stops, targets, trailing and smart exits

BASELINE initial adaptive distance is min(configured percentage cap, max(0.3% of reference price, 2× hourly ATR for swing or 3× for positional)) where valid ATR is available; fallback cap otherwise. Active target uses fixed configured take-profit percent (default 6%). Long/short symmetry. Stored entry, initial SL, current SL and active TP are distinct. Advisory projected target uses updated structure and ATR and must not silently replace active TP. Existing style-specific hard stop, target and Hull exit, favorable-movement trailing and thesis advice are implemented; automated partial exits and runner policy are not. Research OHLC touch uses gap-open first, then conservative stop-first if both stop and target touched with unknown ordering. A modeled reference is not a broker fill. Armed Kite protection checks accepted bid for long exit, ask for short exit; manually armed watches are not integrated durable position protection.

TARGET: trade thesis state tracks expected move, invalidation, actual volatility, momentum, structure, remaining opportunity, adverse/favorable excursion, costs and time; dynamically choose hold, tighten, pre-exit review, partial reduce, exit or runner. Candidate targets T1/T2/T3/runner based on structure/volatility and after-cost feasible reward, not a forced fixed R multiple; preserve minimum risk constraints. Protection ratchet only (long nondecreasing, short nonincreasing), price/tick validity and remaining quantity. Do not put a trailing stop beyond current executable side; confirm modification acknowledgment. If deterioration strong and persistent, smart exit can occur before hard stop, with explicit reason and tested policy. If momentum persists beyond initial target, permit a validated runner only with pre-authorized rules, not retroactive target inflation. Stop events, targets, protection changes and exit fills must be reconciled to broker records. No promises that SL always executes exactly at its level or profits are guaranteed.

## 19. Persistent memory and multi-day lifecycle

BASELINE SQLite `data/hull_algo.db`: signal_tracker, signal_memory_events, trade_notifications, notification_settings/identity, stream_repaint_events, trajectory_bars/scores, risk_state, account, positions, orders, position_marks, decision_log, consumed_trigger and trigger_history. Original mode labels MANUAL, PAPER_AUTO, SEMI_AUTO, AUTO_RESEARCH, MANUAL_RESEARCH, LEGACY_UNKNOWN when uncertain; real orders not present. Identity, source, profile, original entry, SL, target, timestamps, reference P&L, status and events are retained. Existing synthetic and Yahoo monitoring workers operate independently of selected provider, new-entry mode, scanner, dashboard and master power. Stopping the whole backend pauses local monitoring; no protection guarantee while offline. Old signals are not deleted on exit, only removed from active board. Source-specific marks must not contaminate another ledger.

TARGET durable append-only event sequence with transactional materialized state and outbox: signal generated, eligibility, approval, intent, fills, mark, trail, target, review, exit, reconciliation and notification. Persist strategy version and trigger, exchange/receipt clock, bar checkpoint, actual contract/account, original execution mode, side, quantity, remaining lots, actual average fill, risk reservations, P&L, active and projected targets, evidence trajectory and closure reason. Use event IDs and idempotency, not just symbol. Support multiple accounts/segments/contracts without accidental merging. Closed history auditable; corrections additive rather than destructive. Recovery never creates stale new trade from an old trigger. Store explicit mode changes and operator actions. Reset paper account must not erase Yahoo research memory or actual broker history.

## 20. Restart, reconnect and gap reconciliation

BASELINE startup marks open Yahoo signals RECOVERY_PENDING; chronological available missed hourly bars are replayed before latest mark, using causal MTF and stop-first OHLC assumption. Missing/revised/unavailable gap stays unresolved; new Yahoo entry registration blocked. Original synthetic monitoring resumes from its original frozen source. New execution mode defaults to MANUAL. Broker research v8.5 reconstructs current-session historical minute prefix excluding newest minute, requires exact contiguous minute grid, prior warmup and matching connection generation; buffered quote suffix must bridge within five seconds and cover intervening minutes. Unknown cumulative volume boundary marked incomplete. One additional retry per generation/symbol after partial gap; older minute history and full tick recovery remain missing. Manually armed watches are not fully durable actual broker protection. Preview watermark process-local.

TARGET startup order: single-instance lock → schema/version validation and integrity backup → load persistent positions/orders/risk/checkpoints → authenticate → authoritative current instrument master → fetch broker open orders, positions and trade book → compare against journal → freeze new entries while unresolved → rebuild source-specific missing history with event time and version → replay existing protection/thesis without pretending historical broker fills → restore subscriptions and verify freshness/continuity → reconcile protective orders and reservations → resume research and allow explicit new-mode authorization only if ready. If historical and actual broker states differ, broker fills determine exposure; local decision journal records divergence. If recovery unavailable, enter degraded mode, preserve hard broker protections and alert operator. Do not cancel safe broker-side stops just to recover local state. Backups, disk failure and corrupted DB must fail closed with recovery instructions.

## 21. Dashboard and operator experience

Retain current eight tabs and visual structure: Confluence Scanner, Chart & MTF, Algo & Paper Desk, Signals Log, Backtest Lab, YF Map & Universe, Broker & Data Hub, Live Data & Contract Monitor. Existing compact scanner has 11 columns: stock/company/lot, signal time IST, LTP/day change, stacked 1H/4H/1D Hull, ADX/RSI, confluence bar with score below, compact signal/style, entry/current SL, active target, projected target, actions. Preserve hover detail, top/bottom synchronized horizontal scroll, sidebar acquisition diagnostics below Live Data & Contract Monitor, Yahoo/sandbox switch, provider/status/cooldown, PWR, Scan and execution-mode controls, bell. Keep current open and fresh eligible signals on top; filter Current Signals; closed records removed from active board but historical Signals Log retained. Distinguish source clocks and synthetic vs delayed vs live quote. Dashboard refresh: scanner 1s active/2s idle, active levels 2s, streaming 2s, Signals Log 5s, notifications 2s. Polling localhost must not generate extra market-data requests. Worker update and observation availability are not the same as UI refresh. TARGET add coverage and age per symbol, confidence evidence details, low-TF confirmed/provisional, broker reconciliation/OMS status, approvals, exposure/margin, P&L daily/weekly/monthly by originating mode and segment, last ten outcomes, recovery gaps, data-clock display, restart readiness and quality alerts. Preserve small unobtrusive panels and avoid claiming UI cells are executable signals unless qualified. New state changes must publish atomically with sequence and no duplicate rows.

## 22. Notification and human oversight

BASELINE one persistent bell toggle; popups/audio can be muted, journal still records. Events include NEW TRADE, TRAIL SL, PRE-EXIT WARNING, EARLY EXIT, STOP-LOSS HIT, TARGET HIT, EXIT, RETIRED and repaint advisories. Origin mode and source preserved. Exact repeated pre-exit warning deduplicated; recovery followed by deterioration can create new event. Local browser alerts are not OS/mobile push. TARGET notifications for broker connection/reconnect, stale feed, missing history, rejected/unknown/partial order, risk halt, protective order failure and recovery/closure, with priority and acknowledgement. Include symbol, contract, mode, source, side, event and decision timestamps, reference vs actual fill, reason, old/new SL and TP as appropriate. Persist notification identity and delivery cursor; mute controls presentation only, never stops protection or journal. Do not flood alerts on historical bootstrap. Critical operational status stays visible even when sound muted. External notification services require explicit configuration and credentials; avoid exposing secrets.

## 23. Storage, compression, audit and security

BASELINE separate `data/hull_algo_bars.db` archive, zlib-compressed CSV snapshot per symbol/source/acquisition day/timeframe with SHA-256 integrity, rolling 30 acquisition days. Same-day snapshots replace older same-key history; this is not immutable tick replay. Latest report: 723 snapshots, 24,577,820 raw bytes vs 7,772,103 compressed bytes (~68.4% reduction). Archive source limited to synthetic and Yahoo historical. Existing scores/notifications/ledger in main SQLite separate from archive cleanup. Localhost security uses per-process request token for writes, local peer/host/origin checks, no-store and other response headers; credentials stripped from saved config. Default configuration file `config/broker_config.json` is validated and written atomically; malformed config fails rather than silently overwrites. Kite credentials in process memory.

TARGET compressed append-only event chunks partitioned by trading day/source/instrument, recorded observed times and content hashes, retention by configurable policy, disk high/critical watermarks, checksum and backup/restore verification. Retain essential trade, order, risk and reconciliation audit longer than transient raw data according to operator/legal requirements; do not auto-delete open-trade evidence. Use SQLite transaction boundaries, WAL/checkpoint and tested migration/restore policy appropriate to deployment; never copy active DB without proper backup. Avoid unbounded memory and journal growth; compressed replay should be selective not archive full warmup redundantly on every scan. Keep backups encrypted if sensitive; restrict local filesystem and network, redact secrets in logs, use secure OS credential store if persistence necessary, never share credentials in chat. Lock down write APIs, validate symbol/price/qty/range and reject nonlocal access. Dependency pinning, manifest hashes, reproducible release, vulnerability review and operator rollback plan. Local HTTP alone is not a sufficient security boundary if binding or proxy policy changes.

## 24. Performance engineering and measured reference evidence

| Metric | v8.5 archived result |
|---|---:|
| Automated suite | 186/186 in 25.754s |
| Added ASGI checks | 7/7 (in-process) |
| Full synthetic scan | 241/241 in 46.37s |
| Decisions on synthetic fixture | 3 BUY, 4 SELL, 234 WAIT |
| Unintended positions | 0 |
| Mock stream | 58,322 observations in 4.567s |
| Mean / p95 241-observation batch | 18.864 / 33.125 ms |
| Queue drops in fixture | 0 |

The streaming benchmark is accelerated mocked observations with synchronous queue drain and standalone HMA21; not a saved-profile test, broker/internet latency, real session endurance or live order speed. v8.4 comparison 3.857s means v8.5's sampled benchmark was about 18.4% slower. Cold scanner ~46s vs v8.4 ~46.7s, essentially unchanged. No performance numbers are claimed on the user's actual hardware. Evidence source is the packaged release log and JSON, not a new test run for this report. Latest genuine probe found SDK absent and Yahoo/Kite DNS failures; no market observations.

TARGET: separate high-priority protection lane, bounded ingress queue, backpressure and explicit loss detection, per-symbol rolling state, single subscription fanout, per-bar feature invalidation, adaptive coalescing and periodic full reconciliation, prioritization of open positions without starving rest of market. Use small CPU worker groups and one durable writer; preserve ordering per instrument/account. Measure queue depth/age, event→receipt, receipt→validation, validation→decision, protection p50/p95/p99, decision→intent, intent→ack and fill separately. Suggested local engineering goals to test (not guaranteed): quote validation p95 <1ms, armed protection p95 <5ms, rolling candle update p95 <2ms, incremental scoring p95 <10ms/symbol, cached whole-universe ranking <3s; verify realistic bursts, warmup, reconnect and disk under load. Provider network and order latency must be independently measured. REST rate budget never bypassed by adding threads. For 16GB RAM set a measured resource budget with headroom; monitor disk free and backup age. Test full session with all cash/futures/selected options subscriptions and actual saved HMA profile, not only synthetic 2 observations/minute. Benchmark both cold and warm cache, and report distribution, coverage and drops.

## 25. Research, replay and profitability validation

BASELINE Backtest Lab supports 1H/4H/D, strict/relaxed MTF and single TF, modeled next-bar fills, conservative OHLC protection, costs and sizing. `research_validate.py` chronological holdout, `trajectory_lab.py` lower-bar path, benchmark and calibration utilities, historical archive replay and quote-alert evidence export. They do not establish full 1m backtest, actual derivative contract fill parity, portfolio simulation, real calibrated probability or reliable market edge.

TARGET: immutable point-in-time source snapshots with availability times, split/dividend handling and point-in-time instrument universe; explicit survivorship and corporate action bias checks. Compare decision output across batch/stream/replay on identical available data; exact replay of signal and profile, but separately model fill assumptions. Derivative history includes actual contract expiry/roll, premiums, spread, bid/ask and liquidity; realistic cost model including brokerage, exchange and applicable taxes/fees, slippage and impact. Avoid same-bar lookahead; distinguish mark, modeled fill and confirmed broker fill. Walk-forward chronology with purging/embargo for overlapping labels; train/calibrate only development set, freeze parameters before holdout. Report P&L after all costs, expectancy, drawdown, Sharpe/Sortino with assumptions, turnover, trade distribution, exposure, tail loss, sample size and confidence intervals. Compare to simple baseline, feature ablation, parameter sensitivity and multiple-testing controls; Monte Carlo/block bootstrap and adverse scenarios. Evaluate separate strategies, regimes, symbols and horizons; do not optimize on holdout or assume fixed win target. Forward market-data paper tests with no historical fill backdating, then staged broker acceptance if allowed. Profitability gate requires credible prospective performance; even passing cannot guarantee future gains. This report does not recommend a specific trade or return target.

## 26. Mandatory production acceptance and implementation sequence

All items below require evidence on the intended deployment. Prioritize P0 before live enablement; P1 before scale-up; P2 optimization/research. A fixture alone does not certify external interfaces.

| ID | Priority | Required deliverable / acceptance |
|---|---|---|
| P01 | P0 | Authenticated read-only broker feed and Yahoo genuine acquisition on Windows; no fallback contamination |
| P02 | P0 | Current NSE/BSE calendar and instrument/expiry/lot/tick mapping; special sessions and 2027 validated |
| P03 | P0 | Unified source-aware decision pipeline, exact profile and full streaming/replay decision parity |
| P04 | P0 | Durable lower-TF checkpoint, reconnect and restart; gaps/revisions and source generations fail closed |
| P05 | P0 | Exact contract liquidity, quote validity, risk/margin, cash vs futures vs options separation |
| P06 | P0 | Idempotent real OMS, unknown-ack/partial-fill/cancel/modify handling and broker reconciliation |
| P07 | P0 | Persistent position-bound hard protection, verified broker stop/kill behavior; no orphan orders |
| P08 | P0 | Atomic portfolio risk/reservations, daily halt and authorization across mode changes |
| P09 | P0 | Full-session load, disconnect, stale quote, crash, restart, disk and database fault tests |
| P10 | P0 | Genuine market-data shadow/paper and cost-aware forward performance acceptance; live stays locked until approved |
| P11 | P0 | Native Windows clean install/upgrade/restore, secrets, entitlements and applicable broker/exchange requirements verified |
| P12 | P1 | Multi-broker redundancy with tested ownership and recovery, not duplicate routing |
| P13 | P1 | Separate price-only index eligibility plus validated futures/options strategy and contract simulator |
| P14 | P1 | Persistent preview journal, quality calibration, benchmark RS and evidence-family ablation |
| P15 | P1 | Validated adaptive smart exits/partials/runner, price risk vs premium risk, stop priority |
| P16 | P1 | Full lower-TF and portfolio replay, realistic costs, OOS/walk-forward validation |
| P17 | P1 | Notification delivery/recovery, active row/UI/API consistency and complete evidence export |
| P18 | P2 | Profiling, storage compaction, memory budget, incremental cache and realistic p95/p99 benchmarks |

Implementation phases: (A) data, calendar, contract identity, recovery and persisted evidence; (B) unify analytical policy and validate all timeframe/profile variants; (C) genuine source-bound shadow/paper, risk, full lifecycle; (D) broker OMS and reconciliation tested against authorized environment without unintended live orders; (E) sustained session, risk and after-cost prospective evaluation; (F) explicit controlled live enablement if all required gates pass. No arbitrary return or accuracy promise; live rollout remains a separate decision. Regression suites must include malformed data, zero volume/index volume absence, opposite candles, exhaustion, fake breakout, gap, same-timestamp revision, repeated flips, delayed-clock boundaries, insufficient warmup, long/short symmetry, stale/reconnect, concurrency, duplicate intents, missed stop touch, partial fill, kill, mode switch, restart, disk corruption, calendar and Windows browser acceptance. Acceptance artifacts: exact package hash, environment/version manifest, commands and outputs, failing cases and reruns, real-data provenance, risk sign-off and known limitations.

## 27. Source inventory and API map

| Source module | Role |
|---|---|
| config/settings.py; backend/universe.py | Defaults, validation, universe aliases |
| backend/providers/yahoo_finance.py; integrity.py | Delayed data, cache, pacing, canonical bars |
| backend/providers/live_kite.py; synthetic.py | Read-only broker, quote alerts, artificial fixtures |
| backend/indicators/hull_suite.py; incremental.py | Batch and incremental formulas |
| backend/indicators/trajectory.py; confluence.py; repaint.py | Causal evidence, MTF qualification, journal |
| backend/engine/stream_research.py; timed_preview.py; delayed_preview.py | Sampled eight TFs, timed previews, fallback |
| backend/engine/algo_runner.py; decision.py | Discovery, shared levels/protection, workers |
| backend/engine/research_memory.py; signal_tracker.py; dashboard_levels.py | Persistence, replay, lifecycle and dashboard |
| backend/brokers/paper_broker.py; stubs.py | Sandbox broker; unimplemented live routes |
| backend/engine/backtester.py; backend/storage.py | Backtest and compressed archive |
| backend/main.py; backend/telemetry.py; frontend/ | Local APIs, health, UI |

Selected APIs: `/api/health`, `/api/telemetry`, `/api/session`, `/api/universe`, `/api/universe/mapping`, `/api/watchlist`, `/api/scan`, `/api/scan/results`, `/api/chart/{symbol}`, `/api/intelligence/history/{symbol}`, `/api/dashboard/signal-levels`, `/api/signals/log`, `/api/signals/events/{signal_id}`, `/api/trade-notifications`, `/api/trade-notifications/toggle`, `/api/paper/portfolio`, `/api/paper/order`, `/api/paper/close/{symbol}`, `/api/paper/flatten`, `/api/paper/pnl`, `/api/risk/reset-halt`, `/api/algo/mode`, `/api/archive/status`, `/api/archive/backtest`, `/api/backtest`, `/api/config`, `/api/stream-research/start`, `/api/stream-research/status`, `/api/stream-research/repaints/{symbol}`, `/api/delayed-preview/status`, `/api/live-monitor/connect`, `/api/live-monitor/contracts`, `/api/live-monitor/watch`, `/api/live-monitor/margin`, `/api/live-monitor/replay/export`, `/api/live-monitor/yahoo-probe/{symbol}`. Method permissions and payload validation must be preserved; use local token for writes. None is a certified live order route.

## 28. Operator runbook and evidence references

Before upgrade: stop previous process cleanly, back up both SQLite databases and config (do not copy active DB blindly), extract new release into fresh folder and retain rollback. Run `repair_yahoo.bat`; `verify_live_data.bat` for actual hourly/5m acquisition (RELIANCE, NIFTY, MIDCPNIFTY by default); `install_live.bat` if using Kite; `verify.bat` isolated test suite; `run.bat` then localhost:8080 and Ctrl+F5. Select Yahoo, PWR ON, Scan ON for delayed research; monitor SDK/DNS/coverage/age. Authenticate Kite locally for authorized stream research; start research, check warmup/continuity. Existing positions remain monitored by backend when discovery off; close browser is not backend stop. Do not use sandbox prices for real trading or treat delayed preview as fresh execution. On outage: retain positions/history, inspect stale/gap state, resume only after recovery/reconciliation. Before closing terminal ensure any real future deployment has independently verified broker-side protection; v8.5 has no real execution.

Primary reference: exact `HULL_QUANT_MTF_v8_5_Delay_Aware_Fallback_Profile_Recovery.zip` (source and audit directory) and `HULL_QUANT_MTF_v8_5_Delay_Aware_Recovery_Audit.md`. Key packaged evidence: `audit/V8_5_RELEASE_REPORT.md`, `audit/v8_5_release_tests.log`, `audit/v8_5_http.json`, `audit/v8_5_fullscan.json`, `audit/v8_5_stream.json`, `audit/v8_5_live_probe.json`. Historical packaged reports V6_4_SIGNAL_MEMORY, V7_0_TRAJECTORY_AUDIT, V8_0_REAUDIT_REPORT, V8_2_DASHBOARD_ROUTING_AUDIT, V8_3_CONTINUITY_REPORT and V8_4_RELEASE_REPORT explain earlier modifications; latest source takes precedence over historical README sections. External API documentation cited in v8.5 release: https://ranaroussi.github.io/yfinance/reference/api/yfinance.download.html and https://www.kite.trade/docs/connect/v3/historical/ (interval support, not actual connectivity proof). No new web/regulatory verification or fresh test run was performed for this blueprint; current broker permissions and exchange calendar are explicit acceptance tasks.

**Release verdict:** v8.5 is a substantial source-isolated research and sandbox foundation. The proposed v9.0 production architecture is a comprehensive implementation and acceptance specification, not a shipped live-trading build. The essential next milestone is a unified broker/delayed-data decision and position-management layer, durable reconciliation/OMS, and verified real market-data paper performance. Retain live execution lock until evidence supports controlled deployment.
