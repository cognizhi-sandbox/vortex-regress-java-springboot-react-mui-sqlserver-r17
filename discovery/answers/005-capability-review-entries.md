# Answer 5: Review entries

**Question.** Review entries: the user sees their own entries newest first in a sortable table and a chart of total hours per day (from a database view) that marks the public holidays of the user's country (Holidays service, GET /api/v3/PublicHolidays/{year}/{countryCode}). An Admin sees an Everyone's entries control to switch the table to all entries; a Reader is not offered it and the server refuses it. An Admin can lock a week through a stored procedure the application calls; after that no entry dated in that week can be added or changed. Is this the whole of the feature?

**Answer.** Yes. One feature, built after Record a time entry: own entries newest first in a sortable table, daily-hours chart from a database view with public holidays marked, Admin-only Everyone's entries control, and Admin week lock via a stored procedure.

**Answered by.** the autopilot policy (no person read it)

## Facts

- review.table: own entries, newest first, sortable
- review.chart: total hours per day from a database view
- review.holidays: public holidays of the user's country from Holidays service holidays.v3
- review.everyone: Everyone's entries control, Admin only; Reader not offered it
- review.lock: Admin locks a week via a stored procedure the application calls

## Statements it records

- A user sees their own entries newest first in a table they can sort.
- A user sees a chart of total hours per day, taken from a database view.
- The chart marks the public holidays of the user's country, read from the Holidays service through its published contract.
- An Admin can switch the table to everyone's entries with a control labelled Everyone's entries; a Reader is not offered it and cannot read other users' entries.
- An Admin can lock a week through a stored procedure the application calls; no entry dated in a locked week can be added or changed.
