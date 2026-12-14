# T01 Next Instructions --- Decisions, Gap Closure, and Review Protocol

**Project:** `india_quant_research`\
**Tier:** 1 (Tier 2 remains locked)\
**Ticket:** T01 --- Session Calendar and Timestamp Model\
**Prepared:** 2026-12-14\
**Purpose:** Give Claude Code explicit decisions and a bounded work plan
for closing T01 review questions. This supplements, and does not
replace, the canonical AI Coding Assistant Instructions or Master Plan.

## 1. Current state --- verify before acting

The supplied handoff screenshots report:

-   T01 is `HANDOFF_READY`; independent Red-Team review is pending.
-   Builder-reported tests: 61 passed, 0 skipped, 0 failed. This is not
    independently verified.
-   Changes are staged on `main`, not committed.
-   Real NSE calendar coverage is unpopulated; real-data use must fail
    closed.
-   Python 3.14.0 is used under an explicitly approved deviation; Python
    3.11/3.12 compatibility is untested.
-   Repository is at `Trading Platform/india_quant_research/`;
    documentation is outside the repository. Reviewer confirmation is
    requested.
-   T02--T08 are not started. Tier 2 is locked.

First inspect the actual workspace, Git state, source, configuration,
and tests. Do not assume the screenshots still reflect the working tree.

**Prohibited in this task:** commit, push, merge, start T02, populate
real NSE calendar data from memory, or introduce any live broker/order
capability.

## 2. Decisions for the seven Red-Team questions

Apply these decisions unless the governing Master Plan explicitly
contradicts them. If it does, stop and report the exact conflicting
section; do not silently override the plan.

### Q1 --- Fail-closed calendar coverage

**Decision: ACCEPT strict fail-closed behavior.**

-   Dates outside explicitly verified calendar coverage must not be
    inferred to be regular trading days because they are weekdays.
-   Classification requiring unavailable coverage must raise
    `CalendarCoverageError` or the established equivalent.
-   Do not add guessed holidays, coverage bounds, or weekday fallback
    logic.
-   Synthetic calendar fixtures are test-only and are not evidence of
    real NSE holidays or sessions.

**Verify:** dates before, within, and after coverage;
missing/unpopulated coverage; no silent regular-session classification.

### Q2 --- Special-session precedence and overlaps

**Decision: ACCEPT special-session precedence; REJECT ambiguous
overlaps.**

-   A configured special session on a weekend is classified as special,
    not as an ordinary weekend.
-   Conflicting category assignments for one date must be rejected
    during load. Never use "last entry wins".
-   Special sessions remain excluded from normal strategy eligibility by
    default unless a later approved specification explicitly enables
    them.

**Verify:** special session on weekend/holiday, duplicate entries,
conflicting categories, deterministic errors.

### Q3 --- Repository placement

**Decision: RETAIN the current repository location for T01; document the
deviation. Do not move files.**

-   Confirm workspace root, repository root, and documentation root.
-   Confirm tests/imports work from the documented repository root
    without accidental current-directory or undeclared `PYTHONPATH`
    dependence.
-   Record the actual layout and deviation from the Master Plan in
    `PROJECT_STATE.md` and the handoff.
-   Ask the user before moving the repository or broad restructuring.

**Reviewer decision required:** accept or reject the layout for the
longer term. If rejected, propose a separate migration; do not perform
it in T01.

### Q4 --- Half-open session membership

**Decision: ACCEPT `[open, close)` intervals.**

-   Open is included; close is excluded.
-   For 09:15--15:30, 09:15:00 is inside and 15:30:00 is outside.
-   Apply consistently to session membership, candle validity, and
    boundary tests.

**Verify:** exact open, just before/after open, just before close, exact
close, just after close; include 1-minute and 5-minute boundaries where
relevant.

### Q5 --- `is_valid_candle`: exception versus `False`

**Decision: KEEP the distinction and document it.**

-   Malformed input, naive timestamps, invalid timezone data, or
    structurally invalid candles raise the documented validation
    exception.
-   A well-formed candle outside the eligible regular-session interval
    returns `False`.
