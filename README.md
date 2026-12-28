# Event Registration System

## Project Overview
Organizing event sign-ups by hand can lead to duplicate entries and lost information. This system stores users, events and registrations in one place. It is for event organizers and attendees.

## Planned Features
- Create user accounts
- Create and manage events
- Register for an event
- Cancel a registration
- View the attendees of an event

## Database Design
- Tables:
  - `users`: people who organize or attend events
  - `events`: event details, organizer and capacity
  - `registrations`: which user signed up for which event
- Relationships:
  - One user can organize many events (one-to-many)
  - Users and events are many-to-many, linked by `registrations`
- Constraints:
  - Each email is unique
  - Required fields cannot be empty
  - Capacity must be greater than 0
  - Status must be `confirmed` or `cancelled`
  - A user cannot register for the same event twice
  - Deleting a user or event removes related registrations
  - A user who organizes events cannot be deleted while those events exist

## How to Set Up the Database
1. Create an empty PostgreSQL database.
2. Open pgAdmin Query Tool or psql.
3. Run db.sql against that database.

## Verification
| Check | Result |
|---|---|
| Insert a valid user, event and registration | Succeeded |
| Insert a user without a name | Rejected: not-null constraint |
| Insert a duplicate email | Rejected: unique constraint |
| Register for event 999, which does not exist | Rejected: foreign key constraint |

## Future Development
Build an Express API for accounts, events and registrations, including a check that stops an event going over capacity.

## Author
Bemnet Mandefro
