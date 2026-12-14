# AI Collaboration Protocol --- Claude Code ↔ ChatGPT

**Project:** `india_quant_research`\
**Purpose:** Establish a repeatable, evidence-driven conversation loop
between Claude Code (local VS Code Builder) and ChatGPT (independent
Architect / Red-Team reviewer).\
**Status:** Active collaboration protocol\
**Date:** 2026-12-14\
**Canonical policy:** `AI_CODING_ASSISTANT_INSTRUCTIONS_V2_1.md`\
**Governing specification:** `MASTER_PLAN_V2_1_IMPLEMENTATION_READY.md`

------------------------------------------------------------------------

# 1. How this collaboration works

This is a **handoff-based collaboration**, not a shared live session.

-   **Claude Code** can inspect and modify the local VS Code workspace,
    run commands, execute tests, and prepare implementation evidence.
-   **ChatGPT** can independently reason about requirements, challenge
    assumptions, review source/diffs/test evidence supplied in a
    handoff, identify missing cases, and make recommendations.
-   **The user** controls the workflow, approves decisions that require
    user authority, and transfers the handoff between the two
    assistants.

ChatGPT cannot see Claude's local VS Code workspace or terminal
automatically. Claude cannot see this ChatGPT conversation unless the
user provides the relevant handoff or response. Neither assistant should
claim otherwise.

**One Builder rule:** Claude is the only code-writing Builder for a
given ticket/worktree unless the user explicitly changes that
arrangement. ChatGPT is reviewer/advisor by default and must not imply
it changed local files.

**No simultaneous edits:** Do not have both assistants edit the same
files or working tree concurrently. Claude implements; ChatGPT reviews
and proposes. The user transfers the review back to Claude.

------------------------------------------------------------------------

# 2. Roles and authority

  -----------------------------------------------------------------------
  Participant       Primary role      May do            Must not do
  ----------------- ----------------- ----------------- -----------------
  User              Decision owner    Approve scope,    Treat model
                                      resolve genuine   confidence as
                                      product/spec      evidence
                                      decisions,        
                                      authorize         
                                      permitted actions 

  Claude Code       Builder / local   Inspect repo,     Self-approve;
                    operator          implement         invent evidence;
                                      approved changes, bypass gates
                                      configure         
                                      workspace, run    
                                      tests, produce    
                                      diffs and         
                                      handoffs          

  ChatGPT           Independent       Review            Claim local
                    Architect /       requirements,     access; silently
                    Red-Team          challenge design, edit Claude's
                                      inspect supplied  work; approve
                                      code/diffs,       without evidence
                                      design            
                                      adversarial       
                                      tests, issue      
                                      findings and      
                                      recommendations   
  -----------------------------------------------------------------------

## Authority order

1.  Permanent safety invariants and user-approved constraints.
2.  Governing Master Plan and canonical AI instructions.
3.  Explicit user decisions recorded in the decision log.
4.  Ticket-specific approved decisions.
5.  Assistant recommendations.

If two higher-level sources conflict, neither assistant may resolve the
conflict by guessing. Record the exact conflict and ask the user.

------------------------------------------------------------------------

# 3. Current project context --- verify before relying on it

The following is the state reported in supplied screenshots and handoffs
on 2026-12-14. It is **not a live repository inspection**.

-   Project: `india_quant_research`.
-   Tier 1 active; Tier 2 locked.
-   T01: Session Calendar and Timestamp Model. Earlier handoff reported
    61 tests passed and independent review pending.
-   T02: Immutable Data Loader, Manifest, Resampler. Latest handoff
    reports `READY FOR REVIEW`, Builder self-check only, not approved.
-   T02 handoff reports 188 combined tests passed (T01 113 + T02 75), 0
    skipped, 0 failed; this is not independently verified here.
-   T02 handoff records that it began with user authorization while T01
    review was still pending. This is a process deviation, not technical
    approval or waiver of dependency gates.
-   Python 3.14.0 is used under an approved deviation; Python 3.11/3.12
    compatibility has not been demonstrated.
-   Repository is reported at `Trading Platform/india_quant_research/`,
    branch `main`, 0 commits, changes staged. Verify actual state.
-   Real NSE calendar coverage is unpopulated. Real-data
    ingestion/research remains blocked until verified coverage exists.
-   T03--T08 are not approved to start.
-   No live broker order routing, credentials, order
    placement/modification/cancellation, or live execution capability.
    This is a permanent invariant.

The current T01/T02 state, branch, staged changes, test counts, and
dependency state must be refreshed by Claude in every new handoff.

------------------------------------------------------------------------

# 4. Collaboration loop --- one ticket at a time

Use this sequence for each ticket.

## Turn A --- Claude sends an evidence handoff

