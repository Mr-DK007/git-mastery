# INDIA QUANTITATIVE TRADING RESEARCH PLATFORM

# MASTER PLAN v2.2 --- TIER 2 LIVE-DATA PAPER TRADING & MULTI-STRATEGY RESEARCH

**Document:** `MASTER_PLAN_V2_TIER2.md`\
**Version:** 2.2\
**Date:** 14 December 2026\
**Status:** Proposed Tier 2 architecture baseline; implementation begins
only after Tier 1 gates\
**Platform:** Windows 10/11, local Python 3.11/3.12\
**Market:** NSE cash equities, regular session\
**Data provider:** FYERS API v3 Data WebSocket (Standard plan
candidate)\
**Research mode:** Paper-only; no broker order routing\
**Incremental recurring spend target:** ₹0, subject to account terms and
provider limits\
**Scope split:** Tier 2A first; Tier 2B strictly gated behind Tier 2A
stability

------------------------------------------------------------------------

# 0. Purpose and governing principles

This document specifies the next phase of `INDIA_QUANT_AI`.

Tier 1 remains the historical falsification engine described in
`MASTER_PLAN_V2_1_IMPLEMENTATION_READY.md`. Tier 2 is not a replacement
for Tier 1. It adds a live market-data ingestion and paper-execution
environment, then later expands the research platform to additional
strategies and a local dashboard.

The governing sequence is:

1.  Complete and independently review Tier 1.
2.  Permit Tier 2 infrastructure development only after Tier 1
    implementation and safety review are complete.
3.  Permit H1 paper strategy operation only if Tier 1 classifies H1 as
    `ADVANCE`.
4.  Build Tier 2A as a trustworthy live-data and paper-execution engine
    for H1 only.
5.  Collect and qualify the Tier 2A operational sample.
6.  Only after Tier 2A passes its exit gate, begin Tier 2B: H2/H3 and
    read-only dashboard.

## 0.1 Core objective

Build a local Windows application that:

-   Consumes FYERS API v3 market-data SymbolUpdate messages.
-   Treats the stream as a lossy observed-feed reconstruction, not a
    complete exchange tick tape.
-   Reconstructs one-minute and five-minute bars with explicit
    completeness flags.
-   Captures bid/ask quotes and displayed sizes.
-   Simulates H1 entries and exits without submitting broker orders.
-   Persists paper portfolio, risk and event state durably.
-   Recovers deterministically after process, network, WebSocket and
    Windows interruptions.
-   Reconciles live-reconstructed bars against FYERS historical
    five-minute candles.
-   Produces auditable execution-friction and feed-quality reports.

Tier 2B later adds isolated H2/H3 research and a read-only local
Streamlit dashboard.

## 0.2 Non-negotiable safety boundary

Tier 2 is **market-data-only and paper-only**.

Prohibited:

-   Broker order placement, modification or cancellation.
-   Broker trading SDK imports.
-   FYERS General WebSocket subscriptions for orders, trades, positions
    or login events.
-   Live execution adapters, even if disabled by configuration.
-   Order-routing network calls.
-   Dashboard controls that can trigger, alter or cancel simulated or
    broker orders.
-   Persisting access tokens to files, database, logs, reports or crash
    dumps.

The FYERS Data WebSocket is bidirectional as a transport, but this
application must use only the documented market-data connection and
subscription operations. No order-routing capability may be present.

**A paper-only intention is not a security boundary.** Enforce it
through package separation, dependency inspection, static analysis,
runtime tests, configuration validation and network review.

## 0.3 Roles

-   **Builder:** implements one bounded ticket at a time, adds tests,
    reports diffs and test output.
-   **Red-Team Reviewer:** independently inspects data integrity, time
    semantics, recovery, risk, security and reproducibility.
-   A ticket cannot advance on a critical red-team failure.

There is no assumption that multiple autonomous agents are executing
independently.

------------------------------------------------------------------------

# 1. Tier split and scope

## 1.1 Tier 2A --- Trustworthy Live-Data & H1 Paper-Execution Engine

Tier 2A includes:

-   FYERS API v3 DataSocket adapter using `SymbolUpdate` (`type="sf"`
    for equity/option symbol updates).
-   One WebSocket instance.
-   Reconnect and subscription lifecycle.
-   Triple-clock monitoring.
-   Immutable raw event capture.
-   Bounded queue and backpressure handling.
-   Deduplication and bounded out-of-order handling.
-   Live one-minute and five-minute observed-feed bar reconstruction.
-   Cumulative-volume delta tracking with unresolved-boundary handling.
-   Bid/ask quote validation.
-   H1 only.
-   Tier 1 risk engine reused only after interface audit.
-   Quote-based simulated execution.
-   SQLite WAL persistence and deterministic event replay.
-   Stale-feed and clock-drift watchdogs.
-   15:10 internal forced-flat event.
-   15:35 EOD historical reconciliation.
-   Failure-injection harness.
-   Operational metrics and qualification reports.
-   Explicit clean socket shutdown.

## 1.2 Tier 2B --- Multi-Strategy Research and Read-Only Dashboard

Tier 2B is deferred until Tier 2A has passed its exit gate.

Tier 2B includes:

-   H2: VWAP Trend Pullback.
-   H3 Continuation and H3 Fade as separate experiment variants.
-   Shared portfolio risk controls with strategy-level budgets.
-   Deterministic multi-strategy arbitration.
-   Strategy-isolated experiment IDs and P&L attribution.
-   Local read-only Streamlit dashboard.
-   Historical/live comparison and research reporting.

Tier 2B must not add broker order routing. The Tier 2A security boundary
remains in force.

## 1.3 Explicitly out of scope

-   Live broker orders.
-   Automated live execution.
-   Cloud hosting.
-   Paid market-data upgrade.
-   Tick-by-tick completeness claims.
-   Multi-broker abstraction in this phase.
-   Remote dashboard access.
-   Public dashboard deployment.
-   Autonomous strategy deployment.
-   Any claim that simulated fills equal actual exchange fills.

------------------------------------------------------------------------

# 2. Tier 1 dependency and entry gates

## 2.1 Separate infrastructure permission from strategy permission

  -----------------------------------------------------------------------
  Permission                          Requirement
  ----------------------------------- -----------------------------------
  Develop Tier 2A infrastructure      Tier 1 implementation completed and
                                      independently reviewed

  Connect authenticated FYERS market  Paper-only security audit and
  data                                token-handling tests pass

  Enable H1 paper strategy            Tier 1 H1 classification is
                                      `ADVANCE`

  Enable H2/H3                        Tier 2A exit gate passes; Tier 2B
                                      separately approved
  -----------------------------------------------------------------------

If Tier 1 is `REJECT` or `INCONCLUSIVE`, the team may develop generic
feed, persistence and reconciliation infrastructure, but H1 must not be
represented as a qualified paper strategy.

## 2.2 Inherited Tier 1 statistical gate for H1

