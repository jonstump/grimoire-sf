---
status: draft
date: 2026-12-05
implements: [ADR-0001]
---

# SPEC-0001: Wiki Page History and Trash

## Graph Edges

- **Implements:** [ADR-0001](../../../adrs/ADR-0001-wiki-page-revisions-and-trash.md) — keep wiki page history as full-snapshot revisions, and send deleted pages to a trash

## Overview

Campaign wiki pages are overwritten in place on every save and removed outright on delete, so a mistaken edit or delete cannot be undone. This capability records each page's title and body as revisions, lets readers browse and compare them, lets the page's author and the campaign GM restore one, and turns delete into a move to a per-author trash that is purged after a configurable window. It realizes ADR-0001; the decisions recorded there (snapshot storage, autosave coalescing, permissions, trash behaviour) are not reopened here.

## Requirements

### Requirement: Revision Recording

The system MUST record a revision, a full snapshot of a wiki page's `title` and stored `body` (GM secrets included), together with the acting user, the API key the request authenticated with (null for a signed-in session; MCP requests carry their key), a timestamp and whether the write was an autosave. A revision MUST be recorded when a page is created, when a save changes its title or body, when a revision is restored, and when renaming another page rewrites the page's body. A save that changes neither the title nor the body MUST NOT record a revision. Changes to other page fields (visibility, sharing, parent, icon, map choice, sort order) MUST NOT record a revision. Revisions MUST apply to every page type (note, session, map). The revision MUST be written in the same database transaction as the page change it records.

#### Scenario: Explicit save records a revision

- **WHEN** a user saves a page with a changed body
- **THEN** a new revision holding the new title and body, the user and the save time is recorded, marked as not an autosave

#### Scenario: Metadata-only save records nothing

- **WHEN** the author changes only a page's icon and saves
- **THEN** no revision is recorded

#### Scenario: Rename rewrites inbound links

- **WHEN** a user renames page A and page B's body is rewritten to follow the new title
- **THEN** a revision of page B is recorded, attributed to the user who renamed page A

#### Scenario: Page creation

- **WHEN** a page is created, by the editor, a template, an import or an MCP tool
- **THEN** its first revision is recorded with the page's initial title and body

### Requirement: Autosave Coalescing

An autosave MUST overwrite the page's latest revision, instead of recording a new one, when that latest revision is itself an autosave by the same user and was first recorded less than 10 minutes earlier. In every other case an autosave MUST record a new revision. An explicit save MUST always record a new revision. Overwriting MUST keep the revision's original first-recorded time and update its last-written time.

#### Scenario: Typing pauses within the window

- **WHEN** a user's page autosaves at 12:00, 12:03 and 12:08
- **THEN** one revision exists for those writes, first recorded at 12:00 and holding the 12:08 content

#### Scenario: Window elapses

- **WHEN** a user's page autosaves at 12:00 and again at 12:11
- **THEN** two revisions exist

#### Scenario: Explicit save closes the burst

- **WHEN** a user's page autosaves at 12:00, the user presses Save at 12:02, and the page autosaves at 12:04
- **THEN** three revisions exist: the 12:00 autosave, the 12:02 save, and a new autosave revision at 12:04

### Requirement: Edit Conflict Guard

A page update that sends `title` or `body` MUST also send the state it was based on, as `base_revision_id` (the latest revision id the caller read) or `base_body` (the existing guard). An update that sends neither MUST be refused with 422. When the base no longer matches (the page's latest revision is not `base_revision_id`, or the page body does not read as `base_body` to the caller), the update MUST be refused with 412, the page MUST be unchanged and no revision MUST be recorded. An autosave that coalesces into its own latest revision MUST be accepted with that revision's id as its base. Updates that send neither title nor body (icon, visibility, parent, sharing, map) MUST NOT require a base. The SPA MUST send `base_revision_id` on every title or body write.

#### Scenario: Stale base

- **WHEN** a user saves with `base_revision_id` R1 and the page's latest revision is R2
- **THEN** the response is 412, the page is unchanged and no revision is recorded

#### Scenario: Two editors

- **WHEN** two sessions read a page at R1 and both save a new body with base R1
- **THEN** exactly one save succeeds and the other receives 412

#### Scenario: Missing base

- **WHEN** an API-key client sends a body with neither `base_revision_id` nor `base_body`
- **THEN** the response is 422 and the page is unchanged

#### Scenario: Metadata without base

- **WHEN** the author changes only the page's icon without a base
- **THEN** the update succeeds

### Requirement: Strict Page Update Payload

The page create and update payloads MUST reject unknown fields with 422, so a misspelled field is never silently ignored. An absent `body` MUST leave the stored body unchanged and MUST NOT blank it.

#### Scenario: Misspelled field

- **WHEN** a client sends `{"bdy": "new text", "base_revision_id": "..."}`
- **THEN** the response is 422 naming the unknown field, and the page is unchanged

#### Scenario: Body omitted

- **WHEN** a client updates only the title
- **THEN** the stored body is unchanged

### Requirement: Revision Retention

The system MUST keep every revision of a page that is not in the trash. Revisions of a page MUST be deleted only when the page itself is permanently deleted (by purge, by Delete Forever, or by deleting its campaign).

#### Scenario: Old revisions survive

- **WHEN** a page not in the trash has revisions older than the trash window
- **THEN** those revisions remain available

### Requirement: Revision History Access

Any user who can view a page MUST be able to list its revisions and read any one of them. A list entry MUST show the revision's author, first-recorded time, last-written time, whether it is an autosave, whether it was made through an API key (with the key's name when the caller owns the key), and, for a restore, which revision it restored. Every page returned by the wiki API MUST include the id of its latest revision. For a caller who is not the campaign GM, every revision title and body MUST be returned with GM secrets stripped, exactly as the page itself is returned to that caller. A user who cannot view the page MUST receive the same not-found response as for the page itself. Revisions of a page in the trash MUST NOT be reachable through the history endpoints.