Claude must provide: 1. Ticket, status, branch, repository root, and
timestamp. 2. Exact governing plan sections and canonical policy
version. 3. `git status --short`, staged/unstaged diff summary,
untracked files, and commit count. 4. Files created/modified/deleted. 5.
Relevant source code excerpts with paths and line numbers. 6. Test
commands, exit codes, actual test counts, and failures. 7.
Dependency/environment versions. 8. Decisions already made and their
authority/source. 9. Open questions, ambiguities, and known limitations.
10. Security/scope confirmation. 11. A specific request to ChatGPT:
review, challenge, design, or decision support.

Claude must distinguish: - `VERIFIED` --- supported by actual command
output, source, or test. - `OBSERVED` --- visible in supplied material
but not independently checked. - `INFERRED` --- reasoned conclusion. -
`UNKNOWN` --- evidence unavailable. - `CONTRADICTED` --- evidence
conflicts.

## Turn B --- ChatGPT responds with an independent review

ChatGPT will return: 1. **Review verdict:** `APPROVE FOR NEXT REVIEW`,
`FIX REQUIRED`, `REJECT`, or `INSUFFICIENT EVIDENCE`. This is a review
recommendation, not a repository state change. 2. Critical / High /
Medium / Low findings. 3. Exact file/function/line references where
supplied evidence supports them. 4. Failure scenarios and why each
matters. 5. Required fixes and acceptance tests. 6. Questions that
genuinely require user authority. 7. Items that are acceptable as
documented limitations. 8. A copy-ready response block for Claude.

ChatGPT must not report a test as passed unless actual test output was
provided. It must not call a review independent if it only saw Claude's
summary and did not inspect relevant source/diff evidence.

## Turn C --- Claude responds to findings

Claude must: 1. Classify each finding as `ACCEPTED`, `DISPUTED`,
`NOT REPRODUCED`, or `DEFERRED`. 2. For disputed/not reproduced items,
provide evidence and a minimal reproduction attempt. 3. Implement
accepted fixes within ticket scope. 4. Add regression tests for defects.
5. Rerun focused and full tests. 6. Update the handoff with actual
evidence. 7. Return unresolved disagreements to ChatGPT; do not silently
discard them.

## Turn D --- ChatGPT re-reviews

ChatGPT checks: - Whether each finding was actually resolved. - Whether
fixes introduced regressions or scope expansion. - Whether evidence
supports the new claims. - Whether acceptance criteria are met.

Repeat Turns C and D until findings are closed or the user makes a
decision.

## Turn E --- User-controlled approval

Only the user or explicitly designated reviewer can authorize
progression where the Master Plan requires approval. ChatGPT's
recommendation is not itself a Git action or formal project approval.

------------------------------------------------------------------------

# 5. Shared message format

Use the following labels in handoffs and responses:

-   `[CLAUDE → CHATGPT]` --- evidence, implementation status, questions.
-   `[CHATGPT → CLAUDE]` --- review findings, recommendations, test
    design.
-   `[USER DECISION REQUIRED]` --- a decision only the user can
    authorize.
-   `[CLAUDE RESPONSE]` --- disposition of each finding.
-   `[CHATGPT RE-REVIEW]` --- closure verification.
-   `[DECISION LOG]` --- durable decision and rationale.

Do not use conversational agreement as a substitute for recording a
decision.

------------------------------------------------------------------------

# 6. Current next handoff --- Claude must fill this section

Claude: complete this section from the actual local workspace. Do not
infer answers from screenshots or prior summaries. If an item cannot be
verified, write `UNKNOWN` and explain what is needed.

## 6.1 Workspace and Git evidence

  Item                                 Actual value / evidence
  ------------------------------------ -------------------------
  Date/time and timezone               `TO FILL`
  Workspace root                       `TO FILL`
  Repository root                      `TO FILL`
  Current branch                       `TO FILL`
  Commit hash / commit count           `TO FILL`
  `git status --short`                 `TO FILL`
  Staged files                         `TO FILL`
  Unstaged files                       `TO FILL`
  Untracked files                      `TO FILL`
  Canonical instruction version/path   `TO FILL`
  Master Plan version/path             `TO FILL`
  Python executable/version            `TO FILL`
  Dependency lock and key versions     `TO FILL`

## 6.2 Ticket status

  -------------------------------------------------------------------------------------------------
  Ticket            Actual state                                Approval          What blocks
                                                                dependency        progression?
  ----------------- ------------------------------------------- ----------------- -----------------
  T01               `TO FILL`                                   Independent       `TO FILL`
                                                                review            

  T02               `TO FILL`                                   T01 dependency +  `TO FILL`
                                                                independent       
                                                                review            

  T03               `NOT_STARTED unless actual state differs`   T01 and T02       `TO FILL`
                                                                approval          
  -------------------------------------------------------------------------------------------------

