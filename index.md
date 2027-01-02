---
title: How do I start using PivoCloud?
description: "Sign up, verify your email, complete your profile and claim the starting credit when it is offered, then follow three steps to a running app: check your repository, connect GitHub, deploy it. Or start with a database: create it, copy the connection string, connect."
last_verified: 2027-01-01
---

## Get started

PivoCloud builds your app from your own Dockerfile, runs it on infrastructure in
Algeria, and bills you in dinars. This page takes you from a new account to a
deployed app.

### 1. Sign up and verify the email

Register in the PivoCloud console with your first name, last name, email address
and a password. The form also asks `How did you hear about us?`, with the line
`Optional. It helps us know how people find PivoCloud. Only our team reads it.`
You can skip the question. The submit button is `Create account`.

The panel that follows says `Registration successful!` and asks you to check
your email for a verification link. Click that link before you do anything
else. Signing in is gated on the email being verified, so an account whose link
has not been clicked cannot log in at all. If the message never arrives, the
same panel carries a `Resend verification` link that sends it again.

### 2. Complete your profile and claim the credit

A new account starts with a wallet balance of zero. When PivoCloud is offering a
starting credit, it is not granted automatically at signup. You claim it, and a
person approves the claim. The amount is shown on the dashboard banner and on
the `Wallet` page. When no starting credit is offered, neither of them mentions
one, and you add credit by top-up instead
([what does it cost, and when am I charged](/billing/credit-and-charges)).

Two steps, in this order.

**Add your phone number.** On the `Profile` page, fill `Phone number`, then
submit `Save profile`. Your first and last name are already there from sign-up.
If your account has no name yet, fill `First name` and `Last name` too. All
three are required before a claim is possible. While only the phone number is
missing, the dashboard banner's button reads `Add phone number`. While a name is
missing, it reads `Complete Profile`. Both bring you to this page.

`Phone number` takes an Algerian mobile or a number from another country:

- An Algerian mobile is ten digits beginning `05`, `06` or `07`, in the shape the
  field's own placeholder shows, `e.g. 0555 12 34 56`. A leading `+213` is also
  understood, and spaces and hyphens between the digits are ignored.
- For a number from another country, start with `+` and the country code. The
  line under the field says so:
  `Outside Algeria, start with + and the country code.`

Under it, the page says why we ask:
`We use your number to contact you about your account and to check that one person does not receive the free credit several times.`

A number that is refused is not saved, and the profile stays incomplete until it
is fixed. The message under the field is one of these:

- `Enter your phone number.`
- `Enter an Algerian mobile number (05, 06 or 07), or start with + and the country code.`
- `Enter an Algerian mobile number (05, 06 or 07).`
- `Check the country code and the digits of this number.`

**Claim the credit.** Once the profile is saved and complete, claim on the same
page: the `Profile` page shows a `Claim Now` button. The dashboard banner has the
same `Claim Now` button, and the `Wallet` page carries the same action on its
`Free Credits` card, where the button reads `Claim` followed by the amount. Any
one of them works, so click it once.

Then expect a wait. The approval is not automatic: someone at PivoCloud reviews
the claim by hand, so the credit does not appear the moment you click. While the
claim is waiting, the dashboard shows this line in place of the banner, and the
`Profile` page shows it too:

`Your free credit claim is being reviewed. We'll add it to your wallet once approved.`

The `Free Credits` card on the `Wallet` page shows the same claim as
`Pending Review`. There is nothing more to do until it is decided.

### 3. What the credit buys

The starting credit is spent like any other credit on your balance. What each
app plan and database tier costs per month, and so how far the credit goes, is
on [what does it cost, and when am I charged](/billing/credit-and-charges).

### 4. The three things to do first

In this order. The failure that costs a new customer their first hour is a
repository that cannot build, so the check comes before everything else.

**1. Check that your repository meets the deployment contract.** PivoCloud
builds from the Dockerfile in your repository and reads the first `EXPOSE` line
in it to know which port to reach your app on. Six rules decide whether a
repository deploys, and most first deploys that fail, fail on the first two.
Read [what your repository needs](/apps/deployment-contract) before you create
an app, and fix anything it turns up while you still have an empty account.

**2. Connect your GitHub account.** PivoCloud pulls your code through the
PivoCloud GitHub App, which you install once and point at the repositories you
want it to see. Private repositories work through that connection, and so does
deploying on every push.
See [connecting GitHub](/apps/connect-github).

**3. Deploy it.** Create the app, pick the repository and the branch, choose the
subdomain your app answers on, and watch the build. If your app needs API keys,
database URLs or any other configuration, set them as environment variables on
the app before or after the first deploy; changing one replaces the container,
so the new value is live within a deploy.
See [deploying your first app](/apps/deploy).

### Starting with a database instead

If you came for a PostgreSQL database and not for an app, steps 1 to 3 above
still apply: sign up, verify the email, and add credit to your wallet. A database
is paid from the wallet, so it needs credit before it can be created.

Then:

1. Open `Databases` in the console and select `Create Database`. The first time,
   the page offers `Create a Database` instead.
2. Pick a tier. What each tier costs per month is on
   [what does it cost, and when am I charged](/billing/credit-and-charges).
3. Open the new database and find the `Connection` section. Under
   `External connection string`, use `Reveal` and then `Copy`.
4. Paste the string into your client. Some client libraries need one setting
   changed before they accept it, so read
   [how do I connect to my database](/databases/connect) for yours.

Backups and restores are covered in [recovery](/databases/recovery).
