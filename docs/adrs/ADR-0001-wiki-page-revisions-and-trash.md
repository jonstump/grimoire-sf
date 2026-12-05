---
# status: one of proposed | accepted | deprecated | superseded (enum enforced by /sdd:status)
status: proposed
date: 2026-12-05
decision-makers: [Jon Stump]
---

# ADR-0001: Keep wiki page history as full-snapshot revisions, and send deleted pages to a trash

## Context and Problem Statement

A campaign's wiki is its notebook: every page is one `wiki_pages` row whose markdown `body` is overwritten in place on each save (`update_page` in `backend/routers/campaigns/wiki.py`), and `delete_page` removes the row outright. Nothing records what a page used to say, so an accidental delete, a bad paste or an unwanted edit from another member cannot be undone. Since author-only pages now autosave as typing pauses (commit 65b48c45), a mistake is also written to the database within seconds. How should Grimoire keep the history of a wiki page so that edits can be reverted and deleted pages recovered?

## Decision Drivers

* Recover from the two accidents users actually hit: a deleted page, and an edit that needs reverting.
* Work identically on both supported databases, SQLite and PostgreSQL (`backend/models/dialect.py`).
* Never expose the GM's `||secrets||` to players. Players already read bodies through `strip_gm_secrets`, and their saves are merged with `merge_gm_secrets`; history must keep that guarantee.
* Autosave must not flood the history with a revision every few seconds.
* Each revision must be restorable on its own, without depending on the integrity of every row before it.
* Stay small: no new dependency and no versioning of tables that do not need it.

## Considered Options

* Full-snapshot revisions table (`wiki_page_revisions`)
* Diff chain (store a patch against the previous revision)
* Generic versioning library (e.g. SQLAlchemy-Continuum)

Deletion is decided alongside: soft delete into a trash with a timed purge, versus keeping the hard delete and letting revisions outlive the page.

## Decision Outcome

Chosen option: "Full-snapshot revisions table", with deleted pages moved to a trash that is purged after a configurable window (default 90 days), because a snapshot is the simplest record that is restorable on its own, behaves the same on both databases, and keeps all secret handling in the code paths that already own it. Wiki text is small, so the extra disk a snapshot costs over a diff is not worth the fragility a diff chain brings.

The decision in detail:

1. **What is versioned.** Wiki pages (`WikiPage`) of every `page_type` (note, session, map). A revision snapshots the page's `title` and full stored `body`, secrets included, plus who made it, when, the API key it came through (null for a signed-in session; MCP calls carry their key too, so agent edits are attributable), and, for a restore, the revision it restored. Visibility, sharing, parent, icon and map choice are not versioned; templates are out of scope.
2. **When a revision is written.** On create, on every save that changes the title or body, on restore, and on the bodies `rewrite_inbound_titles` changes when another page is renamed (attributed to the user who renamed it). A save that changes neither field writes nothing.
3. **Autosave coalescing.** An autosave by the same user within about 10 minutes of the page's latest revision overwrites that revision instead of adding one. An explicit Save always starts a new revision, so the last state before each Save is always kept.
4. **Retention.** All revisions of a live page are kept. A cap can be added later if storage becomes a problem.
5. **Who sees and restores history.** Anyone who can read a page can list and view its revisions; non-GMs receive each revision through `strip_gm_secrets`, exactly as they receive the page. Only the page's author and the campaign GM can restore a revision, so a player can never roll back secrets the GM added later. A restore writes a new revision; history is never rewritten.
6. **Trash.** Deleting a page sets `deleted_at` instead of removing the row. A trashed page leaves every list, search, link resolution, MCP tool and export. Today's delete side effects still happen at trash time: children are lifted to the page's parent, pins pointing at it are released, and inbound link rows are rebuilt. Only the author, who alone may delete today, can see their trash and restore from it.
7. **Restore from trash.** Restores the page only: it returns under its old parent if that page is still live, otherwise at the top level, and links are re-resolved. Lifted children and released pins stay where they are. If a live page has taken its slug meanwhile, the restored page gets a unique slug the same way a create does.
8. **Edit conflicts.** The existing optional `base_body` guard (412 when the page no longer matches) becomes mandatory: any update that sends a title or body MUST also send the revision it was based on (`base_revision_id`) or `base_body`, and the page update payload rejects unknown fields. Two editors who read the same page can no longer silently overwrite each other, and history never records a write the author did not intend over someone else's.
9. **Purge.** A scheduled job hard-deletes trashed pages, and their revisions, once `deleted_at` is older than the configured window (default 90 days). Deleting a campaign still deletes all of its pages and revisions immediately.

