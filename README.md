# EventHive · Database Design & SQL Queries

PostgreSQL database for EventHive, an event and ticket booking platform. Organizers create events, users book tickets, and reports show events with no bookings and how much popular events earned.

## Design Considerations
- Three tables: `users`, `events`, `bookings`. Each has an auto-generated `id` primary key and `created_at` / `updated_at` timestamps; triggers refresh `updated_at` on every update.
- Roles and booking statuses use `CHECK` constraints (`attendee`/`organizer`, `confirmed`/`cancelled`), so allowed values are easy to change later.
- Event titles are not unique, so two events can share a title; every query groups by event ID.
- Capacity must be positive, and `available_seats` always stays between 0 and `total_seats`.
- `price` and `total_price` are `NUMERIC(10,2)`, never negative.
- `bookings.total_price` stores tickets x price at booking time, so later price changes do not alter old bookings.
- Cancelling keeps the booking row (status `cancelled`); reports exclude cancelled bookings from sales and revenue.
- A trigger blocks organizers from booking their own events. A new event starts with all seats available.
- Passwords are stored as hashes only.

## Tables
### users
`id` PK, `name`, `email` (unique), `password` (hash), `role` (default `attendee`), `created_at`, `updated_at`.

### events
`id` PK, `title`, `description`, `category`, `date` (timestamptz), `location`, `total_seats` (> 0), `available_seats` (0..total_seats), `price` (>= 0), `organizer_id` FK -> users.id, `created_at`, `updated_at`.

### bookings
`id` PK, `event_id` FK -> events.id, `attendee_id` FK -> users.id, `tickets_booked` (>= 1), `total_price` (>= 0), `status` (default `confirmed`), `created_at`, `updated_at`.

## Relationships
| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User organizes events | 1:N | N:1 | An organizer runs zero or more events. Each event has one organizer. |
| User makes bookings | 1:N | N:1 | A user makes zero or more bookings. Each booking belongs to one user. |
| Event receives bookings | 1:N | N:1 | An event has zero or more bookings. Each booking is for one event. |
| Users attend events | M:N | M:N | Implemented through `bookings`, which also holds tickets, price and status. |

## ERD
![EventHive ERD](erd.png)
ERD: https://drive.google.com/file/d/17SYXXIRMFWLb_QlpAl3Lbv9WV8ImlzWO/view?usp=sharing 

## queries.sql Explanation
- **Query 1 (INNER JOIN):** joins bookings to users and events; cancelled bookings stay; ordered by booking ID.
- **Query 2 (NOT EXISTS):** keeps an event only if no booking row of any status points to it, so event 106 (only a cancelled booking) is excluded.
- **Query 3 (WHERE / AND / ORDER BY):** `tech`, `available_seats > 0`, and `date >= '2027-02-01 09:00:00+06'` (cutoff included); sorted by date, then ID.
- **Query 4 (GROUP BY / HAVING):** `WHERE` removes cancelled bookings before grouping; `GROUP BY` event ID keeps same-title events apart; `HAVING COUNT(b.id) > 2` filters groups; revenue descending, then event ID.

All four queries were tested in PostgreSQL 16 with the sample dataset and match the expected output.

## Viva Video
https://drive.google.com/drive/folders/1UxvAdkxzRt6IMUUvydHHgVpmsyGdKQkW?usp=sharing 
