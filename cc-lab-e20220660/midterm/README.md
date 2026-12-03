# Midterm Practical Exam — Variant 3 (Zero-Inbound Private Backend VPC)

- **Student name:** Keo Chanponlork
- **Student ID:** e20220660
- **Learner Lab user name:** voclabs/user5619537=KEO_CHANPONLORK
- **Date completed:** 2026-12-03

## 1. Custom VPC & Dual /25 Subnets
![VPC and /25 subnets](images/01-vpc-subnets.png)

## 2. NAT Gateway & Private Route Table
![NAT GW and priv-rt](images/02-nat-and-routes.png)

## 3. Zero-SSH backend-sg & EC2 Instances
![backend-sg inbound rules](images/03-backend-sg-rules.png)
![frontend-ec2 and backend-ec2](images/04-ec2-instances.png)

## 4. SSM RunShellScript (Outbound NAT & Port 8080 API)
![SSM outbound internet check](images/05-ssm-nat-outbound.png)
![SSM starting port 8080 service](images/06-ssm-start-api.png)

## 5. Internal Verification (:8080 Open, :22 Blocked)
![frontend-ec2 curl backend:8080](images/07-frontend-curl-8080.png)
![SSH port 22 blocked proof](images/08-ssh-blocked-proof.png)

## Clean-Up Confirmation
- [ ] `frontend-ec2`, `backend-ec2`, `ops-nat` (+ Elastic IP released), `backend-sg`, `frontend-sg`, `ops-igw`, and `ops-vpc` deleted.
