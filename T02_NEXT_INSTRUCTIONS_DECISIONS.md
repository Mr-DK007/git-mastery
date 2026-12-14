# T02 Next Instructions --- Red-Team Decisions, Gap Closure, and Review Protocol

**Project:** `india_quant_research`\
**Tier:** 1 (Tier 2 remains locked)\
**Ticket:** T02 --- Immutable Data Loader, Manifest, and Resampler\
**Prepared:** 2026-12-14\
**Purpose:** Give Claude Code explicit proposed decisions for T02
Red-Team questions Q1--Q9, required gap closure, adversarial tests, and
approval sequencing. This supplements, and does not replace, the
canonical AI Coding Assistant Instructions or Master Plan.

------------------------------------------------------------------------

## 1. Current state reported by the supplied handoff

The screenshots of `T02_REDTEAM_HANDOFF.md` report:

-   T02 status: `READY FOR REVIEW`; Builder self-check only, not
    independent and not approved.
-   T02 was started after the user's go-ahead while T01 was still
    awaiting independent Red-Team approval. The handoff explicitly
    acknowledges that this departs from Master Plan §15's ticket
    approval sequence.
-   Repository: `Trading Platform/india_quant_research/`, branch `main`,
    0 commits, all changes staged.
-   T02 imports T01's `session_calendar` and `timestamp_model`.
-   Builder reports 188 tests passing in the combined suite: T01 113 +
    T02 75; 0 skipped, 0 failed.
-   Mutation checks reportedly caused expected test failures and files
    were restored byte-identically.
-   Not run: linter, type checker, coverage, Python 3.11/3.12, or any
    real market data.
-   Python 3.14.0; reported pinned dependencies include pandas 3.1.2,
    PyArrow 26.0.1, NumPy 2.5.5, plus the existing project dependencies.
-   No network/provider adapter, strategy, risk, execution, or Tier 2
    code was intended.

These are Builder-reported facts, not independently verified findings.
Inspect the actual working tree, staged diff, source, tests, dependency
lock, and governing plan before relying on them.

**Do not commit, push, merge, start T03, use real market data, or add
provider/network/broker functionality as part of this review.**

## 2. Process decision --- T02 started before T01 approval

**Decision: Treat this as an explicit process deviation, not as
automatic T01 or T02 approval.**

The handoff says the user authorized starting T02 while T01 review was
pending. Record that authorization accurately. It does not waive the
Master Plan's technical dependency and approval gates.

Apply this sequence:

1.  T01 and T02 may be inspected independently.
2.  T02 may receive findings and be corrected within its own scope.
3.  T02 must not be marked `APPROVED` while its imported T01 dependency
    is unresolved.
4.  If T01 review changes the calendar/timestamp contract, re-run all
    affected T02 tests and review the integration.
5.  Do not start T03 until both T01 and T02 have explicit approval under
    the governing plan.

Do not rewrite history or claim the sequence was followed. Record the
process deviation in `PROJECT_STATE.md` and both relevant handoffs.

------------------------------------------------------------------------

## 3. Decisions for the nine Red-Team questions

Apply these proposed decisions unless the governing Master Plan or an
explicit user decision contradicts them. If there is a direct conflict,
stop and report the exact plan section. Do not silently override the
plan.

### Q1 --- Duplicate rows: reject all copies or collapse identical duplicates?

**Decision: REJECT every row involved in a duplicate
`(symbol, timestamp)` key; do not keep-first or collapse identical
duplicates.**

-   Retain all source rows in the processed audit output with
    `is_valid=False` and a duplicate reason.
-   Do not allow either duplicate copy to contribute to resampling.
-   This is conservative and avoids inventing a tie-break rule based on
    input order.
-   An identical duplicate may be a provider retransmission, but without
    a documented source contract it is not safe to assume it is
    harmless.

**Required tests:** - Two identical rows with same symbol/timestamp:
both invalid. - Two different rows with same symbol/timestamp: both
invalid. - Three or more copies: every copy invalid. - Input row order
permutations produce the same validity outcome. - A duplicate does not
increase the valid distinct-minute count or volume.

A future provider-specific adapter may define a deduplication policy,
but that is out of scope for T02.

### Q2 --- Incomplete 5-minute bars: NaN OHLCV or partial values plus a flag?

**Decision: KEEP NaN OHLCV for every incomplete 5-minute bucket; do not
publish partial OHLCV as a usable bar.**