#### Scenario: Player reads a revision

- **WHEN** a player who can view a page reads a revision whose body contains `||the duke is the vampire||`
- **THEN** the returned body does not contain that secret

#### Scenario: GM reads a revision

- **WHEN** the campaign GM reads the same revision
- **THEN** the body is returned with the secret intact

#### Scenario: No access

- **WHEN** a member who cannot view a GM-only page requests its revisions
- **THEN** the response is 404

### Requirement: Revision Comparison

The system MUST provide a line-based comparison between any revision and either another revision of the same page or the page's current version. The comparison MUST be computed from the same secret-stripped texts the caller would receive, so it never reveals GM secrets to a non-GM.

#### Scenario: Compare with current

- **WHEN** a reader compares a revision with the current page
- **THEN** the response lists the lines added, removed and unchanged between them

#### Scenario: Secret edits invisible to players

- **WHEN** the only difference between two revisions is inside a GM secret and a player compares them
- **THEN** the comparison shows no changed lines

### Requirement: Revision Restore

Only the page's author and the campaign GM MUST be able to restore a revision; every other user MUST receive 403. A restore MUST set the page's title and body from the revision and record a new, non-autosave revision that references the restored revision; it MUST NOT delete or alter existing revisions. When the restoring user is not the campaign GM, the restore MUST be applied as if that user had saved the revision's text as they see it: the GM's current secrets in the page MUST be preserved and the revision's secrets MUST NOT be reinstated. A restore MUST re-resolve the page's links and apply the same title-uniqueness and inbound-link rewriting as a save. Restore MUST be refused on an archived campaign, as other writes are.

#### Scenario: GM restores

- **WHEN** the GM restores a revision from last week
- **THEN** the page's title and body equal that revision's, and a new revision records the restore and names the revision it restored

#### Scenario: Player author restores

- **WHEN** a player restores an old revision of their own page, and the GM has since added a secret to it
- **THEN** the page shows the old text and still contains the GM's current secret

#### Scenario: Non-author editor

- **WHEN** a member with write access who is neither the author nor the GM attempts a restore
- **THEN** the response is 403 and the page is unchanged

### Requirement: Trash on Delete

Deleting a page MUST move it to the trash by recording when it was deleted, instead of removing the row. Every delete path, single and bulk, MUST trash rather than remove. The side effects delete has today MUST still occur at trash time: child pages are lifted to the trashed page's parent, map pins pointing at it are released, and the link rows of pages that linked to it are rebuilt. A trashed page MUST free its slug so a new page can take the same title. A trashed page MUST be excluded from page lists, search, title lookup, link resolution, map pins, the GM screen, exports, MCP tools and resources, and every other read of the campaign's pages. Only the page's author MAY trash it, as only the author may delete it today.

#### Scenario: Trashed page disappears

- **WHEN** an author deletes a page
- **THEN** the page no longer appears in the page tree, in search, or as the target of `[[links]]`, and its children sit under its former parent

#### Scenario: Title reused

- **WHEN** a page titled "Baron Vex" is in the trash and a user creates a new page titled "Baron Vex"
- **THEN** the new page gets the slug `baron-vex` and `[[Baron Vex]]` resolves to it

#### Scenario: MCP cannot see trash

- **WHEN** an MCP client lists or reads campaign wiki pages
- **THEN** no trashed page is returned

### Requirement: Trash View and Restore

