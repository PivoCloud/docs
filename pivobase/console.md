---
title: How do I see and change my Pivobase data in the console
description: "How to open the console of a Pivobase backend, what each screen does (table editor, SQL editor, policies, functions, triggers, extensions, roles, users), which screens do not work yet, and why a console closes after 15 minutes without use."
# last_verified is left out on purpose: this page has not been read against a running console yet.
---

## What the console is

The console is where you see and change what is inside a backend. It is Supabase
Studio, the open source screen that Supabase projects use, running on your own
backend. It opens in a new tab and talks to your backend only.

If your app was built in Lovable, or you work with the Supabase CLI, you can paste
your migrations here and look at the tables they create.

### Beta

Pivobase is in beta. When Pivobase is open to your account, the console shows
`Backends` in the `Resources` group, and the console of a backend is available
from its page. What the beta means is on one page: [What the Pivobase beta means](/pivobase/beta).

## Open the console

1. Open `Backends` and open the page of your backend.
2. In the `Console` card, press `Open console`. The card is shown only when the
   console can open for that backend.
3. A new tab opens. If your browser blocks it, the card says
   `Your browser blocked the new tab. Allow pop-ups for this site, then press Open console again.`
   Allow pop-ups for this site and press the button again.

If your backend was sleeping, the new tab shows `Waking your backend` and opens the
console by itself after a few seconds. Opening a console wakes the backend, and a
backend does not go to sleep while its console is open.

The tab title says `Supabase`. That is the title Studio gives itself, and we do not
change it. Pivobase is not Supabase and is not affiliated with it.

A console link works once and for one minute, and only for the backend it was made
for. If you see `Open your console from PivoCloud`, go back to the page of your
backend and press `Open console` again.

## What each screen does

| Screen | What you can do | Works today |
|---|---|---|
| Table Editor | See, add, edit and delete rows. Create and change tables and columns. | Yes |
| SQL Editor | Run SQL as the `postgres` role, including a migration pasted from Lovable or produced by the Supabase CLI. Queries you save are kept. | Yes |
| Authentication, Users | See your app's users, add a user, change or delete one. | Yes |
| Authentication, Policies | Turn row security on and write policies for your tables. New tables get row security on by default, see [row security on new tables](/pivobase/keys#row-security-on-new-tables). | Yes |
| Database, Functions | Create and change database functions. | Yes |
| Database, Triggers | Create and change triggers. | Yes |
| Database, Extensions | Turn the supported extensions on and off. | Yes |
| Database, Roles | See the roles of the database and create new ones. | Yes |
| Storage | Create buckets, upload and download files, and write the policies that decide who can read and write them. See [files](/pivobase/files). | Yes |
| Database, Publications, and the `Enable Realtime` toggle of a table | Choose which tables send their changes live to your app. See [live changes](/pivobase/realtime). | Yes |
| Realtime inspector | Watch live messages from inside the console. | Not yet |
| Edge Functions | Functions that run on the backend. Studio's own screen does not work. Deploy and manage them on the `Functions` page of your backend in the PivoCloud console: see [server functions](/pivobase/functions). | Use the PivoCloud page |
| Logs and reports | Logs, usage reports and the advisors that read them. | Not yet |
| Project settings that belong to the Supabase platform | Billing, compute size, custom domain, pausing a project. | Do not apply |

A screen that does not work yet is still visible in the console, and you may see an
error or an empty page on it. Nothing is broken on your backend when that happens.
We work on the Realtime inspector first, and on logs and
reports after it. We do not give dates here. The settings that belong to the Supabase
platform do not apply to Pivobase, because the platform around your backend is
PivoCloud: you pay, size and manage a backend from its page in the PivoCloud
console.

Your app does not need the console. A table you create in the SQL Editor is
readable from `supabase-js` as soon as it exists, without any extra step.

## Why a console closes

A console that nobody uses is closed after 15 minutes. It also closes sooner when
another console needs the room and yours was not in use. Each place that runs
consoles can hold ten open at a time, and a console that is in use is never closed
to make room.

When a console is closed, its tab shows `Console paused` with a `Reopen console`
button. Your data and your saved queries are safe, because they are kept with your
backend and not in the tab. Press `Reopen console`, or reload the tab, and it opens
again.

If all ten places are in use and none can be freed, the tab shows
`All consoles are busy` and your place in line. Keep the tab open: it opens your
console by itself as soon as a place is free. You can switch to another tab while
you wait.

A console also closes while your backend regenerates its keys, restores a backup or
upgrades. Its tab then shows `Open your console from PivoCloud`. When the page of
your backend shows the backend as active, press `Open console` on that page again.

A console also closes when your backend is deleted, and the queries saved in it
are deleted with it. Copy the ones you want to keep first.

## If something does not open

| What you see | What to do |
|---|---|
| `Your backend is busy right now. Try again in a moment.` | The backend is regenerating keys, restoring or upgrading. Try again when its page shows it as active. |
| `The console is not available right now. Try again in a few minutes.` | Wait a few minutes and press `Open console` again. Your backend and your app are not affected. |
| `Your console could not start` | Press `Try again`. If it keeps failing, use `Contact support` on that page. |
| `This request was refused` | A request for your data, or a change to it, reached the console from outside its own tab. Open the console from the page of your backend and try again there. |

## What is kept

Your tables, policies, functions and users live in your backend, and your saved
queries are kept for it. Closing a console loses none of them. The page on backups
says what the daily backup keeps and how to restore it.
