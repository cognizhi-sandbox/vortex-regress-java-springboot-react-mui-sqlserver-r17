# Answer 2: Users and roles

**Question.** Who uses the product and what may each role do? We understand it as two roles, both signed in through the project's identity provider with no anonymous access. Reader: records and reviews only their own entries, and is not offered the Everyone's entries control. Admin: does everything a Reader does, switches the table to everyone's entries, and locks a week. No role can add or change an entry dated in a locked week, delete entries, or manage users. A user holds exactly one role, taken from the sign-in, and a signed-in user with neither role is refused. Is that right?

**Answer.** Yes. Two roles, Reader and Admin, both signed in, no anonymous access. Reader records and reviews only their own entries and is not offered Everyone's entries. Admin does all that, can switch the table to everyone's entries and can lock a week. No role can add or change an entry in a locked week, delete entries or manage users. A user holds exactly one role from the sign-in; a signed-in user with neither role is refused.

**Answered by.** the autopilot policy (no person read it)

## Facts

- roles: Admin, Reader
- access.anonymous: none
- reader.scope: own entries only
- admin.scope: own and everyone's entries, locks a week
- role.per.user: exactly one, from the roles claim
- user.no.role: refused
- users.out: delete entries, manage users

## Statements it records

- Every user signs in through the project's identity provider; there is no anonymous access.
- A user holds exactly one role, Admin or Reader, taken from the roles claim at sign-in; a signed-in user with neither role is refused.
- A Reader records and reviews only their own entries and is not offered the Everyone's entries control.
- An Admin has everything a Reader has, can switch the table to everyone's entries, and can lock a week.
- No role can add or change an entry dated in a locked week, delete entries, or manage users.
