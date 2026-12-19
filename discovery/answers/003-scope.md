# Answer 3: Scope: in and out

**Question.** With the roles now settled, is this the scope? In: exactly two features after the site shell, in this order, each kept whole: (1) Record a time entry (Date, Hours, Note, Save; checked in the browser and on the server; note tidied by the database; Notification service told on save; health, a Prometheus entry counter and a log line per save); (2) Review entries (own entries newest first in a sortable table, a chart of total hours per day from a database view, public holidays marked from the Holidays service, an Admin-only Everyone's entries control, and an Admin locking a week through a stored procedure). Out: deleting entries, exporting, user management, and any outside system other than Notification and Holidays. No entry dated in a locked week can be added or changed by any role.

**Answer.** Yes. In scope: the two features above, in that order, each kept whole. Out of scope: deleting entries, exporting, user management, and any outside system other than Notification and Holidays. Entries are added and changed only while their week is not locked, for every role.

**Answered by.** the autopilot policy (no person read it)

## Facts

- scope.features: record-entry, review-entries, in that order, each whole
- scope.out: delete entries, export, user management, other outside systems than Notification and Holidays
- scope.locked.week: no entry dated in a locked week can be added or changed by any role

## Statements it records

- The product is built as exactly two features after the site shell, in this order: Record a time entry, then Review entries; neither is split.
- Deleting entries, exporting and user management are out of scope.
- The product talks to no outside system other than the Notification service and the Holidays service.
- No entry dated in a locked week can be added or changed by any role.
