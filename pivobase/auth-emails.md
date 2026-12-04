---
title: "How your backend sends emails to your users"
description: "Your Pivobase backend sends sign-up confirmations, password resets and other emails to your users. This page says what the built-in sender can and cannot do, how to use your own Brevo or Resend key, why there is no SMTP setting, what the six emails and their variables are, what your app sees when sending is refused, and what happens when a backend sleeps."
last_verified: 2026-12-03
---

## Two ways to send

Open your backend, then `Open authentication settings`, then the `Email sender` tab.
You choose who sends the emails your users receive.

**The built-in sender** is for trying things out. It needs nothing from you.

- It sends only to the email address of your PivoCloud account. A label such as
  `you+test@yourdomain.com` also works, because it still reaches you.
- It sends at most 4 emails per hour for each backend. The limit counts per backend,
  the same way supabase.com counts its built-in limit per project.
- The emails come from `noreply@mail.pivobase.app`.
- Any other address gets an error, so it cannot send a confirmation email to a real user.

**Your own Brevo or Resend key** is what you use once your app has users.

1. Create an API key at Brevo or at Resend.
2. Verify a domain there, and use an address on that domain as the `From address`.
3. Choose `Brevo` or `Resend` on the `Email sender` tab, paste the key and press `Save sender`.
4. Press `Send test email`. The test email goes to your own address.

We store the key encrypted and never show it again. After you save, the page shows
only a masked line. To change the key, press `Replace key`.

If the test email fails, the page shows the provider's own answer, word for word, so you
can fix the cause at the provider. Brevo can refuse a valid key when your Brevo account
only accepts keys from known IP addresses. In that case, open the security settings of
your Brevo account, go to the authorized IPs, and add the address that Brevo names in
its answer. The page shows that answer word for word under the button. We do not list
sending addresses on this page, because they can change.

Saving a sender applies at once. Sign-up and login do not restart.

## Why there is no SMTP setting

Your backend opens no mail port. Emails go out through your provider's web API, so the
page asks for an API key and not for a mail server, a port and a password. Every email
your users receive passes through that provider.

## The six emails

Each email has a subject and an HTML body that you can edit on the `Email templates` tab.
There is a `Source` view and a `Preview` view. The preview shows variables as written.

| Email | When your user gets it |
| --- | --- |
| Confirm sign-up | After signing up, when `Confirm email` is on |
| Invite user | When you invite them |
| Magic link | When they ask to log in with a link |
| Change email address | When they change their address |
| Reset password | When they ask to reset their password |
| Reauthentication | When your app asks them to confirm it is them |

These variables work in every template, except where the table says otherwise:

| Variable | What it holds |
| --- | --- |
| `{{ .ConfirmationURL }}` | The link your user clicks. Empty in the Reauthentication email, which only has a code |
| `{{ .Token }}` | A one-time code they can type instead |
| `{{ .TokenHash }}` | The hashed code, to build your own link |
| `{{ .SiteURL }}` | Your site URL |
| `{{ .RedirectTo }}` | The address your app asked to send the user to |
| `{{ .Email }}` | The user's email address |
| `{{ .NewEmail }}` | The new address, for change email only |
| `{{ .Data }}` | The user's metadata, for example `{{ .Data.name }}` |

An email with no link and no code is useless to your user. The Reauthentication email
has only a code, so it needs `{{ .Token }}`: a link alone is useless there. The page
warns you, and still lets you save.

## What your app sees when sending is refused

Your app gets the error through `supabase-js`, in `error.message`, with these texts.

| Case | Status | Message |
| --- | --- | --- |
| Built-in sender, the address is not yours | 400 | Email address not authorized. The built-in sender only sends to the account owner. Set up your own email provider on the PivoCloud page. |
| Built-in sender, the hourly limit is reached | 429 | Email rate limit exceeded. The built-in sender sends 4 emails per hour. Set up your own email provider on the PivoCloud page. |
| No sender is set up | 400 | No email sender is set up for this backend. Set one up on the PivoCloud page. |

The first words match the messages of supabase.com, so code that matches on them keeps
working. Be careful with `error.code`: it reads `unknown` for these errors. Match on the
status or on the message, not on the code.

## The limit with your own key

Even with your own key, the authentication service allows 30 emails per hour for a
backend. After that, new emails are refused with an `Email rate limit exceeded` error
until the hour passes. Your provider has its own limits as well.

## Emails and sleeping backends

A backend sleeps when nobody uses it. A link in an email wakes it: when your user clicks
the link, the backend wakes up and handles the click after a few seconds. See
[Sleep and wake](/pivobase/sleep-and-wake).

## Failed emails

The `Email sender` tab lists the emails that failed in the last 7 days, newest first.
Each row says which email it was, the recipient, and the reason the provider gave. A send
that the built-in sender refused is not in the list, because it was never sent and your
app saw the error at once.

For the sign-up and URL settings, see [Sign-up and URL settings](/pivobase/auth-settings).
