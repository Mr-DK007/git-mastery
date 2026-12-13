# INDIA QUANTITATIVE TRADING RESEARCH PLATFORM

## Master Plan v2.1 --- Implementation-Ready Tier 1 MVRL

**Document version:** 2.1\
**Date:** 14 December 2026\
**Status:** Proposed implementation baseline --- pending tariff and
data-source verification\
**Target environment:** Windows 10/11, 64-bit, Python 3.11 or 3.12\
**Runtime:** Local-first\
**Execution mode:** Historical research and backtesting only\
**Live broker orders:** Architecturally prohibited\
**Incremental recurring spend:** ₹0 during Tier 1 research\
**Daily development budget:** 1--2 hours\
**Initial delivery target:** 14 calendar days for a first
falsification-capable implementation; not a guarantee of statistical
sufficiency

------------------------------------------------------------------------

# 0. Document purpose and governing rules

This document is the single source of truth for the Tier 1
implementation. It consolidates the original Master Plan v2.0, Gemini's
practical execution review, and the subsequent technical red-team
corrections.

It is written for an AI coding assistant operating as the **Builder**,
with a human and a separate AI review pass operating as the **Red-Team
Auditor**.

The coding assistant must not infer unspecified behaviour. If a required
rule, data field, tariff, or execution condition is unavailable, it must
stop, report the missing specification, and fail closed.

## 0.1 Mission

Build a local-first, broker-independent Indian intraday quantitative
research workbench to test whether **H1 --- Opening Range
Breakout/Acceptance + Session VWAP + Time-of-Day Relative Volume** has
repeatable positive net expectancy on a small, pre-registered universe
of liquid NSE cash equities after realistic transaction costs and
conservative execution assumptions.

The project is not intended to promise returns, target a 99% win rate,
or enable live trading.

## 0.2 Three independent evaluation pillars

Every experiment must be evaluated separately across:

1.  **Research validity:** Does H1 show evidence of a repeatable edge on
    untouched out-of-sample data without look-ahead, selection, or
    survivorship claims that the data cannot support?
2.  **Economic feasibility:** Does the edge survive effective-dated
    brokerage, statutory charges, spread, slippage, capital limits, and
    whole-share position sizing?
3.  **Operational safety:** Are session, risk, execution, audit, and
    no-live-order invariants enforced deterministically?

Passing one pillar does not imply passing the others.

## 0.3 Non-negotiable project constraints

-   One strategy only in Tier 1: H1.
-   Initial universe: 10--20 pre-registered liquid NIFTY 50 cash-equity
    symbols, subject to data and eligibility validation.
-   Initial data horizon: approximately one year of intraday data,
    subject to actual coverage.
-   Data spend: ₹0 incremental recurring spend.
-   Local execution; no cloud dependency.
-   Two working modes: Builder and Red-Team Reviewer.
-   No live broker order submission, modification, or cancellation code.
-   No leverage, no overnight positions, no averaging down.
-   No performance claims from synthetic data.
-   One year of intraday data is a **falsification and screening
    dataset**, not proof of multi-regime robustness.

------------------------------------------------------------------------

# 1. Architecture and safety invariants

The following invariants apply to the entire repository.

## 1.1 Live execution prohibition

Tier 1 must not import or expose a live broker order-placement SDK or
reachable live order-submission path.

Forbidden capabilities include, but are not limited to:

-   `place_order`
-   `modify_order`
-   `cancel_order`
-   equivalent broker order-submission methods
-   dynamically loaded live execution adapters
-   live execution mode configuration

The simulator may use internal objects named `SimulatedOrder` or
equivalent, but these must not wrap or call a live broker SDK.

Market-data ingestion is separate from order execution. A data adapter
must not imply execution capability.

## 1.2 Credential prohibition

-   No API keys, passwords, TOTP secrets, access tokens, or broker
    credentials in source, configuration, logs, or reports.
-   Tier 1 tests and backtests must not require broker credentials.
-   Any future market-data credential, if unavoidable, must be supplied
    through an external secret mechanism and must never be written to
    logs. Prefer imported CSV data for the first implementation.

## 1.3 Risk-engine authority

-   Strategy modules emit candidate signals only.
-   The signal ranker orders eligible candidates deterministically.
-   `risk_engine.py` is the sole authority for risk approval and
    quantity.
-   `execution_engine.py` is the sole authority for simulated fills and
    position-state transitions.
-   Strategy code cannot directly create a position or call a fill
    method.
-   Every accepted or rejected candidate receives an auditable event and
    reason code.

## 1.4 Immutable data and reproducibility

-   Raw input files are immutable.
-   Normalization and resampling write new processed files.
-   Every run binds data, code, configuration, dependencies, and
    calendar version.
-   All monetary calculations use decimal arithmetic or integer paise at
    accounting boundaries.
-   Feature calculations may use floating-point arithmetic with explicit
    tolerances.
-   Experiment outputs must be reproducible from the recorded inputs.

## 1.5 Fail-closed behaviour

When required data or state is unavailable, the system must not invent a
price, candle, fill, eligibility status, or risk result.

Fail-closed examples:

-   Unknown instrument eligibility: reject instrument.
-   Missing executable exit price: mark position unresolved and
    invalidate the affected run for performance acceptance.
-   Missing risk input: reject entry.
-   Corrupt manifest or hash mismatch: abort run.
-   Unknown execution mode: abort.
-   Incomplete signal bar: no new signal.
-   Incomplete/stale data while a position is open: apply the explicit
    stale-position policy in Section 5.8; never silently ignore the
    risk.

------------------------------------------------------------------------

# 2. Tier 1 scope and deferred scope

## 2.1 Tier 1 --- Minimum Viable Research Loop

Tier 1 includes:

-   Provider-neutral CSV ingestion and a future FYERS history adapter
    interface.
-   Session calendar and timestamp model.
-   One-minute data validation and five-minute resampling.
-   Immutable raw data and Parquet processed data.
-   SHA-256 data manifest.
-   VWAP, Opening Range, and time-of-day RVOL features.
-   H1 signal generation.
-   No-Trade baseline.
-   Random-Entry baseline with fixed seeds.
-   Deterministic multi-symbol signal ranking.
-   Independent risk engine.
-   Event-driven simulated execution engine.
-   Effective-dated cost configuration.
-   Two capital modes.
-   Four essential audit artifacts.
-   Statistical falsification report.
-   Mandatory pytest preflight gate.
-   Static and runtime checks for live-order isolation.

## 2.2 Deferred to Tier 2

Do not build these before H1 completes Tier 1 screening:

-   H2 and H3 strategies.
-   Streamlit dashboard.
-   DuckDB or a separate database.
-   Distributed/event-stream infrastructure.
-   Live-feed paper-trading daemon.
-   Failure-injection daemon.
-   Cloud deployment.
-   Autonomous multi-agent orchestration.
-   Any live order capability.

A future paper-trading daemon requires a separate design review and
remains non-live.

------------------------------------------------------------------------

