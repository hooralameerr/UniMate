ADR-01: Booking Conflict Prevention

Status: Accepted

Related Requirements: FR-07.1, BR-01

Context
UniMate must stop a tutor from having two confirmed sessions at the same time. This must still work if two students confirm the same time at the same moment.

Options Considered
1. Unique constraint on (tutor_id, slot_start) in a tutor_time_slots table.
2. Application check with a database lock.

Decision
Use a unique constraint in the database. Time is split into 30-minute slots. When a session is confirmed, one row is added for each slot in the same transaction. If a slot is already taken, the whole confirmation is cancelled and the API returns SESSION_CONFLICT.

Trade-off
The database blocks double booking by itself, even if two students confirm at the same time. It is simple to build and test. But sessions must start at :00 or :30 and last a multiple of 30 minutes.

Consequences
The database has a tutor_time_slots table with UNIQUE (tutor_id, slot_start). Session times follow 30-minute steps, which fits BR-05 (30 to 120 minutes).