### Consequences

* Good, because both accidents become recoverable: an edit by restoring a revision, a delete by restoring from the trash for 90 days.
* Good, because each revision stands alone, so a restore is a copy of one row and one damaged row loses only itself.
* Good, because the secret rules stay in one place: revisions are stored like pages and read through the same stripping, so no second secret-handling path is introduced.
* Good, because one plain table and one nullable column behave the same on SQLite and PostgreSQL, through an ordinary Alembic migration.
* Bad, because a snapshot duplicates the whole body on every revision; a long page edited many times costs far more disk than its diffs would.
* Bad, because "deleted" now has two meanings, so every query over `wiki_pages` must exclude trashed rows. A missed filter leaks a trashed page into a list, a link or an MCP answer, and the existing queries are spread across the wiki routers, helpers, map code and the MCP server.
* Bad, because restore from trash is not a full undo: children lifted and pins released at trash time are not put back.
* Bad, because coalescing means intermediate autosaved states within the window are not individually recoverable.
* Bad, because requiring a base on title and body updates is a breaking change for API-key scripts that omit it, and rejecting unknown fields breaks any client that sends extras.
* Neutral, because keeping every revision forever is a deliberate deferral; a large, long-running campaign may eventually need a cap.

### Confirmation

* Backend tests cover: a revision on create and on each Save; autosaves coalescing within the window and starting a new revision after it; a player listing history receives no secrets; a player's restore is refused and the author's and GM's succeed; restore writes a new revision; a trashed page is absent from list, search, link resolution and the MCP tools; restore-from-trash parent and slug fallbacks; the purge job removes only pages past the window.
* Backend tests cover the conflict guard: a stale base gets 412 with the page unchanged and no revision written; of two saves from the same base exactly one succeeds; a title or body update with no base gets 422; an unknown field gets 422; an API-key or MCP edit records its key on the revision.
* A migration test runs the new revision table and `deleted_at` column on both SQLite and PostgreSQL.
* Code that reads or writes revisions or the trash carries a `Governing: ADR-0001` comment, so `/sdd:check` can trace it.

## Pros and Cons of the Options

### Full-snapshot revisions table

A new `wiki_page_revisions` table (page id, campaign id, title, body, author, created_at, whether it was an autosave), written by the same request that changes the page.

* Good, because any revision can be shown or restored by reading a single row.
* Good, because it is plain SQL on both databases, with no new dependency.
* Good, because it sits next to the existing write path in `update_page`, so the existing GM-secret merge has already run on the body being snapshotted.
* Good, because showing a diff between two revisions is still possible, computed at read time.
* Bad, because storage grows with page size times edit count rather than with the size of the changes.

### Diff chain

Store the first body in full and a patch against the previous revision for each later one, possibly with periodic full checkpoints.

* Good, because storage is proportional to what changed, which suits long pages with small edits.
* Bad, because showing or restoring an old revision means replaying patches, and one corrupt or missing patch breaks every revision after it unless checkpoints are added, which brings back much of the snapshot cost.
* Bad, because patches over a body containing GM secrets must be applied before secrets can be stripped, which makes listing history for players more expensive and harder to reason about.
* Bad, because it needs a patch format and library, plus checkpoint logic, that the codebase does not have today.

### Generic versioning library (SQLAlchemy-Continuum or similar)