# 3. Repository structure

``` text
india_quant_research/
├── config/
│   ├── strategy_h1.yaml
│   ├── costs.yaml
│   ├── risk_modes.yaml
│   ├── sessions.yaml
│   └── universe.yaml
├── data/
│   ├── raw/                     # immutable source files
│   ├── processed/               # validated/resampled Parquet
│   └── data_manifest.json
├── src/
│   ├── data_loader.py
│   ├── session_calendar.py
│   ├── timestamp_model.py
│   ├── resampler.py
│   ├── features.py
│   ├── strategy_h1.py
│   ├── signal_ranker.py
│   ├── risk_engine.py
│   ├── execution_engine.py
│   ├── cost_engine.py
│   ├── backtest.py
│   ├── statistics.py
│   ├── baselines.py
│   └── experiment_registry.py
├── scripts/
│   ├── validate_data.py
│   ├── verify_reproducibility.py
│   ├── audit_execution_boundary.py
│   └── preflight.py
├── tests/
│   ├── unit/
│   ├── property/
│   ├── leakage/
│   ├── execution/
│   ├── risk/
│   ├── statistics/
│   ├── eligibility/
│   ├── determinism/
│   └── security/
├── reports/
│   ├── experiment_registry.csv
│   ├── trades.csv
│   ├── events.jsonl
│   └── report.md
├── requirements.lock
└── README.md
```

The exact module boundaries may be refined only if all interface and
safety contracts remain intact.

------------------------------------------------------------------------

# 4. Data, session, and timestamp specification

## 4.1 Canonical timezone and session

-   Canonical timezone: `Asia/Kolkata`.
-   Regular NSE equity session: 09:15:00--15:30:00 IST.
-   One-minute candle start timestamps: 09:15 through 15:29.
-   Five-minute candle start timestamps: 09:15 through 15:25.
-   Five-minute candle end timestamps: start + five minutes.
-   Five-minute signal availability timestamp: candle end.

Do not use a candle's start timestamp as its decision-availability
timestamp.

Each bar must carry or be associated with:

``` text
symbol
exchange
interval
timestamp_start
timestamp_end
available_at
timezone
timestamp_convention
open
high
low
close
volume
is_complete
```

Example:

``` text
timestamp_start = 09:30:00
timestamp_end   = 09:35:00
available_at    = 09:35:00
```

A signal derived from that bar cannot be acted upon before 09:35.

All timestamps must be timezone-aware internally. Naive timestamps must
be rejected unless an explicit, validated source-timezone conversion is
supplied.

## 4.2 Calendar

`config/sessions.yaml` must identify:

-   Regular sessions.
-   Exchange holidays.
-   Special sessions.
-   Muhurat sessions.
-   Weekend mock sessions.
-   Exceptional closures.
-   Session start and end times.
-   Internal forced-flat time.

Special sessions are excluded by default. They may be included only
through a separately versioned experiment configuration.

The manifest must record calendar source, retrieval date, version, and
SHA-256 hash. Do not assume weekdays are trading days.

## 4.3 One-minute to five-minute resampling

Use:

``` python
resample("5min", label="left", closed="left")
```

Requirements:

1.  Source one-minute timestamps must align to minute boundaries.
2.  A five-minute bucket must contain exactly five unique expected
    one-minute timestamps.
3.  Duplicate source rows cannot count as additional valid observations.
4.  Missing minutes are not forward-filled.
5.  Resampling cannot cross session boundaries.
6.  Partial final buckets are not tradable.
7.  A bucket with fewer than five valid source bars is
    `is_incomplete=True`.
8.  Incomplete bars cannot generate new signals or update signal
    features.
9.  Existing positions still require risk handling; missing data cannot
    be treated as no price movement.

A position affected by missing or stale data must be flagged. If no
reliable executable price can be established, mark it unresolved and
invalidate the run for performance acceptance. Do not fabricate an exit.

## 4.4 Data quality

Reject or flag:

-   Duplicate symbol/timestamp pairs.
-   Invalid OHLC relationships.
-   Negative volume.
-   Invalid or non-finite prices.
-   Misaligned timestamps.
-   Out-of-session records.
-   Missing expected intervals.
-   Inconsistent symbol identity.
-   Unsupported timestamp conventions.

OHLC constraints:

``` text
high >= max(open, close, low)
low  <= min(open, close, high)
volume >= 0
```

A zero-volume bar requires an explicit source/data policy; it must not
silently become a valid ordinary trading bar.

No forward-filling OHLCV to manufacture market candles.

## 4.5 Manifest

`data/data_manifest.json` must record at least:

-   Symbol and exchange.
-   Interval.
-   Start and end dates.
-   Source/provider and retrieval timestamp.
-   Source timezone and timestamp convention.
-   Raw file path and SHA-256.
-   Processed file path and SHA-256.
-   Row count.
-   Valid session count.
-   Missing interval count.
-   Duplicate count.
-   Invalid bar count.
-   Corporate-action adjustment policy.
-   Calendar version/hash.
-   Universe definition/version.
-   Known data limitations.

Raw data must remain unchanged. Processed files must be reproducible
from raw data and recorded transformation settings.

## 4.6 Universe and survivorship limitations

Initial universe: 10--20 liquid NIFTY 50 cash equities, pre-registered
before the test.

If only current constituents are available historically, label the
experiment:

`CURRENT_CONSTITUENTS_SURVIVORSHIP_BIASED_SCREENING`

Do not call it survivorship-free.

Historical point-in-time constituent membership and historical
eligibility are preferred. If unavailable:

-   State the limitation in the report.
-   Do not imply historical universe integrity.
-   Do not replace symbols based on observed test performance.
-   Freeze the initial symbol list before running the test partition.

## 4.7 Instrument eligibility

Maintain effective-dated eligibility records for each symbol and
session.

Exclude:

-   T2T securities from the intended intraday strategy.
-   Instruments subject to a restriction that makes the intended
    transaction unavailable.
-   Short signals where short eligibility is not confirmed.
-   Symbols with unknown eligibility.
-   Symbols with invalid or incomplete market data for the required
    session.

Do not assume all ASM/GSM stages have identical consequences. Apply the
applicable dated exchange/broker rule to the intended instrument and
transaction.

Every eligibility decision must record:

``` text
symbol
session_date
long_eligible
short_eligible
restriction_code
source
source_effective_date
retrieved_at
eligibility_version
```

Never apply today's eligibility list retrospectively without explicitly
labelling that limitation.

------------------------------------------------------------------------

# 5. Feature and H1 specification

## 5.1 Session VWAP

For completed bars only:

\[ VWAP_t = `\frac{\sum_{i=1}^{t}(TP_i \times V_i)}`{=tex}
{`\sum`{=tex}\_{i=1}\^{t}V_i} \]

\[ TP_i = `\frac{H_i+L_i+C_i}{3}`{=tex} \]

Rules:

