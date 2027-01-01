---
title: What does it cost, and when am I charged?
description: "How PivoCloud credit works in Algerian dinars: adding credit and who approves it, a starting credit claim that is waiting for review, where to find the price of every app plan and database tier, when a charge happens and how long a paid period runs, what the 31 January 2027 promise covers, and what happens if your balance runs out."
last_verified: 2026-11-30
---

## Credit and charges

Everything on PivoCloud is paid for out of one balance, in Algerian dinars. This
page covers what that balance is, how you add to it, where to find what each
thing costs, when the money actually leaves, and what happens if it runs out.

### Your credit, and what it is

One account, one balance. Apps, databases and Pivobase backends are all paid from it, so there is
nothing else to set up and no card kept on file anywhere.

`Wallet` in the sidebar is where that balance lives. The page header reads
`Wallet` with the balance beside it, and the same page carries the `Top Up`
button and the history of your transfer top-ups. Card payments are listed on the
`Billing` page.

A new account starts at zero. When PivoCloud is offering a starting credit, you
claim it once, and [how do I start using PivoCloud](/index) covers claiming it.
The amount is shown on the dashboard and on the `Wallet` page when the offer is
available, so this page does not quote a figure for it.

#### A starting credit claim that is waiting

A claim is reviewed by a person at PivoCloud, so the credit does not appear the
moment you claim it. While it waits, your dashboard shows one line saying that
your starting credit claim is being reviewed and that the credit will be added to
your wallet once it is approved.

There is nothing to press on that line and nothing else to do. The `Free Credits`
card on the `Wallet` page shows the same claim as `Pending Review`. The line
stays until the claim is decided, even if you closed the offer banner earlier.

Once the claim is approved, the credit is on your balance and the line goes
away. If it is not approved, the `Free Credits` card on the `Wallet` page shows
`Claim not approved` with the reason, and the reason is also sent to you by
email. While the offer is available, the same card carries `Claim Again`.

### Adding credit

There are three ways to add credit: a transfer to our CCP account by BaridiMob,
a transfer in person at a post office, and, when it is offered in your console,
a card payment. The two transfers are approved by a person at PivoCloud. The
card payment is not: the credit is added automatically as soon as the payment is
confirmed. The card steps, and what to do when the result says still confirming
or card payment is unavailable, are on
[how do I pay by card](/billing/card-payment).

The rest of this section is about the transfer. Three of its four steps are
yours.

1. Open `Wallet` and press `Top Up`. The dialog is titled `Top Up Wallet`.
   Choose one of the `Quick amounts` or type your own figure into
   `Custom amount (DA)`. The smallest amount you can ask for is 100 DA and the
   largest is 10,000,000 DA.
2. If the window shows `How do you want to pay?`, choose `Bank transfer to our
   CCP account`. Then press `Request Top-Up`. The dialog moves to a second step titled
   `Payment instructions`, which shows you three things: the account
   to pay, the `Amount` to send, and a `Payment Reference` to quote on the
   transfer. Send that exact amount and quote that reference. PivoCloud does not
   publish the account to pay anywhere, on this page or on any other: the one to
   use is the one this step shows you, and it is issued with your request.
3. Your request now sits in the table below, under `Date`, `Amount`, `Status`
   and `Actions`. Press `Upload proof` on its row and attach a screenshot of the
   BaridiMob confirmation, or a photo of your post office receipt.

Then comes the step that is not yours. Someone at PivoCloud reviews the request
by hand, so the credit does not appear the moment you upload the proof.

`Status` is where you watch it. `Pending` means the request is waiting to be
reviewed. `Approved` means the credit is already on your balance. `Rejected`
means it was not accepted, and the reason appears under the row. An email
reaches you when the request is decided, either way, so you do not have to sit
on the page waiting.

If a promotion is running, a banner in the console tells you the bonus and, if there
is one, the smallest top-up that earns it. The approval email and your top-up history
show the extra credit as a separate bonus line.

The amount credited can differ from the amount you asked for. This happens when
the transfer that arrived is not the amount you requested. In that case the
`Amount` in your history shows what was actually credited, and a line under the
row reads, for example, `Requested 2,000 DA, credited 1,900 DA.` followed by a
note from the PivoCloud team explaining why. The approval email names the amount
credited too. Any bonus is computed on the amount credited.

