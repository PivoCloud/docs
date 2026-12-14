---
title: "Files: upload, download and share with supabase-js"
description: "Every Pivobase backend stores files for your app, with the same supabase-js calls as supabase.com. This page says what is included (1 GB of files and 50 MB per file), how access follows your own row security policies, how public buckets, signed links and resumable uploads work, why a file link wakes a sleeping backend, what happens when file storage is full, how to download all your files, and what is not available yet."
last_verified: 2026-12-10
---

## What you get

Every backend stores files for your app, and your users upload and download them
with `supabase-js`, the same calls they would use on supabase.com. There is nothing
to turn on.

- **1 GB of files**, counted separately from the 500 MB of your database. The price
  of the backend does not change.
- **50 MB per file.** You can set a lower limit, and allowed file types, per bucket
  in the console or with `supabase-js`. You cannot set a higher one.
- The files of your backend are kept on their own space. Another backend cannot read
  or list them.

### What counts toward the 1 GB

The space your files take on disk, in every bucket. A small file takes at least
4 KB, so many tiny files count for more than their total size. An empty files area
counts for close to nothing. The backend page shows the amount in its `Files` meter.

A deleted file stops counting at once, unlike database rows, which give their space
back only after a table is rewritten (see
[free space in your database](/pivobase/pricing-and-limits#free-space-in-your-database)).

## Upload, download, list and delete

Create the client as shown on [connect your app](/pivobase/connect), then use the
storage calls:

```js
// Create a bucket once, from the console or with your service key on your server.
const { error: bucketError } = await supabase.storage.createBucket('avatars')

// Upload a file.
const { data, error } = await supabase.storage
  .from('avatars')
  .upload('folder/me.png', file, { contentType: 'image/png' })

// Download it.
const { data: blob } = await supabase.storage.from('avatars').download('folder/me.png')

// List a folder.
const { data: files } = await supabase.storage.from('avatars').list('folder')

// Move, copy and delete.
await supabase.storage.from('avatars').move('folder/me.png', 'folder/old.png')
await supabase.storage.from('avatars').copy('folder/old.png', 'folder/copy.png')
await supabase.storage.from('avatars').remove(['folder/old.png', 'folder/copy.png'])
```

Every call answers with `{ data, error }`, and the text of a refusal is in
`error.message`.

## Who can read and write: your own policies

Access to your files follows the row security policies you write on the
`storage.objects` table, the same way as on supabase.com. We add no policy of our
own. A backend with no policy on `storage.objects` refuses uploads and downloads
from the anon key and from signed-in users.

For example, this lets signed-in users read and add files in the `avatars` bucket:

```sql
create policy "Signed-in users read avatars"
on storage.objects for select to authenticated
using (bucket_id = 'avatars');

create policy "Signed-in users add avatars"
on storage.objects for insert to authenticated
with check (bucket_id = 'avatars');
```

Write policies in the SQL editor of the console. Your service key bypasses policies,
as it does everywhere, so keep it in your server code and never in browser code.
See [your keys](/pivobase/keys).

## Public buckets and public links

A bucket made public can be read by anyone who knows a file's address, without a key
and without a policy:

```js
await supabase.storage.createBucket('site-images', { public: true })

const { data } = supabase.storage.from('site-images').getPublicUrl('logo.png')
// data.publicUrl can go in an <img> tag or be shared as is.
```

Uploading and deleting in a public bucket still follow your policies. A public link
wakes a sleeping backend, as [explained below](#links-wake-a-sleeping-backend).

## Signed links

A signed link gives access to one file for a limited time, without a key and without
opening the bucket:

```js
// A download link that works for one hour.
const { data } = await supabase.storage
  .from('private-docs')
  .createSignedUrl('invoice.pdf', 3600)

// A link that lets someone upload one file, without a key.
const { data: slot } = await supabase.storage
  .from('private-docs')
  .createSignedUploadUrl('reports/today.pdf')

await supabase.storage
  .from('private-docs')
  .uploadToSignedUrl('reports/today.pdf', slot.token, file)
```

The link carries its own proof, so the person who holds it needs no key. Anyone who
gets the link can use it until it expires. Regenerating your keys does not change the
signed links or the public links you already gave out: they keep working until they expire.

## Resumable uploads for large files

For files of several megabytes, use a resumable upload: if the connection drops, the
upload continues where it stopped. The address is your backend URL followed by
`/storage/v1/upload/resumable`, and it speaks the standard tus protocol, so a tus
client such as `tus-js-client` works. A tus client does not add your keys by itself,
so you set two headers: your anon key in `apikey`, and the user's access token (or
your anon key again, for a public upload) in `Authorization` with `Bearer`. Send both
headers on every request of the upload, the first one that creates it and the ones
that continue it.

```js
import * as tus from 'tus-js-client'

const upload = new tus.Upload(file, {
  endpoint: `${backendUrl}/storage/v1/upload/resumable`,
  headers: {
    apikey: anonKey,
    authorization: `Bearer ${accessTokenOrAnonKey}`,
  },
  metadata: {
    bucketName: 'private-docs',
    objectName: 'videos/intro.mp4',
    contentType: file.type,
  },
  chunkSize: 6 * 1024 * 1024,
  onSuccess: () => console.log('uploaded'),
})
upload.start()
```

## Links wake a sleeping backend

A public file link or a signed link wakes a sleeping backend, with no key. This is
different from the keyed calls of your app only in that nobody has to hold a key to
cause it. What follows from that:

- **The time it stays awake counts as awake hours.** From the first link, the backend
  is awake and its awake hours count like for any other request. A public image on a
  busy website keeps the backend awake, and uses your awake hours, for as long as
  people load it. See [what a backend costs](/pivobase/pricing-and-limits).
- **There is a limit on wakes without a key.** A backend can be woken by links without
  a key a few times in a row, then about once every 10 minutes. The same limit covers
  the links that finish a sign-in. A link over the limit answers `503` with the code
  `backend_busy` and a `Retry-After` header: open it again after the wait.
- **A cold link can answer `backend_waking`.** The first answer after a sleep takes a
  few seconds. If the wake takes longer than the link is willing to wait, the link
  answers `503` with the code `backend_waking`. Open it again a few seconds later and
  it works.
- **Out of awake hours, or suspended.** A backend that has used all its awake hours,
  or that is suspended, answers file links the way it answers every other request,
  with `402` and the code `out_of_hours` or `suspended`. Nothing is served from a copy
  while the backend sleeps, so a file link never works when the backend does not.

How sleeping works, and what else wakes a backend, is on
[why my backend sleeps and how it wakes](/pivobase/sleep-and-wake#what-wakes-it).

## When file storage is full

At 1 GB of files, uploads are refused and everything else keeps working. Downloads,
listing and deletes still work, so you free space yourself. Your app receives `413`
with the code `size_limit_reached`, and `error.message` reads:

```
This backend's file storage is full, so files cannot be added. Downloads and deletes still work.
```

To free space, delete files you no longer need, with `remove` in your app or from the
file screens of the console. A deleted file gives its space back at once, and
uploads work again as soon as the files are under 1 GB.

The usage is read about once a second, so a burst of uploads can pass 1 GB by what it
writes in that second before the refusal starts. A file bigger than 50 MB is refused
on its own, with the answer that the object exceeded the maximum allowed size.

The backend page shows a banner at 50%, 80% and 100% of the files, and sends an email
once at each level for each period.

## Download your files

The backup you download from the backend page holds your database only. Your files
are backed up too, every day with the database, but to get your files out yourself,
download them with `supabase-js`. This script lists every file in every bucket and
saves them in a folder called `files-export`:

```js
import { createClient } from '@supabase/supabase-js'
import { mkdir, writeFile } from 'node:fs/promises'
import { dirname, join } from 'node:path'

// Use your service key here. Run this on your own computer, never in browser code.
const supabase = createClient(process.env.BACKEND_URL, process.env.SERVICE_KEY)

async function listAll(bucket, prefix, found) {
  for (let offset = 0; ; offset += 100) {
    const { data, error } = await supabase.storage
      .from(bucket)
      .list(prefix, { limit: 100, offset })
    if (error) throw error
    for (const item of data) {
      const path = prefix ? `${prefix}/${item.name}` : item.name
      if (item.id === null) await listAll(bucket, path, found) // a folder
      else found.push(path)
    }
    if (data.length < 100) return
  }
}

const { data: buckets, error } = await supabase.storage.listBuckets()
if (error) throw error

for (const bucket of buckets) {
  const paths = []
  await listAll(bucket.name, '', paths)
  for (const path of paths) {
    const { data, error: downloadError } = await supabase.storage.from(bucket.name).download(path)
    if (downloadError) throw downloadError
    const target = join('files-export', bucket.name, path)
    await mkdir(dirname(target), { recursive: true })
    await writeFile(target, Buffer.from(await data.arrayBuffer()))
  }
}
```

Save it as `export-files.mjs`, then run it with your URL and your service key:

```bash
BACKEND_URL=<your-backend-url> SERVICE_KEY=<your-service-key> node export-files.mjs
```

Downloading wakes a sleeping backend and counts as awake time, like any other call
with a key.

## Not available yet

- **Image transformations.** A request with transform options answers `400` with the
  code `not_available`: "Image transformations are not available on this backend
  yet. Use the file's URL without transform options."
- **S3 access.** The S3 compatible address of supabase.com is not offered. A request
  to it answers `400` with the code `not_available`: "This storage feature is not
  available on this backend. Use supabase-js or the storage API instead."
- **A content delivery network.** Files are served by your backend, not from a
  network of caches, which is also why a link can wake it.
