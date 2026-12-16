---
title: How do I connect my AI coding tool to my Pivobase backends
description: "How to connect Lovable, Replit Agent, Claude Code, Codex, Cursor or Antigravity to your Pivobase backends once, so it can create and change tables, run SQL and generate types on the right backend in every project. Covers how your tool picks the backend, all backends or a pick, the read-only address, locking a tool to one backend, what your AI provider sees, the backup taken before each migration, preview sign-in addresses and what is not available yet."
# last_verified is left out on purpose: this page has not been read against a running staging backend yet.
---

## What your AI tool can do

An AI coding tool connected to your account can create and change tables, run SQL, list your tables and
migrations, generate the types for your app, read the Supabase documentation and add a sign-in address for a
preview of your app. It runs the SQL and the schema changes itself through the connection, so you do not paste SQL
into a console.

You connect it once. It works on all the backends you approve, and every call names the backend it works on, so
each of your projects reaches its own backend and no other.

The tool talks to PivoCloud through an MCP address. MCP is the open standard these tools use to call outside
services.

## Where the address is

1. Open `Backends`. The `Connect your AI tool` card on that page shows the address of your account.
2. The page of each backend shows the same address in its own `Connect your AI tool` card.
3. The card shows two addresses, each with a copy button:
   - `MCP URL` gives your tool read and write access.
   - `Read-only MCP URL` gives your tool read access only.
4. Paste one of them into your tool, as shown below for each tool.

The card is shown only when AI tools are switched on for Pivobase. The account address is
`https://api.pivocloud.com/mcp/pivobase`. The read-only one ends with `?read_only=true`. Copy them from the card,
do not type them.

Every tool works the same way after you paste the address. The tool opens a PivoCloud page, you sign in with
PivoCloud, and you approve. On that page you choose which backends the tool may reach and whether it may write
(see below).

If the page says `This backend is no longer available`, the backend was deleted or could not be created, and nothing was connected. Choose another backend on the approval page. If it says `This backend is not in your account`, you are signed in with a PivoCloud account that does not own the backend. Sign out, then sign in with the account that owns it.

## Project instructions

The connection gives your tool direct access to your backends, so your tool runs the SQL itself and should never ask
you to paste SQL into a console. Some tools still do, especially when they were not told which backend a project
uses. To stop that, copy the `Project instructions` block from the `Connect your AI tool` card on the page of that
backend and paste it into AGENTS.md or CLAUDE.md at the root of your repository, or into your Lovable project's
Instructions. The card fills in the name and the address of your backend. The address is the same one as
`VITE_SUPABASE_URL`. With the account address, this block is how your tool knows which backend a project uses. The
card on the `Backends` list has no block, because it names no single backend.

```text
# Database

This project uses the Pivobase backend named my-backend, at https://my-backend.pivobase.example. It is the address in VITE_SUPABASE_URL.

- Use the Pivobase connector for this backend for every database change: tables, columns, policies, functions and data.
- Run SQL yourself through the connector. Never ask me to paste SQL into a console or a SQL editor.
- Deploy server functions in supabase/functions through the connector. Set their secrets on the PivoCloud page, never in code.
```

## Lovable

1. In Lovable, open the settings for connectors and add a custom MCP server.
2. Paste the `MCP URL` of your account.
3. Sign in with PivoCloud when Lovable asks, and approve.
4. Paste the project instructions from the card into your Lovable project's Instructions. A Lovable connector is
   shared by all your Lovable projects, so the instructions are what tell each project which backend it uses.

## Replit

1. In Replit, add an MCP server to your Replit Agent.
2. Paste the `MCP URL` of your account.
3. Sign in with PivoCloud when Replit asks, and approve.

## Claude Code

Run this command in your terminal, with the address from the card:

```
claude mcp add --transport http --scope user pivobase https://api.pivocloud.com/mcp/pivobase
```

`--scope user` makes the connection work in every project. Without it, Claude Code adds it to the current folder only, and in your other projects your tool has no Pivobase tools.

Then start Claude Code, run `/mcp`, choose `pivobase`, sign in with PivoCloud and approve.

## Codex

Run this command in your terminal, with the address from the card:

```
codex mcp add pivobase --url https://api.pivocloud.com/mcp/pivobase
```

Sign in with PivoCloud when Codex opens the page, and approve. If Codex does not open it, run this command with the
same server name, then approve:

```
codex mcp login pivobase
```

## Cursor

Add an entry to `~/.cursor/mcp.json` in your home folder, with the address from the card, so the connection works in every project:

```
{
  "mcpServers": {
    "pivobase": {
      "url": "https://api.pivocloud.com/mcp/pivobase"
    }
  }
}
```

A `.cursor/mcp.json` file inside one project works in that project only.

Cursor then shows a sign-in button for the server. Sign in with PivoCloud and approve.

## Antigravity

1. In Antigravity, add a custom MCP server.
2. Paste the `MCP URL` of your account.
3. Sign in with PivoCloud when Antigravity asks, and approve.

## How your tool picks the backend

In each project, your tool reads `VITE_SUPABASE_URL` or `SUPABASE_URL` and uses that backend. The project
instructions above name it too. If the project names no backend, your tool lists your backends and asks you which
one to use. It never picks one by itself, even when you have only one.

A backend outside what you approved is refused. Your tool then reads the sentence below and offers the backends it
can reach:

- No backend in reach of the connection: `No backend this connection can reach matches that project_id. Call list_projects, then ask the user which backend to use.`
- No backend at all: `This connection can reach no backend yet. Ask the user to create one on PivoCloud.`

