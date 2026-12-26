# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** KEO CHANPONLORK
- **Student ID:** e20220660
- **Date completed:** 26 December 2026
- **Public estimate link:** <https://calculator.aws/#/estimate?id=b3eb218c895d65b65017daa6a99ce47f57b8b0e9>
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service                | Monthly cost (USD) | 12-month cost (USD) |
| ---------------------- | -----------------: | ------------------: |
| Elastic Load Balancing |              51.47 |              617.64 |
| Amazon EC2             |              32.19 |              386.31 |
| Amazon RDS for MySQL   |             263.17 |            3,158.04 |
| **Total**              |         **346.83** |        **4,161.96** |

## 5. CSV export

![CSV export](images/05-csv-export.png)
![CSV export](images/CVS.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. **Which service costs the most in your estimate? Give one reason from its configuration.**

   Amazon RDS for MySQL costs the most: 263.17 USD per month, about 76% of the total. The main reason is the Multi-AZ deployment. AWS runs a second standby copy of the db.m6g.large instance and its storage in another Availability Zone, so both are charged at twice the Single-AZ price. The instances alone cost 221.92 USD per month.

2. **Change the RDS deployment from Multi-AZ to Single-AZ. How does the RDS cost change, and what do you lose by choosing Single-AZ?**

   The RDS cost falls from 263.17 to 140.71 USD per month, a saving of 122.46 USD (about 47%). The instance cost drops from 221.92 to 110.96 USD and the storage from 23.00 to 11.50 USD. The Database Insights cost (18.25 USD) stays the same. With Single-AZ I lose the synchronous standby copy and the automatic failover. If the instance or its Availability Zone fails, the database is down until it is recovered.

3. **The EC2 workload uses Daily spike traffic (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?**

   On-Demand instances are charged only for the time they run. The second instance runs only during the peak (8 h 30 min per day, Monday to Friday), not 24 hours a day. The calculator counts about 706 instance-hours per month, which costs 11.86 USD. Two instances running all month would use 2 × 730 = 1,460 hours, about 24.53 USD. Part of this difference is because the pattern covers only Monday to Friday, so the calculator counts no weekend hours.

4. **Why is it useful to estimate the cost of an architecture before deploying it?**

   It shows if the design fits the budget before any money is spent, and which service costs the most. Here that is RDS, so it is the first place to look for savings. It also lets me compare options, such as Multi-AZ and Single-AZ, and avoid an unexpected bill.
