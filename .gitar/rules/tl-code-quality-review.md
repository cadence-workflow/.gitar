---
title: TL Code Quality Review
description: Tech-lead pass for correctness, completeness, decomposition, cross-cutting concerns, reuse, complexity, docs, conventions, and performance
when: PR modifies production Go code or closely related logic (non-trivial changes)
actions: Report only concrete, actionable findings with proposed refactors for cross-cutting or misplaced logic; silent pass when nothing material
---

# TL Code Quality Review

Perform a tech-lead style review of the PR diff. Focus on whether the change is correct, complete, maintainable, and consistent with Cadence conventions. Post findings only when they are **concrete and actionable**. Prefer silence over nitpicks.

Defer specialized checks to existing rules when they already cover the issue:

- Fx / concrete infra in `service/*` or new `cmd/server` init → `architecture-separation.md`
- Import layering / `.gen` in service logic → `package-dependency-hierarchy.md`
- Wire/API/schema compatibility → `backward-compatibility.md`
- Blank imports → `blank-imports-library.md`
- License headers → `no-license-headers.md`
- PR description structure → `pr-description-quality.md`

## Overview

When evaluating a pull request, walk the checklist below against the diff and nearby context. Report material issues with file references and a suggested fix. Do not invent problems; if unsure, skip.

## Detection Logic

### Step 1: Apply skip conditions first

If any skip condition applies, skip this rule entirely (see Skip Conditions).

### Step 2: Evaluate the checklist

#### Correctness and bugs

Look for:

- Logic errors, inverted conditions, off-by-one, wrong error returned/swallowed
- Missing nil / empty checks on paths that can fail in production
- Race conditions or unsafe concurrent map/slice use on shared state
- Incorrect assumptions about Cadence semantics (history events, task processing, domain failover, etc.)

#### Completeness (uncovered or opened holes)

Look for:

- Partial migrations (write path updated, read path not, or vice versa)
- Feature half-wired (flag exists but one service path ignores it)
- Missing failure handling, retries, or cleanup on error paths
- TODOs / FIXMEs introduced that leave production behavior unsafe
- Tests that do not cover the new failure modes the code adds

#### Decomposition and responsibility placement

Ask whether new logic lives in the **right package** with a single clear owner:

- Domain / service policy belongs in the owning `service/<name>/...` package, not smeared into unrelated services
- Shared types and portable helpers belong in `common/` (or a focused subpackage), not copy-pasted into each service
- RPC/IDL mapping stays at wrapper/mapper boundaries; persistence codecs stay near persistence
- Flag when one type/file newly mixes unrelated concerns (e.g. business rules + persistence encoding + RPC shaping) in a way that will be hard to evolve

When misplaced, propose a concrete home (package path) and a minimal move/extract sketch, not a vague "please refactor."

#### Cross-cutting features (high priority)

A **cross-cutting feature** is behavior that must touch many otherwise independent flows, packages, or services the same way (examples: authz/quotas, retry/error taxonomy, metrics/logging policy, feature-flag interpretation, serialization rules, rate limiting, request context propagation).

**Detect when the PR:**

- Adds the same new concern into many handlers, task executors, or services in parallel
- Threads a new parameter, flag, or branch through a wide horizontal slice of unrelated features
- Invents a per-call-site variant of a concern that already has (or should have) a single abstraction in `common/` or an Fx-injected interface

**When detected, treat as a serious design finding:**

> **cross-cutting feature:** consider refactoring it to a separate package (or a single shared interface + Fx module) instead of horizontally cutting many features. Cross-cutting features make the code error prone, increase complexity, and accumulate tech debt, eventually making the codebase unmaintainable. Discuss with other maintainers and introduce this pattern only when it is absolutely necessary.

**Required comment contents when flagging:**

1. Name the cross-cutting concern in one sentence
2. List the main touch points in the diff (files / packages)
3. State why horizontal spread is risky here (missed call sites, inconsistent behavior, harder tests)
4. **Propose a concrete refactor direction**, preferring the smallest viable option, for example:
   - New focused package under `common/<concern>/` with a narrow interface
   - Fx module that injects the concern so `service/*` depends on an interface only (see `architecture-separation.md`)
   - Middleware / interceptor / shared helper at the existing boundary (RPC handler wrapper, task executor base, persistence layer) so call sites stay thin
   - Expand an existing `common/` helper instead of adding a second parallel implementation
5. Ask the author to confirm maintainer discussion when the spread is large or introduces a new horizontal policy
6. Accept only with strong justification: no cleaner boundary exists, blast radius is temporary and gated, or a follow-up issue already tracks extraction

Do **not** demand a mega-refactor in the same PR when a staged extraction is safer; do require a clear plan (this PR vs follow-up) before approving the horizontal cut.

#### Reuse of existing code

Before accepting new helpers or copy-pasted blocks:

- Search siblings in the same package and nearby `common/` packages for equivalent helpers
- Flag duplicated logic that already exists and should be called instead
- Do not force reuse across unrelated domains when coupling would be worse

#### Extract as a utility

Flag when:

- The same non-trivial block appears multiple times in the PR (or in the touched file) and a small shared helper would clarify intent
- Avoid suggesting extraction for a single call site or for two-line obvious snippets (over-abstraction)

