# Cloud Lab 3 Submission — AWS Storage Options

- **Student name:** KEO CHANPONLORK
- **Student ID:** e20220660
- **Learner Lab user name:** voclabs/user5619537=KEO_CHANPONLORK
- **Date completed:** 1 December 2026

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](images/01-s3-bucket-list.png)

### Uploaded files

![index.html and error.html in the bucket](images/02-s3-objects.png)

### Static website

Website endpoint: `http://static-web-bucket-855990938576.s3-website-us-east-1.amazonaws.com/`

![Static website in the browser](images/03-s3-website.png)

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume In-use](images/04-ebs-volumes.png)

### Attached volume (lsblk)

![lsblk on instance-1](images/05-ebs-lsblk.png)

**Which device name did your volume get (xvdf, nvme1n1, ...)?**
`nvme1n1`. instance-1 is a t3 (Nitro) instance, so EBS volumes show up as NVMe devices. The root volume is `nvme0n1`, and Backup Volume (attached as `/dev/sdf`) is `nvme1n1`: an 8G disk with no partitions and no mount point.

### File read on instance-2

![cat testfile.txt on instance-2](images/06-ebs-second-instance.png)

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](images/07-efs-file-system.png)

### File created on instance-1

![Creating file_from_1.txt on instance-1](images/08-efs-write.png)

### File listed on instance-3

![Listing the file on instance-3](images/09-efs-read.png)

## Questions

1. **After you turned on static website hosting, the endpoint first answered 403 Forbidden. Why, and what changed after you added the bucket policy?**
   S3 buckets and objects are private by default. Turning off Block Public Access only *allows* public access to be granted; it doesn't grant it. With no policy that allows anonymous reads, every anonymous request to the website endpoint was denied (403). The bucket policy grants `s3:GetObject` on `arn:aws:s3:::static-web-bucket-855990938576/*` to the principal `*` (everyone). After that, anonymous visitors can read the objects and the endpoint serves `index.html` (200 OK).

2. **testfile.txt was still there after you moved Backup Volume to instance-2. What would have happened to a file saved on instance-1's root volume after terminating instance-1?**
   It would be lost. A root volume created at launch has *Delete on termination* turned on, so it is deleted together with the instance. Backup Volume is a separate volume, so it persists independently of the instance and its data survived the move.

3. **Why did you run mkfs on instance-1 but not on instance-2?**
   A new EBS volume is raw, unformatted block storage, so it needed an ext4 file system before it could be mounted on instance-1. The file system (and `testfile.txt`) are stored on the volume itself, so on instance-2 it only needed to be mounted. Running `mkfs` again would have created a new empty file system and erased the data.

4. **Why could instance-1 and instance-3 use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?**
   EFS is a network file system (NFS) managed by AWS. Many clients can mount it in parallel, and EFS handles locking and consistency. A standard EBS volume is a block device attached to one instance at a time (like a local disk), so it must be detached before another instance can use it. Instances reach EFS through a mount target, which is a network interface with an IP address in a subnet of one Availability Zone. instance-1 (us-east-1a) and instance-3 (us-east-1b) each use the mount target in their own AZ/subnet, and `efs-sg` allows NFS (port 2049) traffic to it.

5. **For each need, choose S3, EBS or EFS and give one reason.**
   - (a) **A website's images → S3**: cheap, highly durable object storage that serves files directly over HTTP(S), and can host a static website.
   - (b) **The disk of a database server → EBS**: low-latency block storage attached to the instance, with consistent IOPS (gp3/io2), which suits a database's random reads and writes.
   - (c) **A folder shared by several web servers → EFS**: one POSIX file system mounted by many instances at once, across AZs, and it grows automatically.

## Problems and how I solved them (optional)

- The volume showed up as `nvme1n1` instead of `xvdf` because t3 is a Nitro instance type, so I used `/dev/nvme1n1` in the `mkfs` and `mount` commands.
- The first time I saved the bucket policy in the console editor it didn't apply, and the endpoint kept answering 403. `aws s3api get-bucket-policy` showed *NoSuchBucketPolicy*. I applied the same policy with `aws s3api put-bucket-policy` in CloudShell, and the endpoint returned 200 OK.
- Some resources (security groups, instances, Backup Volume, clab-efs and its mount targets) were created with the AWS CLI in CloudShell, using the same names and settings as the console steps.

## Clean up

- [x] Instances instance-1, instance-2, instance-3 terminated.
- [x] clab-efs and Backup Volume deleted.
- [x] Security groups efs-sg and ec2instances-sg deleted.
- [x] S3 bucket emptied and deleted.