-   Reset at the beginning of each valid regular session.
-   Calculate independently per symbol.
-   Use completed valid bars only.
-   Do not carry VWAP across sessions.
-   Reject zero/invalid cumulative volume.
-   Do not use an incomplete bar for a signal feature.
-   Maintain a `session_data_valid` flag.
-   If required earlier session observations are missing, invalidate
    VWAP-dependent signals for that session unless a separately
    versioned recovery policy is approved.

## 5.2 Opening Range

Opening Range is the high and low of the first three completed
five-minute bars:

-   09:15
-   09:20
-   09:25

\[ OR_H = `\max`{=tex}(H\_{09:15}, H\_{09:20}, H\_{09:25}) \]

\[ OR_L = `\min`{=tex}(L\_{09:15}, L\_{09:20}, L\_{09:25}) \]

The Opening Range becomes available at 09:30. The earliest eligible
signal candle starts at 09:30 and becomes available at 09:35.

All three bars must be complete and valid. If not, reject the session
for H1.

Record:

\[ OR% = `\frac{OR_H-OR_L}{OR_L}`{=tex}`\times100`{=tex} \]

Do not tune OR thresholds using the final test partition.

## 5.3 Relative Volume

Use time-of-day-normalized RVOL:

\[ RVOL\_{s,t} = `\frac{V_{s,t}}`{=tex}
{Median(V\_{s,t,1},...,V\_{s,t,N})} \]

Where the denominator contains the same five-minute time bucket from
prior valid trading sessions only.

Initial configuration:

``` yaml
rvol:
  interval: 5m
  lookback_sessions: 20
  minimum_valid_sessions: 10
  statistic: median
  same_time_bucket_only: true
  current_session_in_denominator: false
  missing_observation_policy: exclude
  clipping: disabled
```

Requirements:

-   Select prior sessions by exchange-session date, not row order.
-   Do not use future observations.
-   Do not include current-session observations in the denominator.
-   Missing historical observations are not zero volume.
-   Require at least 10 valid prior observations.
-   Return NaN and reject the signal when the minimum is not met.
-   Do not silently clip extreme values.
-   Record RVOL, observation count, and as-of timestamp.

## 5.4 H1 hypothesis

H1 is the only strategy in Tier 1:

**Opening Range Acceptance + VWAP + Relative Volume.**

The exact entry, exit, stop, target, and any threshold parameters must
be written in `config/strategy_h1.yaml` before the test partition is
accessed.

The uploaded v2.0 source did not fully specify all numerical H1
thresholds. Therefore, the Builder must not invent them. Before the
first strategy backtest, the user and Red-Team must approve and freeze:

-   Long entry conditions.
-   Short entry conditions.
-   VWAP relationship/confirmation.
-   RVOL threshold.
-   Opening Range acceptance definition.
-   Stop placement.
-   Target or exit rule.
-   Entry cutoff.
-   Any volatility or range filters.

Any parameter change creates a new experiment version.

## 5.5 No-Trade baseline

No-Trade must produce exactly zero trading P&L and zero trading costs,
except for explicitly modelled non-trading charges. It verifies that the
reporting pipeline does not manufacture returns.

## 5.6 Random-Entry baseline

Use 1,000 fixed-seed random experiments.

Random entries must:

-   Use the same eligible symbols and sessions.
-   Match the approximate H1 entry-time distribution.
-   Use the same risk limits and capital.
-   Use the same exit rules.
-   Use the same execution and cost assumptions.
-   Be selected without future price/outcome information.
-   Record each seed and generated trade list.

The random baseline is a diagnostic comparator, not proof of statistical
significance.

------------------------------------------------------------------------

# 6. Deterministic multi-symbol ranking

Only one pending or open position may exist at a time.

For simultaneous eligible signals at the same decision timestamp, rank
by:

1.  Highest time-of-day RVOL, descending.
2.  Highest 20-session median daily traded value, descending.
3.  Alphabetical symbol, ascending.

Time-of-day RVOL:

\[ RVOL_t =
`\frac{\text{current completed five-minute bucket volume}}`{=tex}
{`\text{median volume of the same bucket over prior valid sessions}`{=tex}}
\]

Secondary turnover:

\[ MedianTurnover\_{20} = Median(Close_d `\times `{=tex}Volume_d) \]

Use the prior 20 completed sessions only.

Reference implementation:

``` python
eligible_signals.sort(
    key=lambda s: (
        -s.time_of_day_rvol,
        -s.median_turnover_20d,
        s.symbol,
    )
)
```

Requirements:

-   All candidates use the same decision timestamp.
-   Only completed bars are used.
-   No ranking input may use later information.
-   Input ordering must not affect the selected signal.
-   All rejected simultaneous candidates are logged.
-   No reranking based on subsequent price movement or trade outcome.
-   Freeze ranking before test evaluation.

------------------------------------------------------------------------

# 7. Event-driven execution state machine

## 7.1 Position states

Required states:

``` text
FLAT
PENDING_ENTRY
OPEN
PENDING_EXIT
CLOSED
UNRESOLVED
```

A pending entry reserves the single-position capacity. A rejected or
cancelled pending entry releases the reservation.

Strategy code cannot directly change position state.

## 7.2 Event time model

Every market bar has:

-   `timestamp_start`
-   `timestamp_end`
-   `available_at`

For five-minute candles, decisions based on OHLCV occur no earlier than
`available_at`.

The engine must distinguish market events from bar-close calculations.
The 15:10 forced-flat event is an intrabar/session-boundary event, not a
15:10 bar-close event.

## 7.3 Processing sequence

For each market event, use this sequence:

1.  Process forced session-boundary events and exits due at that event
    time.
2.  Process existing open-position stop/target exits using the available
    event/bar data.
3.  Process pending entry fills at the next eligible bar open.
4.  Revalidate risk and eligibility at actual fill time.
5.  Update cash, realized P&L, unrealized P&L, costs, and risk state.
6.  Process completed-bar features.
7.  Generate all eligible signals.
8.  Rank simultaneous signals.
9.  Pass the top candidate to the risk engine.
10. Reserve capacity and create a pending entry if approved.
11. Log all accepted/rejected decisions and state transitions.

No same-bar signal-close fill is allowed.

## 7.4 Forced-flat cutoff

Internal research cutoff: 15:10:00 IST.

This is an internal conservative simulator rule, not a universal NSE or
broker mandate.

For a five-minute bar starting at 15:10, the bar close is available at
15:15. It must not be used as a 15:10 execution price.

At the 15:10 event, use the 15:10 opening-price proxy:

Long:

\[ P\_{exit}=Open\_{15:10}-AdverseSlippage \]

Short:

\[ P\_{exit}=Open\_{15:10}+AdverseSlippage \]

If the 15:10 opening price is unavailable, do not use a later close as a
substitute. Mark the position unresolved and invalidate the affected run
for performance acceptance.

## 7.5 Gap-through-stop

For a long:

If `bar.open <= stop_price`:

\[ Fill=bar.open-AdverseSlippage \]

For a short:

