# Answer 8: Other systems

**Question.** Which other systems does the product send data to or read data from? We understand it as exactly two: the Notification service (told on each saved entry, POST /v1/notifications) and the Holidays service (public holidays of the user's country, GET /api/v3/PublicHolidays/{year}/{countryCode}). Nothing else. Is that right?

**Answer.** Yes. Two outside systems: Notification (sent to on each save) and Holidays (read for the chart). No other system.

**Answered by.** the autopilot policy (no person read it)

## Facts

- system.notification: Notification service
- system.holidays: Holidays service
