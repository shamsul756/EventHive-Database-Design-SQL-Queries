# 🎟️ EventHive · Sample Data and Query Results

Four PostgreSQL reports for an event booking system: booking history, unbooked events, available tech events, and ticket revenue.

📄 [View queries.sql](queries.sql)

## 📦 Sample data

### 👤 Users

![users_image](image.png)

### 📅 Events

All times are in Dhaka (UTC+06:00). Prices are in Bangladeshi taka (BDT). Available seats reflect the confirmed bookings below.

![events_image](image-1.png)

### 🧾 Bookings

![booking_image](image-2.png)

---

## 📊 Queries and expected results

### 1️⃣ Booking history

Every booking, including cancelled ones, sorted by booking ID.

```sql
SELECT
    b.id AS booking_id,
    u.name AS attendee_name,
    e.id AS event_id,
    e.title AS event_title,
    b.tickets_booked,
    b.total_price,
    b.status
FROM bookings AS b
INNER JOIN users AS u ON u.id = b.attendee_id
INNER JOIN events AS e ON e.id = b.event_id
ORDER BY b.id ASC;
```

![booking-history](image-3.png)
### 2️⃣ Events with no booking history

Events that have never been booked. An event with only cancelled bookings still counts as booked.

```sql
SELECT
    e.id AS event_id,
    e.title,
    e.category
FROM events AS e
WHERE NOT EXISTS (
    SELECT 1
    FROM bookings AS b
    WHERE b.event_id = e.id
)
ORDER BY e.id ASC;
```

![event_with_no booking](image-5.png)

> **Check:** Event 7 has only a cancelled booking, so it is not listed.

### 3️⃣ Available tech events

`tech` events with seats left, starting on or after `2027-02-01 09:00:00+06`, sorted by start time and then event ID.

```sql
SELECT
    e.id AS event_id,
    e.title,
    e.available_seats,
    e.price
FROM events AS e
WHERE e.category = 'tech'
  AND e.available_seats > 0
  AND e.date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'
ORDER BY e.date ASC, e.id ASC;
```

![available](image-6.png)

> **Check:** Event 9 is in the `Technology` category, which is different from `tech`.

### 4️⃣ Ticket sales and revenue

Events with more than two confirmed bookings, highest revenue first, then smallest event ID.

```sql
SELECT
    e.id AS event_id,
    e.title,
    COUNT(b.id) AS confirmed_bookings,
    SUM(b.tickets_booked) AS tickets_sold,
    SUM(b.total_price) AS revenue
FROM events AS e
INNER JOIN bookings AS b ON b.event_id = e.id
WHERE b.status = 'confirmed'
GROUP BY e.id, e.title
HAVING COUNT(b.id) > 2
ORDER BY revenue DESC, e.id ASC;
```

![Ticket sales and revenue](image-7.png)

> **Check:** Only event 1 has more than two confirmed bookings.