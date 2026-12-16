---
title: What does a Pivobase backend cost, and what happens at its limits?
description: "A Pivobase backend costs 2,900 DA for 30 days and includes 400 awake hours, a 500 MB database and 1 GB of files, with live changes and 500,000 function calls included. What is included, the live changes limits, what happens when awake hours run out, how to free space in a full database, and when a renewal fails."
last_verified: 2026-12-15
---

## What is included

One backend costs **2,900 DA for 30 days**. The price is taken from your Pivobase credit first, then your wallet,
in Algerian dinars when the backend is created, and again every 30 days. Your
backend page shows the date of the next charge. A backend keeps the price it was
created at, even if the price of new backends changes later.

Every 30 days period includes:

- **400 awake hours.** A backend counts as awake while it answers requests or
  holds an open live connection. It sleeps 15 minutes after its last request or,
  when a live connection was open, 15 minutes after the last one closed, as
  [why my backend sleeps and how it wakes](/pivobase/sleep-and-wake) explains.
  A sleeping backend uses none of the 400 hours.
- **A database of 500 MB.** The size counts everything your database keeps on
  disk, including the write-ahead log that the database writes before it saves
  your data, not only the rows you can see in a table. A new backend already uses
  about 44 MB of it for its own tables.
- **1 GB of files**, with up to 50 MB per file. Files are counted separately from
  the database, in every bucket. See [files](/pivobase/files). When the 1 GB is
  full, uploads are refused and downloads and deletes keep working, as
  [when file storage is full](/pivobase/files#when-file-storage-is-full) explains.
- **Function calls: 500,000.** Every call to one of your server functions counts as one call. Extra calls are never
  charged: when the 500,000 are used, function calls are refused until the next period, as
  [when function calls run out](#when-function-calls-run-out) explains. See [server functions](/pivobase/functions).
- **Backups.** One a day, each kept for 7 days. See
  [backups](/pivobase/backups).
- **Room to clean up.** Above the 500 MB there is extra space. Your app's REST writes stop at 500 MB; other ways
  of writing, such as a database function, a sign-up or a direct SQL connection,
  continue into the extra space until the hard limit. The extra space is there so that freeing space, described
  below, has room to work. Files need no such room: deleting a file gives its
  space back at once, as [when file storage is full](/pivobase/files#when-file-storage-is-full) says.

The backend page shows four meters, one for hours, one for the database size,
one for files and one for function calls, and your backend page and an email warn
you once at 50%, 80% and 100% of each, once per period.

### Counting awake hours

Awake time is reported to the platform at a short interval. A renewal runs once a
day, in the early morning (UTC), so a new period can start counting up to a day
after the date its page shows. Awake hours before the renewal runs are not counted
in the new period. The count never shows more than your backend was awake.

### Pivobase credit

Charges for a backend are paid with Pivobase credit before they touch your wallet.
See [Pivobase credit](/billing/credit-and-charges#pivobase-credit) for what that credit is and when it ends.

## Live changes

Every backend receives database changes, broadcast and presence live, with the
same price. You choose which tables send changes, and nothing else needs to be
switched on for your backend. Each backend has these limits:

- **200 concurrent connections.**
- **100 messages per second.**
- **100 channel joins per second.**
- **100 channels per connection.**
- **20 presence messages per second.**
- **256 KB broadcast payload.**
- **1,024 KB database-change payload.**

An open live connection keeps the backend awake and uses its awake hours: a page
left open all month uses the 400 included hours in about 17 days. How to subscribe
and what happens above a limit are on [live changes](/pivobase/realtime).

## Server functions

Every backend can run up to 100 server functions. Each function can be up to 20 MB once packed, and a call can use
256 MB of memory, 2 seconds of CPU time and 150 seconds from start to end. Outgoing requests from your functions and
your database have their own limits. All of them, and what a caller receives at each one, are on
[server functions](/pivobase/functions#limits).

## When hours run out

When a period has used its 400 awake hours, your backend goes to sleep and stays
asleep until the next period begins. This is an **out-of-hours sleep**. Nothing is
deleted and nothing is lost: your data, your URL and your keys stay as they are.

While it sleeps out of hours, a request does not wake it. Your app receives
`402` with the code `out_of_hours`, and the message reads:

```
This backend has used all its awake hours for this period. It stays asleep until the next period, unless its owner starts the next period on PivoCloud.
```

If you use `supabase-js`, this sentence is in `error.message`.

You have two choices:

1. **Wait.** The backend wakes by itself when the renewal of the next period
   runs. That is later on the date its page shows, or the next morning.
2. **Start the next period now.** On the backend page, press `Start next period
   now`. The price of one more period is taken from your Pivobase credit first, then your wallet, at once, a new
   period of 30 days starts today with a full 400 hours, and the backend wakes on
   its next request. The hours left in the old period are not carried over, so
   starting early is worth it only when you have used the hours you were given.

If your wallet cannot pay for the next period, the page shows how much is missing
and offers `Top up`.

## When function calls run out

When a period has used its 500,000 function calls, calls to your functions are refused until the next period starts.
Only function calls stop. Your database, sign-in, files and API keep working, and you can still deploy functions and
change secrets. You are not charged for extra calls, and there is nothing to buy.

A refused call is answered `402` with the code `function_calls_used_up`. The backend page and an email warn you at 50%,
80% and 100% of the calls, and the page says when the next period starts. The exact answer is on
[server functions](/pivobase/functions#when-function-calls-run-out).

## Free space in your database

At 500 MB your database is full. Your app can still **read** data, but it cannot
add, change or delete rows through the REST API: those calls answer `507`
with the code `size_limit_reached`, and the message reads:

```
This backend's database is full, so data cannot be added or changed. Reading data still works.
```

Writes made inside a database function you call through RPC are not stopped at
500 MB. They continue into the extra space and stop only at the hard limit, where
the database refuses them with a "No space left on device" error. Your database
does not crash when it reaches that limit: it keeps running and keeps answering
reads. Free space before you get there.

Deleting rows does not return the space by itself. The space is given back only
after the table is rewritten. Files are different: deleting a file frees its file
space at once, with no rewrite
([how to free file space](/pivobase/files#when-file-storage-is-full)). Do it one table at a time, with the SQL editor in
the console or with `psql`:

1. **Find the largest tables.** Run:

   ```sql
   SELECT relname, pg_size_pretty(pg_total_relation_size(oid)) AS size
   FROM pg_class
   WHERE relkind = 'r' AND relnamespace NOT IN ('pg_catalog'::regnamespace, 'information_schema'::regnamespace)
   ORDER BY pg_total_relation_size(oid) DESC
   LIMIT 10;
   ```

2. **Delete what you no longer need** from one table, for example old log rows:

   ```sql
   DELETE FROM my_logs WHERE created_at < now() - interval '30 days';
   ```

3. **Rewrite that table** so the space is given back:

   ```sql
   VACUUM FULL my_logs;
   ```

   `VACUUM FULL` writes a new copy of the table before it removes the old one, so
   it needs room equal to the size of the table. Start with the smaller tables
   and leave the largest one for last. Run the largest one only when the extra
   space above 500 MB is larger than that table, and never run two at once.
4. **Check the meter** on the backend page, or run
   `SELECT pg_size_pretty(pg_database_size(current_database()));`. When the
   size is under 500 MB again, writes work again.


## People signed in to your app

While your backend is suspended or asleep out of hours, it refuses every request
with a `402`, including the request that renews a person's sign-in. A person whose
sign-in cannot be renewed for more than an hour is signed out, and signs in again
once your backend is back. Nothing in your app has to change for that.

## When a renewal fails

On the day your backend renews, 2,900 DA is taken from your Pivobase credit
first, then from your wallet. If the money is not there, nothing is taken and
the backend is **suspended**:

- Your app receives `402` with the code `suspended`, and the message reads:

  ```
  This backend is suspended because its renewal was not paid. Its owner can top up on PivoCloud to resume it.
  ```

- Your data is kept. Nothing is deleted at this step. People signed in to your app
  may have to sign in again, as [described above](#people-signed-in-to-your-app).
- **Top up your wallet and the backend resumes by itself.** A new period of 30
  days starts at that moment, with a full 400 hours, and its price is taken from
  the amount you added. There is nothing else to press.

If it is not paid, the backend is **permanently deleted 30 days after the
suspension**, with its data and its backups. An email names the exact date 7 days
before. After that, nothing can bring it back, so download a backup from the
backend page if you want to keep your data.

A backend that has never started, for example a create that failed on our side,
is refunded to where the money came from and is not renewed.
