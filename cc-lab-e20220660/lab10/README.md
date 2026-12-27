# Cloud Lab 10 Submission — Infrastructure as Code

- **Student name:** KEO CHANPONLORK
- **Student ID:** e20220660
- **Learner Lab user name:** voclabs/user5806471=KEO_CHANPONLORK_2
- **Where I ran Terraform (Windows/WSL/macOS/Linux, Terraform version):** Linux (AWS CloudShell), Terraform v1.17.3
- **Date completed:** 27 December 2026

---

## Part 10.1 — AWS CloudFormation

### Stack created

![Stack resources](images/01-cf-resources.png)

![Stack outputs](images/02-cf-outputs.png)

![First instance in the browser](images/03-cf-browser.png)

### Stack updated

![Resources after the update](images/04-cf-updated-resources.png)

![Outputs after the update](images/05-cf-updated-outputs.png)

![Second instance in the browser](images/06-cf-second-browser.png)

Templates: [original](cloudformation/CloudFormation_Lab_Template.yaml) · [updated](cloudformation/CloudFormation_Lab_Updated_Template.yaml)

## Part 10.2 — Terraform

### S3 bucket, object and policy

![terraform apply: bucket](images/07-tf-s3-apply.png)

![terraform apply: index.html](images/08-tf-object-apply.png)

![index.html in the bucket](images/09-tf-s3-ls.png)

![Bucket policy](images/10-tf-bucket-policy.png)

### Lambda function and function URL

![terraform apply: Lambda](images/11-tf-lambda-apply.png)

![function_url output](images/12-tf-function-url.png)

![Function URL in the browser](images/13-tf-function-url-browser.png)

### EC2 instance

![Security group port 3000](images/14-tf-security-group.png)

![public_ip output](images/15-tf-public-ip.png)

![React app](images/16-tf-react-app.png)

My Terraform code: [main.tf](terraform/main.tf) · [lambda.py](terraform/lambda.py) · [index.html](terraform/index.html)

---

## Questions

1. **In the CloudFormation Changeset preview of the update, which resources were added, and was the first instance changed or replaced? How can you tell?**

   `SecondInstance` and `SecondSecurityGroup` had the action Add. The first instance had the action Modify, with Replacement "Conditional", because its user data changed. After the update it was changed, not replaced: its ID stayed `i-0775a135fdb22f8db`. It was stopped and started, so its launch time and public address are new. Its page still shows the old text without the host name, because user data runs only at the first start.

2. **To remove everything in Part 10.1 you deleted one stack. What is the advantage compared with deleting each resource in the console?**

   CloudFormation knows every resource it created and deletes them in the right order, for example the instance before its security group. It is one action, so nothing is forgotten and left running to cost money.

3. **Why did you run `terraform init` again before creating the Lambda function?**

   The new code uses the `archive_file` data block, which comes from another provider, `archive`. `terraform init` downloads the providers that the code needs. Without it, Terraform stops with an error saying the provider is not installed.

4. **What is stored in `terraform.tfstate`, and why must it not be committed to Git?**

   It stores the resources Terraform created, with their IDs and all their settings, so Terraform can compare the real infrastructure with the code. It can contain secret values in plain text, and anyone who can see the repository could read them. It also changes at every apply, so copies in Git would be out of date and cause conflicts.

5. **The `aws_s3_bucket_acl` block has a `depends_on`. What would go wrong without it?**

   Terraform could set the public ACL at the same time as, or before, the other two blocks. New buckets have ACLs disabled and public access blocked, so S3 would refuse the `public-read` ACL and the apply would fail. `depends_on` makes Terraform change the ownership and the public access settings first.

6. **Compare CloudFormation and Terraform: name one thing they have in common and one difference you noticed in this lab.**

   In common: both describe the infrastructure in text files, show a preview of the changes (changeset or plan) and can delete everything in one step. Difference: CloudFormation runs inside AWS and AWS keeps track of the stack. Terraform runs from my own terminal, keeps its state in a file that I must look after, and can work with other clouds too.

## Problems and how I solved them (optional)

1. **`terraform apply` failed on the S3 bucket with AccessDenied.** The bucket was created, but the AWS provider then tries to read its Object Lock settings, and a policy of the Learner Lab denies that action.

   ![Object Lock error](images/problem-s3-object-lock.png)

   I did not change the code. I ran `terraform untaint aws_s3_bucket.my_bucket` to keep the bucket that was already created, and used `terraform apply -refresh=false`, which does not read the existing bucket again. That is why screenshot 07 shows the three bucket settings being added after the bucket itself.

2. **The function URL answered "Internal Server Error" the first time.** The log showed that the first run reached the 3-second time limit while the function was starting. The second try worked.

## Clean up

- [ ] Stack `cf-lab-stack` deleted.
- [ ] `terraform destroy` finished with `Destroy complete`.
