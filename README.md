# EventHive — Database Design & SQL Queries

## Project Overview

EventHive is a PostgreSQL database project for an event and ticket booking platform. It manages users, events, and bookings while supporting reports for booking history, events that have never been booked, available tech events, and ticket sales and revenue.

The project focuses on relational database design, data integrity, SQL joins, subqueries, aggregate functions, and reporting.

## Technologies Used

- PostgreSQL
- SQL
- diagrams.net (draw.io) for the Entity Relationship Diagram (ERD)

## Database Structure

The database contains three main tables:

### 1. users

Stores user information, including name, email, password, and role.

- Primary Key: `id`
- Unique field: `email`
- Roles: `attendee` and `organizer`
- Default role: `attendee`

### 2. events

Stores event information, including title, description, category, date, location, seat capacity, available seats, ticket price, and organizer.

- Primary Key: `id`
- Foreign Key: `organizer_id` references `users(id)`
- Seat capacity must be positive.
- Available seats must be between zero and total seats.
- Ticket price cannot be negative.

### 3. bookings

Stores ticket booking information, including event, attendee, number of tickets, total price, and booking status.

- Primary Key: `id`
- Foreign Key: `event_id` references `events(id)`
- Foreign Key: `attendee_id` references `users(id)`
- At least one ticket must be booked.
- Booking status can be `confirmed` or `cancelled`.
- Booking status defaults to `confirmed`.

All three tables include `created_at` and `updated_at` timestamps. A PostgreSQL trigger automatically updates `updated_at` whenever a record is modified.

## Entity Relationship Diagram (ERD)

The database contains these relationships:

1. **Users and Events:** One user can organize multiple events (1:N).
2. **Users and Bookings:** One user can make multiple bookings (1:N).
3. **Events and Bookings:** One event can receive multiple bookings (1:N).

The `bookings` table represents the many-to-many relationship between users and events.

**ERD file:** `EventHive-ERD.drawio`

**Public ERD Link:** [Add your public diagrams.net or exported ERD link here]

## Project Structure

```text
EventHive-Database-SQL/
│
├── database/
│   ├── schema.sql
│   └── sample-data.sql
│
├── EventHive-ERD.drawio
├── queries.sql
└── README.md
```

## Setup and Execution

### Prerequisites

- PostgreSQL installed on your computer.
- A PostgreSQL database created for the project.

### Step 1: Create the database

```sql
CREATE DATABASE eventhive_sql;
```

Connect to the database:

```sql
\c eventhive_sql
```

### Step 2: Create the tables and triggers

Run the schema file:

```sql
\i 'database/schema.sql'
```

This creates the three tables, their constraints, the `update_updated_at()` function, and the associated triggers.

### Step 3: Insert sample data

Run:

```sql
\i 'database/sample-data.sql'
```

The sample dataset contains:

- 5 users
- 7 events
- 15 bookings

### Step 4: Execute SQL queries

Run:

```sql
\i 'queries.sql'
```

This executes all four required reports.

**Note:** Run these commands from the project root directory in `psql`, or provide the full file paths if your terminal is in a different directory.

## SQL Queries and Reports

The `queries.sql` file contains four reports:

### Query 1: Booking History

Displays all bookings, including cancelled bookings, with attendee and event information.

Concepts: `INNER JOIN`, `ORDER BY`.

### Query 2: Events That Have Never Been Booked

Finds events without any booking history, including events with no confirmed or cancelled bookings.

Concepts: `NOT EXISTS`, subquery.

### Query 3: Available Tech Events

Displays tech events with available seats that start on or after February 1, 2027, at 09:00 (UTC+6).

Concepts: `WHERE`, `AND`, `ORDER BY`.

### Query 4: Ticket Sales and Revenue

Calculates confirmed booking counts, tickets sold, and revenue for events with more than two confirmed bookings.

Concepts: `COUNT()`, `SUM()`, `GROUP BY`, `HAVING`, `ORDER BY`.

## Sample Data Verification

The sample data was successfully inserted and verified.

| Table | Records |
|---|---:|
| users | 5 |
| events | 7 |
| bookings | 15 |

All four SQL queries were executed successfully, and their results matched the expected assignment outputs.

The `updated_at` trigger was also tested successfully using a transaction and rollback.

## Viva Questions

The project includes preparation for these database concepts:

1. What is a primary key, and why is it important?
2. What is a foreign key, and how does it maintain referential integrity?
3. What is the difference between `WHERE` and `HAVING`?
4. What is the difference between `INNER JOIN` and `LEFT JOIN`?

**Viva Video Link:** https://drive.google.com/file/d/1kHJEUnxi2cQ94F5riQVI6nmvKWzGteyg/view?usp=sharing

## Submission Links

- **GitHub Repository:** https://github.com/imuimuimran/next-level-B8A3
- **ERD:** https://drive.google.com/file/d/10y1Z4COhz4N0Q_6f9yUrWZiOhsVQXPFI/view?usp=sharing
- **Viva Video:** https://drive.google.com/file/d/1kHJEUnxi2cQ94F5riQVI6nmvKWzGteyg/view?usp=sharing

## Conclusion

EventHive demonstrates relational database design using PostgreSQL, including primary keys, foreign keys, constraints, timestamps, triggers, sample data management, and SQL reporting.

The project was developed and tested using PostgreSQL with all four required SQL reports executing successfully.