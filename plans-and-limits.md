---
title: What do my plan's limits mean?
description: "What the memory, processor and included storage of an app plan or database tier mean, what happens when your app or database goes past them, how to move to a bigger plan or tier, and how a change to our plans reaches existing apps and databases."
last_verified: 2026-12-06
---

Every app plan and database tier comes with a set of resources. The current
amounts and prices are on [the pricing page](https://pivocloud.com/pricing), and
only there, so this page never goes out of date when a plan changes. This page
explains what each resource means and what happens when you reach it.

## Memory

**What it means.** Each app has an amount of memory set by its plan. Your app
and everything it starts share that amount.

**When you reach it.** If your app uses more memory than its plan includes, it
may slow down first. Then the system stops one of the processes in your app,
usually the one using the most memory. If it stops your app's main process, your
app restarts by itself. The health history in the console then shows
`Stopped because it ran out of memory.` followed by the memory your app's plan
gives it, and `Container recovered` once the app is back. If this keeps happening, the
badge on your app reads `Keeps crashing`. If it stops another process,
your app keeps running without it. Its log history gets a line for each
process the system stops. If your app stops for any other reason, the
health history shows `Container exited unexpectedly`, then `Container recovered`.
PivoCloud does not send you a message before the limit is reached.

**How to move up.** Change the app to a plan with more memory. See
[Moving up](#moving-up).

## Processor

**What it means.** Each app has a share of processor time set by its plan.

**When you reach it.** An app that asks for more processor time than its share
runs slower. It keeps running and it is not restarted.

**How to move up.** Change the app to a plan with a bigger processor share. See
[Moving up](#moving-up).

## Included storage

**What it means.** Each database tier includes an amount of storage. It is an
amount that is included in the price. It is not a limit that blocks you.

**When you reach it.** Nothing happens automatically. PivoCloud measures the
size of each running database. If a database grows past its included storage, we
contact you before anything changes. Your database page also shows a message
when the database grows past its included storage. See
[When your app or database stays near a limit](#near-limit-hint). Your database is not blocked, and you are not
charged anything extra without talking to us first.

**How to move up.** Open a ticket from **Support** in the console and we move the
database to a higher tier. On the highest tier there is none to move to, so say in
the ticket what you need. See [Moving up](#moving-up) and
[getting help](/getting-help).

## Files in a bucket

File storage is beta, by invitation. An app whose account has been invited can have a
private bucket for its files. The amount of storage and the number of files depend on the
app's plan:

| Plan | Storage | Files |
|------|---------|-------|
| Lite | 1 GB | 40,000 |
| Starter | 5 GB | 200,000 |
| Dev | 20 GB | 800,000 |
| Studio | 50 GB | 2,000,000 |

**When you reach it.** New uploads are refused, and your files stay. Reading and deleting
keep working. The limit on the number of files is enforced as uploads arrive, and a burst
of uploads at the same moment can go slightly past it.

**How to move up.** Change the app to a plan with more storage. See [Moving up](#moving-up).
How to store files is on [how do I store my app's files in a private bucket](/storage/index).

## When your app or database stays near a limit {#near-limit-hint}

A message shows at the top of the app page or the database page, above the
tabs, so you see it on every tab. Memory, processor share and connections show
only after a long stretch near a limit. One short peak never shows them. Ran out
of memory shows after a single stop, and storage past included shows as soon as
a measurement is above the included amount. The message is on the page only.
PivoCloud does not send you an email or any other message about it.

The message has one of these kinds. When several are true, the page shows the
first one in this list.

- **Ran out of memory.** An app only. The system stopped your app's processes
  because of memory at any time in the last 7 days.
- **Memory.** For an app, the memory used stays at or above 85% of the plan's memory for at least 67% of the last 3 days. For a
  database, the memory used stays at or above 90% of the tier's memory for at least 67% of the last 3 days. The message
  goes away when it falls below 55%.
- **Processor share.** The app or database is slowed because it asks for more
  than its share. A stretch of time counts when it was held back at least 25% of the time while using at least 80% of its share. The message shows when that holds
  for at least 50% of the last 3 days, and goes away when it falls below 35%.
- **Connections.** A database only. The connections in use stay at or above
  80% of the maximum connections for at least 67% of the last 3 days. The message
  goes away when it falls below 55%.
- **Storage past included.** A database only. It shows as soon as the latest measurement is above the included storage.

**What to do.** For an app, choose `Change plan` on the message, or open the app,
choose `More actions`, then `Change plan`. For a database, choose `Write to us`
on the message, or open a ticket from **Support** in the console
([getting help](/getting-help)). We move it to a higher tier. On the highest tier
there is none to move to, so say in the ticket what you need. The link `See usage` on the message opens the
Usage tab with the graphs the message is computed from.

**When it does not show.** It never shows for the plan or tier with the most
resources, because there is nothing bigger to move to. The one exception is
storage past included on a database, which still shows. It never shows for a
stopped app or a stopped database. For an app, the memory banner on the app
page comes first, and then the message does not show. For a database, a storage
message needs a measurement from the last 6 hours, so a database that stopped
reporting shows none. A plan or tier change restarts the count, so the message
waits for new readings.

**Hiding it.** `Hide for 7 days` hides that kind of message in this browser for 7
days. A different kind of message still shows.

## Moving up

**An app** changes plan from the console. Open the app, choose `More actions`,
then `Change plan`. The app takes the new plan's resources at once, and a
running app restarts briefly to do it. It takes the new plan's price from your
next billing cycle. The full steps, and what the change does to
your bill, are on
[what does each button on my app page do](/apps/manage). Choosing the plan the
app is already on changes nothing.

**A database** cannot change tier from the console today. Open a ticket from
**Support** in the console and we move it to the higher tier (see
[getting help](/getting-help)). Moving a database to a higher tier means a new
database on that tier, with a new connection string and that tier's price.

Prices and resources of every plan and tier are on
[the pricing page](https://pivocloud.com/pricing).

## When we change our plans

Apps and databases you buy on or before 31 January 2027 keep their price and
resources as long as the subscription stays active.

31 January 2027 is the last day that counts (Algiers time). Anything you buy
after that date has no such promise, and its price may change
later. When you move an app to another plan, it takes that plan as it is on that
day.