The Tier 1 `ADVANCE` decision must satisfy the frozen Tier 1 protocol,
including:

  Requirement                                                                     Minimum
  --------------------------------------- -----------------------------------------------
  Total completed trades                                                              100
  Out-of-sample completed trades                                                       30
  OOS active sessions                                                                  20
  OOS sessions                                                        40, where available
  Valid symbols                                                                        10
  OOS net expectancy                                                             Positive
  Lower 95% bootstrap CI for expectancy                                        Above zero
  OOS profit factor                                                         At least 1.20
  Maximum drawdown                          No more than 10% of starting reference equity
  Net expectancy under 2× slippage                                               Positive
  Random baseline                                       H1 exceeds median random baseline

All Tier 1 critical tests must pass. No critical leakage, risk,
execution, data, tariff or security defect may remain open.

These are pre-registered research screening criteria, not universal
statistical laws or guarantees of future performance.

## 2.3 Required frozen Tier 1 evidence

Before H1 paper mode is enabled, record:

-   Tier 1 experiment ID and decision.
-   Git commit and code hash.
-   Data manifest hash.
-   Calendar hash.
-   Universe version.
-   H1 configuration hash.
-   Cost configuration hash and tariff verification evidence.
-   Statistical report.
-   Critical test report.
-   Security boundary audit.
-   Known limitations, including survivorship bias and OHLC execution
    limitations.

------------------------------------------------------------------------

# 3. FYERS API v3 integration contract

## 3.1 DataSocket only

Use the FYERS API v3 DataSocket and `SymbolUpdate` subscription.

-   Message type `sf`: equity/option symbol update.
-   Full mode: `litemode=False`.
-   One DataSocket instance.
-   Initial universe: 10--20 symbols.
-   Standard plan documented capacity: up to 100 subscribed symbols
    across all DataSocket connections for the user; confirm current
    account terms before deployment.
-   Subscribe from the connection callback.
-   Keep the socket running through the SDK lifecycle.
-   `reconnect=True`.
-   `reconnect_retry` explicitly configured and never greater than 50.
-   The configured initial retry count should be 10; it may be raised
    only through reviewed configuration, with a hard maximum of 50.
-   Handle connect, message, error and close callbacks.
-   Record SDK version and runtime environment in every run manifest.

Do not create multiple socket instances to work around subscription or
reconnect problems.

## 3.2 Expected SymbolUpdate fields

The adapter must parse and validate fields where present:

``` text
type
symbol
ltp
vol_traded_today
exch_feed_time
last_traded_time
bid_price
ask_price
bid_size
ask_size
last_traded_qty
tot_buy_qty
tot_sell_qty
avg_trade_price
open_price
high_price
low_price
prev_close_price
```

Not every field is guaranteed to be present in every message or SDK
mode. Missing fields must be handled explicitly.

Do not infer that a SymbolUpdate message is a complete trade-by-trade
tape. It is an observed market-data update stream. The application must
make no tick-completeness claim.

## 3.3 Verified reconnect timestamp anomaly

FYERS community reports describe intermittent incorrect `exch_feed_time`
epoch values after automatic reconnect, including values mapping to
dates in 1970. Reports indicate the issue may occur intermittently
rather than on every reconnect.

Treat this as a known observed feed-integrity risk, not as a guaranteed
provider defect on every connection.

The adapter must therefore:

1.  Validate `exch_feed_time` on every message.
2.  Compare it against local UTC receive time.
3.  Compare local wall-clock elapsed time against a monotonic clock.
4.  Track per-symbol exchange timestamp ordering.
5.  Reject epoch-zero, implausible, out-of-session and stale timestamps.
6.  Quarantine suspicious post-reconnect timestamps.
7.  Never use local receive time as a substitute market-event timestamp.
8.  Block new entries until timestamp health has recovered.
9.  Log `EXCH_FEED_TIME_INVALID`, `POST_RECONNECT_EPOCH_ANOMALY` or
    `CLOCK_DRIFT_WARNING` as appropriate.

Required failure-injection test:

`test_post_reconnect_bogus_epoch_exch_feed_time_blocks_entries`

Fixture must simulate a healthy session, disconnect, auto-reconnect,
then an `sf` message with a bogus epoch timestamp corresponding to 1970.
Expected result:

-   Raw message preserved.
-   Timestamp rejected/quarantined.
-   No bar assignment.
-   No feature update.
-   No signal.
-   No simulated fill.
-   Feed state remains `RECOVERING` or `DEGRADED`.
-   A structured event is persisted.
-   New entries resume only after the configured recovery qualification.

Also test a legitimate repeated timestamp, a small out-of-order
timestamp and a timestamp rollback greater than the configured
tolerance. Equal timestamps must not automatically be rejected.

## 3.4 Reconnect and retry configuration

Required configuration:

``` yaml
fyers:
  sdk: "fyers-apiv3"
  socket_type: "DataSocket"
  data_type: "SymbolUpdate"
  litemode: false
  reconnect: true
  reconnect_retry: 10
  reconnect_retry_hard_max: 50
  max_socket_instances: 1
```

`reconnect_retry` must be passed explicitly to the installed SDK if the
pinned SDK supports it. The application must verify the constructor
signature at startup or through a compatibility test. Do not silently
omit the setting when the SDK version changes.

After the SDK exhausts its retry budget:

-   Mark the feed `DISCONNECTED`.
-   Block all new entries.
-   Preserve portfolio/risk state.
-   Alert the operator.
-   Do not create an uncontrolled reconnect loop outside the SDK.
-   Any later manual restart must go through the recovery manager and
    requalification process.

Automatic reconnection does not prove that missed market data has been
recovered.

## 3.5 Clean socket shutdown --- mandatory lifecycle requirement

Unsubscribing symbols is not equivalent to terminating the WebSocket
connection or its worker thread.

At the end of the 15:35 IST EOD reconciliation workflow, the daemon must
perform an explicit, ordered shutdown:

1.  Persist reconciliation completion or failure status.
2.  Persist all final events and portfolio/risk state.
3.  Stop accepting new market-data events.
4.  Unsubscribe from the active `SymbolUpdate` symbols.
5.  Call the SDK's `close_connection()` explicitly.
6.  Wait for the socket worker/thread to terminate within a bounded
    timeout.
7.  Verify no FYERS socket worker remains alive.
8.  Close SQLite cleanly and checkpoint WAL as appropriate.
9.  Release the single-instance lock.
10. Exit the process with a status reflecting reconciliation and
    shutdown success.

If unsubscribe fails, still attempt `close_connection()` in a
`finally`-style shutdown path. If `close_connection()` fails or the
worker thread remains alive, mark shutdown failure, emit an alert and do
not claim a clean exit.

Do not call `close_connection()` from the WebSocket callback thread if
doing so can deadlock the SDK. Use a dedicated lifecycle/controller
thread.

Required tests:

-   `test_unsubscribe_does_not_count_as_socket_shutdown`
-   `test_close_connection_called_after_eod_reconciliation`
-   `test_close_connection_called_even_if_unsubscribe_fails`
-   `test_socket_worker_terminates_within_timeout`
-   `test_daemon_exits_without_orphan_socket_thread`
-   `test_shutdown_does_not_discard_uncommitted_events`

Pin and test the exact `fyers-apiv3` version. The method's presence and
thread behaviour must be verified against that installed version. Do not
assume every historical SDK version shuts down identically.