Each user MUST be able to list the pages they authored that are in a campaign's trash, with each page's title, deletion time and the days remaining before purge. The author MUST be able to restore a trashed page. Restoring MUST place the page under its former parent if that parent exists and is not trashed, and at the top level otherwise. Restoring MUST give the page the slug derived from its title, made unique against the campaign's live pages, and MUST re-resolve its links and the links of pages that reference its title. Children lifted and pins released at trash time MUST NOT be moved back. The author MUST also be able to permanently delete a trashed page (Delete Forever), which removes it and its revisions immediately. Restore and Delete Forever MUST be refused on an archived campaign.

#### Scenario: Restore under surviving parent

- **WHEN** an author restores a page whose former parent is still live
- **THEN** the page reappears under that parent with its revisions intact

#### Scenario: Restore when the title is taken

- **WHEN** an author restores "Baron Vex" while another live page has that slug
- **THEN** the restored page gets the slug `baron-vex-2` and the existing page is unaffected

#### Scenario: Another user's trash

- **WHEN** a user lists the trash
- **THEN** only pages they authored are shown

### Requirement: Trash Purge

A trashed page whose deletion time is older than the trash window MUST be permanently deleted, together with its revisions, by a background job that runs at startup and then daily. The trash window MUST be an admin setting stored with the application's other settings, defaulting to 90 days, accepting whole days from 1 to 3650. Exactly one worker process SHOULD run the purge at a time. Deleting a campaign MUST delete its pages and revisions immediately, trashed or not.

#### Scenario: Past the window

- **WHEN** the purge runs and a page was trashed 91 days ago with the window at 90
- **THEN** the page and its revisions are removed

#### Scenario: Window shortened

- **WHEN** an admin changes the window from 90 to 30 days
- **THEN** the next purge removes pages trashed more than 30 days ago

### Requirement: Existing Pages Baseline

When the capability is deployed, every existing page MUST receive one baseline revision of its current title and body, attributed to its creator and timed at its last update, so the first edit after deployment is revertible.

#### Scenario: First edit after upgrade

- **WHEN** a page that existed before the upgrade is edited for the first time
- **THEN** its history shows the pre-edit baseline and the new revision, and the baseline can be restored

### Requirement: History and Trash UI

The page view MUST offer a History panel listing the page's revisions newest first, showing author, time and an autosave marker. Selecting a revision MUST show it rendered as the page would render, and offer a comparison with the current version showing added and removed lines. A Restore action MUST be shown only to the page's author and the campaign GM, and MUST ask for confirmation. The wiki's page tree MUST end with a Trash entry that lists the user's trashed pages in that campaign with days remaining, a Restore action and a Delete Forever action; Delete Forever MUST ask for confirmation stating it cannot be undone. The delete confirmation, including the bulk action dialog, MUST say that pages go to the trash and for how long.

#### Scenario: Restore from history

- **WHEN** the author opens History, selects a revision and confirms Restore
- **THEN** the page shows the restored content and the History panel shows the new revision at the top

#### Scenario: Reader without restore rights

- **WHEN** a group member who is not the author or GM opens History
- **THEN** revisions and comparisons are shown and no Restore action is offered

#### Scenario: Delete wording

- **WHEN** an author deletes a page
- **THEN** the confirmation says the page will be kept in the trash for the configured number of days

### Requirement: Error Handling Standards

All error-producing operations MUST follow structured error handling:

- Errors MUST be wrapped with contextual information at each layer boundary (e.g., "failed to purge trashed wiki page {id}: database delete failed")
- Domain-specific failure modes callers need to distinguish (revision not found, not authorised to restore, page in trash, campaign archived) MUST map to distinct, documented HTTP responses
- Silent error swallowing MUST NOT occur — every error MUST be either returned to the caller, logged with sufficient context, or explicitly handled with a documented reason for suppression; a purge failure on one page MUST be logged and MUST NOT stop the purge of the others
- Structured logging MUST be used for error reporting (key-value pairs, not string interpolation)

#### Scenario: One purge failure

- **WHEN** the purge fails to delete one trashed page
- **THEN** the failure is logged with the page and campaign ids, and the remaining expired pages are still purged

### Requirement: Database Operation Standards

All database operations MUST follow structured data access patterns:

- Transactions MUST be used for multi-step mutations that require atomicity: a page write and its revision, a trash with its side effects, a restore with its link rebuild, and a purge of one page with its revisions
- Connection lifecycle MUST be explicitly managed — sessions opened by the purge job MUST be closed after each pass, with timeouts configured
- Query parameters MUST use parameterized queries — string interpolation in queries MUST NOT occur
- The schema change MUST be an Alembic migration that runs on both SQLite and PostgreSQL

#### Scenario: Revision write fails

- **WHEN** recording the revision for a save fails
- **THEN** the page change is rolled back and the save returns an error

### Requirement: Concurrency Safety

