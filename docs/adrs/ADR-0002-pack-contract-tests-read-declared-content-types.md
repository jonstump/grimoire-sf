---
# status: one of proposed | accepted | deprecated | superseded (enum enforced by /sdd:status)
status: proposed
date: 2026-12-19
decision-makers: [Jon Stump]
tier: quick
governs: [SPEC-0002]
---

# ADR-0002: Pack contract tests read a sheet's declared content types, not a hard-coded list

## Context and Problem Statement

Grimoire's cross-repo contract tests load real sheets and content packs from a community-add-ons checkout (`backend/tests/community_addons.py`). `backend/tests/test_pathfinder_pack.py` hard-codes the pathfinder-2e sheet's content types and asserts that the sheet and the Player Core pack declare exactly those. community-add-ons is adding a sheet-level `item` type (jonstump/community-add-ons-sf PRs #141–#143), and an exact-match list fails CI in whichever repo lands second: Grimoire's against the new add-ons, or the add-ons' against Grimoire's `main`. How should a contract test name the content types it checks?

## Decision

A pack contract test treats the sheet's `content_types` as the source of truth for what the pack holds. It keeps a hard-coded list only as a floor, the core types it must always find (`set(core) <= set(declared)`), and checks that every pack file is a declared type and every declared type has a file. Anything that walks every pack file (entry counts, ID uniqueness, markup and rules-text scans) iterates the declared types. A type that only some add-on releases ship (`item`) is checked when the sheet declares it and skipped otherwise. This lets either repo add a sheet type first without turning the other's CI red, and the test still catches a lost core type or an undeclared file.

## Alternative

Keep the exact list and add each new type to it (`TYPES += ["item"]`). That loses, because Grimoire's CI runs against the published add-ons and the add-ons' CI runs against Grimoire's `main`, so every new sheet type needs a lockstep release across two repos.

## Consequences

* Good, because a new sheet type lands in community-add-ons without breaking Grimoire's CI, and Grimoire can ship coverage for it before the add-ons release does
* Good, because a missing core type, a pack file with no declared type, or a declared type with no file still fails
* Bad, because a sheet can now add a type that Grimoire's tests never look at beyond the generic checks, until someone adds type-specific coverage
* Bad, because the optional-type check skips against older add-ons, so in that state it says nothing

## More Information

- Requirements: SPEC-0002 (`docs/openspec/specs/pack-contract-content-types/spec.md`)
- Upstream change: jonstump/community-add-ons-sf PR #143 (`feature/138-converter-structured-feat-class-spell-and-item-dat`)
- Numbered ADR-0002 because ADR-0001 (wiki page history) is on the unmerged `docs/wiki-page-history` branch