------------------------------------------------------------------------

# 4. Triple-clock and timestamp model

## 4.1 Three independent time measurements

Every received message must retain:

``` text
exchange_event_time_utc
local_receive_time_utc
local_receive_monotonic_ns
queue_enqueue_monotonic_ns
queue_process_monotonic_ns
```

Use:

  -----------------------------------------------------------------------
  Time source                         Purpose
  ----------------------------------- -----------------------------------
  `exch_feed_time`                    Exchange/feed event time and bar
                                      assignment

  Local UTC wall clock                Audit and wall-clock offset
                                      monitoring

  Local monotonic clock               Queue delay, watchdogs, timeouts
                                      and elapsed durations
  -----------------------------------------------------------------------

Do not use Windows wall-clock time alone for watchdogs or event
ordering.

## 4.2 Exchange timestamp validation

Reject or quarantine:

-   Epoch zero.
-   Clearly malformed values.
-   Values that cannot be converted safely.
-   Values implausibly far in the future.
-   Values outside the expected session window, subject to a small
    configured tolerance.
-   Post-reconnect epoch anomalies.
-   Large per-symbol backward jumps.

Do not reject equal exchange timestamps automatically. Multiple messages
may legitimately share a timestamp.

Use a bounded per-symbol reorder buffer of five seconds. Messages
arriving inside the buffer may be ordered by event timestamp and a
deterministic receive sequence. Messages arriving outside the buffer
after finalization must not silently rewrite finalized bars.

## 4.3 Clock warning thresholds

Initial configuration:

``` yaml
clock:
  warning_offset_ms: 1000
  block_entries_offset_ms: 3000
  severe_backward_jump_ms: 5000
  reorder_buffer_ms: 5000
  reject_epoch_zero: true
  reject_missing_exchange_time: true
```

The difference between local UTC and exchange-feed time is not pure
machine clock drift. It includes feed delay, network delay and
callback/queue delay. Name it `observed_event_age_ms` or
`exchange_to_receive_offset_ms`, not simply `clock_drift`.

Separately detect local wall-clock jumps by comparing UTC wall-clock
deltas with monotonic-clock deltas.

If absolute observed offset exceeds three seconds:

-   Set `CLOCK_DRIFT_WARNING` or `FEED_TIME_LAG` as appropriate.
-   Block new entries.
-   Keep existing positions and risk state active.
-   Resume only after the configured number of consecutive valid
    observations and a successful feed-health check.

------------------------------------------------------------------------

# 5. Feed health, queue and backpressure

## 5.1 Feed health states

``` text
CONNECTED
DEGRADED
STALE
DISCONNECTED
RECOVERING
SHUTTING_DOWN
CLOSED
```

Connection state and per-symbol freshness are separate dimensions.

A symbol with no recent update is not automatically proof that the
entire socket is disconnected.

## 5.2 Watchdog

Initial rules:

-   No update for an active symbol for more than 15 seconds during
    market hours: mark that symbol `STALE`.
-   Queue age greater than two seconds: mark the feed `DEGRADED`.
-   Invalid exchange timestamps: quarantine the affected messages.
-   Missing subscription acknowledgement: remain `RECOVERING`.
-   Reconnect: all symbols enter `RECOVERING` until valid post-reconnect
    observations are received.
-   Stale quote at simulated fill: reject the fill.

A stale symbol blocks new entries for that symbol. If portfolio-wide
data integrity or risk visibility is impaired, block all new entries.

## 5.3 Bounded queue

The WebSocket callback must do minimal work:

-   Capture message.
-   Stamp local UTC and monotonic receive time.
-   Append to bounded queue.
-   Return.

No strategy, database-heavy operation, historical REST request or
Streamlit operation should run inside the socket callback.

If queue capacity is reached:

-   Increment overflow counter.
-   Persist or emit an overflow health event through a safe control
    channel.
-   Mark affected data interval incomplete.
-   Block new entries.
-   Do not silently drop and continue.

Use a single ordered event processor for state transitions.

------------------------------------------------------------------------

# 6. Bar-construction contract: lossy observed-feed reconstruction

## 6.1 Contract statement

FYERS SymbolUpdate (`type="sf"`) is treated as a **lossy observed-feed
reconstruction**, not a complete tick tape.

The platform must:

-   Preserve raw received messages.
-   Build one-minute and five-minute bars only from accepted
    observations.
-   Track completeness and volume certainty.
-   Mark bars affected by feed gaps, timestamp anomalies, queue overflow
    or unresolved volume as incomplete.
-   Never claim all exchange trades/ticks were received.
-   Never fabricate missing OHLCV values.
-   Never forward-fill missing candles.
-   Never silently rewrite finalized bars.

## 6.2 Bar schema

``` text
symbol
session_date
interval
timestamp_start
timestamp_end
available_at
open
high
low
close
volume
volume_status
price_status
is_incomplete
incomplete_reasons[]
source_message_count
first_exchange_time
last_exchange_time
first_receive_time
last_receive_time
reconciliation_status
builder_version
```

## 6.3 Timestamp bucketing

-   Use validated `exch_feed_time`, converted to `Asia/Kolkata`.
-   Do not use local Windows receive time to assign a market bar.
-   One-minute bars use exchange-time minute buckets.
-   Five-minute bars use left-closed, left-labelled intervals.
-   A five-minute bar starting 09:30 ends and becomes available at
    09:35.
-   The first H1 signal bar cannot be acted upon before its availability
    time.
-   No cross-session buckets.

## 6.4 OHLC reconstruction

For accepted price observations in a bucket:

-   Open: first accepted observation in event-time order.
-   High: maximum accepted LTP.
-   Low: minimum accepted LTP.
-   Close: last accepted observation in event-time order.

If an observation gap or queue overflow means the price path may be
incomplete, mark the bar incomplete. Do not assume the observed high and
low represent the true exchange high and low.

A late message after finalization must create a correction/audit event.
It must not silently mutate a bar already consumed by a strategy.

## 6.5 Cumulative-volume tracking

Do not sum `last_traded_qty` blindly.

Use `vol_traded_today` cumulative-volume deltas only when the allocation
interval is unambiguous.

For two consecutive accepted observations:

``` text
delta = current_vol_traded_today - previous_vol_traded_today
```

Rules:

1.  First observation of session has no assumed zero baseline unless
    provider reset semantics have been verified.
2.  Repeated identical cumulative-volume observations add zero volume.
3.  Negative delta indicates reset, correction or feed glitch: mark
    affected interval incomplete, record event and rebaseline.
4.  If both observations belong to the same bucket, assign the delta to
    that bucket.
5.  If observations span a bucket boundary, the delta cannot be
    allocated exactly. Mark the affected interval buckets
    `volume_status=UNRESOLVED`; do not assign the entire delta to either
    bucket.
6.  After reconnect, if the delta spans missing buckets, mark every
    affected interval incomplete.
7.  A cumulative-volume decrease must never create negative bar volume.
8.  VWAP-dependent signals remain blocked when required session volume
    is unresolved.

Required event codes:

