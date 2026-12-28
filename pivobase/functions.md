---
title: "Server functions: deploy, call and limit them with supabase-js"
description: "Every Pivobase backend runs your server functions (Supabase Edge Functions, written for Deno) and answers them at /functions/v1/name, so supabase.functions.invoke works as on supabase.com. How to deploy from the console, a folder, a zip or an AI tool, how to call a function, the key check, secrets, database webhooks, the last calls, the limits (20 MB per function, 500,000 calls per period), what happens when calls run out or the platform is busy, and the rules for outgoing traffic."
last_verified: 2026-12-15
---

## What a function is

A server function is a small piece of code that runs next to your backend, for work your app must not do in the
browser: a webhook from a payment partner, a call to an AI provider with a secret key, a job that needs the service
key. It is a Supabase Edge Function, so it is written in TypeScript or JavaScript for Deno, and an app built for
supabase.com works here with the same calls.

Each function answers at your backend's address followed by `/functions/v1/` and its name. Your own database, sign-in
and files are reachable from a function without leaving your backend, and the internet is reachable over HTTP and
HTTPS only, as [outgoing traffic](#outgoing-traffic) explains.

Functions run only when something calls them. A function call counts as activity like any other request, as
[why my backend sleeps and how it wakes](/pivobase/sleep-and-wake) explains.

## Deploy a function

A function is a folder with a file named `index.ts` in it. The folder name is the function's name. Put your
functions in `supabase/functions`, the same layout as the Supabase CLI uses:

```
supabase/functions/hello/index.ts
supabase/functions/_shared/cors.ts
supabase/config.toml
```

Code you share between functions goes in a folder that starts with an underscore, such as `_shared`. A `deno.json` or
an import map is read, and `npm:`, `jsr:` and `https:` imports are all allowed. Your dependencies are downloaded and
packed into the function when you deploy, never when it runs, so a call never waits for a package to download.

**From the console.** Open your backend, then `Functions`, and press `Deploy functions`. Choose one of these, as a
folder or as a zip of it:

- your project folder
- its `supabase` folder
- its `supabase/functions` folder
- one function's own folder

Each function is packed with its dependencies and answers at once. Deploying a function again replaces it with the new
version. If your choice holds `supabase/config.toml`, its `verify_jwt` setting for each function sets that function's
key check (see below). Without it, a new function has the key check on, as on supabase.com, and a function you deploy
again keeps the setting it had.

A function's file must be named `index.ts`. Files and folders named `.env`, `.env.` followed by anything, `.git` and
`node_modules` are never sent, at any depth and in any letter case. Set your secrets on the `Secrets` tab instead.

**From your AI coding tool.** A connected tool can list your functions, read one and deploy one, with the same
`list_edge_functions`, `get_edge_function` and `deploy_edge_function` tools as supabase.com. A read-only connection can
list and read functions and is refused a deploy. Secrets are set on the console page only, and the service key is never
returned to a tool. See [AI coding tools](/pivobase/ai-tools).

**One deploy at a time.** A backend takes one deploy at a time, and PivoCloud takes a limited number of uploads at once. A
deploy that arrives while another one is running is refused at once with `429`, the code `deploy_busy` and a
`Retry-After` header of 30 seconds. Nothing was read or changed, and the running deploy is not touched. Deploy again
after the wait. Your AI coding tool gets the same message as the tool's error.

**Names.** A function name has letters, numbers, hyphens and underscores, starts with a letter and has up to 64
characters. The names `deploy`, `secrets` and `main` are reserved, and two names that differ only by capital letters
cannot both exist.

**Deleting.** `Delete function` on a function's page removes its code. Calls to its address
fail from then on. Its recent calls stay in the list of last calls for up to a day, and show again if you deploy a
function with the same name. Your secrets stay. Deleting a function that is already deleted is not an error.

## Call a function

From your app, with `supabase-js`, which sends your key for you:

```js
const { data, error } = await supabase.functions.invoke('hello', {
  body: { name: 'World' },
})
```

From anywhere else, with `curl`. Send the anon key in the `apikey` header:

```bash
curl -X POST 'https://your-backend-address/functions/v1/hello' \
  -H 'apikey: your-anon-key' \
  -H 'Content-Type: application/json' \
  -d '{"name":"World"}'
```

A request that carries the key as `Authorization: Bearer` followed by the key is accepted as well, and so is the
`apikey` query parameter for a sender that cannot set a header. Your backend's address and keys are on
[connect your app](/pivobase/connect) and [keys](/pivobase/keys). The page of each function in the console shows its
address and these two examples filled in with your values.

**Browsers.** A browser asks permission before a call from another site, with a preflight request (`OPTIONS`). Your
backend answers that request itself and allows the headers the browser asks for, so a browser call works without any
code of yours. For the same reason a function's own code for `OPTIONS` never runs. The backend also sets the
allow-origin header on every answer, so a header of that name set by your function is dropped.

## The key check

Each function has a switch named `Check the caller's key`. It is the same setting as `verify_jwt` in
`supabase/config.toml`.

- **On** (the default). A call must carry your backend's anon key or service key. A call with no key is answered `401`
  with the message `No API key found in request`, and it never reaches your function.
- **Off.** Anyone who has the address can call the function. Use this for webhooks from payment partners and bots, who
  cannot send your key, and check the sender's signature in your function's code.

A call to a function with the check off wakes a sleeping backend. It is held while the backend wakes, for up to 8
seconds. If the wake takes longer, the answer is a `503` with the code `backend_waking` (see the table in
[Limits](#limits)). Calls with no key share one allowance per backend with sign-in links and file links, so a scanner guessing function names cannot keep
your backend awake. See [webhooks and a sleeping backend](/pivobase/webhooks).

## Secrets and the values always set

Open `Functions`, then the `Secrets` tab, to save a secret. Your function reads it with `Deno.env.get('MY_API_KEY')`.
A secret's value is shown once, when you type it, and never again. A new value reaches your functions within a few
seconds. Deleting a secret takes it away from your functions in the same way.

A backend can hold up to 100 secrets, and each value can be up to 48 KiB. A name has letters, numbers and underscores,
starts with a letter or an underscore and has up to 256 characters. Names that start with `SUPABASE_` are reserved.

Every function also gets these values, which you cannot change:

- `SUPABASE_URL`, an address that works only from inside your backend. Use it for calls to your own database API,
  sign-in and files. Do not give it to a browser or to another service: they cannot open it.
- `SUPABASE_PUBLIC_URL`, your backend's public address. Use it for any link or redirect you hand to a browser or to
  another service.
- `SUPABASE_ANON_KEY`, the anon key.
- `SUPABASE_SERVICE_ROLE_KEY`, the service key.
- `SUPABASE_DB_URL`, a direct connection to your database.
- `SUPABASE_FUNCTION_SLUG`, the name of the function that is running.

Never write a secret in the code of a function. The code is kept in your backups, as [backups](/pivobase/backups) says,
and secrets are stored encrypted and kept apart from the code.

## Database webhooks

A database webhook (a trigger that calls `pg_net` or a Supabase database webhook) runs inside your database. It cannot
use the public address of a function, because your database reaches the internet only through the outgoing rules
below. Each function's page in the console shows a second address, `URL for database webhooks`. Copy that one into the
webhook. It works only from your own database.

Calls from your database are checked and counted like any other call. If the function's key check is on, send the anon
key or the service key in the `apikey` header from the trigger, or turn off `Check the caller's key` for that
function. Without a key the call is answered `401`, and it never reaches your function. Every call that reaches your
function counts against your 500,000 calls. A call from `pg_net` with the key looks like this:

```sql
select net.http_post(
  url := 'URL for database webhooks, from the function page',
  body := '{"event":"example"}'::jsonb,
  headers := '{"Content-Type":"application/json","apikey":"your-anon-key"}'::jsonb
);
```

A service outside Pivobase that sends webhooks uses the public address, with the key check off. See
[webhooks and a sleeping backend](/pivobase/webhooks#a-function-as-a-webhook-target).

## The last calls

A function's page lists its calls from the last day, newest first, with the status, the duration and what your code
wrote with `console.log` and `console.error`. The page keeps the last 50 calls and up to 200 lines for each call.
Calls show a few seconds after they finish, and logs are kept for up to 1 day. When calls overlap, or while one is still
running, a log line can show under a neighbouring call.

## Limits

Each backend has these limits for its functions. They are the free plan limits of Supabase Edge Functions.

- **100 functions** per backend.
- **500,000 calls** in each 30 day period.
- **256 MB of memory** for a call.
- **2 seconds of CPU time** for a call.
- **150 seconds** from the start of a call to its end. Work you leave running with `EdgeRuntime.waitUntil` counts, and
  your backend stays awake while a call or its background work runs.
- **150 seconds without an answer** is a timeout.
- **20 MB for a function**, once it is packed with its dependencies. A function that uses `npm:@supabase/supabase-js`
  is about 8 MB.
- **20 MB for one deploy**, as a folder or a zip, before packing.
- **100 secrets**, up to 48 KiB each.
- **Outgoing ports.** Only ports 80 and 443 are open, so email through port 25 or 587 is refused. Send email through
  your provider's web API instead.

What a caller receives when a limit or a rule stops a call, and what the caller should do:

| Situation | Answer | What to do |
|---|---|---|
| No key, and the key check is on | `401`, `No API key found in request` | Send the anon key or the service key in the `apikey` header. |
| A key that works, with a user token that is not valid or has expired | `401`, with a code such as `UNAUTHORIZED_LEGACY_JWT`. Counted. | Sign the user in again, or refresh the session, then call again. |
| A name that is not deployed | `404` | Deploy the function, or fix the name. |
| The period's calls are used up | `402`, code `function_calls_used_up` (see [below](#when-function-calls-run-out)) | Do not retry. Calls answer again when the next period starts. |
| The backend is out of awake hours, or suspended | `402`, code `out_of_hours` or `suspended` (see [sleep and wake](/pivobase/sleep-and-wake) and [pricing and limits](/pivobase/pricing-and-limits)) | Do not retry. Out of hours ends when the next period starts, or when the owner starts it early. A suspended backend answers again once its renewal is paid. |
| The backend did not wake within the hold (20 seconds with a key, 8 seconds without) | `503`, code `backend_waking` or `backend_unavailable`, with a `Retry-After` header | Call again after the time in `Retry-After`. |
| The function used more memory or CPU time than allowed, or ran too long | `546`, `Function failed due to not having enough compute resources (please check logs)` | Look at the function's last calls, then make it lighter. |
| The function did not answer within 150 seconds | `504`, `Request idle timeout limit (150s) reached` | Make the work shorter, or run it in the background. |
| The function failed to start | `503`, `Function failed to start (please check logs)` | Look at the function's last calls, fix the code and deploy again. |
| No worker was free to start the function | `503`, code `WORKER_UNAVAILABLE` | Call again a little later. |
| The function was stopped while it was handling the call | `503`, code `WORKER_RECLAIMED` or `WORKER_REQUEST_CANCELLED` | Part of the work may already be done. Check that before you call again. |
| The platform has no room to start your functions | `503`, code `backend_busy` (see [below](#when-functions-are-busy)) | Call again after the time in `Retry-After`. |

A call refused at the gate is not counted against your 500,000 calls: the `401` for a call with no key, the `402`
answers, the `404`, the busy answer and the `503` answers for a wake that took too long. A call that reaches your
function is counted, whatever the function answers. That includes the `401` for a user token that is not valid, so a
`supabase-js` app whose session has expired still uses calls.

## When function calls run out

When the period's calls are used up, calls to your functions are refused until the next period starts. The answer is
`402` with this body, which `supabase-js` gives you in `FunctionsHttpError`:

```json
{
  "code": "function_calls_used_up",
  "message": "This backend's monthly function calls are used up. Its functions answer again when the next period starts.",
  "details": null,
  "hint": "https://docs.pivocloud.com/pivobase/functions#when-function-calls-run-out"
}
```

Nothing else stops. Your database, sign-in, files and API keep working, and you can still deploy functions and change
secrets. You are never charged for extra calls. We email you and show a banner on the backend page at 50, 80 and 100
percent of the calls. See [pricing and limits](/pivobase/pricing-and-limits#when-function-calls-run-out).

## When functions are busy

Rarely, the platform has no room to start your backend's functions at that moment. The call is then answered `503`
with the code `backend_busy`, the message `The backend is busy, try again shortly.` and a `Retry-After` header that
gives the wait in seconds.

Retry the same call after the time given. The call never reached your function, and it is not counted against your
included calls. A sleeping backend stays asleep when it is refused this way.

## Outgoing traffic

A function reaches the internet through a shared proxy, over HTTP (port 80) and HTTPS (port 443). Raw network
connections (`Deno.connect`) and email through SMTP are blocked, as are addresses inside PivoCloud and private
addresses. Calls to your own backend go straight there and never use this path.

These rules protect everyone from a runaway loop, mining or spam:

- Your functions and your database can each hold 50 connections open at once.
- Function code can send 1,000 requests a minute, all your functions together. Calls to your own backend count too, so a
  function that calls itself in a loop is held at this figure. Past it, `fetch` throws a `RateLimitError` until the
  minute is over.
- Your whole backend, the database included, can send 100,000 requests and 5 GB of data in any 24 hours. A normal app
  never comes near these figures.

Past a daily figure, your backend is slowed and not stopped. Outgoing requests still work, with 2 connections at a time,
until the totals of the last 24 hours fall back under both figures. The backend page and the Functions page say why and,
when it is known, until when. Nobody at PivoCloud is paged. A request beyond the connection limit fails at once, so retry it.

## What is not supported

- Studio's own `Edge Functions` screen. Manage functions on the `Functions` page of your backend in the PivoCloud
  console instead.
- The `create_edge_function_secret` tool. Set secrets on the `Secrets` tab.
- `supabase functions deploy` from the Supabase CLI, and deploy from GitHub.
- A separate download of your functions. They are part of your backup.
- Scheduled functions while your backend sleeps. `pg_cron` does not run while a backend sleeps, as
  [why my backend sleeps](/pivobase/sleep-and-wake) says.
- Extra calls for money. When calls run out you wait for the next period.
