# Answer 7: Data and integrations

**Question.** What data does the product keep, and where? We understand it as time entries in SQL Server (user, date, hours, tidied note), a database view giving total hours per day, and a table of locked weeks changed only by a stored procedure the application calls. The note is tidied by the database on every save path. Entries are never deleted. The Notification and Holidays services hold their own data. Is that right?

**Answer.** Yes. SQL Server holds time entries and locked weeks; a view gives total hours per day; a stored procedure locks a week; the database tidies the note; entries are never deleted.

**Answered by.** the autopilot policy (no person read it)

## Facts

- data.store: SQL Server 2022
- data.entries: user, date, hours, note; never deleted
- data.daily.view: database view of total hours per day
- data.week.lock: locked weeks written only by a stored procedure

## Statements it records

- The database stores time entries with user, date, hours and note, and entries are never deleted.
- Total hours per day are read from a database view.
- Locked weeks are recorded by a stored procedure that the application calls.
- The database trims the note and collapses runs of spaces on every save path.
