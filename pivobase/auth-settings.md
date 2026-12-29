---
title: "Sign-up and URL settings"
description: "How to turn sign-up on or off, how Confirm email works and what it needs, how the site URL and the redirect URLs are used and which rules they follow, and which changes apply at once and which apply when a sleeping backend wakes."
last_verified: 2026-12-06
---

## Where the settings are

Open your backend and press `Open authentication settings`. The page has five tabs:
`Sign-up`, `Sign In / Providers`, `URL configuration`, `Email sender` and `Email templates`. This
page covers `Sign-up` and `URL configuration`. `Sign In / Providers` is where you turn on Google
login: see [How to let your users log in with Google](/pivobase/google-login). The last two tabs are
in [How your backend sends emails to your users](/pivobase/auth-emails).

## Sign-up

`Allow new users to sign up` is on by default. When you turn it off, only existing users
and users you invite can log in.

`Confirm email` makes a new user click a link in a confirmation email before they can
log in.

- It is on for every new backend.
- A backend created before this release keeps confirmation off until you turn it on.
  Until then, a person who signs up can log in at once, with any address, so your app
  should not treat the address as proven.
- With the built-in sender, the confirmation email goes only to your own address. A real
  user would never receive it, so set up your own Brevo or Resend key before your app
  has users. The page shows a warning while this is the case.

## Site URL

The site URL is your app's address, for example `https://myapp.dz`. Users land there
after they confirm their email or reset their password, when your app does not ask for
another address. While you develop, `http://localhost:3000` works.

## Redirect URLs

Redirect URLs are the other addresses your app may send users to after they click a link
in an email. Any other address is refused, and the user goes to your site URL.

The rules:

- Each address starts with `http://` or `https://`.
- You can add up to 50 addresses, each at most 2,048 characters long.
- An address cannot hold a space, a comma, or any of these characters: `[` `]` `{` `}`
  `\` `!`
- Wildcards work in redirect URLs: `*` matches one part of a name, such as
  `https://*.myapp.dz`, and `**` matches anything, such as `https://myapp.dz/**`. The
  site URL takes no wildcard.
- The same address cannot be in the list twice.

## When a change applies

| Change | When it applies |
| --- | --- |
| Email sender, API key, From address, sender name | At once |
| Email templates | At once, for the next email sent |
| Sign-up on or off, Confirm email, site URL, redirect URLs | After a restart of sign-up and login, a few seconds |
| Login providers: Google on or off, its client IDs, client secret or Skip nonce checks | After a restart of sign-up and login, a few seconds, while Google is on or being turned on; saved while Google stays off, nothing restarts |

Saving the second group restarts sign-up and login for a few seconds, and the page shows
a line while it applies. When your backend is asleep, nothing restarts: the new settings
are used the next time it wakes, and the page says so.

If the page says the last changes could not be applied, your changes are saved and we
retry them on our own. Sign-up and login may be unavailable until they apply. Press
`Save changes` to try again now. If it keeps failing, open a ticket from
**Support** in the console. See [getting help](/getting-help).

If you change a setting in two windows at once, the second save is refused and the page
asks you to reload, so one window never overwrites the other without you seeing it.
