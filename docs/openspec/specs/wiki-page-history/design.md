# Design: Wiki Page History and Trash

## Context

Grimoire's campaign wiki stores each page as one `wiki_pages` row (`WikiPage` in `backend/models/campaigns.py`). `update_page` in `backend/routers/campaigns/wiki.py` overwrites `title` and `body` in place, and `delete_page` removes the row after lifting children, releasing map pins and rebuilding inbound link rows. Author-only pages autosave as typing pauses, so a mistake reaches the database within seconds. Nothing records prior content.

[ADR-0001](../../../adrs/ADR-0001-wiki-page-revisions-and-trash.md) decided the shape: full-snapshot revisions, autosave coalescing, readers view and author or GM restore, a trash purged after a configurable window (default 90 days), and restore-from-trash that brings back the page only. [SPEC-0001](spec.md) states the requirements. This document covers how they fit into the existing code.

Constraints from the codebase:

* Both SQLite and PostgreSQL are supported (`backend/models/dialect.py`); schema changes are Alembic migrations in `backend/migrations/versions/`.
* GM secrets (`||...||`) are stored inline in `body`. Players read through `strip_gm_secrets`; their saves pass through `escape_player_pipes` and `merge_gm_secrets`.
* `wiki_pages` has a unique constraint on `(campaign_id, slug)`, and `[[links]]` resolve by slug.
* Background maintenance follows `backend/session_purger.py`: a thread started from `main.py`, one worker holding a file lock, run at startup and daily.
* Admin settings are `AppSetting` key-value rows patched through `backend/routers/settings/core.py` (`SettingsPatch`).

## Goals / Non-Goals

### Goals
- Every title or body change to a page is recoverable.
- A deleted page is recoverable by its author for the trash window.
- History never shows a GM secret to a non-GM, including through a comparison.
- No new runtime dependency on either the backend or the frontend.

### Non-Goals
- Versioning page metadata (visibility, sharing, parent, icon, map, sort order).
- Undoing delete side effects (lifted children, released pins) on restore.
- History or trash tools in the MCP server; MCP only stops seeing trashed pages.
- Versioning wiki templates, map pins, or the legacy session-note tables.
- A revision cap or age-out for live pages.

## Decisions

### Revision table

