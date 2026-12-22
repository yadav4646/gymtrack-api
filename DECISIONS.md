# DECISIONS.md

Each entry: the choice, the option I rejected, why, and what it costs.

## 1. User vs member
- Choice: two tables. `users` is a login identity (email, password_hash or google_id, role). `members` is a person at the gym. `members.user_id` is a nullable, unique foreign key to `users(id)`.
- Rejected: one merged table where every row is both a login and a gym member.
- Why: the plan's four constraints cannot all hold in one table.
  - Staff log in but are not members: a user with no member row.
  - A walk-in member may never log in: a member with `user_id = NULL`.
  - Google OAuth must find an existing member by email: look up `members.email`, then set `user_id` on that row.
  - Ownership must map a token to a member id: the token carries the user id, and `members.user_id` gives the member.
- Cost: one extra lookup (token user id to member id) on member-scoped requests. Two tables to keep consistent.
- Note: "user" does not mean "paid". Paying is a membership, a separate row with its own dates, so an expired membership never touches the user.

## 2. Ids (uuid vs bigint identity)
- Choice: uuid, `DEFAULT gen_random_uuid()` (built in since Postgres 13, no extension).
- Rejected: `bigint GENERATED ALWAYS AS IDENTITY`.
- Why: bigint is also generated automatically, so that is not the reason. Ids appear in URLs. With `/members/7`, anyone can try `/members/8`; a missed ownership check then leaks real data. A uuid cannot be guessed, so a bug is much harder to exploit. A uuid can also be generated before the insert.
- Cost: 16 bytes instead of 8, random values index slightly worse, and ids are unpleasant to type in `.http` files. Negligible at gym scale.

## 3. Money (numeric rupees vs integer paise)
- Choice: integer paise, stored as `integer` in columns named `price_paise` and `amount_paise`. Formatting to rupees happens only in the client.
- Rejected: `numeric(10,2)` rupees.
- Why: "we work in whole numbers" argues for an integer type, not for numeric with two decimals. With GST, 18% of 999 is 1178.82, so real amounts are not whole rupees. node-pg returns `numeric` (and `SUM(numeric)`) as a string, so the revenue query and the API type would need a conversion on every read, and a float would silently lose precision. Integers come back as JavaScript numbers and sum exactly.
- Cost: every API response and request must say whether a value is paise. Mixing the two is the main bug risk, so the unit is in the column and field name.

## 4. Status vs dates (which wins at check-in, who moves it to expired)
- Choice: the dates win. Check-in accepts a membership only when `status = 'active'` AND `end_date` is on or after today, compared in `GYM_TIMEZONE`. A job (Day 16) and the check-in path also set `status = 'expired'` when `end_date` has passed.
- Rejected: trusting `status` alone.
- Why: a stored status is a cache of the dates, and a cache can be stale. The seed includes one row that says active but is past its end date, and check-in must refuse it. Keeping the stored status in sync is still needed, because the dashboard counts active members and a renewal must not hit the one-active index (decision 5) because of a stale row.
- Cost: two places update status (the read-time check and the job), so both must use one shared function.

## 5. One active membership per member
- Choice: one live membership per member, enforced in the database: a partial unique index on `memberships(member_id) WHERE status IN ('active', 'frozen')`. Renewing before expiry extends the current row's end date rather than adding a second row.
- Rejected: allowing several concurrent memberships, such as stacking a new plan on an old one.
- Why: a rule checked only in the service breaks when two requests arrive at once. Both pass the check, both insert. The unique index rejects the second one. Frozen counts as live so a paused member cannot also buy a second plan.
- Cost: the partial index must stay in step with status values (decision 4), and renewals need their own code path.

## 6. Deleting a member
- Choice: soft delete. `members.deleted_at timestamptz NULL`. `DELETE /members/:id` sets it. Foreign keys stay `ON DELETE RESTRICT` as a safety net, so a stray hard delete fails instead of destroying history.
- Rejected: `ON DELETE CASCADE`. A hard delete under RESTRICT was also considered, but it would block deleting any member who has history, and the real requirement is to keep the record.
- Why: memberships and check-ins are financial and attendance history. Cascading would change past revenue after the fact. Soft delete keeps the member's history and the stats stable.
- Cost: every member query needs `deleted_at IS NULL`. Email uniqueness must be a partial unique index `WHERE deleted_at IS NULL`, otherwise a deleted member's email can never be reused.

## 7. Reminder idempotency (column vs membership_reminders table)
- Choice: a `membership_reminders` table with `UNIQUE (membership_id, kind)`, where kind is for example `3_days_before`. The job inserts first with `ON CONFLICT DO NOTHING`, and sends only when the insert returned a row.
- Rejected: a `reminder_sent` boolean column on `memberships`.
- Why: the insert is an atomic claim. If a job retries, or two workers run, only one gets the row, so only one reminder goes out. A single boolean cannot hold "3 days before" and "1 day before", and it has to be reset on every renewal.
- Cost: claim-then-send means a crash between the two loses a reminder (at-most-once). Send-then-claim would instead send twice on a crash (at-least-once). For a gym reminder, at-most-once is acceptable, and I choose it.

## 8. Overbooking (SELECT ... FOR UPDATE vs conditional UPDATE)
- Choice: conditional UPDATE inside the booking transaction.
  `UPDATE classes SET spots_left = spots_left - 1 WHERE id = $1 AND spots_left > 0 RETURNING id`
  Zero rows returned means the class is full, so respond 409. A cancel adds one back. `classes.spots_left` is a column with `CHECK (spots_left BETWEEN 0 AND capacity)`.
- Rejected: `SELECT ... FOR UPDATE` on the class row, then count bookings, then insert.
- Why: the check and the decrement are one atomic statement, so there is no gap between "read free spots" and "take one". It holds a row lock only for that statement, instead of for a read, an application round trip and an insert. The CHECK constraint makes drifting out of range impossible even if code has a bug.
- Cost: `spots_left` duplicates information that the bookings table already holds, so cancel and rebook must keep them in step. This adds one column to migration 004.