-   A complete bucket requires exactly five unique, valid 1-minute
    observations at the expected minute timestamps.
-   If any expected minute is absent or invalid, mark the 5-minute
    bucket incomplete.
-   Set OHLCV to NaN and record explicit reasons/counts.
-   Do not forward-fill or synthesize missing minute values.
-   T04 must treat an incomplete bar as unavailable, not as a partial
    executable/marking price.

**Required tests:** - 4/5 valid minutes; 3/5 valid minutes; 5 rows with
one invalid; duplicates; missing first/middle/last minute; valid minutes
on only one side of a bucket. - Verify no partial OHLCV leaks into
downstream calculations. - Verify bucket boundaries and
left-closed/left-labelled convention against hand-computed examples.

### Q3 --- Definitions of `missing_interval_count`, `valid_session_count`, and coverage

**Decision: DO NOT use one ambiguous count for both absent and
present-but-invalid intervals. Separate these concepts.**

Use explicit definitions, aligned with the Master Plan's later coverage
gate:

-   `expected_interval_count`: number of expected 1-minute slots for the
    configured regular session(s), using the verified calendar and
    session schedule.
-   `observed_interval_count`: number of expected slots with at least
    one source row, regardless of validity.
-   `valid_interval_count`: number of expected slots with exactly one
    valid, non-duplicate, valid-OHLCV observation.
-   `missing_interval_count`: expected slots with no source row at all.
-   `invalid_interval_count`: expected slots with one or more source
    rows but no valid observation.
-   `duplicate_interval_count`: count of duplicate source rows, with the
    counting convention documented (prefer number of rows participating
    in duplicate keys, not merely number of duplicate keys).
-   `session_coverage_ratio`:
    `valid_interval_count / expected_interval_count`, with explicit
    handling for zero expected intervals (configuration error, not
    100%).
-   `valid_session_count`: count of regular sessions meeting the exact
    validity/coverage criterion defined by the Master Plan. Do not
    define "at least one valid bar" as a valid session if a later 95%
    per-session coverage gate is intended.

**Manifest decision:** record per-session expected, observed, valid,
missing, invalid, duplicate counts and coverage ratio now if the
manifest schema can support it without scope expansion. At minimum,
store enough raw counts to calculate the later gate exactly. Do not
silently invent or label a different threshold as the Master Plan's
threshold.

**Required tests:** all-absent session, one missing bar, one
present-invalid bar, duplicate slot, all-valid session, zero expected
intervals, and coverage threshold boundary (just below, exactly at, just
above).

If the exact Plan §10.1 formula is not available to the Builder, stop
and request the exact governing definition rather than guessing.

### Q4 --- Rows outside verified calendar coverage: fatal or flagged?

**Decision: FATAL for the entire ingest; write no processed output or
success manifest.**

-   If a row's session date cannot be classified because calendar
    coverage is missing/unpopulated/outside verified bounds, abort the
    ingest.
-   Do not label it as a normal session, holiday, weekend, or special
    session by inference.
-   Do not convert an unknown calendar state into a row-level quality
    flag and continue.
-   Preserve the raw input unchanged and provide an actionable error.
-   This is consistent with T01's fail-closed calendar contract.

**Required tests:** date before coverage, after coverage, unpopulated
calendar, and mixed file containing both covered and uncovered dates.
Confirm no partial output/manifest is committed on fatal failure.

### Q5 --- `scripts/validate_data.py`: T02 or T08?

**Decision: DEFER the project-level preflight script to T08, as
indicated in the handoff.**

-   T02 must provide the loader/manifest validation primitives and clear
    errors needed by preflight.
-   Do not add a new preflight CLI/script to T02 unless the Master Plan
    explicitly assigns it here.
-   T08 owns first real-data preflight and real-data run readiness.
-   No real market data is authorized by this decision.

**Required documentation:** mark the script as deferred to T08 in the
tracker/gap register; do not claim it exists.

### Q6 --- Unknown extra CSV columns: reject or ignore?

**Decision: REJECT undeclared extra columns by default.**

-   The input schema is explicit and provider-neutral.
-   Silently ignoring unknown columns can hide provider schema drift or
    a mistaken input file.
-   If forward-compatible optional columns are needed later, add an
    explicit, documented allowlist/extension mechanism with manifest
    recording. Do not silently accept arbitrary columns.
-   Preserve raw bytes unchanged regardless of validation outcome.