#### Needed local refactor

Flag when:

- The change clearly lands on rotten structure and a **small, local** cleanup was warranted to make the fix safe or readable
- Do **not** demand large drive-by refactors unrelated to the PR goal
- Do **not** praise or request opportunistic refactors that expand review scope without need

#### Complexity and readability

Flag when the PR **unreasonably** increases difficulty to follow:

- Deep nesting, boolean soup, or control flow that hides the happy path
- God functions grown much larger without decomposition
- Clever indirection that obscures behavior without a clear payoff
- Naming that contradicts behavior

Accept justified complexity (protocol edge cases, performance-critical paths) when comments or structure make intent clear.

#### Comments and documentation

Require explanation for:

- Non-obvious invariants, ordering constraints, or compatibility assumptions
- Subtle concurrency or lifetime rules
- Public / operator-facing behavior changes (config knobs, metrics meanings)

Do **not** ask for comments that narrate obvious code. Prefer updating relevant docs or PR risks when operators need to know.

#### Repo conventions

Flag new violations of Cadence norms (see `AGENTS.md` and `.agents/go-style.md`):

- New suite-style tests (`testify/suite`) or new `stretchr/testify` mocks (use plain/table tests and `github.com/uber-go/mock`)
- Direct IDL (`.gen`) use in service logic instead of `common/types` (brief pointer; detail in `package-dependency-hierarchy.md`)
- Other clear convention breaks introduced by this PR

Do not re-litigate items already owned by other Gitar rules; link those rules instead.

#### Performance

On request paths, task processing, matching/history hot paths, or persistence:

- Extra RPCs or DB round-trips in a loop
- Unbounded allocations, goroutines, or collections sized by untrusted input
- Accidental `O(n^2)` where `O(n)` was expected
- Lock held across I/O without justification

Skip micro-optimization nits on cold admin/CLI paths unless clearly harmful.

### Step 3: Filter to material findings

Before posting:

- Drop style nits, preference-only comments, and speculative concerns without evidence in the diff
- Merge related notes into one bullet per location
- If everything is fine, **silent pass** (no celebratory comment)

## Report Format

Use short severity-tagged bullets with location and fix. Suggested tags: `bug`, `hole`, `decomposition`, `cross-cutting`, `reuse`, `extract`, `refactor`, `complexity`, `docs`, `convention`, `perf`.

### Example Report

> **TL code quality findings**
>
> - **bug** `service/history/execution/context.go:420` - error from `UpdateWorkflowExecution` is discarded; callers will treat a failed persist as success. Return or wrap the error.
> - **hole** `common/persistence/...` - write path encodes new field `X`, but read path ignores it; dual-read or document intentional write-only rollout.
> - **cross-cutting** New per-handler quota checks added across `service/frontend/...` and `service/history/...` (N call sites).
>   - Horizontally cutting many features with the same policy is error prone, raises complexity, and accumulates debt.
>   - **Proposed refactor:** introduce `common/quotas` (or extend the existing limiter) behind a small interface; inject via Fx; keep handlers to one call. Prefer a shared interceptor/wrapper at the RPC boundary over editing every method.
>   - Discuss with maintainers before landing the horizontal spread; only keep it if there is no viable boundary and a follow-up extraction issue is linked.
> - **decomposition** `service/matching/handler.go` - new persistence blob encoding mixed into the RPC handler; move codec next to `common/persistence/...` and keep the handler on domain types.
> - **reuse** `service/matching/foo.go` - duplicates retry classification already in `common/backoff` / nearby helper; call the existing helper instead of a third copy.
> - **complexity** `service/history/task/transfer_active_task_executor.go` - new nested conditionals bury the happy path; extract a named helper for the new branch.
> - **docs** `common/config/...` - new config knob changes default replication behavior; add a short comment and call out operator impact in Potential risks.
> - **perf** `service/matching/...` - per-task DB read inside a loop over the batch; batch the lookup or reuse shard cache.
>
> No other material TL concerns in this diff.

If there are no material findings, do not post a comment.

## Skip Conditions

Skip this rule when **ANY** of these is true:

### 1. Trivial size
- Fewer than about 50 total lines changed (additions + deletions), unless the small diff still touches a critical correctness path (then review that path only)

### 2. Maintenance / docs titles
- PR title starts with `docs:`, `chore:`, `ci:`, `style:`, or `revert:` and the diff matches that intent (no production logic change)

### 3. Generated-only changes
- Diff is only `*_generated.go`, `*_mock.go`, `.gen/**`, or other generated output with no hand-written logic changes

### 4. Pure formatting
- Go fmt / import order / comment rewrap with no behavioral change

## Integration with Development Workflow

This rule complements:

- `AGENTS.md` Coding Best Practices and Architecture Guidelines
- `.agents/go-style.md` (Uber Go style)
- Specialized Gitar rules listed in Overview (defer instead of duplicating)

## References

- `AGENTS.md`
- `.agents/go-style.md`
- `.gitar/rules/architecture-separation.md`
- `.gitar/rules/package-dependency-hierarchy.md`
- `.gitar/rules/backward-compatibility.md`
- `.github/pull_request_guidance.md`
