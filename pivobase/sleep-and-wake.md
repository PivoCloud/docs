---
title: Why my backend sleeps and how it wakes
description: "A Pivobase backend sleeps after 15 minutes with no request and no open live connection, and wakes by itself on the next one. What keeps a backend awake, what does not run while it sleeps, what Active and Sleeping mean, and what to do about a 503 with Retry-After."
last_verified: 2026-12-15
---

## What sleeping is

After 15 minutes with no request and no open live connection, your backend sleeps. Its database, its sign-up
and login service and its REST API stop, so a backend that nobody uses takes no
memory and uses none of your awake hours. The monthly price still applies;
see [what a backend costs](/pivobase/pricing-and-limits).

Your data stays where it is. Nothing is deleted when a backend sleeps, and your
URL and your keys do not change.

## What wakes it

The next request wakes it, with no button to press. Five kinds of request do:

- **A request that carries your anon key or your service key.** This is every
  normal call from `supabase-js`, from your app or from your own server code.
- **The links that finish a sign-in.** When a person is sent back to your
  backend to complete a login, that request wakes it too, even though it carries
  no key.
- **Public and signed file links.** A link to a file in a public bucket, or a
  signed link, wakes it with no key, and the time it then stays awake counts
  toward your awake hours. See
  [links wake a sleeping backend](/pivobase/files#links-wake-a-sleeping-backend).
- **A live connection that carries your anon key or your service key.** Opening
  a live connection with `supabase-js` wakes the backend like any call with a
  key. One without a key never does. See [live changes](/pivobase/realtime).
- **A call to a server function whose key check is off.** It wakes the backend with
  no key, and shares the allowance for calls without a key. See
  [the key check](/pivobase/functions#the-key-check).

A request with no valid key, to any other address, gets the same `401` answer as
always and does not wake anything. So does a call with no key to a server function
whose key check is on.

The first answer after a sleep takes a few seconds. We measured about 3 to 4
seconds for a backend that was fully asleep. The request is held and then
answered normally, so your app sees a slow first call and not an error. Every
call after that runs at normal speed.

The links that finish a sign-in, file links and calls to a function with the key check off wait for a shorter time
than a call with a key. If the wake takes longer than that, a sign-in link shows a short page with `backend_waking`
instead of your app, and a file link or a function call answers `503` with the same code. Pressing Sign in again, or
opening the link again, a few seconds later works.

## What keeps it awake

The 15 minutes count from the last activity, so a backend stays awake while
people use it. These keep it awake:

- any request, including the one that woke it
- a request that is still running: a long request is never cut off by sleep
- work we are doing on the backend for you that you asked for, for example while
  we regenerate its keys
- an open live connection, see below

Backups and upgrades do not keep a backend awake. A sleeping backend that has not
been used since its last backup is left asleep. If it was used since, we start it
briefly for the backup or the upgrade. This does not restart its 15 minutes and
does not count as use, so you are not billed for it. A backend that nobody uses
still sleeps on schedule.

When the last activity is over, the 15 minutes start again.

### Live connections

An open live connection keeps the backend awake and uses awake hours, for as long
as it stays open, even when nobody calls the REST API. A page left open all month
uses the 400 included hours in about 17 days, and then the backend sleeps until
the next period (see [sleeping because the awake hours ran out](#sleeping-because-the-awake-hours-ran-out)).
Close the subscriptions you do not need with `removeChannel`. The 15 minutes start
once the last live connection has closed and no request is running.

When the backend is put to sleep while connections are open, because its hours ran
out or it is suspended, `supabase-js` reconnects by itself once the backend is
awake again. Changes made in about the first 30 seconds after it is awake again
can be missed, so refetch your data after a reconnect, as
[live changes](/pivobase/realtime#receive-changes-in-your-app) shows.

## What does not run while it sleeps

A sleeping backend runs nothing. Two things you may rely on are affected:

- **Scheduled jobs inside the database**, such as `pg_cron`, do not run while the
  backend sleeps. They run again once something wakes it, and they do not catch
  up on the runs they missed.
- **Anything that waits for a timer inside the backend** does not fire while the
  backend sleeps.

If a task must run at a fixed time whatever happens, trigger it from outside, for
example from your own server with a call that carries your service key. That call
wakes the backend, and the task runs.

## What the backend page shows

The backend page and the list of your backends show one of two words next to the
backend:

- `Active`: the backend is awake and answering.
- `Sleeping (wakes on the next request)`: the backend is asleep. You do not need
  to do anything. Copying your keys and reading your URL work the same while it
  sleeps, and opening the console does not wake it.

The page shows the state at the moment it was loaded. Reload the page to see the
current one.

If the platform has not heard from your backend for a few minutes, the page shows
`Active` rather than an old `Sleeping` state.

While a backend is being created or its keys are being regenerated, the page
shows `Setting up` or `Updating keys` instead, whatever the sleep state.

## If you get a 503 with Retry-After

In rare cases the backend cannot answer right away, and the answer is `503` with a
`Retry-After` header. The body has an error code that says why:

- `backend_waking`: the backend was still starting when the wait ran out. Retry
  once.
- `backend_busy`: the platform is very busy and could not start your backend at
  this moment, or too many links and function calls without a key woke your backend in a short time
  (see [links wake a sleeping backend](/pivobase/files#links-wake-a-sleeping-backend)).
  Retry after the wait in `Retry-After`.
- `backend_unavailable`: the backend failed to start a moment ago, and the
  platform waits before it tries again. Retry after the wait in `Retry-After`.
  The wait starts at 30 seconds and can grow to 5 minutes if the backend keeps
  failing to start. If it does not clear, open a ticket from
  **Support** in the console ([getting help](/getting-help)).

In all three cases, wait for the number of seconds in `Retry-After`, then send the same
request again. Nothing was done by the first attempt, so retrying is safe.

`supabase-js` does not retry by itself. In your own server code and in scheduled
tasks, retry on `503` with the wait the header gives, a few times at most. In a
browser app a single retry after the header's wait is enough for the rare case.

## Sleeping because the awake hours ran out

Each 30 day period includes 400 awake hours. When they are used up, your backend
sleeps until the renewal of the next period runs (later on the date the backend page shows, or the next morning), and a request no longer wakes it: your app gets a
`402` answer with the code `out_of_hours`. This is different from the sleep above,
which ends on the next request. You can wait for the next period or start it now
from the backend page. The backend page shows `Sleeping (out of hours)`. What
counts as awake time, and how to start the next period, are on
[what does a backend cost and what happens at its limits](/pivobase/pricing-and-limits#when-hours-run-out).
