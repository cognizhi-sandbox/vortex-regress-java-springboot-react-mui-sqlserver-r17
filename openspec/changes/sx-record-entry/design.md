## Components

- Backend `backend/`: `entry` package with `TimeEntry` entity, `TimeEntryRepository`, `TimeEntryController` (`POST /api/entries`, `@PreAuthorize("hasAnyRole('Admin','Reader')")`), request record validated with Jakarta Bean Validation, answers a `TimeEntryView` record. Errors map to RFC 9457 problem details.
- Frontend `frontend/`: `RecordEntryPage` under `RequireSignIn`, MUI `TextField`s labelled Date, Hours, Note and a Save button; React Hook Form with a Zod schema (hours > 0 and <= 24, date not after today); posts through `apiFetch()` with TanStack Query.
- Sign-in: Spring Security resource server with JWT; roles from the `roles` claim; a token with neither Admin nor Reader is refused (403). No anonymous access.

## Data

- Table `time_entry` (id, user, entry_date, hours, note, created_at); no delete path in code or grants. Schema via entities and `db/schema.sql`.
- Note tidying in the database: an INSTEAD OF / AFTER INSERT and UPDATE trigger in `db/objects.sql` trims both ends and collapses runs of spaces, so every save path stores the same value.
- Locked-week check: the server and a database trigger refuse insert or update of an entry whose date falls in a row of `locked_week` (table owned by the next feature, created here as the schema dependency), for every role.

## Interfaces

- notification.v1: `NotificationClient` using `RestClient`, address from `VORTEX_INTERFACE_URL_NOTIFICATION_V1`, `POST /v1/notifications` after a successful save, with a timeout and bounded retry in one place; a notification failure does not undo the saved entry.
- Observability: Actuator liveness/readiness, Micrometer `Counter` `entries.saved` at `/actuator/prometheus`, one SLF4J log line per save.
- Latency: save path does one insert and one short outbound call with a timeout well under one second.

## Rules this capability touches

ACC-001/ACC-002 (sign-in and server-side role checks), API-103 (problem details), API-106 and ARC-105 (one client with timeout and retry), AVL-002 (time limits), AVL-004 (health), A11Y-001 (labelled, keyboard-operable form), DATA-102 (versioned schema). The design meets each as described above. ACC-003 (audit record of who, what, when) is met by the stored user and created_at on each entry.
