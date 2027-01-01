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

## User stories: Reports (Marwan)

### Story 1
As a manager,
I want to see the total number of members,
so that I know how big KSDO is.

- Given there are 40 members, when I open the reports page, then I see "Members: 40".
- Given there are no members, when I open the reports page, then I see "Members: 0".

### Story 2
As a manager,
I want to see the total number of volunteers,
so that I know how many people can help at events.

- Given there are 12 volunteers, when I open the reports page, then I see "Volunteers: 12".
- Given there are no volunteers, when I open the reports page, then I see "Volunteers: 0".

### Story 3
As a manager,
I want to see the events of this month with the number of registered members,
so that I know which events are popular.

- Given an event in this month has 25 registrations, when I open the events report, then I see the event name and "25".
- Given an event is in a different month, when I open the events report, then it is not listed.

### Story 4
As a manager,
I want to see the events that have no volunteers,
so that I can find helpers before the event.

- Given an event has 0 volunteers, when I open the volunteers report, then I see it in the list.
- Given an event has 3 volunteers, when I open the volunteers report, then it is not listed.

### Story 5
As a manager,
I want to see the events with the most registrations first,
so that I can see the most popular event at the top.

- Given events with 10, 30 and 20 registrations, when I open the sorted report, then the order is 30, 20, 10.
- Given there are no events, when I open the sorted report, then I see an empty list.