## All your backends or a pick

On the approval page you choose `All my backends` or `Only these`, and then the backends. `All my backends` also
covers the backends you create later. With `Only these`, a backend you create later stays out of reach until you
connect again. To change a pick, revoke the connection in `Integrations`, under `AI agents`, and connect again.

## Lock to one backend

Use the address on the page of one backend when a tool must reach that backend only. That address looks like
`https://api.pivocloud.com/mcp/pivobase/` followed by the reference of the backend, and a tool connected with it cannot reach your other backends. The page of the backend
also has its read-only form.

> **Your backend's data will reach your AI provider**
> Your AI tool can read the tables of this backend. It sends what it reads to the AI provider you use with it, such as Anthropic or OpenAI. That provider handles the text under its own terms. Your tables can contain your users' personal data.

## Read-only

Use the `Read-only MCP URL` when you want your tool to look but not touch. The account form of it never writes, on
any backend. A read-only connection can list
tables, extensions and migrations, run queries, generate types, read advisors and project issues, read the project
URL and the publishable keys, and search the documentation. The
database itself refuses any write from it, so a tool that tries to change something gets an error and nothing
changes. Tools that change the schema, and the tool that adds sign-in addresses, answer that the connection is
read-only.

## What your AI provider sees

> **Your backends' data will reach your AI provider**
> Your AI tool can read the tables of the backends you allow. It sends what it reads to the AI provider you use with it, such as Anthropic or OpenAI. That provider handles the text under its own terms. Your tables can contain your users' personal data.

Read only stops your tool from changing your backends. It does not stop your tool from reading them. Whatever the
tool reads reaches your AI provider.

If your tables hold personal data, do not let the tool reach that backend. Approve only the backends that have no
personal data, or lock the tool to one of them.

## Server functions

Your tool can list your server functions, read one and deploy one, with the tools `list_edge_functions`,
`get_edge_function` and `deploy_edge_function`. A function it deploys is live at once, under the same limits as a
deploy from the console: up to 20 MB for a function, and `index.ts` as its entry file. A read-only connection can list
and read functions and is refused a deploy. A deploy from a tool sets the key check to what the tool sends, and to on when it sends nothing. So a tool that redeploys a webhook function must send the setting again, or the sender gets `401`. Secrets are set on the `Secrets` tab of the Functions page, never through
a tool, and a tool never receives the service key. See [server functions](/pivobase/functions).

## Migrations and backups

Before your tool applies a migration, PivoCloud makes sure a backup of your backend from the last 15 minutes
exists. If the last backup is older, PivoCloud takes a new one first and the tool waits for it. If the backup
cannot be taken, the migration is not applied and the tool is told to retry. Running a plain SQL query does not
take a backup, so a query that changes data has no backup of its own.

To go back, restore the backup the same way as any other backup. The steps are on
[Backups: what is kept and how to restore](/pivobase/backups).

Three things to know:

- A restore brings your tables back but empties the migration history. After a restore, the list of migrations
  your tool sees is empty, and the next migration it applies becomes the new start of the history.
- If you ran SQL by hand before you connected a tool, that SQL has no row in the migration history. The first
  migration your tool applies sets the baseline, and the tool can read your tables to see what is already there.
- Two migrations applied in the same second collide, because the history is keyed by the second. The second one
  fails. Ask your tool to apply them one after the other.

If a call is cut off and the tool cannot tell whether it was applied, it is told to check the list of migrations
or tables before it retries.

## Sign-in from a preview address

Many tools run your app on a preview address, such as `https://my-app.lovable.app`. Sign-up and login only send
users to addresses in your redirect URLs. Your tool can add one for you with the `add_auth_redirect_url` tool.

It follows the same rules as the settings page, which are on
[Authentication settings](/pivobase/auth-settings#redirect-urls), with one more: it refuses an address with a
wildcard in the part of the name you own, such as `https://*` or `https://*.com`, and an address with a user name
or password in it. `https://*.lovable.app` is accepted. Sign-up and login restart to apply the change if the
backend is awake, or the change applies the next time it wakes.

## When your backend cannot answer

A call from your tool wakes a sleeping backend, like any request, unless your awake hours have run out. Awake time
counts toward your plan. Read more on [why a backend sleeps and how it wakes](/pivobase/sleep-and-wake).

A backend that is not ready answers your tool with a sentence it can act on:

- A paused backend: `This backend is paused, so it cannot answer tool calls. Open it on PivoCloud to see why and what to do.`
- A backend being created or getting new keys: `The backend is starting. Retry in a few seconds.`
- Too many consoles open: `Too many consoles are open right now, so this backend cannot answer tool calls. Retry in one minute.` Tool calls and people opening the console share the same limit.

AI tools are also refused with `AI tools are not available for this backend yet.` when PivoCloud has switched them
off for Pivobase, or when the machine your backend runs on cannot serve them yet.

## What is not available yet

- Logs. A tool that asks for them gets `Logs are not available on Pivobase yet.`
- Storage and branching.
- Setting a function's secrets. Do that on the `Secrets` tab of the Functions page.
- A read-only connection lists only the read tools known when this Pivobase release shipped, so a read tool
  Supabase adds later appears on read-only connections after the next Pivobase update. Read and write
  connections get a new tool with the same update.

## Cut a tool off

The tools you approve are listed in `Integrations`, under `AI agents`. Press `Revoke` on one and its next call
is refused. Your backend and its data are not changed by a revoke.
