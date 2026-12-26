# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** KEO CHANPONLORK
- **Student ID:** e20220660
- **Learner Lab user name:** voclabs/user5806471=KEO_CHANPONLORK_2
- **Date completed:** 26 December 2026

---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the Running state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

The `clab-imagestore-…` bucket with its public access settings and bucket policy.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` with the status Available and its endpoint.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status Available and its writer and reader endpoints.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status Active and its partition key `post_id`.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 instance terminal after `npm start`.

![Application started in the terminal](images/07-app-start.png)

The application in the browser on port 5173.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

![Signup and sample post](images/10-signup-post.png)

---

## Questions

1. **Signup writes to the Aurora writer endpoint and login reads from the reader endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?**

   The single writer instance answers both endpoints. When a cluster has no replica, Aurora points the reader endpoint to the writer. The application still works because the writer can also serve reads, and it holds the same `users` table.

2. **A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?**

   `user_post` in RDS stores the post `id` and the `username` of the author. `posts` in DynamoDB stores `post_id`, `title`, `content` and, if there is a file, the `media` URL. The two IDs are the same value. `/get_posts` reads all rows from `user_post`, then uses each `id` to get the matching item from DynamoDB, and adds the `username` to it. The join is done in the Python code, not by a database.

3. **The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?**

   Both cases give the same ID, because the date is not part of it. The `id` column is the primary key of `user_post`, so RDS refuses the second insert as a duplicate. The code then returns "Error creating Post", and the second post is not saved. The insert into RDS happens first, so the item in DynamoDB is not overwritten. A UUID, or a full date and time with a random part, would avoid this.

4. **Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?**

   Posts do not all have the same fields. For example, some have a media file and others do not. DynamoDB does not need a fixed structure, so each item can have different attributes. User data always has the same fields, so it fits a SQL table.

5. **The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.**

   - Plain-text passwords: anyone who gets access to the database can read every password and try it on the users' other accounts. Passwords should be stored as salted hashes.
   - Public bucket: anyone who has the URL can open a user's uploaded file, even without an account, so private photos can leak.

## Clean up

- [ ] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [ ] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [ ] S3 bucket emptied and deleted.
- [ ] DynamoDB table `posts` deleted.