**Required tests:** one unexpected column, multiple unexpected columns,
reordered expected columns, duplicate header, case variation, whitespace
variation, and explicitly allowed optional column if such a mechanism
exists.

If the Master Plan explicitly requires permissive extra-column handling,
follow it and record the conflict rather than changing behavior
unilaterally.

### Q7 --- Parquet determinism across PyArrow versions

**Decision: GUARANTEE deterministic output only within the pinned
serialization environment; do not claim byte-identical Parquet across
arbitrary PyArrow versions.**

-   Pin PyArrow and relevant serialization dependencies in the lock
    file.
-   Record package versions and serialization settings in the manifest.
-   Same canonical input + same pinned environment + same options should
    produce byte-identical output, if that is the tested contract.
-   A dependency upgrade that changes Parquet bytes creates a new
    artifact hash and must be reviewed as a reproducibility change.
-   Do not normalize away a hash mismatch or compare only row values
    while claiming byte identity.
-   If cross-version semantic equivalence is desired, define a separate
    canonical data-level comparison; it is not the same as file-byte
    determinism.

**Required tests:** repeat identical serialization in the pinned
environment; verify SHA-256 equality; test stable row order, schema,
null representation, compression, metadata, and timestamp encoding.
Document that PyArrow upgrade compatibility has not been established.

### Q8 --- Processed 1-minute file: retain invalid rows or valid rows only plus rejects file?

**Decision: RETAIN all normalized source rows, including invalid rows,
in the processed 1-minute audit dataset with explicit validity flags and
reasons.**

-   Invalid rows must never enter resampling or strategy inputs.
-   Preserve source row identity and original-row provenance.
-   Do not discard rejected records silently.
-   A separate rejects file may be added later if operationally useful,
    but it must not replace the auditable row-level record or expand T02
    unnecessarily.
-   The manifest must distinguish source row count, valid row count, and
    invalid row count.

**Required tests:** invalid rows retained with reasons; valid-only
resampler input; counts reconcile to input rows; duplicate rows retained
but excluded from valid data; fatal file-level errors produce no
processed artifact.

### Q9 --- Was starting T02 before T01 approval acceptable?

**Decision: RECORD AS A PROCESS DEVIATION AUTHORIZED BY THE USER; DO NOT
TREAT IT AS A WAIVER OF DEPENDENCY APPROVAL.**

-   The user authorized T02 work to begin; the handoff must retain that
    fact.
-   Master Plan §15 still requires each ticket's review/approval before
    the next ticket begins.
-   T02 is currently a review candidate, not approved.
-   T01's calendar/timestamp contract must be stable before T02 can be
    approved.
-   If T01 receives `FIX REQUIRED`, assess and rerun affected T02
    integration tests after T01 fixes.
-   Do not start T03 until T01 and T02 are both approved.

------------------------------------------------------------------------

## 4. Adversarial scenarios the reviewer must execute or independently verify

The Builder listed these attack surfaces. Review the implementation and
run targeted tests where possible.

### Resampler

-   Half-open bucket boundaries and left-closed/left-labelled semantics.
-   First valid bar later than 09:15; verify bucket origin is still the
    specified session origin, not silently shifted.
-   Buckets with valid bars on only one side.
-   Non-five-minute-aligned offsets.
-   Session with 374 versus 375 expected minute slots, using the
    governing session definition.
-   Missing first, middle, and last minute.
-   Duplicate timestamps and invalid rows inside otherwise complete
    buckets.
-   No future observation changes an earlier completed bucket
    (`test_future_minutes_cannot_change_earlier_buckets`).

### CSV ingestion

-   Quoted fields, embedded newlines, mixed timestamp offsets, `Z`
    suffix, unsorted input, duplicate timestamps.
-   Large files and high-volume numeric values; measure performance
    rather than asserting an unmeasured claim.
-   Empty file, header-only file, malformed header, duplicate header,
    BOM, CRLF/LF.
-   Scientific notation, locale-formatted numbers, non-finite values,
    values beyond expected numeric precision.
-   Very large but valid volume values; avoid silent float precision
    loss if volume is required to be integral.
-   Missing/naive/ambiguous timestamps and unsupported timestamp
    conventions.
-   Symbol/exchange validation and undeclared extra columns.

### Raw immutability and filesystem safety

-   Concurrent modification of raw input during ingest.
-   Output directory equal to, inside, or a sibling of the raw
    directory.