#### Balance adjustments

Sometimes the PivoCloud team changes your balance directly, for example to
refund a charge or to correct a mistake. Every such change appears on the
`Wallet` page, under the top-up history, in a section called
`Balance adjustments`. Each row shows the `Date`, the `Amount` (a plus sign when
credit was added) and a `Note` explaining the reason. The section only appears
once there is at least one adjustment on your account.

### When an action is refused for credit

A deploy, a rollback, a new database or a restore that your wallet cannot cover
is refused. The console shows `Your wallet balance is too low` beside the button
you pressed, with the price of the action, your balance and the amount that is
missing.

Nothing was charged. Your app or database keeps the status it had: an app that
was online stays online with its previous version.

Press `Top up` in the notice. It opens the same top-up dialog as the `Wallet`
page, with the missing amount filled in. When the missing amount is less than
100 DA, the dialog fills in 100 DA, the smallest top-up you can ask for. Once
the top-up is approved and credited, press the button again. Nothing retries on
its own, with one exception: a suspended app comes back by itself once the
top-up is credited. Its month is paid once, by the top-up or by your
`Redeploy`, whichever comes first.

### When you are charged

Two rules, and they are not the same rule.

**An app is charged when it first deploys**, not when you create it. Creating an
app takes nothing from your balance. The first deploy opens a paid period and
takes that app's monthly price. Every deploy inside a paid period takes nothing,
whatever started it: you can redeploy as often as you like inside a period you
have already paid for. An app whose monthly price is zero is never charged.

**`Redeploy` on a suspended or expired app takes a new month.** It takes the
app's monthly price and opens a paid period of 30 days starting that day. The
app page says the price before you press. If your wallet does not cover it, the
press is refused, nothing is taken and the app stays as it was. For an expired
app with `Auto-renewal` off, `Redeploy` pays 30 days and leaves the switch off,
so the app expires again after them unless you turn it on.

**`Redeploy` on a stopped app gives back your paid days.** If the app had paid
days left when you stopped it, they are counted again from the day you press,
and nothing is taken. If it had none left, `Redeploy` takes the monthly price
and opens 30 days starting that day. The time the app was off is never billed.

**A deploy from a push is charged exactly like the deploy button.** If your
wallet does not cover the charge, the push is not deployed, nothing is taken,
and the failed attempt shows in the app's deployment history so you can see it.
Your previous version keeps running. A push to a suspended or expired app is not
built and takes nothing.

**A failed deploy is refunded only when it made the charge itself and no earlier
version of your app is still running**, which in practice means a first deploy,
or a deploy that was bringing back an app with no paid month left (suspended,
expired, stopped with no paid days left, or `Failed`).
When an earlier version keeps running, you keep the month, because that version
is still being served to you. A failed update never refunds a month you already
paid for and were using. An app that failed after its paid month ended pays a
new month on its next deploy or rollback.

**A top-up that brings a suspended app back is refunded if the app then fails to
start.** The top-up pays a new month for the app and starts it again. If the app
cannot start and no version of it is running, the month it paid is returned to
your balance. Your billing history shows an `App refund` row for it.

**A database is charged when you create it.** There is no separate deploy step
for a database, so the tier's monthly price leaves your balance at the moment
the database is created.

**A Pivobase backend is charged when you create it**, like a database. The
backend's monthly price leaves your balance at that moment and again every 30
days. If the backend cannot be created, the charge is refunded to where it came
from. What a backend includes, and what happens when its awake hours run out or
a renewal fails, is on
[what does a backend cost and what happens at its limits](/pivobase/pricing-and-limits).

There is no setup fee and no bandwidth charge.

A paid period is 30 days long in both cases. When it renews, the next period
starts exactly where the last one ended, so there is no gap and no day is paid
for twice. Your app's `Billing` tab shows its `Monthly price` and a
`Next charge` line carrying the amount and the date it falls on.

**An app that has never run is never renewed.** If none of an app's deploys
ever started successfully, the monthly renewal takes nothing for it and the
low-balance warning does not list it.

That tab also carries the `Auto-renewal` switch, and this is the page that
covers it. Turn it off and the app stops renewing: at the end of the period you
have already paid for, it expires instead of opening another one. You can turn
it back on at any time, including on an app that has already expired: switch it
on, make sure the wallet can pay for the plan, then use `Redeploy` to bring the
app back. That press takes the monthly price for 30 days from that day.

