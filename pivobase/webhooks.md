---
title: Webhooks and a sleeping backend
description: "What a webhook sender sees when it calls a Pivobase backend that is asleep: the request is held while the backend wakes, what a 503 with Retry-After means, what to set in the sender, and how to avoid storing the same event twice."
last_verified: 2026-12-15
---

## What happens when a webhook reaches a sleeping backend

A backend that gets no request for 15 minutes sleeps. When a webhook arrives, the request is held while the backend wakes. We measured about 3 to 4 seconds for a backend that was fully asleep. Then the request is answered as usual. The request that woke the backend counts as activity like any other.

What wakes a backend is in [Why my backend sleeps and how it wakes](/pivobase/sleep-and-wake#what-wakes-it).

## When the wake takes longer than the hold

The hold is 20 seconds for a request that carries a key, and 8 seconds for a request with no key. Past the hold, the answer is `503` with a `Retry-After` header and the code `backend_waking`. The backend is still starting, and a retry after the wait usually finds it awake. The `503` answers are listed in [If you get a 503 with Retry-After](/pivobase/sleep-and-wake#if-you-get-a-503-with-retry-after).

## What to set in the sender

- Retry on `503` and on a timeout, after the `Retry-After` wait, a few times at most.
- Where the sender lets you choose, set its timeout above 20 seconds.
- Check your sender's own retry policy, because each sender has its own.

## Several requests at once

Several requests can arrive while one backend wakes. Each of them waits up to its own hold and is then answered. A sender can receive any of the answers below.

## The other answers a sender can get

- `503` with `Retry-After` and the code `backend_waking`, `backend_busy` or `backend_unavailable`. Each is explained in [If you get a 503 with Retry-After](/pivobase/sleep-and-wake#if-you-get-a-503-with-retry-after).
- `402` when the backend is suspended or out of awake hours. See [Sleeping because the awake hours ran out](/pivobase/sleep-and-wake#sleeping-because-the-awake-hours-ran-out).

Retry `503` answers and timeouts. Never retry a `402`, because it does not clear by itself.

## A function as a webhook target

A [server function](/pivobase/functions) can receive the webhook, so your backend handles the event without any other
server. There are two addresses, and each function's page in the console shows both:

- **From outside, the public address.** A payment partner or a bot calls your backend's address followed by
  `/functions/v1/` and the function's name. These senders cannot send your key, so turn off `Check the caller's key`
  for that function and check the sender's signature in your function's code. A call to a function with the check off
  wakes a sleeping backend like any webhook above, and shares the allowance for calls without a key.
- **From your own database, the `URL for database webhooks`.** A database webhook or a `pg_net` call runs inside your
  database, where the public address does not work. Copy the second address of the function's page into the webhook.
  It works from your own database only. The call is checked and counted like any other: if the function's key check is
  on, send the anon key or the service key in the `apikey` header from the database, or turn off the check for that
  function. Without a key the answer is `401`. Every call that reaches the function counts against your 500,000 calls.
  The [functions page](/pivobase/functions#database-webhooks) shows an example.

A function can also be called with the key, from a sender that can set a header: send the anon key in the `apikey`
header, as the [functions page](/pivobase/functions#call-a-function) shows. The retry advice above applies to a function
too.

## The same event twice

A sender that retries after a timeout can deliver an event your backend already stored. Store each event once, by its id, for example with a unique column on the event id, and ignore an event whose id you already have.

## Keys for a sender that cannot set headers

The gateway also accepts the key as the `apikey` query parameter, for a sender that cannot set a header. Use the anon key, with row-level security policies that allow only the insert the webhook needs. Never put the service key in a webhook URL, because the sender stores the URL. What each key is for is in [keys](/pivobase/keys).