-   Output filename colliding with raw filename.
-   Symlink/junction resolving into raw directory.
-   Path traversal (`..`) and resolved-path checks.
-   Raw file opened read-only; verify raw bytes and hash unchanged after
    successful and failed ingest.
-   Failure halfway through writing processed data or manifest: no
    partial success artifact should be mistaken for complete output.

### Manifest integrity

-   Modify raw bytes after ingest; verification must fail.
-   Modify processed Parquet bytes; verification must fail.
-   Modify calendar version/hash; verification must fail.
-   Change paths to traversal paths; verification must reject unsafe
    references.
-   Verify manifest itself is validated against expected schema and safe
    path rules.
-   Ensure hash verification uses the same raw/processed bytes that were
    parsed/written; no time-of-check/time-of-use gap.

### Data leakage and auditability

-   Confirm no 5-minute bar is available before its final required
    1-minute observation is complete.
-   Confirm later data cannot mutate earlier bars or manifest counts
    without a new artifact/version.
-   Verify row provenance (`source_row`) is stable and correctly defined
    as 1-based data-row index after header, if that remains the
    contract.
-   Verify manifest quality counts reconcile exactly to retained
    processed rows and resampled output.

------------------------------------------------------------------------

## 5. Builder-identified weaknesses --- required disposition

1.  **Performance unmeasured**
    -   Do not claim large-file performance without measurement.
    -   Add a reproducible benchmark or explicitly defer performance
        qualification to a later ticket.
    -   Record machine, Python/dependency versions, file size/row count,
        elapsed time, and peak memory if measured.
2.  **`incomplete_reasons` does not explain why a minute is missing**
    -   Add structured per-reason counts or a per-session/per-bucket
        diagnostic that distinguishes absent, invalid, duplicate, and
        excluded rows.
    -   Avoid an unversioned nested manifest schema change. If schema
        changes, update manifest version and tests.
3.  **`IngestResult.quality` is an unversioned dictionary**
    -   Define a typed, documented schema or explicitly version the
        quality payload.
    -   Preserve stable keys and numeric types; do not make consumers
        depend on undocumented dictionary contents.
4.  **`source_row` is not validated against raw file during manifest
    verification**
    -   Decide whether it is intended only as a provenance pointer or a
        verified row identity.
    -   If it is a provenance pointer, document its semantics and
        limitation.
    -   If verification claims row-level integrity, validate the
        referenced raw row or add a stronger stable row identifier/hash.
    -   Do not overstate what the manifest proves.
5.  **Vendor quirks are untested**
    -   This is acceptable for a provider-neutral CSV core only if
        explicitly documented.
    -   Do not invent vendor-specific behavior or claim provider
        compatibility.
    -   Provider adapters and their contract tests remain future work.
6.  **PyArrow upgrade behavior**
    -   Document pinned-environment determinism only.
    -   Add a dependency-upgrade review checklist; do not claim
        cross-version byte determinism.

------------------------------------------------------------------------

## 6. Required independent review checks

-   [ ] Inspect actual `git status`, staged/unstaged diff, untracked
    files, branch, and commit count.
-   [ ] Confirm all T02 files are within ticket scope.
-   [ ] Confirm T01 dependency files were not silently modified.
-   [ ] Confirm no broker SDK, order
    placement/modification/cancellation, credentials, provider network
    adapter, or live-order capability.
-   [ ] Confirm no raw input mutation on success or failure.
-   [ ] Confirm no partial output/manifest can be mistaken for
    successful ingest.
-   [ ] Confirm calendar coverage failure aborts the entire ingest.
-   [ ] Confirm duplicate policy matches the chosen all-copies-invalid
    rule.
-   [ ] Confirm invalid rows are retained for audit but excluded from
    resampling.
-   [ ] Confirm incomplete 5-minute buckets have NaN OHLCV and cannot
    leak downstream.
-   [ ] Confirm coverage counters distinguish absent from
    present-invalid intervals.
-   [ ] Confirm unknown CSV columns are rejected by default (subject to
    governing plan).
-   [ ] Confirm Parquet byte determinism is claimed only within pinned
    environment.
-   [ ] Confirm manifest hashes, schema, paths, calendar metadata, and
    quality counts are verified.
-   [ ] Confirm output paths cannot resolve into raw input directory
    through symlinks/junctions.
-   [ ] Confirm no lookahead: completed 5-minute bars become available
    only after the final required minute.
-   [ ] Independently rerun focused and full tests.
-   [ ] Record that linter, type checker, coverage, Python 3.11/3.12,
    performance, and real-data validation were not run unless actually
    run by reviewer.