If `bar.open >= stop_price`:

\[ Fill=bar.open+AdverseSlippage \]

Never fill at the stop price when the market has gapped through it.

Slippage is reflected in execution price and must not be deducted again
as a separate duplicate P&L charge.

## 7.6 Stop/target intrabar ambiguity

OHLC bars cannot reveal the true sequence of intrabar events.

Processing rules:

1.  Evaluate opening gaps first.
2.  Evaluate whether the open is already beyond stop or target.
3.  Evaluate the remaining bar range.
4.  If both stop and target could have been reached intrabar and
    sequence is unknown, assume the adverse stop-first outcome in the
    base model.
5.  Set `ambiguous_bar=true`.
6.  Report ambiguous trades separately.
7.  Run sensitivity reporting with ambiguous trades excluded and with
    the alternative ordering.

For target gaps, do not assume a better-than-target fill unless a
separately specified executable limit-order model supports it.

## 7.7 Pending entry and fill-time revalidation

Two-stage approval is mandatory.

**Stage 1 --- Signal-time approval**

-   Calculate expected entry proxy.
-   Calculate stop distance.
-   Estimate quantity and all-in risk.
-   Check capital, risk limits, eligibility, entry cutoff, and position
    reservation.

**Stage 2 --- Fill-time approval**

At the actual next-bar open:

-   Recalculate entry price.
-   Recalculate stop distance.
-   Recalculate whole-share quantity.
-   Recalculate all-in cost and gap reserve.
-   Recalculate available cash.
-   Recheck daily risk.
-   Recheck entry cutoff.
-   Recheck instrument eligibility.
-   Reject if any constraint fails.

Do not silently fill at a worse price than the one used for approval.

For Tier 1, if actual opening price changes quantity or causes a risk
breach, reject the pending entry rather than silently altering the
approved order.

## 7.8 Entry cutoff

Internal last permitted fill time:

``` yaml
last_permitted_fill_time: "14:45:00"
comparison: "strictly_before"
```

A fill at exactly 14:45:00 is rejected. A signal is ineligible if its
next executable event would occur at or after the cutoff.

## 7.9 Missing/stale data with open position

If required price data is missing:

-   Mark the instrument stale.
-   Block new entries.
-   Record the missing data event.
-   Do not assume the stop was not hit.
-   Do not fabricate a fill.
-   Apply the pre-registered conservative unresolved-position policy.
-   Mark the affected run invalid for performance acceptance if
    executable exit cannot be established.

The simulator must not report a normal successful trade when its exit
price is unknown.

------------------------------------------------------------------------

# 8. Risk engine and capital modes

## 8.1 Dual-mode configuration

Both modes must be run for every approved experiment.

  -----------------------------------------------------------------------
  Parameter              Mode 1: Edge Discovery     Mode 2: Small-Account
                                                              Feasibility
  ------------------- ------------------------- -------------------------
  Starting virtual                    ₹1,00,000                   ₹10,000
  equity                                        

  Maximum planned                          ₹500                       ₹50
  price risk/trade                              

  Maximum all-in                           ₹650                       ₹75
  risk/trade                                    

  Daily loss limit                       ₹1,500                      ₹150

  Maximum concurrent                          1                         1
  positions                                     

  Maximum entries/day                         2                         2

  Leverage                             Disabled                  Disabled

  Overnight positions                  Disabled                  Disabled
  -----------------------------------------------------------------------

These are initial research configuration values, not recommended
live-trading risk limits. The all-in amount is a ceiling, not a target.

## 8.2 All-in risk definition

\[ R\_{all-in} = R\_{price} + C\_{brokerage/statutory} +
C\_{spread/slippage} + R\_{gap reserve} \]

A trade may be approved only when:

\[ R\_{all-in} `\leq `{=tex}R\_{all-in,max} \]

The engine must not loosen risk limits to make the ₹10,000 scenario
appear viable.

Actual losses can exceed planned risk due to gaps, halts, liquidity and
model limitations. The gap reserve is not a guarantee.

## 8.3 Position sizing

The original simple formula is insufficient because it omits full costs
and gap reserve.

Calculate the largest integer quantity (Q) satisfying all of:

\[ Q `\times `{=tex}StopLossPerShare + EstimatedTotalCosts(Q) +
GapReserve(Q) `\leq `{=tex}AllInRiskBudget \]

\[ Q `\times `{=tex}EntryPrice + EntryCharges(Q)
`\leq `{=tex}AvailableCash \]

\[ Q `\times `{=tex}StopLossPerShare `\leq `{=tex}PriceRiskBudget \]

Use deterministic integer search or bounded search. Quantity must be
rounded down to whole shares.

Reject when:

-   Quantity is zero.
-   Stop distance is zero, negative, or invalid.
-   All-in risk exceeds cap.
-   Available cash is insufficient.
-   Any cost or gap-reserve input is missing.

## 8.4 Daily loss

Daily P&L must include realized and unrealized results and accrued
costs:

\[ DailyPnL = RealizedPnL + UnrealizedPnL - AccruedCosts \]

When:

\[ DailyPnL `\leq `{=tex}-DailyLossLimit \]

the engine must:

1.  Block new entries.
2.  Cancel pending entries and release reservations.
3.  Apply the configured emergency policy to any open position.
4.  Record the trigger, state, and execution result.
5.  Persist the daily risk state across process restart.

Reset daily risk only at the next valid regular session. Switching
symbols or restarting the process must not reset it.

## 8.5 Other risk invariants

-   One pending or open position maximum.
-   Maximum two entries per day.
-   No averaging down.
-   No leverage.
-   No overnight exposure.
-   Whole-share quantity only.
-   Risk state is portfolio-wide, not per symbol.
-   Missing risk input fails closed.
-   Strategy cannot bypass the risk engine.
-   Pending entry reserves capacity.
-   Fill-time risk revalidation is mandatory.

------------------------------------------------------------------------

# 9. Cost engine and tariff governance

## 9.1 Separate cost components

The cost engine must separately model:

1.  Brokerage.
2.  STT.
3.  Exchange transaction charges.
4.  IPFT or other applicable exchange charges.
5.  Stamp duty.
6.  SEBI turnover fee.
7.  GST on the applicable charge base.
8.  Bid-ask spread.
9.  Adverse slippage.
10. Any explicitly applicable additional charges.

Do not combine these into one opaque percentage and then charge them
again during execution.

## 9.2 FYERS Standard tariff template

The original v2.0 proposal used the following assumptions:

-   Brokerage: lower of 0.03% of turnover or ₹20 per executed order.
-   STT: 0.025% on sell-side turnover.
-   Stamp duty: 0.003% on buy-side turnover.
-   SEBI turnover fee: ₹10 per crore.
-   GST: 18% on the applicable charge base.
-   Exchange transaction charges and IPFT: effective-dated values to be
    verified.