Two things this page deliberately does not repeat. What each button on a running
app does to your bill, control by control, is on
[what does each button on my app page do](/apps/manage). What happens to a
charge when a deploy fails, including the part of your history that looks wrong
and is not, is on [why did my deploy fail](/apps/troubleshooting).

**A database your AI agent ordered is charged only when you approve the order in
the console with your password.** The charge is the tier's price at that moment,
the same database charge as one you create yourself, and it appears in your
billing history the same way. An agent never pays and cannot approve. A declined
or expired order charges nothing. See
[How does my AI agent order a database?](/agents/orders).

### Pivobase credit

Pivobase credit is a balance that PivoCloud gives you for Pivobase backends, for
example one month of use at no charge while Pivobase is in beta. It is separate from your
wallet:

- **It pays backend charges first.** When a backend is charged, the credit is
  used before any wallet money. The part the credit does not cover comes from the
  wallet.
- **It can only pay for backends.** It cannot pay for an app or a database, and
  it cannot be withdrawn or moved to your wallet.
- **It ends on its expiry date.** Credit that is not used by then is gone. The
  billing page shows how much you have left and when it ends.

A charge that was paid fully with credit shows `Paid by credit` in your billing
history, and its amount is `0 DA`, because no wallet money moved. The balance at the top of the page
is your wallet only: Pivobase credit is shown in its own card, between the balance
and the history.

### Your billing history

The `Billing` page lists every charge, refund and top-up on your account, newest
first. At the top it shows your current balance, as it is today. Below it,
`Charges and top-ups` holds the list, 50 rows to a page, with `Previous` and
`Next` under it.

Each row has a date, a description and an amount. Money in and money out are
told apart three ways, so you never have to rely on colour alone: money in has a
plus sign, an arrow pointing down and green text, and money out has a minus sign
and an arrow pointing up. A row where no money moved shows `0 DA` with a dash
icon and does not change your balance.

| Row label | What it means |
| --- | --- |
| App charge, first 30 days | The first deploy of an app opened its first paid period. |
| App renewal, 30 days | An app renewed for another 30 days. |
| App refund | A deploy failed, or an app brought back by a top-up could not start, so the charge it made was returned. |
| Database charge, first 30 days | A database was created and its first paid period was charged. |
| Database renewal, 30 days | A database renewed for another 30 days. |
| Database refund | The charge for a database was returned. |
| Top-up by transfer | Credit added by a transfer to our CCP account, once a person at PivoCloud approved it. |
| Top-up by card payment | Credit added by a card payment. |
| Top-up bonus | The bonus that came with a top-up. |
| Free credit | Your starting credit claim was approved. |
| Balance adjustment by PivoCloud | A correction made by PivoCloud, with the note we left for you. |
| App charge, 30 days | An app was charged for a paid period that is neither its first nor a renewal of the one before. |
| Database charge, 30 days | A database was charged for a paid period that is neither its first nor a renewal of the one before. |
| Renewal failed: not enough credit | A renewal needed more than your balance. Nothing was taken. |
| Charge failed: not enough credit | A charge, for example a deploy from a push, needed more than your balance. Nothing was taken. |
| Renewal failed: a problem on our side | A renewal did not go through because of a problem on the PivoCloud side, not because of your balance. Nothing was taken. |
| Charge failed: a problem on our side | A charge did not go through because of a problem on the PivoCloud side, not because of your balance. Nothing was taken. |
| Account activity | An entry this page has no specific wording for. |

Rows where no money moved carry a short label saying why: `Waiting for approval`
for a top-up or a starting credit claim a person at PivoCloud has not reviewed
yet, `Rejected` or `Not approved` for one that was turned down, and
`Not charged` for a charge that did not go through. A top-up that is waiting
shows `0 DA` because nothing has been added yet. When it is approved, the
credited amount shows on its own row.

Every card payment you start is one row, labelled `Top-up by card payment`,
including the ones that did not end in a payment. The outcome is shown as a tag
on the row.

| Tag | What it means |
| --- | --- |
| Accepted | The payment was confirmed and the credit was added. |
| Refused | The card payment did not go through. The row may show the reason given by the payment partner. |
| Cancelled | The payment was cancelled, or you left the payment page without paying. |
| Still confirming | We do not have the result yet. |
| TEST | A test payment. No money was taken. |

