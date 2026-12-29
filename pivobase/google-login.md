---
title: "How to let your users log in with Google"
description: "Set up Sign in with Google for your Pivobase backend: the Google Cloud Console steps, the settings to fill in, the supabase-js calls for a redirect login and for Google One Tap, the common errors, and what to change if your app comes from Lovable."
last_verified: 2026-12-06
---

## What it does

Your users press a Sign in with Google button in your app and come back logged in. The first sign-in
after a quiet period can take a few seconds longer, and sometimes needs a second try (see the table
below). Email and password keep working next to it. Each user gets a normal Pivobase user, with a Google identity
attached.

You need a Google client of your own. It takes about ten minutes.

## In Google Cloud Console

1. Open [Google Cloud Console](https://console.cloud.google.com/apis/credentials) and pick or
   create a project.
2. Set up the OAuth consent screen. Your app's name and a support email are enough to start.
3. Create credentials, then `OAuth client ID`, and choose the type `Web application`.
4. Under `Authorized redirect URIs`, paste the callback URL that PivoCloud shows you (see the next
   section). It must match exactly: same scheme, same path, no trailing slash.
5. Save. Google shows the client ID and the client secret. Keep this window open.

## In PivoCloud

1. Open your backend and press `Open authentication settings`.
2. Open the `Sign In / Providers` tab and the `Google` row.
3. Copy the value of `Callback URL (for OAuth)` into Google, as in step 4 above.
4. Turn on `Enable Sign in with Google`.
5. Paste the client ID into `Client IDs`.
6. Paste the client secret into `Client Secret (for OAuth)`.
7. Press `Save changes`.

The page then shows `Enabled`. The secret is stored encrypted and is never shown again. To change
it later, press `Replace secret` and paste the new one. Saving restarts sign-up and login for a few
seconds. A sleeping backend uses the new settings when it wakes.

Last, add your app's address to the redirect URLs in `URL configuration`. In production, list the
exact page your app sends users back to, for example `https://myapp.dz/auth/callback`: an exact
address means a login can only ever return to a page you chose. Keep the `/**` pattern, for example
`https://preview.myapp.dz/**`, for local and preview addresses whose paths change. The rules are on
the [sign-up and URL settings](/pivobase/auth-settings) page.

## In your app

A redirect login, which works in any browser app:

```ts
await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: { redirectTo: `${window.location.origin}/` },
})
```

The user goes to Google, then comes back to the `redirectTo` address, logged in. The address must
be in your redirect URLs.

To use the PKCE flow, set it when you create the client:

```ts
const supabase = createClient('<your-backend-url>', '<your-anon-key>', {
  auth: { flowType: 'pkce' },
})
```

For Google One Tap, or for an Android or iOS app, Google gives your app an ID token. Hand it to
Pivobase:

```ts
await supabase.auth.signInWithIdToken({
  provider: 'google',
  token: '<google-id-token>',
  nonce: '<raw-nonce>',
})
```

Put your web client ID first in `Client IDs`, then add the One Tap, Android or iOS client IDs after
it, separated by commas. The redirect login always uses the first one.

`Skip nonce checks` lets Pivobase accept a Google ID token without checking its nonce. That is less
safe. Leave it off unless your Google library cannot set a nonce, as can happen on iOS.

## Common errors

| What you see | What it means | What to do |
| --- | --- | --- |
| `redirect_uri_mismatch` on Google's page | The callback URL is missing in Google, or it differs by a character | Copy `Callback URL (for OAuth)` again into `Authorized redirect URIs`, with no trailing slash |
| The user lands on your site URL, not on your app | Your app's address is not in the redirect URLs | Add it in `URL configuration`, for example `https://myapp.dz/auth/callback` |
| `Unsupported provider: provider is not enabled` | Google is off, or the last save is not applied yet | Turn on `Enable Sign in with Google`, press `Save changes`, wait a few seconds |
| `OAuth state has expired` | The user spent more than 5 minutes on Google's screens | Start the login again |
| A page with `backend_waking` in it when your user presses Sign in with Google | Your backend had slept (15 minutes with no request) and was still waking when the sign-in link ran out of wait. Your user sees this page, not your app | Press Sign in with Google again a few seconds later. It works once the backend is awake. If your app is used after quiet periods, call your backend now and then so it stays awake, see [why a backend sleeps](/pivobase/sleep-and-wake) |
| Google sign-in fails before Google's page opens, and your settings are right | Your backend could not reach Google | Try again in a minute. If it keeps failing, open a ticket from **Support** in the console ([getting help](/getting-help)) |

## Coming from Lovable

Lovable Cloud has its own managed Google login. It uses Lovable's own sign-in service, so it does
not work once your app runs outside Lovable. After you export the app, Google login fails until you
change it.

To find the calls, search your code for `cloud-auth-js` and for `lovable.auth`. Replace each call
with `supabase.auth.signInWithOAuth`, as shown above:

```ts
// before
await lovable.auth.signInWithOAuth('google')

// after
await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: { redirectTo: window.location.origin },
})
```

Then set up the Google client:

- **You used Lovable's managed Google login.** You have no Google client yet. Create one in Google
  Cloud Console, as described at the top of this page.
- **You used your own Google credentials in Lovable.** Keep that Google client. Add the PivoCloud
  callback URL as one more `Authorized redirect URI` in Google, then paste the same client ID and
  client secret in the `Google` row.