**Important:** The exact exchange transaction rate, IPFT treatment, GST
base, and broker tariff must be verified against dated official
FYERS/NSE documentation and a representative contract-note calculation
before the first real-data performance experiment. Do not treat an
unverified rate copied from an earlier draft as authoritative.

`costs.yaml` must record:

``` yaml
version: "1.0"
broker_template: "FYERS_STANDARD"
effective_from: null
verified_at: null
source_documents: []
verification_status: "UNVERIFIED_BLOCKS_PERFORMANCE_RUN"

brokerage:
  calculation: "lower_of_percentage_or_order_cap"
  percentage: 0.0003
  cap_per_executed_order: 20.0

statutory:
  stt_sell: 0.00025
  stamp_duty_buy: 0.00003
  sebi_fee_per_crore: 10.0
  gst: 0.18
  exchange_transaction_charge: null
  ipft_charge: null

execution:
  spread_model: "explicit_or_zero"
  slippage_bps_per_side:
    baseline: 5
    stress: 10
```

Null or unverified mandatory tariff fields must block the performance
backtest.

## 9.3 Slippage scenarios

Run every approved experiment at:

-   Baseline: 5 basis points adverse slippage per side.
-   Stress: 10 basis points adverse slippage per side.

These are research assumptions, not measured execution costs.

Spread must be separate from slippage. If spread is not modelled from
quote data, report that limitation and use an explicitly declared proxy
or zero-spread assumption. Never imply that 5 bps slippage automatically
includes a separately charged spread.

## 9.4 Cost invariants

-   Brokerage is calculated per executed order.
-   Partial fills are accounted for.
-   Entry and exit charges are calculated separately.
-   Charges use actual executed turnover.
-   STT and stamp duty use the correct side.
-   GST uses the verified applicable charge base.
-   Slippage is not double-counted.
-   Spread is not double-counted.
-   Gross P&L less itemized costs equals net P&L.
-   More adverse cost assumptions cannot improve net P&L for identical
    trades.

------------------------------------------------------------------------

# 10. Statistical falsification protocol

This section is mandatory. The first real-data run is a falsification
experiment, not proof of an edge.

## 10.1 Data adequacy gate

Initial screening targets:

  Requirement                                                      Minimum
  ------------------------------------------------- ----------------------
  Valid regular sessions in dataset                                    200
  Valid sessions per symbol                                            180
  Initial eligible symbols                                              10
  Intraday history                                    Approximately 1 year
  Valid five-minute coverage per eligible session                      95%
  Historical RVOL observations                                 At least 10

These are screening thresholds. Actual data coverage must be reported. A
symbol failing its own data-quality requirement is excluded under the
pre-registered rule; it cannot be replaced based on performance.

If fewer than 10 valid symbols remain, classify the experiment as
data-inadequate and do not issue Advance.

## 10.2 Chronological partition

Partition by sorted valid exchange sessions, not calendar days.

``` python
train_end = floor(N * 0.60)
validation_end = floor(N * 0.80)

train_sessions = sessions[:train_end]
validation_sessions = sessions[train_end:validation_end]
test_sessions = sessions[validation_end:]
```

For 250 sessions, this produces approximately:

  Partition      Sessions Use
  ------------ ---------- ---------------------------------
  Training            150 Development and debugging
  Validation           50 Limited specification selection
  Test                 50 Locked final evaluation

Record actual start date, end date, and count for each partition in the
manifest and experiment registry.

Historical observations before a partition may be used for legitimate
indicator warm-up if they were available at the decision time. Test
outcomes may not be used for parameter selection, universe selection, or
ranking design.

Once test results influence a design decision, that test set is no
longer untouched evidence. Any changed specification must receive a new
experiment ID and, ideally, a later untouched test period.

## 10.3 Freeze before test evaluation

Record and hash:

-   Strategy rules and parameters.
-   Universe.
-   Data manifest.
-   Calendar.
-   Eligibility rules.
-   Ranking logic.
-   Entry/exit logic.
-   Stop and target rules.
-   Risk configuration.
-   Cost configuration.
-   Slippage scenarios.
-   Feature warm-up rules.
-   Statistical protocol.
-   Dependency lock.
-   Git commit.

No tuning against the final test partition.

## 10.4 Minimum sample requirements

Advance consideration requires:

  Requirement                                            Minimum
  ---------------------------------------- ---------------------
  Completed trades across all partitions                     100
  Out-of-sample completed trades                              30
  Out-of-sample active sessions                               20
  Out-of-sample sessions                     40, where available
  Valid symbols                                               10

If fewer than 30 OOS trades or fewer than 20 active OOS sessions occur,
classify as Inconclusive regardless of positive P&L.

These are screening thresholds, not proof that the sample is
statistically sufficient.

## 10.5 Bootstrap

Use a moving block bootstrap of daily portfolio returns, not independent
trade resampling.

``` yaml
bootstrap:
  method: moving_block_bootstrap
  sampling_unit: trading_day
  primary_block_length_sessions: 5
  sensitivity_block_lengths: [3, 5, 10]
  iterations: 10000
  confidence_level: 0.95
  seed: 20261214
  preserve_cross_symbol_dependence: true
```

All portfolio trades and symbol results for a sampled day remain
together. Resample contiguous blocks of trading days to preserve
short-horizon dependence and cross-symbol co-movement.

Report 95% confidence intervals for:

-   Mean daily net P&L.
-   Net expectancy per trade.
-   Cumulative net return.
-   Maximum drawdown distribution.
-   Fraction of bootstrap samples with positive expectancy.

Ten thousand iterations do not create ten thousand independent market
observations. Bootstrap uncertainty is conditional on the observed
sample and cannot create missing market regimes.

## 10.6 Block-length sensitivity

Repeat bootstrap analysis with 3-, 5-, and 10-session blocks. If the
conclusion changes materially across block lengths, downgrade to
Inconclusive.

## 10.7 Required metrics

Calculate on net P&L after all modelled costs:

-   Completed trades.
-   Net expectancy per trade.
-   Profit factor.
-   Win rate.
-   Average win/loss.
-   Maximum drawdown.
-   Daily return volatility.
-   Net return on initial reference equity.
-   Turnover.
-   Total costs and cost ratio.
-   Exposure.
-   P&L by symbol and month.
-   Best and worst day.
-   Best and worst symbol.
-   Percentage of profit from top five trades.
-   Percentage of profit from top three symbols.
-   Risk rejections.
-   Insufficient-capital rejections.
-   Ambiguous bars.
-   Gap-through-stop events.
-   Forced-flat exits.

Win rate is not the primary pass/fail metric.

## 10.8 Baseline comparison

No-Trade must produce zero trading P&L.

Random-Entry must use 1,000 fixed-seed experiments and the same
universe, sessions, approximate entry-time distribution, risk, exits,
costs, and execution assumptions.

Compare H1's locked OOS result with the randomized distribution. At
minimum, H1 must exceed the median random baseline for Advance
consideration. Report its percentile against the random distribution.

## 10.9 Reject / Inconclusive / Advance decision

### REJECT

