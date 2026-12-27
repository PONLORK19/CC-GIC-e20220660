# Cloud Lab 9 Submission — Amazon ECS

- **Student name:** KEO CHANPONLORK
- **Student ID:** e20220660
- **Learner Lab user name:** voclabs/user5806471=KEO_CHANPONLORK_2
- **Build environment used:** AWS CloudShell (it has Docker and the AWS CLI installed)
- **Date completed:** 27 December 2026

---

## 1. Image in ECR

![Image in ECR](images/01-ecr-image.png)

## 2. Target group health

![Target group health](images/02-target-health.png)

## 3. ECS service

![ECS service](images/03-ecs-service.png)

## 4. Load balancer

![Load balancer](images/04-load-balancer.png)

## 5–6. Application in two Availability Zones

![Application in us-east-1a](images/05-app-zone-a.png)

![Application in us-east-1b](images/06-app-zone-b.png)

## Application files

- [app/app.py](app/app.py)
- [app/Dockerfile](app/Dockerfile)

---

## Questions

1. **Put these in the order they happen and say what each does: `docker push`, `docker build`, `docker login`, `docker tag`.**

   1. `docker login`: signs Docker in to my private ECR registry with a temporary password from AWS.
   2. `docker build`: reads the Dockerfile and makes the image on the build machine.
   3. `docker tag`: gives the image a second name, the ECR repository URI with `:latest`, so Docker knows where to send it.
   4. `docker push`: uploads the image to ECR.

   Login only has to happen before push, so it can also be done after build.

2. **What is the difference between the ECR repository, the ECS task definition, a task and the ECS service?**

   - ECR repository: the place where the image is stored.
   - Task definition: the plan. It says which image to run, how much CPU and memory, which port and which roles.
   - Task: a running copy made from that plan. Here it is one container.
   - Service: keeps the wanted number of tasks running (2 here) and registers them with the load balancer.

3. **`ecs-task-sg` allows port 5000 only from `alb-sg`. What would happen if you opened `http://<task-public-IP>:5000` directly in your browser? Why is this rule safer than allowing port 5000 from anywhere?**

   The page would not load and the browser would time out. The request comes from my computer, not from the load balancer, so the security group drops it. It is safer because there is only one way in. Nobody can scan or attack the containers directly, and all traffic goes through the load balancer.

4. **Why must the target group use the target type IP addresses for Fargate tasks?**

   With Fargate there is no EC2 instance in my account to register. Each task gets its own network interface and private IP address, so the load balancer has to send traffic to that IP.

5. **Stop one of the two tasks in the console (optional). What does the service do, and why?**

   I stopped one task. The service went down to 1 running task, removed the stopped one from the load balancer and started a new task by itself. About a minute later 2 tasks were running again. The service does this because the desired count is 2. During that time the site kept working from the other zone.

## Problems and how I solved them (optional)

Creating the cluster failed the first time with "Unable to assume the service linked role". AWS creates that ECS role the first time ECS is used in an account. I ran the same command again and it worked.

## Clean up

- [x] ECS service and cluster deleted.
- [x] Load balancer and target group deleted.
- [x] Cloud9 environment (or EC2 build instance) deleted. (Not used: I built in CloudShell.)
- [x] ECR repository deleted.
- [x] Security groups `ecs-task-sg` and `alb-sg` deleted.
