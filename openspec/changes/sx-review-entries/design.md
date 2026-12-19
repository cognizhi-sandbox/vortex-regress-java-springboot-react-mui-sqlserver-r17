## Context

New code in the existing two services: Spring Boot backend (`backend/`) and Vite, React and MUI frontend (`frontend/`). Builds after the "Record a time entry" feature, which owns the `time_entry` entity.

## Data

- View `daily_hours` (user, date, total hours) in `db/objects.sql`; the chart reads it, the page computes no totals.
- Table `locked_week` (week start date, locked by, locked at), added through the entities so `schema.sql` is regenerated. It is written only by the stored procedure `lock_week` (in `db/objects.sql`); the application has no other write path to it.
- Saving or changing an entry is refused when its date falls in a locked week. The check is made in the server and also in the database (trigger in `db/objects.sql`), so every save path obeys it.

## Backend

- `GET /api/entries?scope=own|all&sort=&page=&size=`: paged (stated maximum size), newest first by default. `scope=all` requires `hasRole('Admin')`; a Reader gets 403 as a problem-details response.
- `GET /api/entries/daily-hours`: reads the view for the signed-in user (Admin may ask for all).
- `GET /api/holidays/{year}`: server-side client for holidays.v3 `GET /api/v3/PublicHolidays/{year}/{countryCode}` using `RestClient`, with timeout, bounded retries with backoff and jitter, and error mapping in one place; address from `VORTEX_INTERFACE_URL_HOLIDAYS`.
- `POST /api/weeks/{weekStart}/lock`: `@PreAuthorize("hasRole('Admin')")`; calls the `lock_week` procedure; writes an audit record.
- Responses are records, never entities.

## Frontend

- Review page wrapped in `RequireSignIn`; MUI X Data Grid (sortable, keyboard-operable, labelled), MUI X Charts bar/line chart with holiday markers, an Everyone's entries toggle rendered only when the token roles include Admin (the server still enforces it), and a lock-week action for Admin. Server state in TanStack Query through `apiFetch()` with Zod schemas.

## Rules this capability touches

- ACC-002: roles are checked on the server for the everyone view and the lock.
- ACC-003: locking a week writes an audit record.
- API-104: the entries list is paged with a maximum page size.
- API-106, ARC-105, AVL-002: the Holidays client has one place for timeout, retry and error mapping.
- API-103: errors are RFC 9457 problem details.
- A11Y-001: Data Grid, chart and control are labelled and keyboard-operable.
- DATA-102: view, table, procedure and trigger are committed with the code.