The purge job runs as a background worker and MUST follow safe concurrency patterns:

- Cancellation MUST propagate: the purge worker MUST observe the application's shutdown signal between pages and exit promptly
- Worker lifecycle MUST be explicitly managed — the purge worker MUST have a clean start at application startup and a graceful stop at shutdown, following the existing session purge worker
- Race safety MUST be ensured — concurrent autosaves of the same page MUST NOT produce two coalesced revisions or lose a write; shared state between workers MUST be coordinated through the database or a process lock, not in-memory globals
- Concurrency tests for coalescing and the purge lock MUST run in CI

#### Scenario: Shutdown during purge

- **WHEN** the application shuts down while a purge pass is running
- **THEN** the worker stops after the current page's transaction and the shutdown completes

## Security Requirements

This capability adds authenticated HTTP endpoints under the existing campaign API. Endpoints:

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | /api/campaigns/{campaign_id}/wiki/{page_id}/revisions | Required | List a page's revisions (viewers) |
| GET | /api/campaigns/{campaign_id}/wiki/{page_id}/revisions/{revision_id} | Required | Read one revision (viewers, secrets stripped for non-GMs) |
| GET | /api/campaigns/{campaign_id}/wiki/{page_id}/revisions/{revision_id}/compare | Required | Line comparison with `?against=current` or another revision id (viewers) |
| POST | /api/campaigns/{campaign_id}/wiki/{page_id}/revisions/{revision_id}/restore | Required | Restore a revision (author or GM) |
| GET | /api/campaigns/{campaign_id}/wiki/trash | Required | List the caller's trashed pages |
| POST | /api/campaigns/{campaign_id}/wiki/trash/{page_id}/restore | Required | Restore a trashed page (author) |
| DELETE | /api/campaigns/{campaign_id}/wiki/trash/{page_id} | Required | Delete Forever (author) |

The existing `DELETE /api/campaigns/{campaign_id}/wiki/{page_id}` changes meaning to trash; its auth is unchanged. The existing `PUT /api/campaigns/{campaign_id}/wiki/{page_id}` gains the conflict guard and strict payload above; its auth is unchanged. The trash window is set through the existing admin settings endpoint, which requires an admin.

- **Authentication**: Every endpoint above MUST require an authenticated user through the existing `get_current_user` dependency, and API keys MUST be subject to their existing permission model (`backend/api_keys.py`: the routes carry the campaigns tag, so GET needs Read and restore and Delete Forever need Write). Authorization MUST reuse the existing page view check for history reads, author-or-GM for revision restore, and author-only for trash operations. No endpoint is public.
- **Rate limiting**: No new limit. The application limits authentication routes only (`docs/security.md` § "Auth rate limiting"); these routes are authenticated campaign routes like the rest of the wiki API. The compare endpoint MUST bound its work by refusing comparisons where either text exceeds the page body cap the wiki already enforces (`WIKI_BODY_MAX_LENGTH`, 1,000,000 characters).
- **Security headers**: Per `docs/security.md` § "Security headers" — every response already carries the application CSP, `X-Content-Type-Options`, `X-Frame-Options` and `Referrer-Policy`. No deviation in this capability.
- **Request body size limits**: The new POST and DELETE routes take no request body; any body sent MUST be ignored. `base_body` keeps the existing `WIKI_BODY_MAX_LENGTH` cap. The admin setting is a single bounded integer (1–3650).
- **CSRF protection**: Per the existing auth design (`backend/auth.py`, `get_current_user`) — the session cookie is accepted only on read methods, and every write needs the `Authorization` header the SPA adds. Restore and Delete Forever are writes and inherit this. No deviation.
- **Redirect validation**: None of these endpoints redirect. The UI navigates only to in-app wiki routes built from page ids, never to URLs taken from revision content.

## Accessibility Requirements

This spec involves user-facing UI. The following are MANDATORY for every UI component this spec produces, per WCAG 2.1 AA:

- **WCAG 2.1 AA compliance** — the minimum conformance target
- **ARIA landmarks** — `role="banner"`, `role="navigation"`, `role="main"`, `role="contentinfo"` on page-structure elements
- **`aria-label` on icon-only controls** — every button or link with no visible text label
- **`aria-live` regions for dynamic content** — `polite` for routine updates, `assertive` for critical status changes (HTMX swaps, auto-refresh panels, real-time status)
- **Keyboard navigation** — logical tab order, Enter/Space activation, Escape to dismiss, arrow keys within composite widgets
- **Focus management in modals and dialogs** — trap focus while open, move focus to the first focusable element on open, return it to the trigger on close

The full checklist behind each line is the SDD plugin's `references/accessibility-requirements.md`; this section is the normative summary and is not expanded inline.
