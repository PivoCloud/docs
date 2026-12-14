---
title: "Live changes: receive database changes, broadcast and presence with supabase-js"
description: "Every Pivobase backend sends database changes, broadcast and presence to your app with the same supabase-js calls as supabase.com. How to choose tables, subscribe, refetch after a reconnect, the limits, and why a live connection uses awake hours."
last_verified: 2026-12-14
---

## What you get

Every backend can push live changes to your app, and your app receives them with
`supabase-js`, the same calls it would use on supabase.com. Three things work:

- **Database changes.** Your app is told when a row is inserted, updated or
  deleted in a table you chose.
- **Broadcast.** Your app sends a small message to a channel and everyone
  subscribed to that channel receives it. Nothing is stored.
- **Presence.** Your app shares a small state, for example who is online in a
  room, and every subscriber sees the list change as people join and leave.

Private channels work as on supabase.com: you write your own policies on
`realtime.messages` to say who can send and receive on a channel. There is
nothing to turn on for your backend. The only choice you make is which tables
send their changes.

## Choose which tables send changes

A new table sends nothing until you add it to the `supabase_realtime`
publication, which is empty on a new backend. There are three ways, and all
three do the same thing:

- In the console, open the table in the Table Editor and use its `Enable
  Realtime` toggle.
- In the console, open `Database`, then `Publications`, and add the table to
  `supabase_realtime`.
- In the SQL Editor or with `psql`, run:

  ```sql
  alter publication supabase_realtime add table public.messages;
  ```

Two timings to know when you add a table:

- When the publication was empty before, changes start flowing within about a
  minute of adding the first table, not instantly.
- An app that subscribed before you added the table does not receive its
  changes until it subscribes again (reloading the page is enough).

To stop a table from sending changes, turn the toggle off, remove it in
`Publications`, or run `alter publication supabase_realtime drop table
public.messages;`.

## Receive changes in your app

Create the client as shown on [connect your app](/pivobase/connect), then
subscribe to the table:

```js
// A signed-in user: give Realtime their token BEFORE you subscribe.
const { data: { session } } = await supabase.auth.getSession()
await supabase.realtime.setAuth(session.access_token)

const channel = supabase
  .channel('messages-feed')
  .on(
    'postgres_changes',
    { event: '*', schema: 'public', table: 'messages' },
    (payload) => {
      console.log(payload.eventType, payload.new, payload.old)
    }
  )
  .subscribe((status) => {
    if (status === 'SUBSCRIBED') {
      // Also runs again after every reconnect: load the rows you may have missed.
      refetchMessages()
    }
  })

// Later, when the page no longer needs the changes:
await supabase.removeChannel(channel)
```

Three things in this code matter:

1. **Await `setAuth` before you subscribe.** Until you do, the connection
   carries your anon key and row security runs as the anonymous role, so a
   signed-in user receives nothing from a table that only signed-in users can
   read.
2. **Refetch when the status is `SUBSCRIBED`.** `supabase-js` reconnects by
   itself after a network drop, and changes made while the connection was down
   are not replayed. Loading the rows again on every `SUBSCRIBED` covers the
   gap.
3. **Close what you do not use.** `removeChannel` ends a subscription. An open
   connection keeps your backend awake, see
   [live connections and awake hours](#live-connections-and-awake-hours).

### Row security decides what each subscriber receives

Database changes follow your row security policies, as on supabase.com. A
subscriber receives a change only for rows their own policies let them read, so
the policies you already wrote for `select` protect live changes too. Your
service key bypasses row security, here as everywhere, so keep it in your own
server code and never in a browser.

## Broadcast and presence

Broadcast and presence need no table and no publication:

```js
const room = supabase.channel('room-1', { config: { presence: { key: 'user-42' } } })

room
  .on('broadcast', { event: 'cursor' }, ({ payload }) => console.log(payload))
  .on('presence', { event: 'sync' }, () => console.log(room.presenceState()))
  .subscribe(async (status) => {
    if (status !== 'SUBSCRIBED') return
    await room.send({ type: 'broadcast', event: 'cursor', payload: { x: 10, y: 20 } })
    await room.track({ name: 'Amina' })
  })
```

A broadcast message is delivered to the subscribers who are connected at that
moment and is not kept. For a private channel, add `config: { private: true }`
to the channel and write your policies on `realtime.messages`.

## Limits

Each backend has these limits:

- **200 concurrent connections.**
- **100 messages per second.**
- **100 channel joins per second.**
- **100 channels per connection.**
- **20 presence messages per second.**
- **256 KB broadcast payload.**
- **1,024 KB database-change payload.**

They are listed with the rest of the plan on
[what a backend costs and what happens at its limits](/pivobase/pricing-and-limits#live-changes).

Going over a limit is refused by Realtime itself. A connection above the 200th
is not accepted, and `supabase-js` reports the channel in an error status
(`CHANNEL_ERROR` or `TIMED_OUT`) while the first 200 keep working. Changes
above the messages per second limit are dropped, not queued, so a table that
changes faster than that does not reach your app in full: treat live changes as
a signal to refetch for busy tables.

## Live connections and awake hours

A backend with an open live connection stays awake and uses your awake hours,
even when nobody calls its REST API. A page left open all month uses the 400
included hours in about 17 days. When a backend sleeps, its live connections
reconnect by themselves once it is awake again, and changes made in about the
first 30 seconds after that can be missed. The details are on
[why my backend sleeps and how it wakes](/pivobase/sleep-and-wake#live-connections).
