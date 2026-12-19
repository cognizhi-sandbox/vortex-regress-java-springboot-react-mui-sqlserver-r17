## 1. Data model

- [ ] 1.1 Add the locked-week entity and regenerate schema.sql
- [ ] 1.2 Add the daily-hours view, the lock_week stored procedure and the locked-week guard to db/objects.sql

## 2. Backend

- [ ] 2.1 Add the entries list endpoint with own and everyone scope, sorting and paging
- [ ] 2.2 Add the daily-hours endpoint reading the view
- [ ] 2.3 Add the Holidays client and endpoint for holidays.v3
- [ ] 2.4 Add the Admin-only lock-week endpoint calling the stored procedure, with audit
- [ ] 2.5 Refuse adds and changes dated in a locked week

## 3. Frontend

- [ ] 3.1 Build the review page with the sortable entries table
- [ ] 3.2 Build the daily-hours chart with holiday markers
- [ ] 3.3 Add the Admin-only Everyone's entries control and lock-week action
- [ ] 3.4 Make the table, chart and control keyboard-operable and labelled

## 4. Tests

- [ ] 4.1 Add Admin and Reader sign-in tests, repository and view tests, and a Playwright review flow