Declare `WikiPage` versioned and let the library maintain a shadow `_version` table and transaction log automatically.

* Good, because history is captured for every write path without touching each handler.
* Good, because more models could be versioned later with little extra work.
* Bad, because it adds a dependency that hooks into the session's flush, and its behaviour across the two dialects and Alembic migrations would have to be proven.
* Bad, because it versions every column on every flush, including sort order and link-driven updates, which is noise for a notebook and cannot coalesce autosaves without fighting the library.
* Bad, because the decisions that matter here (secret stripping, who may restore, coalescing) are domain rules the library cannot express, so most of the code would still be ours.

### Deletion: trash with timed purge, versus revisions outliving a hard delete

* Trash, chosen: good, because the page, its revisions and its place are all intact until purge, and a user sees and restores it in one step; bad, because every `wiki_pages` query must learn to exclude trashed rows.
* Revisions outliving the page: good, because existing queries are untouched; bad, because recovery means recreating a new page from text, losing its id, links, pins, sharing and position, and the revisions are orphaned rows with no page to authorise access against.

## Architecture Diagram

```mermaid
flowchart TD
    subgraph Save["update_page / create_page"]
        S1[Save or autosave] --> S2{title or body changed?}
        S2 -- no --> S9[No revision]
        S2 -- yes --> S3{autosave by same user within ~10 min of latest revision?}
        S3 -- yes --> S4[Overwrite latest revision]
        S3 -- no --> S5[Insert new revision]
    end

    subgraph History["History"]
        H1[Reader lists revisions] --> H2{caller is GM?}
        H2 -- yes --> H3[Full body]
        H2 -- no --> H4[strip_gm_secrets body]
        R1[Author or GM restores revision] --> S5
    end

    subgraph Trash["delete_page"]
        D1[Author deletes] --> D2[Lift children, release pins, rebuild inbound links]
        D2 --> D3[Set deleted_at]
        D3 --> D4{Restored within window?}
        D4 -- yes --> D5[Clear deleted_at, old parent or top level, unique slug, re-resolve links]
        D4 -- no, default 90 days --> D6[Purge job hard-deletes page and revisions]
    end
```

## More Information

### Clarification log

**Round 1**

* Q1 Storage: full snapshots, a diff chain, or a versioning library? Answer: full-snapshot table.
* Q2 Deletion: trash with 30-day purge, trash kept forever, or revisions outliving a hard delete? Answer: trash with purge, with the window configurable and defaulting to 90 days.
* Q3 Autosave: coalesce per editing session, only explicit saves, or every write? Answer: coalesce (same user, about 10 minutes; an explicit Save always starts a new revision).
* Q4 Permissions: readers view and author plus GM restore, editors view and restore, or author and GM only? Answer: readers view with secrets stripped; author and GM restore.

**Round 2**

* Q5 Retention for live pages: keep all, cap per page, or age out? Answer: keep all.
* Q6 Restore from trash: page only, or also undo the lifted children and released pins? Answer: page only.

**Round 3** (after review of the ADR against suggestions from another agent session on agent-driven wiki editing)

* Q7 Adopt: record the API key on each revision, link a restore to the revision it restored, reject unknown fields on page update. Not adopted now: a rule for future MCP edit tools.
* Q8 Conflict guard: add `base_revision_id` and require it or `base_body` whenever title or body is sent.

Defaults taken without a question: versioning covers `title` and `body` of all wiki pages and no other fields; link rewrites caused by renaming another page create revisions on the affected pages.

### Related code

* `backend/models/campaigns.py`: `WikiPage`
* `backend/routers/campaigns/wiki.py`: `create_page`, `update_page`, `delete_page`
* `backend/routers/campaigns/_wiki_helpers.py`: `rewrite_inbound_titles`
* `backend/mcp_server/tools/campaigns.py`: wiki tools, which must exclude trashed pages
* `backend/scheduler.py`: home for the purge job

No ADRs existed in this repository before this one, so it declares no graph edges.
