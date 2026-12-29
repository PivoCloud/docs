---
title: What is a Pivobase backend
description: "A Pivobase backend gives your supabase-js or Lovable app a database, sign-up and login, and an API. It is in beta. This page says what works now, what does not work yet, and what to expect from sign-ups and logins."
last_verified: 2026-12-18
---

## What a Pivobase backend is

A Pivobase backend is a ready-made backend for an app that talks to Supabase.
You create one from the console with a single name, and you get back a URL and
two keys. Paste them into your app and it connects, the same way it would
connect to a Supabase project.

A backend gives your app three things:

- a PostgreSQL database that belongs to this backend alone
- sign-up and login for your app's own users
- a REST API over your tables

It works with `supabase-js`, and with apps built in Lovable, which use
`supabase-js` underneath. The page on connecting an app has the exact values for
both.

### Beta

Pivobase is in beta. When Pivobase is open to your account, the console shows a
`Backends` item in the `Resources` group. If it does not, Pivobase is not open to
your account yet and there is nothing to enable. If you already have a backend, you keep
seeing `Backends` even when we close the beta to new backends. The beta has no uptime promise,
and its limits are on one page: [What the Pivobase beta means](/pivobase/beta).

### Create a backend

1. Open `Backends` and press `Create backend`.
2. Type a name. The name is only for you. It is not part of the URL, and nobody
   else sees it.
3. Press `Create backend` again. The console takes you to the backend's page,
   which says `Setting up your backend` and updates by itself when it is ready.

When it is ready, the page shows your URL, your two keys and a box with the code
to connect your app.

When the platform is very busy, setting up can take a couple of minutes longer.
If it still cannot start your backend, the page shows `Failed`. Create a new
backend a few minutes later.

### What works now

- Creating a backend and reading its URL and keys.
- The anon key and the service key, with the service key hidden until you ask
  for it.
- Regenerating both keys when one has leaked.
- Sign-up with an email address and a password, and login with the same.
- The REST API and the database, from `supabase-js` or from plain HTTP.
- A daily backup of every backend, kept for 7 days, that you can download from
  the backend page: [Backups: what is kept and how to restore](/pivobase/backups).
- Emails to your users: sign-up confirmation, password reset and the other four,
  through the built-in sender or your own Brevo or Resend key. See
  [How your backend sends emails to your users](/pivobase/auth-emails) and
  [Sign-up and URL settings](/pivobase/auth-settings).
- Login with Google for your users, once you paste your Google client ID and secret:
  [How to let your users log in with Google](/pivobase/google-login).
- Files: upload, download and share them from `supabase-js`, under storage policies you
  write: [Files: upload, download and share with supabase-js](/pivobase/files).
- Live changes: your app receives your database's changes, broadcast and presence:
  [Live changes](/pivobase/realtime).
- Your AI coding tool, connected once for your account, creates and changes tables on the
  backend of the project it works in: [How do I connect my AI coding tool to my Pivobase backends](/pivobase/ai-tools).
- Server functions, deployed from the console or by your AI tool and called with `supabase.functions.invoke`, with
  secrets, a key check per function, database webhooks and the last calls with their logs: [server functions](/pivobase/functions).
- A console for each backend, to see and change your tables, run SQL, write policies
  and manage users: [How do I see and change my Pivobase data in the console](/pivobase/console).

### What does not work yet

- **Deleting a backend is not in the console yet.** Open a ticket from
  **Support** in the console if you need one removed. See
  [getting help](/getting-help).

### Sleep and wake

A backend that gets no request for 15 minutes sleeps, and the next request wakes
it by itself after a few seconds. The page on why a backend sleeps and how it
wakes says what keeps it awake, what does not run while it sleeps and what to do
with a `503` answer: [Why my backend sleeps and how it wakes](/pivobase/sleep-and-wake).

### Login limits

Logins are rate limited, as they are on supabase.co. The limit is counted per
network address, not per user. Two users who sit behind the same address, for
example in one office or one school, share one limit. If a group on one network
all log in at the same moment, some of them may be asked to wait a little.

### What comes next

We are working on more of what a Supabase project offers, one piece at a time.
We do not give dates here. This page lists what works today, and it is updated
when that changes.