-   Do not turn malformed input into `False`; that conceals data-quality
    defects.
-   Document the contract in the function docstring and tests.

**Verify:** malformed/naive raises; valid out-of-session returns
`False`; valid in-session returns `True`; callers handle exceptions.

### Q6 --- `forced_flat` location

**Decision: KEEP `forced_flat` in the session/calendar model for T01**,
as reported in the handoff and attributed there to Master Plan §18.

-   Preserve configured 15:10 IST.
-   Treat it as a configured time boundary, not proof that an exchange
    auction or executable market event occurs at that instant.
-   T03/T04 own risk/execution behavior, executable-price rules, and
    unresolved-position handling.
-   Do not move the setting unless the governing plan explicitly
    requires it.

**Verify:** timezone-aware 15:10 boundary and correct session
association; do not confuse it with the 15:30 close or use the close as
a forced-flat execution price.

### Q7 --- Special-session candle generation

**Decision: ACCEPT regular-session-only candle generation for T01;
special-session strategy support is out of scope.**

-   `candle_starts` generates regular-session candle starts only.
-   Special sessions remain classifiable but are not automatically
    treated as regular sessions.
-   Do not fabricate special-session schedules from regular-session
    hours.
-   Any future special-session experiment requires a versioned
    specification, explicit hours, separate eligibility rules, and
    dedicated tests.

**Verify:** special sessions excluded from regular candle generation by
default; regular-session generation remains deterministic.

## 3. Builder-identified weaknesses --- disposition

Address these within T01 if safe and in scope. Otherwise document the
limitation and why it is deferred.

1.  **`SessionCalendar` mutability**
    -   Make the public object effectively immutable after construction.
    -   Do not expose mutable internal sets/dicts directly; use
        immutable representations, defensive copies, or read-only views.
    -   Add tests proving callers cannot mutate internal state through
        public attributes or returned collections.
2.  **`regular_sessions` performance**
    -   Day-by-day iteration may be acceptable for the expected horizon.
    -   Do not optimize without measured need.
    -   Measure a multi-year range if used on a hot path; preserve
        deterministic ordering and coverage semantics.
3.  **IST midnight-crossing timestamps**
    -   Test UTC instants converting to the previous/next IST date.
    -   Include 18:29:59, 18:30:00, and 18:30:01 UTC and timezone-aware
        equivalents.
    -   Ensure classification uses the converted IST date, not the input
        timestamp's original date.
4.  **YAML BOM and line endings**
    -   Test UTF-8 BOM, normal UTF-8, LF, and CRLF.
    -   Parsing must be deterministic with actionable errors.
    -   Duplicate/conflicting entries must not be silently ignored.
5.  **`to_ist` timezone validation**
    -   Do not accept arbitrary or nonsensical timezone objects just
        because they expose `tzinfo`.
    -   Define the accepted contract: aware datetime with valid
        offset/timezone; reject naive or invalid values.
    -   Never guess a source timezone for naive input.
6.  **Calendar hash semantics**
    -   Establish whether the hash covers raw file bytes or normalized
        semantic content.
    -   Preserve documented behavior unless defective.
    -   If raw bytes are hashed, document that whitespace/line-ending
        changes alter the hash.
    -   Test the chosen behavior; do not silently change semantics.
7.  **Property-test quality**
    -   Tests must assert independent invariants, not merely restate
        implementation logic.
    -   Keep hand-computed expectations for boundaries and opening-range
        timing.
    -   Add targeted coverage for timezone conversion, coverage,
        overlaps, mutability, and malformed configuration.
    -   Label synthetic dates as test fixtures only.

## 4. Additional independent review checks

-   [ ] Inspect actual `git status`, staged/unstaged diff, and untracked
    files.
-   [ ] No unrelated files or later-ticket code included.
-   [ ] No broker SDK, order placement/modification/cancellation,
    credentials, or live-order capability introduced.
