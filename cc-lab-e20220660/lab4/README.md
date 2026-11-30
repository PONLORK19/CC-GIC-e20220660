# Cloud Lab 4 Submission — Amazon VPC

- **Student name:** KEO CHANPONLORK
- **Student ID:** e20220660
- **Learner Lab user name:** voclabs/user5619537=KEO_CHANPONLORK
- **Date completed:** 1 December 2026

## VPC and internet gateway

![lab4-vpc 10.0.0.0/24](images/01-vpc.png)

![lab4-internet-gateway attached to lab4-vpc](images/02-internet-gateway.png)

## Public subnet

![lab4-public-subnet 10.0.0.0/25](images/03-public-subnet.png)

![Route 0.0.0.0/0 to lab4-internet-gateway](images/04-public-route-table.png)

![lab4-ec2-01 running in lab4-public-subnet with a public IP](images/05-ec2-public.png)

![Run Command Success on lab4-ec2-01](images/06-test-public.png)

## Private subnet

![lab4-private-subnet 10.0.0.128/25](images/07-private-subnet.png)

![lab4-nat-gateway in lab4-public-subnet with an Elastic IP](images/08-nat-gateway.png)

![lab4-custom-route-table 0.0.0.0/0 to lab4-nat-gateway](images/09-private-route-table.png)

![lab4-ec2-02 running in lab4-private-subnet, no public IP](images/10-ec2-private.png)

![Run Command Success on lab4-ec2-02](images/11-test-private.png)

## Questions

1. **The VPC is 10.0.0.0/24 and the subnets are 10.0.0.0/25 and 10.0.0.128/25. How many IP addresses does each block contain, and why do the two subnets not overlap?**
   A /24 has 2^(32−24) = **256** addresses (10.0.0.0–10.0.0.255). Each /25 has 2^(32−25) = **128** addresses: 10.0.0.0/25 is 10.0.0.0–10.0.0.127 and 10.0.0.128/25 is 10.0.0.128–10.0.0.255. They are the two halves of the VPC range, so they don't overlap. In each subnet AWS reserves 5 addresses (network, VPC router, DNS, future use, broadcast), so 123 are usable. The console showed 121 and 122 available because the instances and the NAT gateway already used some.

2. **Both subnets are in the same VPC. What exactly makes lab4-public-subnet public and lab4-private-subnet private?**
   Their route tables. lab4-public-subnet is associated with a route table that has `0.0.0.0/0 → lab4-internet-gateway`, so its instances (which have public IPs) are routed directly to and from the internet. lab4-private-subnet uses lab4-custom-route-table, whose default route is `0.0.0.0/0 → lab4-nat-gateway` and which has no route to the internet gateway. Its instances have no public IP and can't be reached from the internet.

3. **Why is the NAT gateway placed in the public subnet and not in the private one?**
   The NAT gateway itself has to reach the internet. It translates the private instances' addresses to its own Elastic IP and forwards the traffic to the internet gateway. Only the public subnet's route table sends 0.0.0.0/0 to the internet gateway. A NAT gateway in the private subnet would send its traffic back to itself and could never reach the internet.

4. **lab4-ec2-02 has no public IP address. Can someone on the internet open a connection to it? Can it download updates? Explain both answers.**
   **No inbound:** it has no public IP, and its subnet has no route from the internet gateway, so no one on the internet can address it or open a connection to it. A NAT gateway only allows return traffic for connections started from inside. Its security group also has no inbound rules.
   **Yes outbound:** it can download updates. Its traffic to 0.0.0.0/0 goes to the NAT gateway, which sends it out through the internet gateway using its Elastic IP, and the replies come back the same way. The Run Command `sudo yum update -y` on lab4-ec2-02 finished with **Success** (yum reached the Amazon Linux repositories and reported "No packages marked for update").

5. **You tested internet access with Systems Manager instead of SSH. Why did the instances need LabInstanceProfile for this?**
   Run Command works through the SSM Agent on the instance, which calls the Systems Manager service API over HTTPS (outbound) to register and fetch commands. These calls must be signed with AWS credentials. LabInstanceProfile attaches the IAM role **LabRole** to the instance, which gives it temporary credentials with SSM permissions. Without it the instance never registers as a managed node and doesn't appear in Run Command. Because the agent only makes outbound connections, no inbound rule or SSH key was needed.

## Problems and how I solved them (optional)

- I created the resources with the AWS CLI in CloudShell, using the same names, CIDRs and settings as the console steps: lab4-vpc, lab4-internet-gateway, both subnets, the route tables and their associations, lab4-nat-gateway with an allocated Elastic IP, and lab4-ec2-01/02 (Amazon Linux 2 kernel 5.10, t2.micro, 8 GiB gp2, LabInstanceProfile, security groups with no inbound rules). I sent the `sudo yum update -y` tests with `aws ssm send-command` (AWS-RunShellScript), and the screenshots show their results in the Run Command console.
- The NAT gateway takes a few minutes to become Available, so I waited for it (`aws ec2 wait nat-gateway-available`) before adding the private route.

## Clean up

- [x] Instances terminated.
- [x] NAT gateway deleted and its Elastic IP released.
- [x] Internet gateway detached and deleted.
- [x] lab4-vpc deleted.
