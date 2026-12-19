## 1. Data model

- [ ] 1.1 Define the TimeEntry entity (user, date, hours, note) and regenerate schema.sql
- [ ] 1.2 Add the note-tidy trigger and locked-week guard to db/objects.sql

## 2. Server

- [ ] 2.1 Add the save endpoint with validation, role checks and problem-details errors
- [ ] 2.2 Add NotificationClient for POST /v1/notifications
- [ ] 2.3 Add the saved-entries counter, health signals and the per-save log line

## 3. Frontend

- [ ] 3.1 Build the record form (Date, Hours, Note, Save) with browser validation
- [ ] 3.2 Cover keyboard operation and labels with tests