-   [ ] Calendar coverage remains unpopulated and fails closed.
-   [ ] No real NSE holidays or special sessions invented.
-   [ ] Timestamp conversion handles IST date rollover.
-   [ ] Naive timestamps rejected; no local-time fallback.
-   [ ] `[open, close)` applied consistently.
-   [ ] Duplicate/conflicting calendar entries fail during load.
-   [ ] Public calendar state cannot be mutated after construction.
-   [ ] YAML BOM/CRLF behavior tested.
-   [ ] Calendar hash semantics documented and tested.
-   [ ] Tests contain independent expected values and meaningful
    property invariants.
-   [ ] Reviewer independently reruns tests from the documented
    repository root.
-   [ ] Python 3.14 deviation recorded; Python 3.11/3.12 compatibility
    is not claimed.
-   [ ] Repository placement deviation documented and reviewer
    disposition recorded.
-   [ ] No commit or push has occurred.

The Builder's reported `61 passed` is not a substitute for independent
reviewer execution.

## 5. Claude Code execution sequence

1.  Read the canonical AI Coding Assistant Instructions, Master Plan,
    `PROJECT_STATE.md`, existing T01 handoff, T01 source/tests, and this
    file.
2.  Inspect actual repository root, branch, Git status, and diffs.
3.  Map each Q1--Q7 decision to implementation and test evidence.
4.  Implement only in-scope T01 fixes from Section 3 and checks in
    Section 4.
5.  Run focused tests, then the complete T01 suite.
6.  Inspect the final diff for scope, security, and unintended behavior
    changes.
7.  Update the existing T01 handoff and project tracker with actual
    commands, exit codes, test counts, limitations, and unresolved
    issues.
8.  Do not commit or push.
9.  Return the updated handoff for independent Red-Team review. Do not
    self-approve.

Stop and ask the user if a decision conflicts with the Master Plan, or
if work requires moving the repository, changing a hard invariant,
adding an unapproved dependency, using external/network access, or
expanding ticket scope.

## 6. Handoff update requirements

Update the existing T01 handoff document. Use its actual filename; do
not create a second similarly named handoff.

For each Q1--Q7, record: - Decision: accepted / changed / unresolved. -
Relevant source file and function/line. - Test names and actual
results. - Deviations from this file or the Master Plan. - Remaining
risk or limitation.

For each fix, record: - Before-state and failure scenario. - Exact
change. - Regression test added/updated. - Test command and actual
output. - Whether public behavior or configuration changed.

Leave the Red-Team response section for the independent reviewer. Claude
must not present its own review as independent.

## 7. Exit criteria

T01 can be marked `APPROVED` only after an independent reviewer has
inspected source/configuration/tests/diff, rerun tests, resolved
critical/high findings, confirmed hard invariants, explicitly
accepted/rejected the repository-layout deviation, and recorded one
verdict: `APPROVED`, `FIX REQUIRED`, `REJECT`, or
`INSUFFICIENT EVIDENCE`.

Until then: - T01 remains in external-review/fix cycle. - T02 remains
`NOT_STARTED`. - Tier 2 remains `LOCKED`. - No real-data run is
permitted while verified NSE calendar coverage is absent.

## 8. Startup prompt for Claude Code

Read these files before acting:

1.  `AI_CODING_ASSISTANT_INSTRUCTIONS_V2_1.md` (canonical policy; use
    the actual repository path).
2.  `MASTER_PLAN_V2_1_IMPLEMENTATION_READY.md`.
3.  `docs/ai/PROJECT_STATE.md`.
4.  The existing T01 handoff document.
5.  `T01_NEXT_INSTRUCTIONS_DECISIONS.md`.

Your task is limited to closing T01 against the decisions and checks in
this file. First inspect the actual repository and Git state; do not
assume screenshot state is current. Do not start T02, populate real NSE
calendar data, commit/push, or add live broker/order functionality.
Apply Q1--Q7 only if consistent with the governing Master Plan. Address
in-scope weaknesses, run and report real tests, update the existing
handoff and tracker, and return the work for independent Red-Team
review. Do not self-approve. Stop and ask the user if you encounter a
plan conflict, destructive action, unapproved dependency, or unresolved
critical ambiguity.