Do not change ticket state merely to make the table look complete.

## 6.3 T01 review status

-   Current T01 handoff path:
-   Current T01 review verdict:
-   Q1--Q7 dispositions:
-   Critical/high findings open:
-   T01 source files changed since its first handoff:
-   T02 compatibility impact from T01 changes:
-   Tests independently rerun by reviewer:
-   Evidence paths/line ranges:

## 6.4 T02 implementation evidence

-   Current T02 handoff path:
-   Source files:
-   Test files:
-   Dependency changes:
-   Actual focused test command/output:
-   Actual full-suite command/output:
-   Mutation tests and results:
-   Linter/type-check/coverage status:
-   Python 3.11/3.12 status:
-   Performance benchmark status:
-   Real-data status (must remain not run at this stage):
-   Manifest schema/version:
-   Raw-file immutability evidence:
-   Resampler completeness/leakage evidence:

## 6.5 T02 decisions Q1--Q9 --- Claude disposition

For each question, write `ACCEPTED`, `DISPUTED`, `NOT REPRODUCED`, or
`USER DECISION REQUIRED`. Cite the governing Master Plan section and
source/test evidence.

  ------------------------------------------------------------------------------------------------------------------
  Question          Proposed decision from T02 instruction file         Claude         Plan section / Concern
                                                                        disposition    evidence       
  ----------------- --------------------------------------------------- -------------- -------------- --------------
  Q1 Duplicate rows Reject all rows participating in duplicate keys     TO FILL        TO FILL        TO FILL

  Q2 Incomplete 5m  NaN OHLCV; incomplete flag/reasons                  TO FILL        TO FILL        TO FILL
  buckets                                                                                             

  Q3 Coverage       Separate                                            TO FILL        TO FILL        TO FILL
  counts            expected/observed/valid/missing/invalid/duplicate                                 
                    counts                                                                            

  Q4                Fatal whole-ingest failure                          TO FILL        TO FILL        TO FILL
  Out-of-coverage                                                                                     
  rows                                                                                                

  Q5 Preflight      Defer to T08                                        TO FILL        TO FILL        TO FILL
  script                                                                                              

  Q6 Extra CSV      Reject by default unless plan says otherwise        TO FILL        TO FILL        TO FILL
  columns                                                                                             

  Q7 Parquet        Claim byte determinism only in pinned environment   TO FILL        TO FILL        TO FILL
  determinism                                                                                         

  Q8 Invalid rows   Retain in audit output, exclude from resampling     TO FILL        TO FILL        TO FILL

  Q9 Start order    Record user-authorized process deviation; no        TO FILL        TO FILL        TO FILL
                    approval waiver                                                                   
  ------------------------------------------------------------------------------------------------------------------

## 6.6 Questions for ChatGPT

Claude should ask focused questions. Include: 1. Exact question. 2. Why
the answer affects correctness. 3. Relevant plan section. 4. Options
considered. 5. Claude's recommendation. 6. Consequence of delaying the
decision.

Questions that can be answered from the Master Plan should not be
escalated to the user.

------------------------------------------------------------------------

# 7. ChatGPT review response --- reserved section

ChatGPT: complete after reviewing the filled handoff and supplied
evidence.

## 7.1 Review scope

-   Files actually inspected:
-   Diff actually inspected:
-   Test output actually inspected:
-   Governing specification sections checked:
-   Evidence unavailable:

## 7.2 Findings

  --------------------------------------------------------------------------------------
  ID         Severity   File/function/line   Finding    Failure    Required   Status
                                                        scenario   fix/test   
  ---------- ---------- -------------------- ---------- ---------- ---------- ----------
  C-001      TO FILL    TO FILL              TO FILL    TO FILL    TO FILL    OPEN

  --------------------------------------------------------------------------------------

Severity definitions: - **Critical:** hard invariant/security violation,
data corruption, or invalidates all research output. - **High:**
materially incorrect data, resampling, manifest, time, or leakage
behavior. - **Medium:** meaningful robustness, maintainability,
observability, or reproducibility gap. - **Low:** limited-impact clarity
or cleanup issue.

## 7.3 Proposed decisions

  -----------------------------------------------------------------------
  Item              ChatGPT           Evidence /        User decision
                    recommendation    rationale         needed?
  ----------------- ----------------- ----------------- -----------------
  TO FILL           TO FILL           TO FILL           Yes/No

  -----------------------------------------------------------------------

## 7.4 Verdict

`APPROVE FOR NEXT REVIEW / FIX REQUIRED / REJECT / INSUFFICIENT EVIDENCE`

This verdict is advisory. It does not update the local tracker or
authorize the next ticket.

