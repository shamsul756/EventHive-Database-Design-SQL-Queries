<div align="center">

# 🎟️ EventHive

### Database Design & SQL Queries

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Reports-F29111?style=for-the-badge)
![Assignment](https://img.shields.io/badge/Batch_8-Assignment_3-2EA44F?style=for-the-badge)

**A relational database for managing events, ticket bookings and revenue reports.**

[📊 View ERD](https://drive.google.com/file/d/1Uyapdc2OO5fKcoUtWg-qvBfwwuampSrf/view?usp=drive_link) •
[🎥 Watch Viva](https://drive.google.com/file/d/1638VNwC2kMA-koFe3G7ktNDo2G95Kxi5/view?usp=sharing) •
[💻 Repository](https://github.com/shamsul756/EventHive-Database-Design-SQL-Queries)

</div>

---

## 📖 Overview

**EventHive** is an event booking system. Organizers run events, and users book tickets for them. The database helps an organizer answer questions such as:

- Which events have never received a booking?
- Which tech events still have seats?
- How many tickets has each popular event sold, and how much has it earned?

---

## 🗂️ Database Structure

| Table | Purpose | Main fields |
|:------|:--------|:------------|
| 👤 `users` | Attendee and organizer accounts | `id`, `name`, `email`, `password`, `role` |
| 📅 `events` | Event details, seats and price | `id`, `title`, `category`, `date`, `total_seats`, `available_seats`, `price`, `organizer_id` |
| 🎫 `bookings` | Ticket reservations and history | `id`, `event_id`, `attendee_id`, `tickets_booked`, `total_price`, `status` |

Every table also has `created_at` and `updated_at` timestamps.

## 🔗 Table Relationships

```mermaid
erDiagram
    USERS ||--o{ EVENTS : organizes
    USERS ||--o{ BOOKINGS : makes
    EVENTS ||--o{ BOOKINGS : receives
```

| Relationship | Type | Foreign key | Meaning |
|:-------------|:----:|:------------|:--------|
| User → Events | 1:N | `events.organizer_id` | An organizer runs zero or more events. Each event has one organizer. |
| User → Bookings | 1:N | `bookings.attendee_id` | A user makes zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | `bookings.event_id` | An event has zero or more bookings. Each booking is for one event. |

> 💡 **Many-to-many:** a user can attend many events, and an event can have many attendees. The `bookings` table connects them.

---

## 📋 Business Rules

| Area | Rule |
|:-----|:-----|
| 👤 Users | Email is unique. Passwords are stored hashed. The default role is `attendee`. |
| 🚫 Own events | Organizers can book only events run by someone else. |
| 💺 Seats | Capacity is positive. Available seats stay between 0 and capacity. |
| 💰 Money | Prices cannot be negative and use two decimal places. |
| 🎫 Booking | At least one ticket is required. Bookings fail if there are too few seats. |
| ❌ Cancellation | Seats are restored, the record is kept, and revenue excludes it. |
| 🔒 Price history | Later price changes do not affect earlier booking totals. |

---

## 📊 SQL Reports

All queries are in [`queries.sql`](./queries.sql).

| # | Report | Key concepts |
|:-:|:-------|:-------------|
| 1 | Booking history, including cancelled bookings | `INNER JOIN` |
| 2 | Events with no booking history | `NOT EXISTS` |
| 3 | Available tech events from 1 February 2027, 09:00 (Dhaka) | `WHERE`, `AND`, `ORDER BY` |
| 4 | Ticket sales and revenue for events with more than two confirmed bookings | `GROUP BY`, `HAVING`, `COUNT`, `SUM` |

---

## 🚀 How to Run

1. Create a fresh PostgreSQL database.
2. Create the three tables and insert the [sample data](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md).
3. Run the reports:

```bash
psql -d your_database_name -f queries.sql
```

---

## 🎤 Viva Topics

| # | Topic |
|:-:|:------|
| 1 | Primary keys |
| 2 | Foreign keys |
| 3 | `WHERE` vs `HAVING` |
| 4 | `INNER JOIN` vs `LEFT JOIN` |

---

## 🔗 Submission Links

| Item | Link |
|:-----|:-----|
| 💻 GitHub repository | [EventHive-Database-Design-SQL-Queries](https://github.com/shamsul756/EventHive-Database-Design-SQL-Queries) |
| 📊 ERD | [View diagram](https://drive.google.com/file/d/1Uyapdc2OO5fKcoUtWg-qvBfwwuampSrf/view?usp=drive_link) |
| 🎥 Viva video | [Watch video](https://drive.google.com/file/d/1638VNwC2kMA-koFe3G7ktNDo2G95Kxi5/view?usp=sharing) |

---

<div align="center">

Made with ❤️ by [**shamsul756**](https://github.com/shamsul756)

</div>
