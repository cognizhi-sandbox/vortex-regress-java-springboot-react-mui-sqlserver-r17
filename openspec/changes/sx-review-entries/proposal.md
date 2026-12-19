## Why

Once people can record time entries, they need to look back at them. A user wants to see their own entries, newest first, in a table they can sort, and a chart of total hours per day that marks the public holidays of their country. An Admin also needs to review everyone's entries and to lock a week so that no entry dated in it can be added or changed.

## What Changes

- A review screen with a sortable table of the user's own entries, newest first.
- A chart of total hours per day, read from a database view, with public holidays marked from the Holidays service (holidays.v3).
- An Everyone's entries control, offered to an Admin only; the server refuses a Reader the everyone view.
- An Admin week lock, done by a stored procedure the application calls, which writes the locked-weeks table; no entry dated in a locked week can be added or changed by any role.
- Keyboard operation and labels on the table, chart and control.
