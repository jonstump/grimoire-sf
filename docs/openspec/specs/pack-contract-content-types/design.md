# Design: Pack Contract Tests Read Declared Content Types

## Context

Grimoire's community-add-ons contract tests (`backend/tests/community_addons.py`) load sheets and packs from a sibling checkout or `$COMMUNITY_ADDONS_PATH`. CI sets `REQUIRE_COMMUNITY_ADDONS=true`, and `backend/tests/conftest.py` fails the run on any skip whose reason contains `community_addons.MISSING`. The community-add-ons repo runs `pytest -m community_addons` against Grimoire's `main`, so the contract is checked from both sides.

`backend/tests/test_pathfinder_pack.py` pins the pathfinder-2e sheet to seven content types. jonstump/community-add-ons-sf PR #143 adds a sheet-level `item` type and a 221-row `item.json` to pf2e-player-core, which breaks `test_every_file_is_a_declared_content_type` and `test_loads_through_the_real_loader`. [ADR-0002](../../../adrs/ADR-0002-pack-contract-tests-read-declared-content-types.md) decided that the test reads the sheet's declared types instead. [SPEC-0002](spec.md) states the requirements.

## Goals / Non-Goals

### Goals
- Pass against community-add-ons both before and after `item` lands, so neither repo has to merge first
- Still fail when a core type disappears or the files and declared types drift apart
- Check `item.json` rows whenever the sheet declares `item`

### Non-Goals
- Behaviour checks for items (Bulk, investment, proficiency). Those belong with the sheet's computed values once Grimoire depends on them.
- Changing other contract tests. A grep of `backend/tests` found no other hard-coded pathfinder type list; `test_bundled_sheets.py` already iterates `content_types`.

## Decisions

### Core list as a floor, declared set as the truth

**Choice**: Keep `TYPES` as the seven core types. Assert `set(TYPES) <= declared` and `files == declared`. Iterate `declared` (in a module-level `_declared_types()`) wherever the test walks every pack file.
**Rationale**: The floor keeps the test's teeth for the types the rest of the module depends on. The file/declared equality still catches a stray or missing file without naming every type.
**Alternatives considered**:
- Add `"item"` to `TYPES`: fails against the current community-add-ons release (ADR-0002).
- Drop `TYPES` entirely: loses the guard against a core type disappearing.

### Optional-type checks skip with their own reason

**Choice**: The `item` test calls `pytest.skip("the pathfinder-2e sheet declares no item content type")` when `item` is not declared.
**Rationale**: conftest only escalates skips that contain `community_addons.MISSING`. A distinct reason keeps the skip harmless under `REQUIRE_COMMUNITY_ADDONS=true`.

### Per-type property check parametrizes over core types only

**Choice**: `test_the_sheet_declares_every_property` stays parametrized over `TYPES`, and the new `item` test covers `item`. The ID uniqueness, markup and rules-text scans iterate all declared types.
**Rationale**: Parametrize ids are computed at collection time. Reading the sheet there would run file I/O at import even when the checkout is missing (the module's `pytestmark` skip only applies once collection succeeds).

### Warning tests assert on the warning they test

**Choice**: `test_a_versatile_heritage_suits_any_ancestry` asserts that no warning mentions a heritage, like its sibling `test_a_heritage_from_another_ancestry_warns`, instead of asserting that there are no warnings at all.
**Rationale**: The rules checker in jonstump/community-add-ons-sf PR #143 adds sheet validators (an unset attribute that the ancestry boosts now warns). A test that requires zero warnings breaks whenever the sheet gains an unrelated validator, which is the same cross-repo lockstep that ADR-0002 removes for content types.

## Architecture

```mermaid
flowchart TD
    S[pathfinder-2e.json<br/>content_types] --> D[declared types]
    P[pf2e-player-core/*.json] --> F[pack files]
    C[TYPES: 7 core] --> A1{core ⊆ declared?}
    D --> A1
    D --> A2{files == declared?}
    F --> A2
    D --> L[entry count / uniqueness /<br/>markup / rules-text scans]
    D --> I{item declared?}
    I -- yes --> IC[load item.json:<br/>_id, name, declared fields]
    I -- no --> SK[skip: own reason,<br/>not MISSING]
```

## Risks / Trade-offs

- **A new sheet type gets only generic coverage** → the uniqueness and text scans still run on it; type-specific checks are added as needed, as for `item` here.
- **The `item` check says nothing against old add-ons** → expected; it runs as soon as the add-ons release ships `item`, and the verification for this change runs it against PR #143.

## Open Questions

- Should the `item` check also require a `description`, like the markup scan assumes for every row? All 221 rows in PR #143 carry one, so the scan covers it today.
