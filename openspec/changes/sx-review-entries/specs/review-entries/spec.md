## ADDED Requirements

### Requirement: Keyboard operation and labels
ID: CGNZ94-R-0002
Recovered from: IV-418575c7-1fc7d9eb-002
The review table, chart and Everyone's entries control SHALL be keyboard-operable and labelled.

#### Scenario: Keyboard use
- **GIVEN** a signed-in user on the review screen
- **WHEN** the user moves through the page with the keyboard only
- **THEN** the table, chart and Everyone's entries control can each be reached and operated, and each has a label

### Requirement: Own entries table
ID: CGNZ94-R-0003
Recovered from: IV-418575c7-265e186f-001
The review screen SHALL show a user their own entries, newest first, in a table the user can sort.

#### Scenario: Default order
- **GIVEN** a user with entries dated on three different days
- **WHEN** the review screen opens
- **THEN** only that user's entries are listed, the newest date first

#### Scenario: Sorting
- **GIVEN** the review screen showing the user's entries
- **WHEN** the user sorts by hours
- **THEN** the rows are reordered by hours

### Requirement: Daily hours chart
ID: CGNZ94-R-0004
Recovered from: IV-418575c7-265e186f-002
The review screen SHALL show a chart of total hours per day, with the totals read from a database view and not computed by the page.

#### Scenario: Chart totals
- **GIVEN** a user with two entries of 3 and 4 hours on one day
- **WHEN** the review screen opens
- **THEN** the chart shows 7 hours for that day, as given by the database view

### Requirement: Public holidays on the chart
ID: CGNZ94-R-0005
Recovered from: IV-418575c7-265e186f-003
The chart SHALL mark the public holidays of the user's country, read from the Holidays service by GET /api/v3/PublicHolidays/{year}/{countryCode} through its published contract (holidays.v3).

#### Scenario: Holiday marked
- **GIVEN** the Holidays service returns a public holiday for the user's country on a day shown in the chart
- **WHEN** the chart is displayed
- **THEN** that day is marked as a public holiday

#### Scenario: Holidays unavailable
- **GIVEN** the Holidays service does not answer within its time limit
- **WHEN** the chart is displayed
- **THEN** the chart shows the daily totals without holiday marks and the page does not fail

### Requirement: Everyone's entries control
ID: CGNZ94-R-0006
Recovered from: IV-418575c7-265e186f-004
An Admin SHALL be offered a control labelled Everyone's entries that switches the table to everyone's entries, and a Reader SHALL NOT be offered it.

#### Scenario: Admin switches
- **GIVEN** a signed-in Admin on the review screen
- **WHEN** the Admin uses the Everyone's entries control
- **THEN** the table lists the entries of all users

#### Scenario: Reader not offered
- **GIVEN** a signed-in Reader on the review screen
- **WHEN** the screen is displayed
- **THEN** no Everyone's entries control is present

### Requirement: Admin week lock
ID: CGNZ94-R-0007
Recovered from: IV-418575c7-265e186f-005
An Admin SHALL be able to lock a week, and only an Admin SHALL be able to; the lock SHALL be done by a stored procedure in the database that the application calls, and locked weeks SHALL be written only by that procedure.

#### Scenario: Admin locks a week
- **GIVEN** a signed-in Admin and an unlocked week
- **WHEN** the Admin locks the week
- **THEN** the application calls the stored procedure and the week is recorded as locked

#### Scenario: Reader tries to lock
- **GIVEN** a signed-in Reader
- **WHEN** the Reader asks the server to lock a week
- **THEN** the server refuses the request and no week is locked

### Requirement: View and locked-week table
ID: CGNZ94-R-0009
Recovered from: IV-418575c7-8680e129-002
The database SHALL hold a view giving total hours per day and a table of locked weeks.

#### Scenario: Objects exist
- **GIVEN** a freshly created database
- **WHEN** its objects are listed
- **THEN** the daily-hours view and the locked-weeks table are present

### Requirement: Reader sees own entries only
ID: CGNZ94-R-0018
Recovered from: IV-418575c7-ca248a73-003
The server SHALL show a Reader only their own entries and SHALL refuse a Reader's request for everyone's entries.

#### Scenario: Reader asks for everyone
- **GIVEN** a signed-in Reader
- **WHEN** the Reader requests everyone's entries from the server
- **THEN** the server refuses the request and returns no other user's entries

### Requirement: Locked week blocks changes
ID: CGNZ94-R-0019
Recovered from: IV-418575c7-d24b318e-001
From the moment a week is locked, no entry dated in that week SHALL be added or changed by any role.

#### Scenario: Add in a locked week
- **GIVEN** a locked week
- **WHEN** any user, including an Admin, saves a new entry dated in that week
- **THEN** the server refuses it and no entry is stored

#### Scenario: Change in a locked week
- **GIVEN** an existing entry dated in a week that is then locked
- **WHEN** any user tries to change it
- **THEN** the server refuses the change and the entry is unchanged