Only an `Accepted` row moves money. The other rows show `0 DA` and are not
counted in your balance. A `Still confirming` row changes to its result once the
payment is confirmed.

A `Top-up bonus` row sits just under the top-up that earned it, indented, and
says which top-up it came with.

When an app or a database has been deleted, its rows stay in your history and
keep the name it had, with a `Deleted` label beside it.

The balance at the top is today's balance. The list does not show a running
balance row by row, so it is not a statement you can read down and re-add to the
dinar. In particular, database creation and restore charges appear in the
history from November 2026, so a database created before then shows its
renewals but not its creation charge.

### What an app plan or a database tier costs

An app is bought on an app plan, and a database is bought on a database tier.
The price is per app or per database, per month, in dinars. The current price,
memory, processor and included storage of every plan and tier are on
[the pricing page](https://pivocloud.com/pricing), and only there. This page does
not repeat them, so it cannot disagree with the pricing page.

What each limit means, what happens when you reach it, and how to move to a
bigger plan or tier is on [what do my plan's limits mean](/plans-and-limits).

The tiers differ in how far back you can go as well as in how much they hold.
`Starter` brings a database back to one of its backups. `Growth` and `Business`
can bring it back to a moment you choose rather than only to a backup, and how
far back that reaches depends on the tier. What a restore actually produces,
what it costs and how far each tier lets you go is on
[how do I get my data back](/databases/recovery).

### Two names that mean two things

`Starter` is the name of an app plan and, separately, of a database tier: the
same word, two different products, with two different prices. An app plan never
includes a database, and a database tier never includes an app, so what you pay
each month is one line for every thing you created, at the price of the plan or
tier it was created on.

### Your price does not change under you

Apps and databases you buy on or before 31 January 2027 keep their price and
resources as long as the subscription stays active.

31 January 2027 is the last day that counts: the offer ends when that day ends,
Algiers time. An app or database counts as bought when you chose its plan or tier
by then and your account had an approved real top-up by then. A top-up that is
still waiting for review at that moment does not count. Free credit alone does not
count either. Anything bought from 1 February 2027 has no such promise, and its
price may change later.

When you change an app's plan, the app takes the new plan's resources as they
stand on the day you change it, and its price from your next billing cycle. A
database cannot change tier from the console. Open a ticket from
**Support** in the console and we move it to the higher tier (see
[getting help](/getting-help)). That means a new database on that tier, with a new connection
string and that tier's price.

### If your credit runs out

Nothing is taken away without warning. Four steps, in this order.

1. **A low-balance warning, 5 days ahead.** When a charge is coming that your
   balance cannot cover, one email lists every app and database renewing in the
   next 5 days, each with its renewal date and price, then the total, your
   balance and the amount missing.
2. **Suspension, when the charge fails.** The app or the database stops serving.
   Nothing is deleted and nothing is lost at this step.
3. **A notice 7 days before deletion, naming the date.** One email per suspended
   app or database, carrying the exact date its data goes.
4. **Permanent deletion, 30 days after suspension.** After that the data is gone
   and cannot be brought back.

An app's file bucket follows the app through these steps. It is disabled when the app is
suspended, with every file kept, and it comes back when a top-up brings the app back. The
notice 7 days before deletion names the bucket and the same date, and the bucket is deleted
with the app on that day. This is the only way a bucket is deleted without you asking: a
bucket whose app you deleted yourself stays until you delete it. See
[how do I store my app's files in a private bucket](/storage).

Three things worth knowing about that ladder.

**The low-balance warning is one email per account, and it lists everything due
in the next 5 days.** You get it again if the amount missing grows, if a renewal
it did not list becomes due in those 5 days, or 5 days after the last one if your
balance is still too low. An app with renewal turned off is not listed, because
it stops at the end of its period and takes no money.

**The date you are told is the date that is used.** The notice names a day, and
that is the day the deletion runs.

**Deletion can be extended for some accounts. Suspension never is.** Where an
extension applies it delays the deletion only, and when it ends the full wait
starts again from that point, with a fresh notice before anything goes.

The good news is the simplest part of this page. Top up, and your suspended apps
and databases come back on their own, up to what the new balance covers. There
is nothing else to press.