``` text
VOLUME_BASELINE_UNVERIFIED
CUMULATIVE_VOLUME_RESET
CUMULATIVE_VOLUME_GAP
CROSS_BUCKET_VOLUME_UNRESOLVED
VOLUME_REBASELINE
```

## 6.6 Quote-quality validation

Before spread calculation or simulated fill, require:

``` python
valid_quote = (
    bid_price > 0
    and ask_price > 0
    and ask_price >= bid_price
    and bid_size > 0
    and ask_size > 0
    and spread_bps <= max_sanity_spread_bps
    and quote_age_ms <= max_quote_age_ms
)
```

Initial configuration:

``` yaml
quote_quality:
  max_sanity_spread_bps: 100
  max_quote_age_ms: 2000
  require_positive_bid_size: true
  require_positive_ask_size: true
  reject_crossed_quotes: true
```

100 bps is an anomaly rejection boundary, not an acceptable spread
target. A quote below the threshold is not automatically economically
attractive.

Displayed bid/ask sizes are not guaranteed executable liquidity.

------------------------------------------------------------------------

# 7. Live spread and simulated execution model

## 7.1 Quote snapshots

At signal time and at the simulated fill event, preserve quote
snapshots.

Required fields:

``` text
symbol
quote_exchange_timestamp
quote_receive_timestamp
decision_timestamp
simulated_fill_timestamp
bid_price
ask_price
bid_size
ask_size
mid_price
quoted_spread_bps
quote_age_ms
```

Never reuse the signal-time quote as the fill-time quote.

## 7.2 Simulated fill prices

Long:

\[ Entry = Ask + AdditionalAdverseSlippage \]

\[ Exit = Bid - AdditionalAdverseSlippage \]

Short:

\[ Entry = Bid - AdditionalAdverseSlippage \]

\[ Exit = Ask + AdditionalAdverseSlippage \]

The quote side already accounts for crossing the displayed spread. Do
not charge the full spread again.

## 7.3 Three-way friction reporting

Every simulated fill/report must distinguish:

1.  `observed_spread_cost`
2.  `simulated_adverse_slippage`
3.  `actual_live_execution_slippage = UNMEASURED`

Additional fields:

``` text
observed_spread_bps
observed_half_spread_cost
simulated_adverse_slippage_bps
simulated_fill_price
signal_to_fill_shortfall_bps
quote_age_ms
displayed_size
```

Actual live execution slippage, queue position, market impact and broker
execution latency remain unmeasured because no orders are submitted.

## 7.4 Slippage scenarios

Run:

-   Baseline: 5 bps adverse slippage per side.
-   Stress: 10 bps adverse slippage per side.

Do not claim the model measures actual execution slippage. It measures
quote-based simulated friction plus an explicit adverse assumption.

## 7.5 Displayed liquidity

If requested simulated quantity exceeds displayed best-quote size:

-   Implement a deterministic partial-fill model using available quote
    depth only if the required depth data is available and validated;
    otherwise
-   Fill only the supported quantity and leave the remainder unfilled or
    reject it according to the pre-registered policy.

Do not assume the entire order fills at best bid/ask.

------------------------------------------------------------------------

# 8. H1 paper strategy and risk integration

## 8.1 H1 only in Tier 2A

Use the exact frozen H1 rules and parameters that passed Tier 1. Do not
tune H1 using Tier 2A outcomes and then claim the Tier 1 test remains
untouched.

Any strategy change creates a new version and experiment. If Tier 2
observations influence the strategy, the affected historical test is no
longer an untouched final test for that variant.

## 8.2 Reuse Tier 1 risk engine carefully

Reuse `risk_engine.py` and strategy logic only after auditing their
interfaces for live-event and restart behaviour.

Tier 2A must preserve:

-   One pending/open position maximum.
-   Maximum two entries/day.
-   No leverage.
-   No overnight exposure.
-   Whole-share sizing.
-   Price-risk and all-in-risk caps.
-   Daily realized plus unrealized P&L.
-   Pending entry reservation.
-   Fill-time revalidation.
-   15:10 internal forced-flat.
-   Persisted risk state.

No strategy code may directly mutate paper portfolio state or bypass
risk approval.

## 8.3 Event state machine

``` text
FLAT
PENDING_ENTRY
OPEN
PENDING_EXIT
CLOSED
UNRESOLVED
```

A pending entry reserves capacity. All state transitions must be
committed durably.

## 8.4 15:10 forced-flat

15:10 IST remains an internal research cutoff, not a universal exchange
or broker rule.

Use a valid 15:10 event price only if available under the pre-registered
execution model. If the feed is disconnected or the quote is invalid:

-   Mark position `UNRESOLVED`.
-   Persist the forced-flat event.
-   Block new entries.
-   Alert the operator.
-   Do not substitute a 15:13 reconnect quote or 15:15 bar close for the
    15:10 execution price.

------------------------------------------------------------------------

# 9. SQLite WAL persistence and recovery

## 9.1 Database architecture

Use one local SQLite database:

``` text
state.db
```

Recommended tables:

``` text
schema_version
raw_events
processed_events
feed_health
bars
quotes
signals
risk_decisions
paper_orders
paper_fills
positions
daily_portfolio_state
reconciliation_runs
reconciliation_differences
system_events
state_snapshots
```

## 9.2 WAL configuration

Initial connection configuration:

``` sql
PRAGMA journal_mode=WAL;
PRAGMA synchronous=FULL;
PRAGMA foreign_keys=ON;
PRAGMA busy_timeout=5000;
```

Use a local NTFS disk. Do not place the database on a network share or
cloud-synced directory.

A single writer owns database mutations. Readers use read-only
connections.

## 9.3 Event durability

-   Append events with unique IDs and monotonic sequence numbers.
-   Simulated fill and corresponding position/risk changes occur in one
    transaction.
-   No fill is considered accepted until its transaction commits.
-   Derived snapshots may be rebuilt from committed events.
-   Restart replays committed events exactly once.
-   An uncommitted transaction must not be replayed.
-   Daily entry count, realized P&L, unrealized P&L and risk state
    persist.
-   Database corruption must abort startup; never initialize an empty
    replacement and continue as if state were flat.

## 9.4 Crash recovery

On restart:

1.  Acquire single-instance lock.
2.  Verify database integrity.
3.  Apply only validated schema migrations.
4.  Replay committed events.
5.  Rebuild/check state snapshot.
6.  Restore open/pending/unresolved paper positions.
7.  Restore daily risk state and entry count.
8.  Mark feed `RECOVERING`.
9.  Connect/reconnect and resubscribe.
10. Requalify timestamp, quote and bar health.
11. Only then permit new entries.

The system must not assume that an open paper position disappeared
because the process stopped.

## 9.5 Windows-specific failures

Explicitly test:

-   Sleep/hibernation.
-   Lid close.
-   Wake/resume.
-   Wi-Fi disconnect/reconnect.
-   Network adapter reset.
-   Windows clock resynchronization.
-   Windows update/restart.
-   Process kill.
-   Duplicate daemon launch.
-   Disk full.
-   File lock/antivirus delay.
-   WAL checkpoint and backup consistency.

If Windows sleeps during market hours, the daemon must re-enter
`RECOVERING` after wake. No new signal may be accepted until data
validity is re-established.