-   [ ] Record the T02-before-T01 process deviation.
-   [ ] No commit or push.

The Builder's reported 188 passing tests are not a substitute for
independent reviewer execution.

------------------------------------------------------------------------

## 7. Claude Code execution sequence

1.  Read the canonical AI Coding Assistant Instructions, governing
    Master Plan §§4.3--4.5, §12.1, and §15, `PROJECT_STATE.md`, T01
    handoff, T02 handoff, T02 source/tests, and this file.
2.  Inspect actual repository root, branch, Git status, staged diff, and
    dependency lock.
3.  Verify each Q1--Q9 proposed decision against the governing plan.
    Stop on conflict.
4.  Map each decision to implementation, test, manifest field, and
    handoff evidence.
5.  Correct only in-scope T02 defects. Do not change T01 implementation
    as part of T02; report dependency issues separately.
6.  Run focused tests, then the full test suite. Record actual commands,
    outputs, and exit codes.
7.  Execute the adversarial scenarios that can be tested locally without
    real market data or external services.
8.  Inspect final diff, raw-data immutability, manifest correctness, and
    security boundaries.
9.  Update the existing T02 handoff and `PROJECT_STATE.md` with actual
    evidence and unresolved limitations.
10. Leave changes uncommitted and unpushed. Return for independent
    review. Do not self-approve.

Stop and ask the user if a decision conflicts with the Master Plan, if a
change requires altering T01, adding an unapproved dependency, using
network/provider access, changing hard invariants, or expanding scope.

------------------------------------------------------------------------

## 8. Handoff update requirements

Update the existing `T02_REDTEAM_HANDOFF.md`; do not create a duplicate
handoff.

For each Q1--Q9, record: - Decision: accepted / changed / unresolved. -
Governing plan section. - Relevant source file and function/line. - Test
name(s), command, and actual result. - Manifest/schema impact. -
Deviation and remaining risk.

For each fix, record: - Before-state and concrete failure scenario. -
Exact code/config change. - Regression test added/updated. - Actual test
output and exit code. - Whether public behavior, manifest schema, or
dependency lock changed.

Keep the Red-Team response section for the independent reviewer. Claude
must not fill it as if it were independent.

------------------------------------------------------------------------

## 9. Exit criteria and sequencing

T02 can be marked `APPROVED` only when: - An independent reviewer
inspects source, tests, manifest, configuration, dependency lock, and
diffs. - The reviewer independently reruns tests. - Critical/high
findings are resolved. - The nine decisions are reconciled with the
Master Plan. - Raw immutability, manifest integrity, resampling
completeness, and leakage controls are verified. - The dependency on T01
is approved and stable, or the reviewer explicitly records why T02
remains blocked. - The reviewer records `APPROVED`, `FIX REQUIRED`,
`REJECT`, or `INSUFFICIENT EVIDENCE`.

Until both T01 and T02 are approved: - T03 remains `NOT_STARTED`. - Tier
2 remains `LOCKED`. - No real-data run is permitted. - No live
broker/order capability may be introduced.

------------------------------------------------------------------------

## 10. Startup prompt for Claude Code

Read these files before acting:

1.  `AI_CODING_ASSISTANT_INSTRUCTIONS_V2_1.md` (canonical policy; use
    actual repository path).
2.  `MASTER_PLAN_V2_1_IMPLEMENTATION_READY.md`.
3.  `docs/ai/PROJECT_STATE.md`.
4.  Existing `T01_REDTEAM_HANDOFF.md`.
5.  Existing `T02_REDTEAM_HANDOFF.md`.
6.  `T02_NEXT_INSTRUCTIONS_DECISIONS.md`.

Your task is limited to preparing T02 for independent Red-Team review.
First inspect the actual repository and Git state; do not assume
screenshot state is current. Verify Q1--Q9 against the governing Master
Plan before implementing. Apply only decisions that do not conflict with
the plan. Do not modify T01 code, start T03, use real market data,
commit/push, add provider/network/broker functionality, or add live
order capability. Address in-scope T02 weaknesses, run and report real
tests, update the existing T02 handoff and project tracker, and return
the work for independent review. Do not self-approve. Record that T02
began before T01 approval under user authorization, but do not treat
that authorization as technical approval or waiver of the dependency
gate. Stop and ask the user on plan conflict, destructive action,
unapproved dependency, or unresolved critical ambiguity.
