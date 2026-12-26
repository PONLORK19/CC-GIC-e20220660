# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

- **Student name:** KEO CHANPONLORK
- **Student ID:** e20220660
- **Learner Lab user name:** voclabs/user5806471=KEO_CHANPONLORK_2
- **Bucket name:** clab-datastore-e20220660
- **Date completed:** 26 December 2026

---

## 1. Bucket

![Bucket list](images/01-bucket.png)

## 2. Object ownership

![Object Ownership](images/02-object-ownership.png)

## 3. Public access policy

![Bucket policy](images/03a-bucket-policy.png)

![Public object loaded in the browser](images/03b-public-object.png)

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). Explain which line limits public access to the `public/` folder:

Line 9, the `Resource` line: `arn:aws:s3:::clab-datastore-e20220660/public/*`. The `/public/*` part means the permission covers only objects whose key starts with `public/`. Everything else, such as `private-notes.txt` at the root, is not matched, so S3 denies it. The `Action` is only `s3:GetObject`, so the public can read these objects but cannot list, change or delete anything.

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

---

## Questions

1. **You turned off parts of Block Public Access for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?**

   Block Public Access overrides bucket policies. While it is fully on, S3 rejects a public policy and blocks public requests. I turned off only the two settings about public bucket policies and kept the two settings about public ACLs on. Objects outside `public/` are still safe because S3 objects are private by default, and my policy allows only `public/*`. I tested it: `public/index.html` opened, and `private-notes.txt` returned AccessDenied.

2. **What is a noncurrent version? Give an example from your own test.**

   It is an older copy of an object that S3 keeps after the object is overwritten or deleted in a bucket with versioning. In my test I uploaded `public/index.html` with the text "Version 1", then uploaded it again with "Version 2". Version 2 became the current version, which visitors see. Version 1 became a noncurrent version, and I can still restore it with its version ID.

3. **Why move noncurrent versions to S3 Standard-IA instead of deleting them?**

   The content team wants to keep old versions so they can go back to them after a mistake. Old versions are rarely opened, so Standard-IA fits: storage costs less, and the files are still available immediately. There is a fee to read them, but that happens rarely. Deleting them would save more money, but the history would be lost.

## Clean up

- [x] All object versions deleted and the bucket deleted.
