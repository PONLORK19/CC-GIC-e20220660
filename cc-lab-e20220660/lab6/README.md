# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** KEO CHANPONLORK
- **Student ID:** e20220660
- **Learner Lab user name:** voclabs/user5806471=KEO_CHANPONLORK_2
- **Bucket name:** my-bucket-832508301683
- **Date completed:** 26 December 2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

I uploaded four files, one at a time: `photo1.png`, `notes.txt`, `photo2.png` and `data.csv`. The function created three folders: `png/` (2 files), `txt/` (1 file) and `csv/` (1 file).

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. **Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.**

   1. Amazon S3 stores the uploaded file in the bucket. This is a PUT event.
   2. The S3 trigger sends the event, with the bucket name and file name, to AWS Lambda.
   3. Lambda starts `educative-lambda-function` with the permissions of the IAM role `LabRole`.
   4. The function reads the file extension, copies the file into the folder for that type, and deletes the original from S3.
   5. The function lists the bucket, counts the files in each folder and prints the result.
   6. Lambda sends the printed lines to Amazon CloudWatch Logs, where they appear in the function's log stream.

2. **Why was the trigger limited to PUT events? What would happen with All object create events?**

   The function writes to the same bucket that triggers it. An upload is a PUT event, but the function's `copy_object` is a Copy event, so a PUT-only trigger does not react to the function's own copy. With All object create events, each copy would start the function again. The second run would try to copy the file onto itself, S3 would refuse, and Lambda would retry the failed run. If the code wrote a new name each time, it would be an endless loop that costs money.

3. **The function uses `LabRole`. Which two permissions does this role need for the function to work?**

   - Access to Amazon S3, to read, copy, delete and list the objects in the bucket.
   - Permission to write logs to Amazon CloudWatch Logs.

4. **You never started or stopped a server in this lab. Who runs your code, and what do you pay for?**

   AWS runs the code. Lambda starts and manages the servers for me. I pay for the number of requests and for the time the code runs (based on the memory set), and nothing when no file is uploaded. S3 storage and CloudWatch logs are charged separately.

## Clean up

- [ ] Lambda function deleted.
- [ ] S3 bucket emptied and deleted.