------------------------------------------------------------------------

# 10. 15:35 EOD historical reconciliation

## 10.1 Schedule

At 15:35 IST, after the regular session:

1.  Finalize observed-feed bars where possible.
2.  Fetch FYERS historical five-minute candles for all pre-registered
    symbols.
3.  Respect documented REST rate limits and request windows.
4.  Retry bounded transient failures.
5.  Compare live-reconstructed and historical bars.
6.  Audit missing/changed H1 signals.
7.  Audit simulated fills and forced exits.
8.  Persist an immutable reconciliation report.
9.  Unsubscribe from active SymbolUpdate subscriptions.
10. Call `close_connection()` explicitly.
11. Verify socket thread termination.
12. Close/checkpoint SQLite and exit cleanly.

The 15:35 task must not rely on an unbounded retry loop. If
reconciliation cannot complete by 15:45, mark it
`RECONCILIATION_PENDING` or `RECONCILIATION_DEGRADED`; do not silently
mark it passed.

## 10.2 Comparison fields

Compare separately:

-   Expected candle count.
-   Missing bars.
-   Duplicate bars.
-   Open.
-   High.
-   Low.
-   Close.
-   Per-bar volume.
-   Session aggregate volume.
-   Incomplete flags.
-   H1 signal presence and timestamp.
-   Simulated entry/exit differences.

Historical data is a second delivery path from the same provider.
Agreement is useful but is not independent proof of exchange tick
completeness.

Never overwrite raw live bars with historical bars. Preserve both and
record differences.

## 10.3 Initial reconciliation thresholds

These are engineering screening thresholds to be frozen before
qualification:

  Measure                                              Initial limit
  ------------------------------------- ----------------------------
  Close difference                          Max of one tick or 5 bps
  High/low difference                     Max of two ticks or 10 bps
  Per-bar volume divergence                                       5%
  Session aggregate volume divergence                             2%
  Missing expected bars                                         Zero
  Duplicate finalized bars                                      Zero

For price difference:

\[ Difference\_{bps} = `\frac{|LivePrice-HistoricalPrice|}`{=tex}
{HistoricalPrice}`\times10000`{=tex} \]

For volume divergence:

\[ VolumeDivergence = `\frac{|LiveVolume-HistoricalVolume|}`{=tex}
{`\max`{=tex}(HistoricalVolume,1)}`\times100`{=tex} \]

The tick-size lookup must be instrument-specific and versioned. Do not
hardcode one tick size for every instrument.

## 10.4 Session status

``` text
RECONCILIATION_PASSED
RECONCILIATION_DEGRADED
RECONCILIATION_PENDING
RECONCILIATION_FAILED
```

A session is degraded if any mandatory comparison exceeds its threshold,
a required bar is missing, an affected bar remains incomplete, or the
historical response is unavailable at the end of the bounded retry
window.

## 10.5 Missed-signal audit

Recompute H1 signals on the historical completed bars using the frozen
strategy version and compare against live signal events.

Report:

-   Signal found in both.
-   Live-only signal.
-   Historical-only signal.
-   Signal timestamp difference.
-   Feature difference.
-   Incomplete live bar reason.
-   Whether the difference could have changed a simulated entry.
-   Whether a position was open during the discrepancy.

Any discrepancy overlapping a live paper signal, simulated fill or open
position is critical for that session.

------------------------------------------------------------------------

# 11. Tier 2A operational exit gate

Tier 2A exit means qualification to proceed to an extended H1
paper-research phase. It does not authorize live trading or
automatically authorize Tier 2B.

## 11.1 Observation minimums

  -----------------------------------------------------------------------
  Metric                                                         Required
  ------------------------------ ----------------------------------------
  Valid reconciled regular                                    At least 60
  sessions                       

  Eligible H1 signals                                        At least 100

  Simulated fills                                             At least 50

  Maximum observation window                           120 valid sessions

  Reconciliation-degraded            No more than 3 per 60 valid sessions
  sessions                       

  Degraded sessions containing                                       Zero
  H1 signal/fill/open position   
  -----------------------------------------------------------------------

A degraded session does not count toward the 60 valid sessions.

If the strategy does not generate 100 eligible signals and 50 fills
within 120 valid sessions, classify the result as `INCONCLUSIVE`. Do not
lower the threshold.

## 11.2 Friction divergence

Compare total per-side friction measured from midpoint to simulated fill
against the corresponding Tier 1 modeled friction under the same
scenario.

\[ Friction\_{buy} =
`\frac{FillPrice-Mid}{Mid}`{=tex}`\times10000`{=tex} \]

\[ Friction\_{sell} =
`\frac{Mid-FillPrice}{Mid}`{=tex}`\times10000`{=tex} \]

  Measure                                               Requirement
  ---------------------------- ------------------------------------
  Median absolute divergence                            ≤2 bps/side
  P90 adverse divergence                                ≤5 bps/side
  P95 total friction             Within Tier 1 stress-cost envelope

If Tier 1 did not include spread, record that limitation explicitly. Do
not compare spread-inclusive Tier 2 friction to Tier 1 slippage alone
without normalizing definitions.

These are proposed engineering qualification thresholds, not empirically
established universal constants.

## 11.3 Operational uptime

  Measure                                              Requirement
  -------------------------------------------------- -------------
  WebSocket availability during valid market hours          ≥99.5%
  Minimum availability per session                          ≥99.0%
  Maximum unrecovered outage                            60 seconds
  Quote age at simulated fill                           ≤2 seconds
  Duplicate state transitions                                 Zero
  Unresolved critical risk defects                            Zero
  Failure-injection tests                                100% pass

Measure connection availability separately from per-symbol quote
freshness. A symbol without a recent trade/update does not automatically
prove a socket outage.

## 11.4 Degraded-session allowance

Maximum three `RECONCILIATION_DEGRADED` sessions per 60 valid sessions.

Rules:

-   Degraded sessions do not count as valid sessions.
-   Degraded sessions containing an H1 signal, fill or open position
    invalidate the qualification run until investigated and rerun.
-   More than three degraded sessions per 60 valid sessions fails the
    operational gate.
-   Historical API unavailability must not be treated as a successful
    reconciliation.

## 11.5 Exit decision

`PASS_TO_EXTENDED_PAPER_RESEARCH` only if all minimum sample, friction,
uptime, reconciliation, recovery, security and test requirements pass.

`INCONCLUSIVE` if the 120-session window ends without minimum
signal/fill sample or if the evidence is insufficient.

`FAIL` if critical data integrity, risk, persistence, security or
operational requirements fail.

A positive paper P&L is not sufficient to pass. Passing this gate does
not prove profitability.

------------------------------------------------------------------------

# 12. Failure-injection and acceptance tests

The following tests are mandatory before Tier 2A qualification.

## 12.1 WebSocket lifecycle tests

