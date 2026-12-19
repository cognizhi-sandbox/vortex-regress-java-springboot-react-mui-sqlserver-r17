## ADDED Requirements

### Requirement: Accessible record form
ID: CGNZ94-R-0001
Recovered from: IV-418575c7-1fc7d9eb-001
The record form fields and controls SHALL be keyboard-operable and labelled.

#### Scenario: Keyboard use
- **GIVEN** the record form is displayed
- **WHEN** a user tabs through it
- **THEN** Date, Hours, Note and Save each take focus in turn and each has a label

### Requirement: Entry storage
ID: CGNZ94-R-0008
Recovered from: IV-418575c7-8680e129-001
The system SHALL keep each time entry in SQL Server with its user, date, hours and tidied note, and SHALL never delete entries.

#### Scenario: Entry kept
- **GIVEN** a saved entry
- **WHEN** it is read from the database
- **THEN** it carries its user, date, hours and tidied note

#### Scenario: No deletion
- **GIVEN** any role
- **WHEN** a delete of an entry is attempted
- **THEN** no way to delete exists and the entry remains

### Requirement: Record form and save
ID: CGNZ94-R-0010
Recovered from: IV-418575c7-9c06de53-001
The record form SHALL present fields labelled Date, Hours and Note and a Save button, and a signed-in Reader or Admin SHALL be able to record the hours worked on a date with a note.

#### Scenario: Reader records an entry
- **GIVEN** a signed-in Reader on the record form
- **WHEN** they enter Date, Hours 7.5 and Note and press Save
- **THEN** the entry is stored for that user

### Requirement: Browser validation
ID: CGNZ94-R-0011
Recovered from: IV-418575c7-9c06de53-002
The browser form SHALL reject hours not more than 0 or more than 24, and a date in the future, before sending.

#### Scenario: Invalid hours
- **GIVEN** the form with Hours 0 or 25
- **WHEN** Save is pressed
- **THEN** an error is shown and no request is sent

#### Scenario: Future date
- **GIVEN** the form with tomorrow's date
- **WHEN** Save is pressed
- **THEN** an error is shown and no request is sent

### Requirement: Note tidying in the database
ID: CGNZ94-R-0012
Recovered from: IV-418575c7-9c06de53-003
The database SHALL trim spaces at both ends of the note and collapse runs of spaces to one on every save path, so every way of saving stores the note the same way.

#### Scenario: Note tidied
- **GIVEN** a note "  met   the  team "
- **WHEN** the entry is saved by any path
- **THEN** the stored note is "met the team"

### Requirement: Notification on save
ID: CGNZ94-R-0013
Recovered from: IV-418575c7-9c06de53-004
When an entry is saved, the application SHALL tell the Notification service by POST /v1/notifications through its published contract (notification.v1).

#### Scenario: Notification sent
- **GIVEN** a valid entry
- **WHEN** it is saved
- **THEN** the application sends POST /v1/notifications as the contract describes

### Requirement: Save latency
ID: CGNZ94-R-0014
Recovered from: IV-418575c7-9c06de53-005
Saving an entry SHALL answer within one second.

#### Scenario: Timely answer
- **GIVEN** a valid entry
- **WHEN** it is saved
- **THEN** the answer arrives within one second

### Requirement: Health, metric and log
ID: CGNZ94-R-0015
Recovered from: IV-418575c7-9c06de53-006
The application SHALL report its health, SHALL count saved entries as a metric readable by Prometheus, and SHALL write one log line for each save.

#### Scenario: Observability after a save
- **GIVEN** one entry has been saved
- **WHEN** health and /actuator/prometheus are read and the log is inspected
- **THEN** health is up, the saved-entries counter has risen by one, and one log line records the save

### Requirement: Server validation
ID: CGNZ94-R-0016
Recovered from: IV-418575c7-ca248a73-001
The server SHALL apply the same rules (hours more than 0 and at most 24; date not in the future) and refuse an entry that breaks them, whatever the browser does.

#### Scenario: Direct request with bad hours
- **GIVEN** a signed-in user
- **WHEN** a request with hours 25 is sent straight to the API
- **THEN** it is refused with a problem-details error and nothing is stored

#### Scenario: Direct request with a future date
- **GIVEN** a signed-in user
- **WHEN** a request dated tomorrow is sent to the API
- **THEN** it is refused and nothing is stored

### Requirement: Locked week refusal
ID: CGNZ94-R-0017
Recovered from: IV-418575c7-ca248a73-002
The system SHALL refuse to add or change an entry dated in a locked week, for every role.

#### Scenario: Admin adds to a locked week
- **GIVEN** a locked week
- **WHEN** an Admin or a Reader saves an entry dated in it
- **THEN** the save is refused and nothing is stored

### Requirement: Sign-in and roles
ID: CGNZ94-R-0020
Recovered from: IV-418575c7-f447d1c0-001
Every user SHALL sign in through Microsoft Entra ID (OpenID Connect) with no anonymous access, holding exactly one role (Admin or Reader) from the roles claim, and a signed-in user with neither role SHALL be refused.

#### Scenario: Anonymous request
- **GIVEN** no token
- **WHEN** the save endpoint is called
- **THEN** the answer is 401

#### Scenario: No role
- **GIVEN** a signed-in user whose roles claim holds neither Admin nor Reader
- **WHEN** they call the save endpoint
- **THEN** they are refused