------------------------------------------------------------------------

# 8. Claude response to ChatGPT findings --- reserved section

  -----------------------------------------------------------------------------
  Finding ID  Disposition   Evidence /     Fix commit  Regression   Actual
                            reproduction   or diff     test         result
                                           reference                
                                           (if any)                 
  ----------- ------------- -------------- ----------- ------------ -----------
  C-001       TO FILL       TO FILL        TO FILL     TO FILL      TO FILL

  -----------------------------------------------------------------------------

No commits are permitted unless separately authorized by the user and
allowed by the project workflow.

------------------------------------------------------------------------

# 9. User decisions --- reserved section

Only list questions that cannot be resolved from the governing plan,
established constraints, or objective engineering evidence.

  ----------------------------------------------------------------------------
  Decision ID Question    Options     Assistant        User        Date
                                      recommendation   decision    
  ----------- ----------- ----------- ---------------- ----------- -----------
  U-001       TO FILL     TO FILL     TO FILL          PENDING     TO FILL

  ----------------------------------------------------------------------------

------------------------------------------------------------------------

# 10. Durable decision log

Record only decisions that have been made by the user or are directly
specified by the governing plan. Recommendations must not be recorded as
user-approved decisions.

  --------------------------------------------------------------------------------
  Date           Decision         Authority       Rationale        Affected
                                                                   tickets/files
  -------------- ---------------- --------------- ---------------- ---------------
  2026-12-14     No live broker   Permanent       Research/paper   All
                 order routing or project         simulation only  
                 live order       invariant                        
                 capability                                        

  2026-12-14     Tier 2 remains   Governing       Prevent          T01--T08
                 locked until     project plan    premature        
                 Tier 1 gates are                 expansion        
                 satisfied                                         

  2026-12-14     T02 began before User            Preserve         T01/T02
                 T01 review       authorization   accurate audit   
                 completion under as reported in  trail            
                 user             T02 handoff                      
                 authorization;                                    
                 record as                                         
                 process                                           
                 deviation, not                                    
                 approval waiver                                   
  --------------------------------------------------------------------------------

------------------------------------------------------------------------

# 11. Mandatory safety and quality rules

-   No live order routing, order placement, modification, or
    cancellation code.
-   No credentials or secrets in source, logs, screenshots, or handoffs.
-   No invented NSE calendar facts, tariffs, data, provider guarantees,
    or test results.
-   No real-data use while verified calendar coverage is absent.
-   No later ticket starts before required approval gates.
-   No test is described as passing without actual output.
-   No dependency is installed globally or added without authorization
    under the canonical policy.
-   No destructive cleanup, forced Git operation, commit, push, merge,
    or release without explicit authorization.
-   No raw-data mutation; ingest must preserve raw bytes and verify
    hashes.
-   No assistant self-approval presented as independent review.
-   All unresolved uncertainty must be visible in the handoff.

------------------------------------------------------------------------

# 12. Reusable prompts

## Claude --- prepare next handoff

Read this collaboration protocol and the canonical project instructions.
Inspect the actual workspace, Git state, T01/T02 source, tests,
dependency lock, Master Plan, and existing handoffs. Fill Section 6 of
this file with current evidence. For T02 Q1--Q9, compare each proposed
decision with the exact governing plan text and state your disposition
with evidence. Do not assume the proposed decisions are automatically
correct. Do not start T03, use real market data, commit, push, or change
hard invariants. Do not fill ChatGPT's review sections. Return this file
as the next handoff and identify any genuine user decisions separately.

## ChatGPT --- review Claude's handoff

Review the completed Section 6 and the exact source files/diffs/test
outputs supplied by the user. Treat the handoff as evidence claims, not
proof. Check the governing Master Plan. Complete Sections 7 and 9 only
where justified. Identify critical/high findings first, provide precise
fixes and independent regression tests, distinguish plan requirements
from your own recommendations, and ask the user only for decisions that
cannot be resolved from the plan or evidence. Do not claim local
workspace access or test execution.

## Claude --- respond to ChatGPT

Read ChatGPT's completed review. For each finding, provide a disposition
and evidence. Reproduce disputed findings where possible. Implement
accepted in-scope fixes, add regression tests, rerun focused and full
tests, update Section 8, and return the handoff for re-review. Do not
self-approve or start the next ticket.

------------------------------------------------------------------------

# 13. Completion rule

A ticket is complete only when its specified implementation, tests,
independent review, required user decisions, and approval gates are
satisfied. A handoff file being filled in is not approval. A passing
test suite is not proof of correctness. Agreement between two language
models is not independent evidence.

**The objective is not to make Claude and ChatGPT agree. The objective
is to make the implementation withstand evidence-based challenge.**
