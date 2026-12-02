---
title: How do I browse my bucket's files with a desktop app
description: "Connect a desktop S3 client, such as Cyberduck, to your app's private bucket with the endpoint, region, bucket and access key from the Files tab. Beta, by invitation."
last_verified: 2026-12-01
---

## Browse your files

File storage is beta, by invitation. Any desktop S3 client can open your bucket, look at
its files, upload and download. Cyberduck, Mountain Duck and rclone all work, and so does
the AWS command line. The names of the fields differ a little from one client to the next.

## What to enter

Open the app's `Files` tab. It shows every value below.

| Field | Value |
|-------|-------|
| Server or endpoint | `s3.dz-alg.pivofiles.com` |
| Port | 443, with a secure connection (HTTPS) |
| Region | `dz-alg` |
| Bucket | the bucket name shown on the tab |
| Access key ID | shown on the tab |
| Secret access key | hidden until you press `Reveal` |
| Addressing | virtual-hosted (turn path-style off) |

Enter the bucket name in the client's bucket or path field. Do not put it in the server
name.

## From the command line

Two command line tools need one addressing setting, because with a custom endpoint they
use path-style addressing by default and the bucket refuses it.

The AWS command line, once:

```bash
aws configure set default.s3.addressing_style virtual
aws s3 ls s3://YOUR_BUCKET --endpoint-url https://s3.dz-alg.pivofiles.com --region dz-alg
```

rclone, in the remote's settings (`force_path_style` is on by default):

```ini
[pivo]
type = s3
provider = Other
endpoint = https://s3.dz-alg.pivofiles.com
region = dz-alg
force_path_style = false
```

## Cyberduck, step by step

1. Choose `Open Connection` and pick `Amazon S3` in the first list.
2. In `Server`, type `s3.dz-alg.pivofiles.com`.
3. Enter the access key ID and the secret access key.
4. Open `More Options` and put the bucket name in `Path`.
5. Connect. The files of the bucket appear.

## When the client cannot connect

- **The client lists no buckets and gives an error.** Your key can read and write inside
  its own bucket, but it cannot list buckets or create new ones. Type the bucket name in
  the path field so the client opens it directly.
- **The client answers an XML error about addressing.** It is using path-style
  addressing. Turn path-style off, or choose the virtual-hosted option, and try again.
  For the AWS command line this is `addressing_style virtual`, and for rclone
  `force_path_style = false`, both shown in the command line part above.
- **The client says the region is wrong.** Set the region to `dz-alg`.
- **Uploads answer `AccessDenied`.** The bucket may be full. The `Files` tab says so.

The page on storing files in a bucket has the details: [Store your app's files in a private bucket](/storage/index).
