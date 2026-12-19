# Answer 9: Sign-in

**Question.** What do the product's users sign in with? We understand it as Microsoft Entra ID through OpenID Connect (tenant 01db967d-fdb3-4a44-a78f-f39d17a86045), with the role (Admin or Reader) read from the roles claim, and no accounts kept by the product. Is that right?

**Answer.** Yes. Microsoft Entra ID, tenant 01db967d-fdb3-4a44-a78f-f39d17a86045; role from the roles claim; the product keeps no accounts of its own.

**Answered by.** the autopilot policy (no person read it)

## Facts

- identity.provider: Microsoft Entra ID
- identity.tenant: 01db967d-fdb3-4a44-a78f-f39d17a86045