-   `test_disconnect_marks_all_symbols_degraded`
-   `test_reconnect_resubscribes_expected_symbols`
-   `test_missing_subscription_ack_blocks_entries`
-   `test_reconnect_does_not_assume_data_recovered`
-   `test_expired_token_stops_connection_attempts`
-   `test_single_websocket_instance_enforced`
-   `test_queue_overflow_marks_data_gap`
-   `test_reconnect_retry_limit_enforced`
-   `test_reconnect_retry_never_exceeds_50`
-   `test_post_reconnect_bogus_epoch_exch_feed_time_blocks_entries`
-   `test_post_reconnect_valid_timestamp_recovers_after_qualification`
-   `test_equal_exchange_timestamps_not_automatically_rejected`
-   `test_post_reconnect_timestamp_rollback_quarantined`
-   `test_unsubscribe_does_not_count_as_socket_shutdown`
-   `test_close_connection_called_after_eod_reconciliation`
-   `test_close_connection_called_even_if_unsubscribe_fails`
-   `test_socket_worker_terminates_within_timeout`
-   `test_daemon_exits_without_orphan_socket_thread`

## 12.2 Clock tests

-   `test_wall_clock_backward_jump_does_not_break_watchdog`
-   `test_wall_clock_forward_jump_detected`
-   `test_monotonic_timeout_remains_valid`
-   `test_exchange_timestamp_and_receive_timestamp_separate`
-   `test_clock_offset_threshold_triggers_alert`
-   `test_windows_timezone_mismatch_detected`
-   `test_laptop_resume_requires_feed_requalification`
-   `test_missing_exchange_timestamp_has_no_local_clock_fallback`

## 12.3 Queue and data integrity tests

-   `test_queue_latency_over_2_seconds_marks_degraded`
-   `test_callback_queue_overflow_marks_incomplete`
-   `test_duplicate_message_idempotent`
-   `test_out_of_order_message_does_not_corrupt_finalized_bar`
-   `test_late_message_creates_correction_event`
-   `test_missing_price_interval_marks_bar_incomplete`
-   `test_raw_message_immutable`
-   `test_bar_finalization_uses_exchange_time`

## 12.4 Cumulative-volume tests

-   `test_first_session_observation_baseline_unverified`
-   `test_repeated_cumulative_volume_adds_zero`
-   `test_cumulative_volume_delta_same_bucket`
-   `test_cross_bucket_delta_marks_interval_unresolved`
-   `test_cumulative_volume_decrease_marks_incomplete`
-   `test_volume_rebaseline_after_reset`
-   `test_reconnect_volume_gap_marks_affected_buckets`
-   `test_no_negative_bar_volume`
-   `test_unresolved_volume_blocks_vwap_signal`

## 12.5 Quote tests

-   `test_buy_fill_uses_ask`
-   `test_sell_fill_uses_bid`
-   `test_short_entry_uses_bid`
-   `test_short_exit_uses_ask`
-   `test_bid_zero_rejected`
-   `test_ask_less_than_bid_rejected`
-   `test_zero_bid_size_rejected`
-   `test_zero_ask_size_rejected`
-   `test_500_bps_spread_spike_rejected`
-   `test_stale_quote_rejected`
-   `test_signal_quote_not_reused_as_fill_quote`
-   `test_spread_not_double_counted`
-   `test_simulated_slippage_not_reported_as_actual`
-   `test_quote_friction_reconciles_to_cost_report`

## 12.6 Persistence and recovery tests

-   `test_committed_event_recovered_exactly_once`
-   `test_uncommitted_transaction_not_replayed`
-   `test_position_and_risk_state_reconstructed`
-   `test_pending_entry_survives_restart`
-   `test_open_position_survives_restart`
-   `test_daily_entry_count_survives_restart`
-   `test_daily_pnl_survives_restart`
-   `test_duplicate_daemon_instance_rejected`
-   `test_disk_full_blocks_new_state_transitions`
-   `test_database_corruption_aborts_startup`
-   `test_schema_migration_preserves_previous_state`
-   `test_wal_checkpoint_and_backup_consistency`
-   `test_state_snapshot_matches_event_replay`
-   `test_restart_during_1510_forced_flat`
-   `test_database_sequence_numbers_monotonic`

## 12.7 Windows failure-injection tests

-   `test_sleep_and_resume_mid_session`
-   `test_network_adapter_reset`
-   `test_wifi_disconnect_mid_position`
-   `test_windows_clock_jump_during_open_position`
-   `test_process_kill_and_restart`
-   `test_wake_requires_feed_requalification`
-   `test_shutdown_does_not_leave_socket_thread`
-   `test_disk_full_during_eod_reconciliation`

## 12.8 Reconciliation tests

-   `test_historical_partial_final_candle_remains_pending`
-   `test_historical_api_unavailable_triggers_bounded_retry`
-   `test_live_missing_bar_detected`
-   `test_duplicate_live_bar_detected`
-   `test_close_difference_threshold`
-   `test_high_low_difference_threshold`
-   `test_per_bar_volume_threshold`
-   `test_session_volume_threshold`
-   `test_reconciliation_does_not_overwrite_live_bars`
-   `test_missed_signal_audit`
-   `test_more_than_two_percent_session_volume_divergence_degraded`
-   `test_reconciliation_pending_not_marked_passed`
-   `test_degraded_session_excluded_from_valid_session_count`

## 12.9 Security tests

-   `test_no_broker_trading_sdk_import`
-   `test_no_order_submission_functions`
-   `test_no_general_websocket_import`
-   `test_no_live_mode_configuration`
-   `test_unknown_execution_mode_rejected`
-   `test_token_not_written_to_file`
-   `test_token_not_written_to_database`
-   `test_token_not_written_to_logs`
-   `test_token_not_in_exception_text`
-   `test_dashboard_process_has_no_token` \# Tier 2B
-   `test_network_adapter_uses_market_data_endpoint_only`

------------------------------------------------------------------------

# 13. Tier 2A implementation tickets

Do not implement the entire platform in one pass. Each ticket is
bounded, tested and reviewed before the next begins.

## T2-01 --- Security Boundary, Runtime and Data Contracts

**Scope**

-   Scaffold Tier 2A package layout.
-   Pin supported Python and `fyers-apiv3` version after compatibility
    verification.
-   Define config schema.
-   Define event, timestamp, quote, bar and state schemas.
-   Implement token injection through process environment only.
-   Implement single-instance lock.
-   Implement static dependency and import audit.
-   Define socket lifecycle controller interface.

**Deliverables**

``` text
src/
  market_data/
  persistence/
  paper/
  monitoring/
config/tier2a.yaml
tests/security/
tests/clock/
tests/contracts/
requirements.lock
```

**Acceptance**

-   No broker trading SDK or General WebSocket import.
-   No token persistence.
-   Constructor supports explicit reconnect settings.
-   `reconnect_retry` validated in range 1--50.
-   `close_connection()` availability checked against pinned SDK.
-   Contract and security tests pass.

## T2-02 --- FYERS DataSocket Adapter and Durable Raw Event Pipeline

**Scope**

-   One DataSocket instance.
-   Full SymbolUpdate mode.
-   `reconnect=True`.
-   Explicit `reconnect_retry=10` default, maximum 50.
-   Subscribe in on-connect callback.
-   Raw message capture.
-   UTC and monotonic receive timestamps.
-   Bounded callback queue.
-   Connection and subscription state.
-   Reconnect qualification.

