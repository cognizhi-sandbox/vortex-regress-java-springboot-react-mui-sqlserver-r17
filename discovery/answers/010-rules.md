# Answer 10: Rules and policies

**Question.** Which business rules must always hold? We understand them as: hours more than 0 and at most 24; date not in the future; no entry dated in a locked week can be added or changed by any role; a Reader sees only their own entries and the server refuses the everyone view for a Reader; only an Admin can lock a week; the browser and the server apply the same validation. Is that the full list?

**Answer.** Yes. Those six rules, enforced on the server whatever the browser does.

**Answered by.** the autopilot policy (no person read it)

## Facts

- rule.hours: more than 0 and at most 24
- rule.date: not in the future
- rule.locked.week: no add or change in a locked week, any role
- rule.reader.scope: Reader sees own entries only; server refuses everyone view
- rule.lock.role: only Admin locks a week

## Statements it records

- The server refuses hours that are not more than 0 and at most 24, and a date in the future.
- The server refuses to add or change an entry dated in a locked week, for every role.
- The server refuses a Reader the everyone's-entries view and refuses a Reader locking a week.
- Only an Admin can lock a week.
