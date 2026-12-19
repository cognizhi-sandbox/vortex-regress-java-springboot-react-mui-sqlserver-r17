## Why

People need to record the hours they worked on a date, with a short note. The owner wants one form (Date, Hours, Note, Save) that checks its input in the browser and on the server, stores the note tidied by the database, tells the Notification service, and answers within one second. Every user signs in through Microsoft Entra ID as an Admin or a Reader.

## What changes

- A record form with fields labelled Date, Hours and Note and a Save button, keyboard-operable.
- A server endpoint that validates and stores time entries in SQL Server; entries are never deleted.
- Database-side tidying of the note on every save path.
- A call to POST /v1/notifications (notification.v1) after each save.
- Health, a Prometheus counter of saved entries, and one log line per save.
- Refusal of adds and changes dated in a locked week, for every role.

## Out of scope

Reviewing entries, the chart, week locking and holidays (the next feature); deleting entries; managing users.
