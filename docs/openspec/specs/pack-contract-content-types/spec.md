---
status: draft
date: 2026-12-19
implements: [ADR-0002]
---

# SPEC-0002: Pack Contract Tests Read Declared Content Types

## Graph Edges

- **Implements:** [ADR-0002](../../../adrs/ADR-0002-pack-contract-tests-read-declared-content-types.md): pack contract tests read a sheet's declared content types, not a hard-coded list

## Overview

`backend/tests/test_pathfinder_pack.py` checks the pathfinder-2e sheet and the pf2e-player-core pack from a community-add-ons checkout. It currently requires the sheet to declare exactly seven content types, so it fails when the sheet gains an `item` type. Per ADR-0002, the test reads the sheet's `content_types` as the source of truth, keeps the seven core types as a floor, and checks `item` when the sheet declares it. The test must pass against community-add-ons releases with and without `item`.

## Requirements

### Requirement: Declared Content Types Drive the Pack Checks

The pathfinder pack contract test MUST treat the sheet's `content_types` as the set of types the pack holds. It MUST require every core type (`ancestry`, `heritage`, `background`, `class`, `feature`, `feat`, `spell`) to be declared, so that `set(core) <= set(content_types)`. It MUST require the pack's data files (`*.json` not starting with `_`) to be exactly the declared types. The loader entry count, ID uniqueness, markup scan and rules-text scan MUST iterate over the declared types, not the core list. Declaring a type beyond the core seven MUST NOT on its own fail the test.

#### Scenario: Sheet declares only the core types

- **WHEN** the sheet declares exactly the seven core types and the pack ships one file per type
- **THEN** the test passes, and the loader's entry count equals the rows across those seven files

#### Scenario: Sheet declares an extra type with a matching file

- **WHEN** the sheet also declares `item` and the pack ships `item.json`
- **THEN** the test passes, and the loader's entry count includes the `item` rows

#### Scenario: A core type is missing

- **WHEN** the sheet does not declare one of the seven core types (e.g. `spell`)
- **THEN** the test fails

#### Scenario: A pack file has no declared type

- **WHEN** the pack ships a data file whose name is not a declared content type, or a declared type has no file
- **THEN** the test fails

### Requirement: Item Rows Are Checked When Declared

When the sheet declares an `item` content type, the test MUST load `item.json` from the pack and check that every row has a non-empty `_id` and `name`, and that every row's keys other than `_id` are fields declared on the `item` content type. When the sheet does not declare `item`, these checks MUST be skipped with a reason that does not match the community-add-ons "not checked out" skip text, so `REQUIRE_COMMUNITY_ADDONS=true` does not treat the skip as a failure.

#### Scenario: Item declared and shipped

- **WHEN** the sheet declares `item` and the pack ships `item.json` whose rows all have `_id`, `name` and only declared fields
- **THEN** the item checks pass

#### Scenario: Item row carries an undeclared field

- **WHEN** an `item.json` row has a key that the sheet's `item` content type does not declare
- **THEN** the item checks fail and name the row's `_id`

#### Scenario: Item not declared

- **WHEN** the sheet does not declare `item`
- **THEN** the item checks are skipped and the run still passes under `REQUIRE_COMMUNITY_ADDONS=true`
