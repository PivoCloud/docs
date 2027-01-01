---
title: How do I store my app's files in a private bucket
description: "A private bucket for your app's files, stored in Algeria, that any S3 client can use. It is beta, by invitation. This page gives the endpoint and variables, the limits, how to read usage, get a new key and delete a bucket, and what happens when the app is deleted."
last_verified: 2026-12-06
---

## What a bucket is

A bucket is a private place for your app's files, stored in Algeria. Any client that speaks
the S3 protocol can read and write it, so the libraries you already use for uploads work
without changes to how you call them.

File storage is beta, by invitation. If your account has been invited, an app has a
`Files` tab. If it does not, storage is not open to your account yet and there is nothing
to enable. To ask for it, open a ticket from **Support** in the console
([getting help](/getting-help)). To report abuse of a bucket,
write to abuse@pivocloud.com.

An app has one bucket. Its name is chosen for you and cannot be changed. Files are private:
nobody can read one without the bucket's key or a link you made.

## Create a bucket

1. Open the app and choose the `Files` tab.
2. Press `Create bucket`.
3. The page says `Setting up your bucket` and updates by itself. A short while after the
   bucket is ready, its address is ready too. Until then the page says
   `Preparing address`.

When the bucket is ready, the tab shows its endpoint, region, bucket name and access key
ID. The secret access key is hidden. Press `Reveal` to show it.

## The values to use

| Setting | Value |
|---------|-------|
| Endpoint | `https://s3.dz-alg.pivofiles.com` |
| Region | `dz-alg` |
| Bucket | the name shown on the `Files` tab |
| Access key ID and secret access key | shown on the `Files` tab |

Put the bucket name in your client's bucket setting, never in the endpoint. Use
virtual-hosted addressing. Most SDKs do this by default. Three clients do not: when you give
them a custom endpoint they use path-style addressing, which is refused, so each needs one
setting:

| Client | Setting |
|--------|---------|
| Python with boto3 | `botocore.config.Config(s3={"addressing_style": "virtual"})` passed to the client |
| Django with django-storages | `AWS_S3_ADDRESSING_STYLE = "virtual"` |
| AWS command line | `aws configure set default.s3.addressing_style virtual` |
| rclone | `force_path_style = false` in the remote's settings |

Node (AWS SDK v3) and Laravel's `s3` disk already use virtual-hosted addressing with the
settings shown on this page.

## What your app receives

Once the bucket is ready, your app gets seven environment variables on its next deploy
or push. The `Files` tab has an `Apply now` button if you do not want to wait.
A stopped, suspended or expired app has no such button: it gets the variables
when it next starts or is deployed.

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `AWS_DEFAULT_REGION`
- `AWS_ENDPOINT_URL_S3`
- `AWS_ENDPOINT`
- `AWS_BUCKET`

Most SDKs read these names by themselves. A value you set yourself on the app always wins:
if you already have `AWS_BUCKET` set, we do not replace it, and the `Files` tab lists
which names keep your own value. Remove your own value in the `Environment` tab to use the
bucket's.

The `Environment` tab lists the same seven names too, each marked as set by the bucket or as
your own value. The secret access key is hidden there and shown only on the `Files` tab.

## Private files and presigned links

Every file is private. To let one person download a file, make a presigned link in your
code. It is a normal address that works for a limited time and then stops. Every S3 SDK
can make one, and the examples below show it.

## Size limits and large files

- One request can carry up to 1 GB. A file larger than that must be sent in parts.
  The AWS SDKs do this by themselves above a size threshold, and so does `rclone`, so
  you rarely write anything for it.
- An upload that you start and never finish is cleaned up after 1 day.

## Your plan's allowance

