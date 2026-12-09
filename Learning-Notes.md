# Learning Notes – TATA IAM Simulation

## Main Concepts I Wanted to Remember

### Authentication vs Authorisation
- **Authentication** = proving identity (passwords, MFA, biometrics)
- **Authorisation** = what that identity is allowed to access

I kept mixing these up at the beginning.

### Least Privilege
Give users only the access they need to do their job — nothing more. This reduces the blast radius if an account is compromised.

### Role-Based Access Control (RBAC)
Instead of assigning permissions one by one to every user, group them into roles (e.g. “Finance User”, “IT Admin”). Much easier to manage at scale.

### Joiner-Mover-Leaver (JML)
- **Joiner:** New employee gets the right access from day one
- **Mover:** Access is updated when someone changes role
- **Leaver:** Access is removed promptly when someone leaves

Failing on the “Leaver” part is a very common real-world problem.

---

## Questions I Still Have

- How do large organisations handle IAM across hybrid (on-prem + cloud) environments?
- What does a mature access review process actually look like in practice?
- How do privileged access management (PAM) tools fit into a broader IAM strategy?

These are areas I want to explore further later.
