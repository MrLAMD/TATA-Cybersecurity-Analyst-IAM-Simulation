# Expanded Technical Notes – IAM

## Authentication vs Authorisation
- Authentication answers: "Who are you?"
- Authorisation answers: "What are you allowed to do?"
Mixing these up leads to weak designs (e.g. assuming that being logged in is enough to access any object).

## Least Privilege
Every extra permission increases blast radius when an account is compromised. Implementing least privilege requires both technical controls and process (especially movers and leavers).

## RBAC
Role-Based Access Control groups permissions into roles that match job functions. It reduces admin effort and makes reviews possible. Poorly designed roles (too broad or too many) recreate the original problem.

## Joiner-Mover-Leaver (JML)
- Joiner: correct access from day one
- Mover: access updated when role changes
- Leaver: access removed promptly
Failure on the leaver step is one of the most common real-world IAM weaknesses.

## Integration
IAM does not live alone. It must work with directories, applications, cloud platforms, and HR processes. Strategy that ignores integration stays theoretical.

## Link to Offensive Learning
Broken access control and privilege issues are among the most common web and application findings. Studying IAM defensively makes those offensive findings more meaningful and easier to explain to stakeholders.
