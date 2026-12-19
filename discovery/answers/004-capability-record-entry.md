# Answer 4: Record a time entry

**Question.** Record a time entry: a signed-in user (Reader or Admin) enters Date, Hours and Note and presses Save. The browser and the server both check hours > 0 and <= 24 and a date not in the future; an entry dated in a locked week is refused. The database trims the note and collapses runs of spaces on every save path. On save the application tells the Notification service (POST /v1/notifications), answers within one second, counts saved entries as a Prometheus metric, writes one log line per save and reports health. Is this the whole of the feature?

**Answer.** Yes. One feature with form fields labelled Date, Hours, Note and a Save button; identical browser and server validation; note tidied by the database; Notification service called on save via its published contract; save answers within 1 second; health endpoint, a Prometheus entries-saved counter and a log line per save.

**Answered by.** the autopilot policy (no person read it)

## Facts

- entry.fields: Date, Hours, Note, Save button
- entry.hours.rule: more than 0 and at most 24, checked in browser and on server
- entry.date.rule: not in the future, checked in browser and on server
- entry.note.tidy: database trims and collapses spaces on every save path
- entry.notify: Notification service notification.v1 POST /v1/notifications on save
- entry.save.latency: within 1 second
- entry.observability: health, Prometheus saved-entries counter, log line per save

## Statements it records

- A signed-in user can record an entry with Date, Hours and Note using a Save button.
- Hours must be more than 0 and at most 24, and the date cannot be in the future; the browser and the server check the same rules.
- The database trims the note and collapses runs of spaces so every save path stores it the same way.
- When an entry is saved the application tells the Notification service through its published contract.
- Saving an entry answers within one second.
- The application reports its health, counts saved entries as a Prometheus metric and logs one line per save.
- An entry dated in a locked week cannot be added.
