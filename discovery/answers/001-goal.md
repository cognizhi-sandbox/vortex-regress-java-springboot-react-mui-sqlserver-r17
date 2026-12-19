# Answer 1: Goal and success

**Question.** The roles are now settled (Reader: own entries only; Admin: also everyone's entries and locking a week). Is this still the goal and the success test: users record and review their time entries; saving an entry answers within one second; the database always tidies the stored note (trimmed, runs of spaces made one) however the entry was saved; and no entry dated in a locked week can be added or changed?

**Answer.** Yes. Success: users record and review their entries as described; saving answers within one second; the stored note is always tidied by the database; no entry dated in a locked week can be added or changed by any role.

**Answered by.** the autopilot policy (no person read it)

## Facts

- success.save.latency: saving an entry answers within 1 second
- success.note.tidy: database trims and collapses spaces in the note on every save path
- success.week.lock: no entry dated in a locked week can be added or changed
- roles: Admin, Reader

## Statements it records

- Saving a time entry answers within one second.
- The database stores the note with spaces trimmed at both ends and runs of spaces made one, whichever way the entry is saved.
- No entry dated in a locked week can be added or changed by any role.
