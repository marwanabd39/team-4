# KSDO Management System: Requirements

## Actors
- **Admin:** manages members, events and users
- **Member:** joins KSDO and registers for events
- **Volunteer:** helps at events
- **Manager:** reads reports and makes decisions

## System context diagram

```mermaid
flowchart LR
  Admin -- member details, events --> S[KSDO System]
  Member -- join request, event registration --> S
  S -- event list, confirmation --> Member
  Volunteer -- availability, attendance --> S
  S -- assigned tasks --> Volunteer
  S -- reports --> Manager
```
## Who builds which part

| Person | Part | What it covers |
|---|---|---|
| Marwan | Manager | Reports: number of members, events, volunteers |
| Suhaib | Volunteer | Volunteer list, availability, assign to events |
| Abdulrahman | Member | Member list, join request, event registration |
