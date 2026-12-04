---
title: Backward Compatibility for Wire Surfaces
description: Reviews API, IDL, enum, schema, and persistence changes for backward and forward compatibility risks
when: PR modifies idls/, proto/, .gen/, schema/, common/types/, client/*/interface.go, or persistence serialization
actions: Detect wire-breaking patterns in the diff, assess PR impact analysis quality, and post concrete compatibility findings
---

# Backward Compatibility for Wire Surfaces

Changes that travel over the wire (RPC, IDL, enums, persistence blobs, DB schema) must stay safe across rolling upgrades and rollbacks. Mixed-version clusters are normal: old binaries must read new data when possible, and new binaries must tolerate old data.

This rule reviews the **diff** for breaking patterns and whether the PR description adequately covers impact. It does **not** re-implement the CI check that only verifies the breaking-change template headings are present (see `.github/workflows/breaking_change_reminder.yml`).

## Overview

When evaluating a pull request:

1. **Identify wire-surface files** touched by the PR
2. **Detect risky change patterns** (removals, renames, type/tag changes, non-additive schema)
3. **Check safe additive patterns** and document when they are acceptable
4. **Assess impact analysis** in the PR description when risks exist
5. **Report concrete findings** with rollout/rollback guidance

## Wire Surfaces (in scope)

Treat changes under these paths as potential wire/compat changes:

- `idls/**` - Thrift / shared IDL definitions (submodule)
- `proto/**` - Protobuf definitions
- `.gen/**` - Generated stubs (usually follow IDL/proto; still inspect if hand-edited)
- `schema/**` - Cassandra / MySQL / Postgres / Elasticsearch schema
- `common/types/**` - Internal API types and enums that map to wire formats
- `client/*/interface.go` - Cross-service client contracts (`frontend`, `history`, `matching`, `admin`, etc.)
- Persistence serialization: packages that encode/decode blobs stored in DB (e.g. under `common/persistence/`, `common/persistence/serialization/`, and related mapper code)

Also watch for validation or default changes in handlers that alter accepted inputs or on-wire meaning even when IDL files are untouched.

## Detection Logic

### Step 1: Confirm wire-surface touch

If the PR does not modify any in-scope path (and does not change request validation/defaults that affect previously valid inputs), skip this rule.

### Step 2: Flag risky patterns

Inspect the diff for:

**IDL / proto / generated / common/types / client interfaces**

- Removed or renamed fields, methods, or enum values
- Changed field types, wire tags, or thrift/protobuf field numbers
- Reordered thrift field IDs or reused an ID for a different meaning
- Making a previously optional field required
- Changing enum integer assignments
- Tightening validation so previously valid requests fail
- Changing defaults so existing callers observe different behavior without an opt-in

**Schema / persistence**

- `DROP` table/column/index, or `ALTER` that changes type/nullability in a way old readers cannot handle
- Removing or renaming persisted blob fields without dual-read
- Incompatible encoding changes to data already on disk
- Migrations that are not expandable/contractible for rolling deploy

**When any of the above appear, require explicit analysis covering:**

- Backward compatibility (old clients / old binaries vs new data)
- Forward compatibility (new clients / new binaries vs old data)
- Rollout order (which service or schema step first)
- Rollback safety and rollback order
- Kill switch or feature flag if applicable
- Dual-read / dual-write or expand-contract plan when persisted shape changes

Align expectations with `.github/workflows/breaking_change_pr_template.md` (Detailed Description, Impact Analysis, Testing Plan, Rollout Plan). Do not merely check that those headings exist; check that the content matches the actual diff.

### Step 3: Recognize safe additive patterns

Generally acceptable when done carefully (still mention residual risk if relevant):

- New **optional** fields with documented defaults and nil/zero handling
- New RPC methods that existing callers ignore
- New enum values **only if** unknown-value handling is defined for older readers (or gated until all readers upgrade)
- Additive schema: new tables/columns with defaults, new indexes that do not block writes, expand-contract migrations
- New persistence fields written only after readers can ignore/skip unknown data

### Step 4: Assess PR description quality for compat

When risky patterns are present:

- If Impact Analysis / Rollout Plan is missing or generic ("N/A", "no risk") relative to a clearly wire-affecting diff, flag it
- If CI already reminded about the template, still comment when the filled-in analysis is wrong or incomplete for this change
- If the change is additive-only and safe, a short risks note is enough; do not demand the full breaking-change essay

## Report Format

When issues are found, provide:

1. **Files / symbols** with the risky change
2. **Compatibility concern** (backward, forward, or both)
3. **What is missing** from the PR description or implementation plan
4. **Recommended mitigation** (additive field, dual-read, feature flag, deploy order)

Silent pass when wire surfaces are untouched, or when changes are clearly safe and adequately described.

### Example Report

> **Backward compatibility: wire-surface risks**
>
> **idls/.../shared.thrift** / mapped `common/types/...`
> - Removes field `Foo` / reuses thrift ID for a new meaning
> - **Concern:** old and new binaries in a mixed cluster will mis-decode
> - **Fix:** keep the old field; add a new field with a new ID; migrate with dual-read; remove only after all clusters upgraded
>
> **schema/mysql/...**
> - Drops column used by previous server versions
> - **Concern:** rollback of binaries after schema apply will fail
> - **Fix:** expand-contract (add new column → dual-write → switch reads → stop writing old → drop later)
>
> **PR description gaps**
> - Impact Analysis does not cover forward compatibility or rollback order for the schema change
> - Fill in the sections from `.github/workflows/breaking_change_pr_template.md` with analysis that matches this diff
>
> **Why this matters:**
> - Cadence clusters roll forward and back with mixed versions
> - Wire and persistence incompatibilities cause silent data corruption or hard outages
> - CI only checks that template headings exist; this review checks the change itself

## Skip Conditions

Skip this rule when **ANY** of these is true:

### 1. No wire surfaces modified
- PR does not touch in-scope paths and does not change validation/defaults that affect previously valid inputs

### 2. Docs-only or comment-only
- Markdown / comments with no IDL, schema, type, or serialization behavior change

### 3. Test-only fixtures
- Changes confined to `*_test.go`, test fixtures, or mocks that do not alter production codecs/schema

### 4. Internal rename with no wire mapping change
- Pure renames of unexported helpers where thrift/protobuf IDs, JSON/blob tags, and schema remain identical (still flag if tags or numbers changed)

## Integration with Development Workflow

This rule complements:

- `.github/workflows/breaking_change_reminder.yml` (template presence for `schema/**` and `client/*/interface.go`)
- `.github/workflows/breaking_change_pr_template.md`
- `.gitar/rules/pr-description-quality.md` (Potential risks section)
- `AGENTS.md` Types guidance (map via `common/types`, do not leak IDL into service logic)

## References

- `.github/workflows/breaking_change_pr_template.md`
- `.github/workflows/breaking_change_reminder.yml`
- `.github/pull_request_guidance.md` - Potential risks
- `AGENTS.md` - Types / mappers
- `idls/.github/pull_request_template.md` - IDL-side compat expectations