**Deliverables**

``` text
src/market_data/fyers_data_socket.py
src/market_data/raw_event_store.py
src/market_data/event_processor.py
src/monitoring/feed_health_monitor.py
tests/websocket/
tests/failure_injection/
```

**Acceptance**

-   Duplicate and out-of-order events handled deterministically.
-   Queue overflow degrades feed.
-   Post-reconnect bogus epoch test passes.
-   Reconnect exhaustion blocks new entries.
-   No order endpoint dependency.

## T2-03 --- Live Bar Builder and Market-Data Quality

**Scope**

-   Triple-clock validation.
-   Exchange-time bucketing.
-   Bounded reorder buffer.
-   One-minute and five-minute bar aggregation.
-   Cumulative-volume delta tracker.
-   Quote-quality validation.
-   Incomplete-bar propagation.
-   Immutable finalized bars and correction events.

**Deliverables**

``` text
src/market_data/live_bar_builder.py
src/market_data/volume_tracker.py
src/market_data/quote_validator.py
src/market_data/bar_quality.py
tests/bar_aggregation/
tests/feed_quality/
```

**Acceptance**

-   No local-time fallback for market bar assignment.
-   No arbitrary cross-bucket volume allocation.
-   No silent finalized-bar rewrite.
-   Unresolved volume blocks VWAP-dependent H1 signals.
-   Quote sanity and freshness tests pass.

## T2-04 --- SQLite WAL State Store and Crash Recovery

**Scope**

-   SQLite WAL.
-   Single writer.
-   Append-only event log.
-   Atomic fill and position transactions.
-   Schema migrations.
-   Event replay.
-   State snapshots.
-   Single-instance protection.
-   Restart recovery.

**Deliverables**

``` text
src/persistence/state_store.py
src/persistence/event_replay.py
src/persistence/recovery_manager.py
src/persistence/schema_migrations/
tests/persistence/
tests/recovery/
```

**Acceptance**

-   Exact committed-state recovery.
-   `PENDING_ENTRY`, `OPEN`, daily P&L and entry count persist.
-   No duplicate state transitions.
-   Corrupt database aborts startup.
-   Disk-full and mid-write crash tests pass.

## T2-05 --- H1 Quote-Based Paper Execution

**Scope**

-   Import frozen H1 strategy.
-   Reuse audited Tier 1 risk engine.
-   Quote snapshots at signal and simulated fill.
-   Bid/ask-based paper fills.
-   Additional adverse slippage scenarios.
-   Displayed-size policy.
-   Position/risk persistence.
-   15:10 forced-flat handling.

**Deliverables**

``` text
src/paper/paper_execution.py
src/paper/paper_portfolio.py
src/paper/quote_fill_model.py
src/paper/friction_report.py
tests/quote_execution/
tests/risk/
```

**Acceptance**

-   No direct fill without risk approval.
-   Fill-time risk revalidation.
-   Stale/invalid quote rejected.
-   Spread and slippage not double-counted.
-   Actual execution slippage labelled unmeasured.
-   No overnight paper position.

## T2-06 --- EOD Reconciliation, Clean Shutdown and Qualification

**Scope**

-   15:35 historical 5-minute retrieval.
-   Bounded retries and rate limiting.
-   OHLCV reconciliation.
-   Missed-signal audit.
-   `RECONCILIATION_*` session states.
-   Unsubscribe and explicit `close_connection()`.
-   Worker-thread termination verification.
-   Operational uptime and friction metrics.
-   Tier 2A preflight and exit-gate report.
-   60-session soak qualification.

**Deliverables**

``` text
src/reconciliation/eod_reconciler.py
src/reconciliation/signal_audit.py
src/monitoring/session_quality_report.py
scripts/tier2a_preflight.py
scripts/tier2a_exit_gate.py
tests/reconciliation/
tests/failure_injection/
```

**Acceptance**

-   Reconciliation thresholds enforced.
-   Missing historical response is not a pass.
-   No live bar overwrite.
-   Socket is explicitly closed after EOD reconciliation.
-   No orphan WebSocket thread.
-   All failure-injection tests pass.
-   Exit-gate report accurately classifies Pass, Fail or Inconclusive.

------------------------------------------------------------------------

# 14. Tier 2A operating schedule

During regular market sessions:

-   Before market: validate token presence, config, database integrity,
    calendar, symbol list and single-instance lock.
-   Connect DataSocket and subscribe.
-   Remain in `RECOVERING` until subscription and feed qualification
    pass.
-   Process messages through bounded queue.
-   Update feed health and quote freshness.
-   Build observed-feed bars.
-   Run frozen H1 only after data/risk gates pass.
-   At 15:10, apply internal forced-flat policy.
-   At 15:30, stop accepting new session signals and finalize session
    data.
-   At 15:35, retrieve historical five-minute bars and reconcile.
-   By 15:45, mark reconciliation complete, pending or degraded.
-   Unsubscribe, explicitly call `close_connection()`, verify worker
    termination, persist and exit.

The daemon must not remain indefinitely alive because the SDK thread is
still running.

------------------------------------------------------------------------

# 15. Tier 2A observability and artifacts

Required output files:

``` text
reports/tier2a/
  daily_feed_health.csv
  live_bars.parquet
  raw_event_manifest.json
  quote_snapshots.parquet
  paper_trades.csv
  paper_events.jsonl
  daily_reconciliation.csv
  reconciliation_diffs.parquet
  friction_report.md
  uptime_report.md
  failure_injection_report.md
  tier2a_exit_gate.md
```

Every artifact must identify:

-   Run ID.
-   Date/session.
-   Git commit.
-   SDK version.
-   Config hash.
-   Symbol universe version.
-   Data builder version.
-   Reconciliation version.
-   Cost/friction assumptions.

Never include the access token.

------------------------------------------------------------------------

# 16. Tier 2B entry gate --- strictly behind Tier 2A

Tier 2B cannot begin strategy integration or dashboard deployment until
Tier 2A has:

-   Passed its 60-valid-session minimum.
-   Met signal and simulated-fill minimums.
-   Passed friction divergence thresholds.
-   Passed uptime and reconciliation thresholds.
-   Passed all critical failure-injection tests.
-   Demonstrated deterministic crash recovery.
-   Demonstrated clean SDK shutdown.
-   Passed paper-only security audit.
-   Produced a signed-off `PASS_TO_EXTENDED_PAPER_RESEARCH` report.

If Tier 2A is `FAIL` or `INCONCLUSIVE`, Tier 2B remains blocked.

## 16.1 H2 --- VWAP Trend Pullback

H2 must have its own:

-   Hypothesis.
-   Entry/exit specification.
-   Parameter freeze.
-   Experiment ID.
-   Signal and trade attribution.
-   Statistical protocol.
-   No-look-ahead tests.

It must not be added to H1's results retrospectively.

## 16.2 H3 --- Gap Continuation and Gap Fade

Treat these as two separate variants:

-   `H3_CONTINUATION`
-   `H3_FADE`

Each gets a separate experiment ID and independent evaluation. Do not
select the better variant using the same final test data and call it
unbiased.

## 16.3 Multi-strategy risk