Reject the tested H1 specification if any of the following apply with
adequate data/sample:

-   OOS 95% bootstrap upper confidence bound for net expectancy is at or
    below zero.
-   Net expectancy is negative under both baseline and stress slippage.
-   OOS profit factor is below 1.0 and the uncertainty analysis does not
    support positive expectancy.
-   Results collapse under modest conservative execution assumptions.
-   The strategy cannot comply with capital or execution constraints.
-   A critical leakage or risk defect invalidates the experiment.

### INCONCLUSIVE

Classify as Inconclusive if any of the following apply:

-   Fewer than 30 OOS trades.
-   Fewer than 20 active OOS sessions.
-   95% expectancy interval includes zero.
-   Results depend materially on one symbol or a few trades.
-   Profitability disappears under modest slippage stress.
-   Bootstrap block-length sensitivity materially changes the
    conclusion.
-   Data quality, eligibility, or survivorship limitations materially
    affect the result.

### ADVANCE TO PAPER RESEARCH

Advance only if all conditions are met:

-   Minimum sample requirements satisfied.
-   Positive OOS net expectancy.
-   Lower 95% bootstrap confidence bound for net expectancy above zero.
-   OOS profit factor at least 1.20.
-   Maximum drawdown no greater than 10% of initial reference equity.
-   Positive net expectancy under 2x slippage.
-   H1 outperforms the median random baseline.
-   No material unexplained concentration of profits.
-   No critical leakage, risk, execution, or reproducibility defects.

These thresholds are pre-registered screening criteria, not guarantees
or universal market laws.

**Advance authorizes only a longer controlled paper-research phase. It
does not authorize live trading.**

## 10.10 Multiple testing and experiment discipline

-   Register every strategy/configuration experiment.
-   Do not silently discard failed runs.
-   Do not select the best variant on the final test set.
-   Record all parameter variants and selection decisions.
-   Treat repeated test-set inspection as contamination of the test set.
-   If many variants are explored, disclose the number of trials and
    apply an appropriate multiple-testing correction or use a new
    untouched evaluation period.
-   Report negative and inconclusive outcomes with the same completeness
    as positive outcomes.

------------------------------------------------------------------------

# 11. Four essential audit artifacts

All outputs are written to `reports/`.

## 11.1 `experiment_registry.csv`

Minimum fields:

-   Experiment ID.
-   Run timestamp.
-   Git commit.
-   Code hash.
-   Config hash.
-   Data manifest hash.
-   Calendar hash.
-   Dependency lock hash.
-   Strategy version.
-   Universe version.
-   Capital mode.
-   Cost version.
-   Slippage scenario.
-   Train/validation/test dates.
-   Status.
-   Summary metrics.
-   Decision classification.

## 11.2 `trades.csv`

Minimum fields:

-   Experiment ID.
-   Trade ID.
-   Symbol.
-   Direction.
-   Signal timestamp.
-   Entry timestamp.
-   Entry price.
-   Exit timestamp.
-   Exit price.
-   Quantity.
-   Stop and target.
-   Price risk.
-   Gap reserve.
-   Gross P&L.
-   Itemized costs.
-   Slippage.
-   Net P&L.
-   Exit reason.
-   Ambiguous-bar flag.
-   Eligibility version.
-   Risk decision ID.

## 11.3 `events.jsonl`

Every event contains:

-   Unique event ID.
-   Experiment ID.
-   Monotonic sequence number.
-   Event timestamp.
-   Event type.
-   Symbol, if applicable.
-   State before and after.
-   Decision.
-   Reason code.
-   Relevant price/risk inputs.
-   Configuration reference.

Log signals, rankings, risk approvals/rejections, pending reservations,
fills, stops, targets, forced-flat events, missing data, unresolved
positions, and errors.

Logs must contain operational decisions and evidence, not secrets.

## 11.4 `report.md`

Include:

-   Experiment identity.
-   Data coverage and quality.
-   Universe and survivorship limitations.
-   H1 specification.
-   Cost assumptions and source verification.
-   Capital mode.
-   Baseline and stress slippage.
-   Train/validation/test dates.
-   Metrics and confidence intervals.
-   Random baseline comparison.
-   Risk and execution events.
-   Ambiguous and unresolved cases.
-   Limitations.
-   Reject/Inconclusive/Advance decision.
-   Reproduction instructions.

------------------------------------------------------------------------

# 12. Mandatory pytest acceptance suite

All critical tests must pass before the first real-data backtest. Test
descriptions below are acceptance contracts; the Builder must implement
executable tests with deterministic fixtures and property-based cases.

## 12.1 Data and calendar tests

-   `test_duplicate_symbol_timestamp_rejected`
-   `test_invalid_ohlc_rejected`
-   `test_negative_volume_rejected`
-   `test_missing_minute_detected`
-   `test_incomplete_five_minute_bucket`
-   `test_duplicate_minute_does_not_count_twice`
-   `test_resample_left_label_left_closed`
-   `test_resampling_does_not_cross_sessions`
-   `test_partial_final_bucket_rejected`
-   `test_timezone_normalization`
-   `test_naive_timestamp_rejected_without_source_timezone`
-   `test_market_holiday_excluded`
-   `test_special_session_excluded_by_default`
-   `test_raw_file_immutable`
-   `test_manifest_contains_hashes`
-   `test_changed_data_changes_hash`
-   `test_manifest_records_calendar_version`

## 12.2 Feature tests

-   `test_vwap_manual_calculation`
-   `test_vwap_resets_at_session_start`
-   `test_vwap_uses_completed_bars_only`
-   `test_vwap_zero_volume_handling`
-   `test_vwap_invalidated_by_required_missing_session_data`
-   `test_opening_range_uses_first_three_bars`
-   `test_opening_range_available_at_0930`
-   `test_first_signal_bar_available_at_0935`
-   `test_opening_range_incomplete_session_rejected`
-   `test_rvol_same_time_bucket_only`
-   `test_rvol_excludes_current_session`
-   `test_rvol_uses_prior_20_sessions`
-   `test_rvol_minimum_10_valid_sessions`
-   `test_rvol_missing_observations_not_zero`
-   `test_rvol_observation_count_recorded`
-   `test_feature_as_of_timestamp`
-   `test_feature_session_isolation`

## 12.3 Leakage and property tests

-   `test_future_data_cannot_change_past_features`
-   `test_future_data_cannot_change_past_signals`
-   `test_future_data_cannot_change_past_ranking`
-   `test_future_data_cannot_change_past_position_size`
-   `test_signal_only_after_bar_close`
-   `test_entry_not_filled_on_signal_close`
-   `test_training_precedes_validation`
-   `test_validation_precedes_test`
-   `test_test_data_not_used_for_parameter_selection`
-   `test_rvol_prior_session_only`
-   `test_turnover_prior_20_sessions_only`
-   `test_no_future_calendar_information`
-   `test_indicator_warmup_uses_prior_observations`
-   `test_random_entry_has_no_future_selection`