Each plan includes an amount of storage and a number of files, listed on
[what do my plan's limits mean](/plans-and-limits). Storage is beta, by invitation, like
the rest of this page.

When the bucket reaches either limit, new uploads are refused. The S3 client receives an
`AccessDenied` answer with the HTTP status 403 for the upload. Reading and deleting
files keep working, so you can free space. The `Files` tab shows a notice that reads
`Bucket full`. The limit on the number of files is enforced as uploads arrive, and a
burst of uploads at the same moment can go slightly past it before the refusals start.

If you move the app to a smaller plan and the bucket holds more than the new plan allows,
every file is kept. New uploads are refused until you move the app to a bigger plan or
delete files, and the tab says `Over this plan's allowance`.

## How much your bucket holds

The `Files` tab has a `Usage` section with two meters: `Space used`, as a figure against
your plan's allowance (for example `312 MB of 5 GB`), and `Files`, the number of files
against the plan's limit. Under them the tab says how much is in unfinished uploads. Those
are uploads your app started and did not finish or cancel. They take space until your app
finishes or cancels them, and they are cleaned up after 1 day.

The figures are read once each time you open the tab, and the tab says when it read them.
Press `Refresh usage` to read them again. If the figures cannot be read, the tab says
`Usage figures are unavailable right now` and shows no number, so a missing figure never
means an empty bucket. Press `Refresh usage` to try again.

## Get a new key

Open `Bucket actions` on the `Files` tab and choose `Regenerate key`. The bucket gets a new
access key ID and secret access key. You choose what happens to the old key:

- **Keep the old key for one hour.** This is the default and the one we recommend. Uploads
  keep working while your app is redeployed with the new key, and the old key stops working
  one hour after you confirm. The tab shows the time, under the access key ID, for as long
  as the old key still works.
- **Stop the old key now.** Use this when the key leaked. The old key stops working at
  once, so your app's uploads and downloads fail until the redeploy has finished.

If your app is running, it is redeployed with the new key. If it is stopped, it gets the new
key the next time you start it or deploy it. Any other program that uses the old key needs
the new one: copy it from the `Files` tab after you confirm.

If the redeploy fails, the old key's end does not move. Your app keeps running with the old
key, and a line on every tab of the app says when that key stops and offers `Redeploy now`.
Redeploy before that time. If the old key has already stopped, the line says so, because
your app's uploads and downloads fail until a redeploy succeeds.

After you choose to stop the old key now, the page may say that
the old key has not stopped yet. The new key already works. We keep trying to stop the
old one, and you have nothing to do.

You cannot get a new key while the bucket is being set up, while it is disabled, while its
app is suspended or while it is being deleted. The `Bucket actions` menu gives the reason when
the bucket's address is still being prepared, the bucket is disabled or the app is suspended.
While the bucket is being created or deleted, the menu is not shown.

We can also take a bucket down ourselves, for example after a report of abuse. A bucket we
took down shows as disabled, and you cannot delete it. To know why, open a ticket from
**Support** in the console. See [getting help](/getting-help).

## Delete a bucket

Open `Bucket actions` on the `Files` tab and choose `Delete bucket`. The window lists what
is deleted and asks you to type the bucket's name to confirm.

- Every file in the bucket is deleted and cannot be brought back.
- Its access key stops working at once.
- Its settings in the app's environment variables are removed at the app's next deploy,
  restart or settings change.
- Its address stops answering.

The name is never given to another bucket. The tab shows `Deleting` while the files are
removed, which can take a while for a large bucket. It updates by itself, and we send you an
email when the deletion is done. If the tab still says `Deleting` after a long wait, reload
the page to check again. If a bucket says `Could not be deleted`, open a
ticket from **Support** in the console and we finish it. See
[getting help](/getting-help).

## A bucket whose app was deleted

Deleting an app, or stopping it, never deletes its bucket. The bucket is kept with every
file in it, and the dialogs for stopping and deleting the app tell you so. A bucket whose
app was deleted takes no new uploads and is free during the beta. It stays until you delete
it. We never delete it for you.

Find it on the `Storage` page in the side menu, which lists every bucket of your account,
with or without an app. Choose a bucket to open its page. There you see its usage, its
access key (press `Reveal` to show the secret), `Regenerate key` and `Delete bucket`. The
bucket's files stay readable and downloadable with its key. The page works like the `Files`
tab, except that no app is redeployed, because no app uses the bucket.

If you do not pay, a bucket follows its app. When an app is suspended because a charge
failed, its bucket stops serving and keeps every file, and it comes back when you top up
and the app resumes. The notice sent 7 days before the app is deleted names the bucket and
the same date, and the bucket is deleted with the app on that day. If you delete an app that
is suspended for an unpaid charge, the suspension ends and its bucket becomes a bucket whose
app was deleted, as described above. [What happens when your credit runs out](/billing/credit-and-charges#if-your-credit-runs-out)
has the full steps.

## Where the files are kept

Your files are kept in Algeria, on one storage machine. During the beta there is one copy
of your files. A copy in a second datacenter is not active yet. Keep your own copy of
anything you cannot lose.

## What can be lost

Today your files have one copy. If the storage machine that holds your bucket is lost, you
can lose your files. A file you delete or overwrite is gone, and we cannot give it back.

Keep your own copy of anything you cannot lose.

## No request limit per key during the beta

During the beta there is no limit on how many requests a key can make per second. Please
keep an eye on your own client loops. We may add one later and we will say so on the
What's new page.

## Uploads from a browser

Uploading directly from a visitor's browser to the bucket does not work yet: there is no
setting for the cross-origin rules a browser needs. Send the file to your app first and
let your app write it to the bucket, or make a presigned link for downloads only.

## When something goes wrong

**A client with an older SDK fails on upload with a checksum message.** Set this
variable on the app, and the client sends checksums only where the protocol requires
them:

```bash
AWS_REQUEST_CHECKSUM_CALCULATION=when_required
```

**A client says the region is wrong, or the bucket cannot be found.** The region is
`dz-alg`. A client left on its default region (`us-east-1` for most SDKs) can be refused,
for example when it makes a presigned link or asks for an object's details, and the
error names the region it expected. Set `AWS_REGION` and `AWS_DEFAULT_REGION`
to `dz-alg`, which the platform already does for you.

**You call the endpoint in a browser or with `curl` and get an XML error.** The address
`https://s3.dz-alg.pivofiles.com` alone is not a bucket. The answer is a short XML
error that tells you to use virtual-hosted addressing and to put the bucket name in
the client's bucket setting. That is expected. Your SDK builds the right address from
the bucket name. If a client that you set up gets this error, it is at path-style
addressing: set `addressing_style` to `virtual` (boto3, AWS command line) or
`AWS_S3_ADDRESSING_STYLE` to `"virtual"` (django-storages), as in the table above.

**Uploads answer `AccessDenied`.** If reads work and only uploads fail, the bucket is
full. See the allowance section above.

## Node

This uses `@aws-sdk/client-s3`. The endpoint, region, bucket and keys all come from the
variables your app already has.

```js
import { S3Client, PutObjectCommand, GetObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const s3 = new S3Client({
  endpoint: process.env.AWS_ENDPOINT,
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  },
});

await s3.send(
  new PutObjectCommand({
    Bucket: process.env.AWS_BUCKET,
    Key: "reports/may.pdf",
    Body: fileBuffer,
  })
);

const link = await getSignedUrl(
  s3,
  new GetObjectCommand({ Bucket: process.env.AWS_BUCKET, Key: "reports/may.pdf" }),
  { expiresIn: 900 }
);
```

## Django

This uses the S3 backend of `django-storages`. Add it with `pip install django-storages boto3`.
The addressing line is needed: with a custom endpoint, `boto3` otherwise uses path-style
addressing and the bucket refuses it.

```python
import os

STORAGES = {
    "default": {"BACKEND": "storages.backends.s3.S3Storage"},
    "staticfiles": {"BACKEND": "django.contrib.staticfiles.storage.StaticFilesStorage"},
}

AWS_ACCESS_KEY_ID = os.environ["AWS_ACCESS_KEY_ID"]
AWS_SECRET_ACCESS_KEY = os.environ["AWS_SECRET_ACCESS_KEY"]
AWS_STORAGE_BUCKET_NAME = os.environ["AWS_BUCKET"]
AWS_S3_ENDPOINT_URL = os.environ["AWS_ENDPOINT"]
AWS_S3_REGION_NAME = os.environ["AWS_REGION"]
AWS_S3_ADDRESSING_STYLE = "virtual"
AWS_DEFAULT_ACL = None
AWS_QUERYSTRING_AUTH = True
AWS_QUERYSTRING_EXPIRE = 900
```

With `AWS_QUERYSTRING_AUTH` on, the URL of a stored file is a presigned link that works
for 15 minutes.

## Related pages

- [Use the bucket from Laravel](/storage/laravel)
- [Browse your files with a desktop client](/storage/browse-your-files)
- [What do my plan's limits mean](/plans-and-limits)