Shared portfolio controls must include:

-   Portfolio-wide position and loss limits.
-   Strategy-level budgets.
-   Deterministic conflict arbitration.
-   Strategy ID/version on every signal and event.
-   No strategy bypass of shared risk.
-   Independent P&L and cost attribution.
-   Restart-safe portfolio state.

## 16.4 Read-only Streamlit dashboard

Dashboard requirements:

-   Bind only to `127.0.0.1`.
-   Use SQLite read-only connection mode.
-   Use SELECT-only query layer.
-   No write path to database.
-   No order/execution controls.
-   No risk configuration controls.
-   No daemon restart control.
-   No broker SDK import.
-   No access token in dashboard environment.
-   Dashboard crash must not stop the daemon.

Dashboard is a reader of persisted state and reports, not a control
plane.

------------------------------------------------------------------------

# 17. Risk register

  -----------------------------------------------------------------------
  Risk                    Severity                Mitigation
  ----------------------- ----------------------- -----------------------
  Post-reconnect bogus    Critical                Triple-clock
  epoch                                           validation, quarantine
                                                  and failure test

  Cumulative-volume       Critical                Mark interval
  cross-boundary                                  unresolved; no
  ambiguity                                       arbitrary allocation

  Missed ticks/high-low   High                    Lossy-feed declaration,
  under-reconstruction                            incomplete flags and
                                                  EOD comparison

  Queue overflow          Critical                Bounded queue, health
                                                  event and entry block

  Windows sleep/resume    High                    Monotonic timers and
                                                  mandatory feed
                                                  requalification

  SQLite crash during     Critical                Atomic transactions and
  fill                                            event replay

  SDK worker thread       High                    Explicit
  remains alive                                   `close_connection()`
                                                  and thread-termination
                                                  test

  Quote becomes stale     High                    Fill-time quote
  between decision and                            freshness check
  fill                                            

  Displayed size not      High                    Size-aware
  executable                                      partial/reject model

  Historical              High                    Pending/degraded
  reconciliation                                  status; never pass
  unavailable                                     silently

  Token leakage           Critical                Process environment
                                                  only; log/database
                                                  redaction

  Accidental              Critical                No trading SDK, static
  order-routing                                   and runtime audit
  dependency                                      

  Strategy interaction in High                    Isolated experiments
  Tier 2B                                         and portfolio risk
                                                  arbitration
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 18. Builder and Red-Team contract

For every ticket, Builder must provide:

1.  Files changed.
2.  Five-line diff summary.
3.  Tests added.
4.  Full pytest output.
5.  SDK version and compatibility evidence where relevant.
6.  Known limitations.
7.  Unresolved decisions.
8.  Reproduction instructions.

Red-Team must independently verify:

-   No live order path.
-   Correct event-time and clock handling.
-   No volume fabrication.
-   No silent bar repair.
-   Correct quote-side fill model.
-   Correct risk enforcement.
-   Durable state transitions.
-   Correct reconnect and recovery behaviour.
-   Explicit socket shutdown and no orphan thread.
-   EOD reconciliation integrity.

A critical FAIL blocks the next ticket.

------------------------------------------------------------------------

# 19. Immediate kick-off prompt --- T2-01

> Read `MASTER_PLAN_V2_TIER2.md` completely and inspect the completed
> Tier 1 repository. Implement **T2-01 ONLY**.
>
> 1.  Scaffold the Tier 2A package structure.
> 2.  Pin Python and `fyers-apiv3` versions only after checking SDK
>     compatibility.
> 3.  Define the timestamp, raw event, quote, bar, health, paper state
>     and reconciliation schemas.
> 4.  Define configuration validation for `reconnect=True`,
>     `reconnect_retry=10` default and hard maximum 50.
> 5.  Inspect the installed SDK API for `unsubscribe()` and
>     `close_connection()`. Add a compatibility test proving explicit
>     close is available.
> 6.  Define the token-injection boundary without implementing the
>     market-data connection yet.
> 7.  Add static security tests proving no trading SDK or General
>     WebSocket dependency is introduced.
> 8.  Add single-instance lock interface and tests.
>
> Do not implement T2-02 through T2-06. Do not add H2/H3, Streamlit,
> live order code or dashboard code.
>
> Run relevant tests and full pytest. Return changed files, five-line
> diff summary, full test output, SDK evidence and unresolved
> limitations. Stop for Red-Team review.

------------------------------------------------------------------------

# 20. Source and verification register

This register distinguishes official API documentation from
community-reported operational observations.

## 20.1 Official FYERS API v3 documentation

1.  DataSocket connection, SymbolUpdate message types, auto-reconnect
    and resubscription:
    https://fyers.in/api-docs/v3/api/websockets/data-socket/overview/data-socket-connect-and-subscribe/

2.  DataSocket unsubscribe and connection management, including
    `reconnect_retry` maximum 50:
    https://fyers.in/api-docs/v3/api/websockets/data-socket/overview/data-socket-unsubscribe-and-connection-management

3.  DataSocket overview, symbol limits and single-instance guidance:
    https://fyers.in/api-docs/v3/api/websockets/websocket-overview/

4.  Historical candle API:
    https://support.fyers.in/portal/en/kb/articles/how-can-i-get-historical-data-for-a-symbol-over-a-specific-date-range-using-the-history-api

## 20.2 Community-reported operational observations

1.  Intermittent incorrect `exch_feed_time` epoch after automatic
    reconnect:
    https://fyers.in/community/t/fyers-websocket-onmessage-function-message-exch-feed-time-not-returning-proper-epoch-time/13556

2.  Similar reports of bad `exch_feed_time` after server-side reconnect:
    https://fyers.in/community/t/data-mismatch-during-subscription-disconnection/13485

3.  Community guidance that `unsubscribe()` does not itself close the
    socket and `close_connection()` is needed:
    https://fyers.in/community/t/how-to-stopLive-data-websocket-program/13126

The reconnect timestamp anomaly is a reported intermittent behaviour,
not a claim that every reconnect is faulty. The explicit close
requirement is an SDK lifecycle safeguard and must be integration-tested
against the exact pinned SDK version.

## 20.3 Verification policy

Before the first live-data session:

-   Record the exact `fyers-apiv3` version.
-   Inspect constructor signature and reconnect parameters.
-   Verify `close_connection()` exists and works.
-   Verify worker thread termination after reconnect cycles.
-   Verify token redaction.
-   Verify the exact SymbolUpdate field names and types from captured
    sanitized messages.
-   Verify current account subscription limits and data terms.
-   Verify historical API rate limits and candle retrieval behaviour.

If SDK behaviour differs from this document, stop and update the
specification through a reviewed change. Do not silently work around a
mismatch.

------------------------------------------------------------------------

# 21. Final governing principle

Tier 2A is successful only if the system knows when its data is
incomplete, when its timestamps are untrustworthy, when its state has
not been durably committed, and when it must refuse to simulate a fill.

A clean dashboard, a positive paper P&L or a reconnecting socket is not
proof of a trustworthy system.

**Build the data-integrity and recovery engine first. Add strategy
complexity only after the evidence says the foundation is reliable.**