**Choice**: A new `wiki_page_revisions` table: `id`, `page_id` (FK, indexed with `created_at`), `campaign_id` (indexed), `title`, `body` (Text), `author_id` (nullable FK to users, so a revision survives its author's account removal), `api_key_id` (nullable, copied from `CurrentUser.api_key_id`, which API-key and MCP requests both set; not a foreign key, so deleting a key keeps the record), `restored_from_id` (nullable, the revision a restore copied), `is_autosave`, `created_at` (first recorded), `updated_at` (last written, differs only for a coalesced autosave).
**Rationale**: One row is one restorable state, written with the same SQL on both dialects. `campaign_id` lets campaign deletion and purge remove revisions with one indexed delete.
**Alternatives considered**:
- Store revisions as JSON on the page row: unbounded row growth and no way to list metadata without loading every body.
- Diff chain or versioning library: rejected in ADR-0001.

### One choke point for recording

**Choice**: A helper, `record_revision(db, page, user, *, autosave)`, called after the page fields are set and before commit in `create_page`, `update_page`, the restore handler, and `rewrite_inbound_titles` (for each page whose body it rewrites). It compares the page's title and body with its latest revision and returns without writing when neither changed, then applies coalescing.
**Rationale**: Every caller already holds the page and the session inside the request's transaction, so the revision commits or rolls back with the page. Comparing against the latest revision, rather than tracking which request fields were sent, is what makes "metadata-only save records nothing" hold for every caller, including templates, imports and the MCP `create_wiki_page` tool, which all go through `create_page`.
**Alternatives considered**:
- SQLAlchemy `before_flush` event on `WikiPage`: catches every write automatically, but has no access to the acting user or the autosave flag, and fires on sort-order and parent changes that must not record revisions.

### Conflict guard on revision ids

**Choice**: `WikiPageUpdate` gains `base_revision_id`; the page summary returns `revision_id` (the latest revision). `update_page` requires `base_revision_id` or `base_body` whenever `title` or `body` is sent (422 otherwise), checks it against the latest revision under the same lock coalescing takes, and refuses a mismatch with the existing 412. Both create and update schemas set Pydantic `extra="forbid"`. The SPA's `usePageSaver` / `pageFields` send `base_revision_id` (replacing `base_body`) and update it from each response; `WikiView` already sends no title or body, so its icon, visibility and move calls are unaffected.
**Rationale**: The existing `base_body` guard is optional, so an API-key script or a future agent tool is one omitted argument away from last-write-wins, and versioning would then faithfully record an overwrite nobody intended. A revision id is cheaper than echoing up to a megabyte of body back, and it exists now. `base_body` stays accepted so the change does not strand clients that already send it.
**Alternatives considered**:
- Keep the guard optional: no breaking change, but no guarantee either; rejected.
- Revision ids only, dropping `base_body`: cleaner, but breaks clients that already do the right thing.

### Autosave coalescing

**Choice**: Inside `record_revision`, when `autosave` is true, lock and read the latest revision (`SELECT ... FOR UPDATE` on PostgreSQL; SQLite serialises writers already). If it is an autosave by the same user with `created_at` within 10 minutes, overwrite its title, body and `updated_at`; otherwise insert. Explicit saves always insert.
**Rationale**: Measuring the window from `created_at` rather than `updated_at` guarantees a new revision at least every 10 minutes of continuous typing, so a long session still has intermediate restore points. Requiring the latest revision to be an autosave means an explicit Save is never overwritten.
**Alternatives considered**:
- Window from `updated_at` (sliding): a continuous two-hour session would collapse into one revision.

### Secret handling in history

**Choice**: Revisions store the body exactly as the page stores it. The history endpoints pass every revision's title and body through the same player view (`strip_gm_secrets`) used to return pages, unless the caller is the campaign GM. Comparisons are computed server-side with Python's `difflib` over the texts the caller is allowed to see. A non-GM restore computes the caller's view of the revision and applies it with `merge_gm_secrets(current_body, view)`, the same as a save, skipping `escape_player_pipes` because a stored body's player pipes are already escaped.
**Rationale**: No second secret-handling path is introduced, and because the comparison is computed from stripped text, a change inside a secret produces no diff line for a player. Server-side diffing also avoids adding a diff library to the frontend.
**Alternatives considered**:
- Client-side diff: needs a new frontend dependency and the client would receive both texts anyway; no benefit.
- Restoring the raw revision for every restorer: would let a player author reinstate old GM secrets and delete current ones, which ADR-0001's permission choice exists to prevent.

### Trash as a column, with the slug freed

**Choice**: Add `deleted_at` (nullable DateTime, indexed) to `wiki_pages`. Trashing runs today's side effects, then sets `deleted_at` and rewrites `slug` to a reserved form (`~trash-{page id}`) that `slugify` can never produce, so the `(campaign_id, slug)` constraint no longer blocks a new page with the same title. Restore recomputes the slug from the title with `_ensure_unique_slug`, chooses the parent (former parent if live, else top level), clears `deleted_at`, and rebuilds the page's links and the link rows of pages whose unpinned `[[Title]]` now resolves to it. Delete Forever and the purge reuse the hard-delete path of today's `delete_page` minus the side effects already done at trash time.
**Rationale**: Keeping the row keeps the page id, so its revisions, shares and created-by survive without copying. Freeing the slug keeps link resolution and the "Title reused" scenario working without touching the unique constraint, which would need a partial index that SQLite and PostgreSQL express differently.
**Alternatives considered**:
- Partial unique index on `(campaign_id, slug) WHERE deleted_at IS NULL`: correct, but dialect-specific DDL and a constraint change on an existing table.
- Move trashed pages to a separate `wiki_pages_trash` table: no filter needed on live queries, but restore and purge must copy rows and every FK to the page (shares, revisions, hidden rows) must follow.

### Excluding trashed pages from reads

**Choice**: A `live_pages(db, campaign_id)` query helper (and a `WikiPage.is_live` expression) used by every read of `wiki_pages`; today that is about 35 query sites across `wiki.py`, `_wiki_helpers.py`, `_wiki_maps.py`, `wiki_pins.py`, `wiki_io.py`, `categories.py`, `gm_screen.py`, `_file_access.py`, `services/campaigns/map_copies.py`, `services/library_fs/rehome.py` and the MCP tools. A test enumerates `query(WikiPage)` / `select(WikiPage)` call sites and fails if a new one in the routers, services or MCP server does not go through the helper, except an allow-list (the trash routes, purge, migrations).
**Rationale**: The ADR names the missed filter as the main risk. A guard test makes the omission fail in CI rather than leak a page.
**Alternatives considered**:
- A global `do_orm_execute` criteria filter: invisible at call sites, and the trash, purge and restore code would need to opt out of it everywhere, which is easy to get wrong in the other direction.

### Purge worker

**Choice**: `backend/wiki_trash_purger.py`, modelled on `session_purger.py`: started in `main.py` startup, holds a file lock in the data directory for the process's life, runs once at startup and then every 24 hours, and stops on shutdown via a `threading.Event` checked between pages. Each pass reads the `wiki_trash_days` setting (default 90), selects expired trashed pages, and purges each in its own transaction, logging and continuing on failure.
**Rationale**: Reuses a lifecycle the codebase already trusts, and per-page transactions mean one bad page cannot block the rest or hold a long write lock on SQLite.

### Admin setting

**Choice**: `wiki_trash_days: Optional[int]` (1–3650) on `SettingsPatch`, stored as an `AppSetting` row, shown in the admin Settings page, read by the purge and by the trash list (to compute days remaining) and the delete confirmation.

### Baseline migration

**Choice**: The migration that creates `wiki_page_revisions` and adds `deleted_at` also inserts one non-autosave revision per existing page, with `author_id = created_by_id` and `created_at = updated_at`, in batches.
**Rationale**: Without it, a page's pre-upgrade content would be lost on its first edit after the upgrade.

### UI

**Choice**: A History button in the page view opens a side panel (revision list; selecting one shows it through `WikiMarkdown` with a Rendered / Changes toggle, where Changes shows the server comparison against current). Restore appears for author and GM only and opens a confirmation dialog. A Trash row at the bottom of the wiki page tree opens a list of the user's trashed pages in that campaign with days left, Restore and Delete Forever. `WikiBulkActionDialog` and the single delete confirmation say pages go to the trash for N days.

## Architecture

```mermaid
erDiagram
    CAMPAIGNS ||--o{ WIKI_PAGES : has
    WIKI_PAGES ||--o{ WIKI_PAGE_REVISIONS : "history of"
    USERS ||--o{ WIKI_PAGE_REVISIONS : authored
    WIKI_PAGES {
        string id PK
        string campaign_id FK
        string slug "~trash-{id} while trashed"
        text body
        datetime deleted_at "null = live"
    }
    WIKI_PAGE_REVISIONS {
        string id PK
        string page_id FK
        string campaign_id
        string title
        text body "stored with GM secrets"
        string author_id FK "nullable"
        string api_key_id "nullable, set for API key and MCP"
        string restored_from_id "nullable"
        bool is_autosave
        datetime created_at "first recorded"
        datetime updated_at "last written"
    }
```

```mermaid
sequenceDiagram
    participant UI as PageEditor / History panel
    participant API as wiki routes
    participant H as record_revision
    participant DB as Database
    UI->>API: PUT page (body, base_revision_id, autosave)
    API->>API: permission check
    API->>DB: latest revision (locked)
    alt base is not latest
        API-->>UI: 412, nothing written
    end
    API->>API: secret merge (unchanged)
    API->>H: record_revision(page, user, autosave)
    alt title and body unchanged
        H-->>API: nothing to record
    else autosave, same user, within 10 min of latest autosave
        H->>DB: overwrite latest revision
    else
        H->>DB: insert revision
    end
    API->>DB: commit page + revision together
    UI->>API: GET revisions/{id}/compare?against=current
    API->>API: strip secrets for non-GM, difflib
    API-->>UI: line ops
```

## Risks / Trade-offs

- **A read site misses the live filter and leaks a trashed page** → the `live_pages` helper plus the call-site guard test; trashed slugs use a reserved form so even a missed filter cannot resolve a `[[link]]` to a trashed page.
- **Storage growth on long, often-edited pages** → coalescing bounds autosave revisions to one per 10 minutes of editing; keep-all is a deliberate deferral, and a cap can be added later without a schema change.
- **Requiring a base breaks API-key scripts that omit it, and strict payloads break clients that send extra fields** → call both out in `CHANGELOG.md` and `docs/api.md`; the error says which field is missing or unknown. Check the SPA's own payloads against the strict schema in the frontend tests before release.
- **Coalescing race between two tabs autosaving the same page** → the latest-revision read is locked inside the write transaction; SQLite's single writer serialises it already.
- **Baseline migration time on large installs** → batched inserts; one revision per page is a single pass over `wiki_pages`.
- **Restore-from-trash surprises users who expect children back** → the trash list and restore confirmation say that child pages stayed where they were moved.
- **Comparison cost on very large pages** → bounded by `WIKI_BODY_MAX_LENGTH`; `difflib` on line lists is fast at that size.

## Migration Plan

1. Alembic migration: create `wiki_page_revisions`, add `wiki_pages.deleted_at` with an index, insert baseline revisions. Downgrade drops the table and column, permanently deleting any trashed pages first.
2. Ship the backend (revision recording, history and trash routes, live filter, purge worker, setting) and the UI together; the delete route switches to trash in the same release.
3. Note in `CHANGELOG.md` the breaking API changes (a base is required on title or body updates; unknown fields are rejected) and, there and in `docs/campaigns.md`, that delete now goes to a trash for 90 days by default. Document the admin setting in `docs/settings.md` and the new fields in `docs/api.md`.

Rollback before any trash has been purged is lossless for live pages; pages in the trash at downgrade time are deleted.

## Open Questions

- Should the GM be able to see and restore trashed pages authored by players who have left the campaign? Today only the author can, which strands those pages until purge.
- Should the History panel group consecutive revisions by the same author for readability, or list each one?
