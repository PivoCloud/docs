---
title: How do I store my app's files in a private bucket
description: "A private bucket for your app's files, stored in Algeria, that any S3 client can use. It is beta, by invitation. This page gives the endpoint, region and variables your app receives, the limits, what happens when the bucket is full, and snippets for Node and Django."
last_verified: 2026-12-01
---

## What a bucket is

A bucket is a private place for your app's files, stored in Algeria. Any client that speaks
the S3 protocol can read and write it, so the libraries you already use for uploads work
without changes to how you call them.

File storage is beta, by invitation. If your account has been invited, an app has a
`Files` tab. If it does not, storage is not open to your account yet and there is nothing
to enable. To ask for it, write to contact@pivocloud.com. To report abuse of a bucket,
write to the same address.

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

## Where the files are kept

Your files are kept in Algeria, as one copy during the beta. Keep your own copy of
anything you cannot lose. A second copy comes later.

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