Property-based tests must mutate all observations after a generated
cutoff timestamp and prove that all earlier features, signals, rankings,
and sizing outputs remain identical.

## 12.4 Execution and state-machine tests

-   `test_flat_to_pending_entry`
-   `test_pending_entry_to_open`
-   `test_open_to_closed`
-   `test_pending_entry_reserves_capacity`
-   `test_rejected_pending_entry_releases_capacity`
-   `test_pending_entry_revalidated_at_fill`
-   `test_pending_entry_rejected_after_cutoff`
-   `test_long_gap_through_stop`
-   `test_short_gap_through_stop`
-   `test_long_stop_target_same_bar_stop_first`
-   `test_short_stop_target_same_bar_stop_first`
-   `test_opening_gap_processed_before_intrabar_ambiguity`
-   `test_ambiguous_bar_logged`
-   `test_target_gap_fill_conservative`
-   `test_slippage_applied_once`
-   `test_force_flat_at_1510_open`
-   `test_force_flat_not_at_1515_close`
-   `test_missing_1510_price_fails_closed`
-   `test_no_overnight_position`
-   `test_missing_market_data_position_flagged`
-   `test_no_exit_without_open_position`

Required 15:10 fixture:

``` text
15:05 candle: open=100, close=102
15:10 candle: open=103, close=106
Long position remains open at 15:10.
Expected exit proxy: 103 less adverse slippage.
Forbidden exit proxy: 106.
```

## 12.5 Risk tests

-   `test_price_risk_budget_enforced`
-   `test_all_in_risk_budget_enforced`
-   `test_daily_loss_includes_unrealized`
-   `test_daily_loss_blocks_new_entries`
-   `test_daily_loss_cancels_pending_entry`
-   `test_daily_loss_emergency_policy`
-   `test_max_entries_per_day`
-   `test_one_pending_or_open_position`
-   `test_pending_entry_reserves_capacity`
-   `test_pending_entry_releases_capacity`
-   `test_no_averaging_down`
-   `test_no_leverage`
-   `test_insufficient_capital_rejected`
-   `test_zero_stop_distance_rejected`
-   `test_negative_stop_distance_rejected`
-   `test_quantity_is_integer`
-   `test_quantity_rounds_down`
-   `test_gap_reserve_included`
-   `test_risk_state_survives_symbol_change`
-   `test_risk_state_survives_restart`
-   `test_missing_risk_input_rejected`
-   `test_actual_fill_price_recalculates_risk`
-   `test_strategy_cannot_call_fill_without_risk_approval`

## 12.6 Eligibility tests

-   `test_t2t_symbol_excluded`
-   `test_ineligible_short_symbol_rejected`
-   `test_applicable_surveillance_restriction_applied`
-   `test_unknown_eligibility_fails_closed`
-   `test_eligibility_as_of_date`
-   `test_eligibility_source_recorded`
-   `test_eligibility_change_creates_new_version`

## 12.7 Cost tests

-   `test_brokerage_percentage_calculation`
-   `test_brokerage_cap`
-   `test_stt_sell_side`
-   `test_stamp_duty_buy_side`
-   `test_exchange_charge`
-   `test_ipft_charge`
-   `test_sebi_fee`
-   `test_gst_charge_base`
-   `test_partial_fill_costs`
-   `test_entry_and_exit_charges_separate`
-   `test_spread_not_double_counted`
-   `test_slippage_not_double_counted`
-   `test_stress_costs_not_lower_than_baseline`
-   `test_gross_net_reconciliation`
-   `test_cost_version_in_experiment_hash`
-   `test_unverified_tariff_blocks_performance_run`

## 12.8 Ranking tests

-   `test_highest_rvol_selected`
-   `test_turnover_secondary`
-   `test_symbol_alphabetical_final_tiebreaker`
-   `test_input_order_independent`
-   `test_all_candidates_same_timestamp`
-   `test_rejected_candidates_logged`
-   `test_one_candidate_selected`

## 12.9 Statistical tests

-   `test_chronological_partition`
-   `test_partition_boundaries_manifest`
-   `test_minimum_data_adequacy`
-   `test_minimum_trade_count`
-   `test_no_trade_baseline_zero`
-   `test_random_baseline_seed_reproducible`
-   `test_bootstrap_resamples_days`
-   `test_bootstrap_preserves_cross_symbol_dependence`
-   `test_bootstrap_iteration_count`
-   `test_bootstrap_seed_recorded`
-   `test_bootstrap_block_sensitivity`
-   `test_net_expectancy_calculation`
-   `test_profit_factor_calculation`
-   `test_max_drawdown_calculation`
-   `test_daily_pnl_reconciliation`
-   `test_reject_inconclusive_advance_logic`
-   `test_test_set_not_used_for_selection`
-   `test_multiple_variants_registered`

## 12.10 Determinism and audit tests

-   `test_same_data_same_hash`
-   `test_same_config_same_hash`
-   `test_same_code_same_experiment_id`
-   `test_same_run_same_trades`
-   `test_same_run_same_report_metrics`
-   `test_events_have_sequence_numbers`
-   `test_events_have_unique_ids`
-   `test_trades_reconcile_to_events`
-   `test_experiment_registry_complete`
-   `test_dependency_versions_recorded`

## 12.11 Security tests

-   `test_no_broker_order_modules`
-   `test_no_order_submission_functions`
-   `test_no_live_mode_configuration`
-   `test_paper_execution_only`
-   `test_unknown_execution_mode_rejected`
-   `test_cli_rejects_live_mode_argument`
-   `test_broker_credentials_not_required`
-   `test_no_live_order_network_dependency`

Static AST/import scanning alone is insufficient. Combine static
scanning, dependency inspection, and runtime initialization tests. A
string search for `place_order` alone does not establish that no
indirect order path exists.

------------------------------------------------------------------------

# 13. Preflight authorization gate

A real-data backtest must not start simply because the user runs
`python backtest.py`.

The CLI must require a successful preflight authorization.

Required commands:

``` bash
pytest tests/ -q

python scripts/verify_reproducibility.py

python scripts/audit_execution_boundary.py

python scripts/validate_data.py \
  --manifest data/data_manifest.json

python scripts/preflight.py \
  --config config/strategy_h1.yaml
```

Preflight must fail if:

-   Any critical test fails.
-   Any critical test is skipped or marked xfail.
-   Data hashes do not match the manifest.
-   The session calendar is invalid or unversioned.
-   Strategy parameters are not frozen.
-   Cost tariff is unverified.
-   Risk configuration is invalid.
-   Test partition is not locked.
-   Live-order boundary audit fails.
-   An unresolved critical defect exists.
-   Required data-quality thresholds are not met.

A suite with 100 passing tests and one skipped critical leakage test is
a failure.

------------------------------------------------------------------------

# 14. Builder and Red-Team operating contract

## 14.1 Builder

The coding assistant must:

-   Implement one bounded ticket at a time.
-   Read this document completely.
-   Avoid implementing future tickets prematurely.
-   Write unit/property/failure-mode tests with the implementation.
-   Run tests and report full output.
-   Never invent missing H1 parameters or tariff values.
-   Stop after each ticket and await review.

Required ticket output:

1.  Files changed.
2.  Five-line diff summary.
3.  Tests added.
4.  Full pytest output.
5.  Known limitations and unresolved decisions.

## 14.2 Red-Team Auditor

The reviewer independently checks:

1.  Zero look-ahead and selection leakage.
2.  Risk engine cannot be bypassed.
3.  Gap-through-stop and 15:10 forced-flat correctness.
4.  Deterministic hashes and reproducible outputs.
5.  Zero live-order imports, credentials, or reachable order paths.

A single critical FAIL blocks the next ticket.

The reviewer must inspect code and evidence rather than relying only on
the Builder's summary.

## 14.3 Handoff evidence

For each ticket, share:

-   Git commit or exact code revision.
-   Diff.
-   Test output.
-   Configuration.
-   Data/schema changes.
-   Known defects.
-   Reproduction command.

Do not exchange lengthy persona reports. The shared code revision and
evidence are the source of truth.

------------------------------------------------------------------------

# 15. Sequenced implementation backlog

Do not implement H1 and the backtest orchestrator simultaneously.

  -----------------------------------------------------------------------
  Ticket                  Scope                   Completion criteria
  ----------------------- ----------------------- -----------------------
  T01                     Session calendar and    Session and timestamp
                          timestamp model         tests pass

  T02                     Immutable data loader,  Data tests pass
                          manifest, resampler     

  T03                     Cost and risk engines   Cost and risk tests
                                                  pass

  T04                     Event-driven execution  State-machine and
                          engine                  execution tests pass

  T05                     VWAP, OR, RVOL and      Feature and leakage
                          leakage suite           tests pass

  T06                     H1, ranker, baselines   Strategy/ranking
                          and orchestrator        integration tests pass

  T07                     Statistics, registry,   Statistical and
                          reproducibility and     security tests pass
                          security                

  T08                     Preflight and first     All gates pass and
                          real-data falsification report generated
                          run                     
  -----------------------------------------------------------------------

Each ticket must be reviewed and approved before the next begins.

------------------------------------------------------------------------

# 16. First-run experiment matrix

After all preflight checks pass and the H1 parameters and tariffs are
frozen, run the following four core configurations:

  Capital mode   Slippage      Purpose
  -------------- ------------- ------------------------------------
  ₹1,00,000      5 bps/side    Edge discovery baseline
  ₹1,00,000      10 bps/side   Edge discovery stress
  ₹10,000        5 bps/side    Small-account feasibility baseline
  ₹10,000        10 bps/side   Small-account feasibility stress

Run No-Trade and Random-Entry baselines under matching conditions.

Do not combine results across capital modes. The ₹1 lakh experiment
tests the hypothesis under a less restrictive capital constraint; the
₹10,000 experiment tests economic feasibility.

------------------------------------------------------------------------

# 17. Decision gates and stop conditions

Stop and investigate if:

-   Raw/processed data hashes disagree.
-   The timestamp model is ambiguous.
-   Required tariff rates are unverified.
-   A signal uses incomplete data.
-   A position has no reliable exit price.
-   A risk control can be bypassed.
-   A test-set result influenced strategy selection.
-   The same experiment cannot reproduce the same trades and report
    metrics.
-   Any live-order capability is detected.

Research outcomes:

-   **Reject:** Evidence under the pre-registered protocol indicates the
    tested H1 specification is not viable.
-   **Inconclusive:** Evidence is insufficient, noisy, or sensitive to
    reasonable assumptions.
-   **Advance:** H1 qualifies for a longer paper-research experiment
    only.

No outcome in Tier 1 authorizes live trading.

------------------------------------------------------------------------

# 18. Immediate kick-off prompt --- Ticket T01

Copy the following into the AI coding assistant after creating/opening
the project repository.

> Read `MASTER_PLAN_V2_1.md` completely. You are the Builder under the
> two-role operating contract.
>
> Implement **Ticket T01 ONLY**.
>
> 1.  Scaffold the repository structure from Section 3.
> 2.  Pin initial dependencies in `requirements.lock` for the supported
>     Python version. Include only dependencies required for the planned
>     local Tier 1 implementation.
> 3.  Create `config/sessions.yaml` with Asia/Kolkata timezone, regular
>     NSE equity session 09:15--15:30, internal 15:10 forced-flat event,
>     and structured holiday/special-session fields. Do not invent a
>     complete holiday calendar; mark unpopulated dates as requiring
>     verified source data.
> 4.  Implement `src/session_calendar.py` and `src/timestamp_model.py`
>     with strict timezone-aware timestamps,
>     candle-start/end/availability semantics, session validation, and
>     special-session exclusion.
> 5.  Write deterministic tests under `tests/unit/` and property tests
>     under `tests/property/`.
> 6.  Add no strategy, broker SDK, live execution code, or future ticket
>     implementation.
>
> Do not implement T02--T08. Do not invent missing market-calendar
> facts. If a required source or rule is unavailable, document the
> blocker.
>
> Run the relevant tests and then the full pytest suite. Return the
> five-line diff summary, changed files, full test output, and
> unresolved limitations. Stop for Red-Team review.

------------------------------------------------------------------------

# 19. Open decisions that must be resolved before the first performance backtest

The following are deliberately not invented in this document:

1.  **Exact H1 numerical entry/exit parameters:** Must be frozen in
    `strategy_h1.yaml`.
2.  **Effective-dated FYERS/NSE cost rates:** Must be verified against
    official dated documentation and reconciled to a representative
    contract-note calculation.
3.  **Actual historical data coverage:** Must be measured from the
    supplied/downloaded dataset.
4.  **Historical point-in-time universe membership:** If unavailable,
    preserve and disclose survivorship bias.
5.  **Historical instrument eligibility:** Must be sourced by effective
    date; unknown status means ineligible.
6.  **Spread model:** If quote data is unavailable, explicitly state the
    proxy or limitation; do not pretend OHLCV reveals bid/ask spread.
7.  **Stale-position emergency policy:** Must be specified before a
    performance run; unresolved exit prices invalidate the run.
8.  **Data source rights and access constraints:** Verify provider terms
    before bulk ingestion or redistribution.

A coding assistant must stop rather than silently select values for
these items.

------------------------------------------------------------------------

# 20. Final governing principle

The objective is not to build the most sophisticated trading platform or
to make a backtest look profitable.

The objective is to build the smallest reproducible system capable of:

-   Showing that a trading hypothesis is wrong.
-   Identifying which assumption caused failure.
-   Producing credible evidence when a hypothesis survives conservative
    tests.
-   Preventing research software from silently turning into live trading
    software.

**A profitable backtest is not success by itself. A reproducible,
leakage-resistant, cost-aware, independently reviewed experiment is the
minimum standard for learning anything useful.**
