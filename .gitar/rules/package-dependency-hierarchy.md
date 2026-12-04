---
title: Package Dependency Hierarchy
description: Enforces Cadence import layering and IDL type boundaries; flags new reverse or cross-service dependencies
when: PR adds or changes Go imports in cmd/, service/, client/, or common/
actions: Detect new hierarchy or IDL-boundary violations in the diff and post actionable findings with recommended fixes
---

# Package Dependency Hierarchy

Cadence package imports must flow downward through a fixed layering so services stay decoupled and types stay portable. Flag **new** violations introduced by the PR diff. Do not demand a full-repo cleanup of legacy edges.

See `AGENTS.md` (Types, Architecture Guidelines, Repository layout) for full context.

This rule covers **import layering and type boundaries**. It does **not** cover Fx wiring or concrete infrastructure types in `service/*` (see `architecture-separation.md`).

## Overview

When evaluating a pull request:

1. **Check import direction** across `cmd/`, `service/`, `client/`, and `common/`
2. **Check cross-service imports** (`service/<A>` importing `service/<B>`)
3. **Check IDL / `.gen` usage** in non-wrapper service logic
4. **Report only new violations** added or expanded by this PR

## Allowed Dependency Direction

High-level allowed edges:

```text
cmd        → service, client, common
service    → client, common
client     → common
common     → (other common packages only; not service or client)
```

Disallowed (flag when newly added in the diff):

- `common` importing `service/...` or `client/...`
- `client` importing `service/...`
- `service/<A>` importing `service/<B>` where `A` and `B` are different top-level services (`frontend`, `history`, `matching`, `worker`)
- Non-wrapper `service/**` logic newly importing `.gen/go/` or `.gen/proto/` instead of `common/types` (and mappers under `common/types/mapper/`)

Cross-service calls must go through `client/<B>` (or shared types in `common/`), not by importing another service's packages.

## Detection Logic

### Step 1: Identify Go import changes

Inspect the PR diff for **added** import lines (diff lines starting with `+`) in `**/*.go` under:

- `cmd/**`
- `service/**`
- `client/**`
- `common/**`

Ignore removed imports and unchanged imports. Focus on paths matching `github.com/uber/cadence/...`.

If no such added imports exist, skip this rule.

### Step 2: Flag reverse-layer imports

For each **added** import:

| File location | Added import of | Verdict |
| --- | --- | --- |
| `common/**` | `github.com/uber/cadence/service/...` | Violation |
| `common/**` | `github.com/uber/cadence/client/...` | Violation |
| `client/**` | `github.com/uber/cadence/service/...` | Violation |

**Allowable exceptions (do not flag):**

- Test files (`*_test.go`) that import higher layers only for fixtures or integration harnesses (still prefer fakes/interfaces when practical)
- Generated mocks under clearly generated names (`*_mock.go`, `*_generated.go`) when the generator forced the import
- Temporary `replace`-driven local IDL testing is out of scope for import checks (see `AGENTS.md` IDL local testing note)

### Step 3: Flag cross-service imports

For a file under `service/<A>/...` (where `<A>` is `frontend`, `history`, `matching`, or `worker`):

- Flag an **added** import of `github.com/uber/cadence/service/<B>/...` when `<B>` is a different top-level service.
- **Allow** imports within the same top-level service (e.g. `service/history/task` importing `service/history/execution`).
- **Allow** imports among packages under `service/worker/...` (worker hosts many internal subsystems that share packages).
- **Recommend** `client/<B>` (or a shared interface in `common/`) instead of reaching into another service's internals.

### Step 4: Flag IDL / `.gen` usage in service logic

From `AGENTS.md`: never use IDL code (`.gen/go/` or `.gen/proto/`) directly in service logic. Map to `common/types` or `common/persistence` types via mappers in `common/types/mapper/`.

Flag **added** imports of:

- `github.com/uber/cadence/.gen/go/...`
- `github.com/uber/cadence/.gen/proto/...`

in `service/**/*.go` when the file is **not** exempt.

**Exempt (do not flag):**

- `service/**/wrappers/**` (thrift/grpc adapter layers that intentionally speak IDL types)
- Generated files: `*_generated.go`, and other clearly generated wrappers
- Pure move/rename diffs that do not add new `.gen` import usage (only relocate existing lines)
- Comments or `go:generate` directives that mention `.gen` paths without importing them into logic

**When flagging, recommend:**

1. Use or extend types in `common/types` (or persistence types where appropriate)
2. Add/update mappers under `common/types/mapper/`
3. Keep `.gen` types confined to wrapper/adapter packages at the RPC boundary

### Step 5: Out of scope (defer to other rules)

Do **not** re-check under this rule:

- New initialization / Fx wiring in `cmd/server` or concrete infra types in `service/*` → `architecture-separation.md`
- Blank imports (`import _`) → `blank-imports-library.md`
- Per-file license headers → `no-license-headers.md`

## Report Format

When violations are detected, provide:

1. **File and line** (or diff hunk) of the new import
2. **Violation type** (reverse layer / cross-service / IDL boundary)
3. **Recommended fix**

Silent pass when no new violations are found.

### Example Report

> **Package dependency hierarchy: new violations**
>
> **common/foo/bar.go** (added import)
> - Imports `github.com/uber/cadence/service/history/...`
> - **Type:** reverse layer (`common` → `service`)
> - **Fix:** Move shared types/helpers into `common/`, or have `service/history` depend on an interface defined in `common/` / injected via Fx. Do not make `common` depend on a service package.
>
> **service/matching/handler.go** (added import)
> - Imports `github.com/uber/cadence/service/history/engine`
> - **Type:** cross-service
> - **Fix:** Use `client/history` (or a shared interface) instead of importing history service internals.
>
> **service/history/execution/context.go** (added import)
> - Imports `github.com/uber/cadence/.gen/go/shared`
> - **Type:** IDL boundary
> - **Fix:** Use `common/types` and mappers under `common/types/mapper/`. Keep `.gen` types in `service/**/wrappers/**` only.
>
> **Why this matters:**
> - Reverse and cross-service imports couple deployable units and create import cycles
> - Direct `.gen` usage in service logic breaks the internal-type boundary and custom builds
> - See `AGENTS.md` Types and Architecture Guidelines
>
> **Related rules:** `architecture-separation.md` (Fx / concrete infra), not import layering

## Skip Conditions

Skip this rule when **ANY** of these is true:

### 1. No relevant Go import additions
- PR does not add `github.com/uber/cadence/...` imports under `cmd/`, `service/`, `client/`, or `common/`

### 2. Docs / non-Go only
- PR only changes markdown, yaml, scripts, or other non-Go files

### 3. Only exempt locations for `.gen`
- All new `.gen` imports are confined to `service/**/wrappers/**` or generated files

### 4. Hierarchy improvements only
- PR removes reverse/cross-service/IDL violations without adding new ones (this is good; no comment needed)

## Integration with Development Workflow

This rule complements:

- `AGENTS.md` Types and Architecture Guidelines
- `.gitar/rules/architecture-separation.md` (Fx and interface vs concrete infra)
- Code review for import cycles and service boundaries

## References

- `AGENTS.md` - Types, Architecture Guidelines, Repository layout
- `.gitar/rules/architecture-separation.md` - Fx modules and interface abstraction
- `common/types/mapper/` - IDL ↔ internal type mapping
