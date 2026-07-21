# The Global Launch — Static Site on Cloud Object Storage

A personal portfolio website hosted on cloud object storage (AWS S3 / Azure Blob),
served globally with no server to run, patch, or pay for by the hour.

**Live site:** `<paste your S3 or Azure endpoint URL here once it's deployed>`

---

## What this is

A static website (plain HTML and CSS) hosted directly out of a cloud storage
bucket instead of a traditional web server. The storage service's built-in
"static website hosting" feature turns a folder of files into a public,
globally reachable site.

This was built as the first project in a cloud computing track: prove you can
deliver a live, low-cost, high-availability site through cloud configuration
alone.

## How it works

```
  Visitor  ──HTTPS──▶  Internet / Edge  ──▶  Object Storage (S3 / Blob)
                                              serves: index.html, 404.html
```

There is no compute layer (no EC2, no VM), so there is no operating system to
manage and nothing to keep patched. The storage service handles availability and
scale on its own.

## Tech

- HTML / CSS (single self-contained page)
- AWS S3 **or** Azure Blob Storage for hosting
- Static website hosting + a public-read access policy

## Deploying it (AWS S3)

1. Create an S3 bucket with a globally unique name.
2. Turn off **Block all public access** for the bucket (this is a public site).
3. Enable **Static website hosting** in the bucket's Properties. Set the index
   document to `index.html` and the error document to `404.html`.
4. Upload `index.html` and `404.html` to the bucket.
5. Attach the public-read bucket policy (see `bucket-policy.json` — replace
   `your-bucket-name` with your actual bucket name).
6. Open the bucket website endpoint URL. Live.

## Deploying it (Azure Blob — alternative)

1. Create a Storage account (Standard, LRS).
2. Enable **Static website** on the account and set the index document to
   `index.html`. Azure auto-creates a `$web` container.
3. Upload `index.html` and `404.html` into `$web`.
4. Open the account's primary web endpoint URL. Live.

## Run it locally

It's a static page — just open `index.html` in a browser. Or serve it:

```bash
# Python 3
python -m http.server 8000
# then visit http://localhost:8000
```

## What I learned

- The difference between object storage and a traditional server, and why a
  static site doesn't need compute.
- How public access actually works on a bucket: turning off the block is not
  enough on its own — a resource policy has to grant public read.
- The principle of least privilege: grant only the access a task needs
  (`s3:GetObject`), never blanket access.

## Notes

- File names are case-sensitive on the website endpoint. `index.html` and
  `Index.html` are not the same file.
- The public bucket policy only grants read access to objects. Don't store
  anything private in this bucket.
