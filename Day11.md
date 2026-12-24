# AWS Elastic Load Balancing & Auto Scaling

## Elastic load balancing

- Elastic load balancing is an aws managed service that automatically
distributes incoming application traffic across multiple targets, such
as EC2 instances, containers and IP addresses.

What it does : Splits incoming traffic across multiple servers
Why : No single server gets overloaded, and traffic only goes to healthy
servers

It helps improve application availability, performance and reliability by
preventing a single server from becoming overloaded.

## 2. Why Do We Need a Load Balancer?
- Prevents server overload.
- Improves application performance.
- Provides High Availability.
- Reduces Single Point of Failure.
- Automatically detects unhealthy targets.
- Supports scalable application architecture.

## Types of Load Balancers

| Type | OSI Layer | Protocol / Purpose |
| --- | --- | --- |
| Application Load Balancer (ALB) | Layer 7 | HTTP, HTTPS |
| Network Load Balancer (NLB) | Layer 4 | TCP, UDP, TLS |
| Gateway Load Balancer (GWLB) | Layer 3 | Virtual network security appliances |
| Classic Load Balancer (CLB) | Layer 4 & 7 | Legacy applications |

---

## Components :

Load Balancer - Receives incoming application requests and distributes
traffic across registered tergets, such as ec2 instances .

listener - Receives incoming requests using a specific protocol and port
such as HTTP:80 or HTTPS:443.

listener rules - Define where incoming requests should be forwarded based
on conditions such as URL path or hostname.

Target group - A group of registered resources that receive traffic from
the load balancer.

Target -  An individual resource, such as an EC2 instance or IP address,
that processes requests.

Security group - Controls allowed incoming and outgoing traffic .
it is firewall .


### Application Load Balancer Architecture

```mermaid
flowchart TD
    U[Users] -->|HTTP or HTTPS| ALB[Application Load Balancer]
    ALB --> L[Listener]
    L --> R[Listener Rules]
    R --> TG[Target Group]
    TG -->|Request| E1[EC2 Instance - AZ 1]
    TG -->|Request| E2[EC2 Instance - AZ 2]
    TG -. Health Check .-> E1
    TG -. Health Check .-> E2
```



---

## Amazon EC2 Auto Scaling

- Amazon EC2 Auto Scaling is an AWS service that automatically adjust the number of ec2 instances
based on application demand, resource utilization and configured scaling policies.

- it helps maintain application availability , improve performance and optimize infrastructure
costs by ensuring that the number of ec2 instance are running.

- EC2 Auto Scaling also monitors instance health and automatically replaces unhealthy instances.

- The ASG service itself is free. You only pay for the resources it creates (EC2, EBS, etc.).


### Why Do We Need Auto Scaling?
- Without Auto scaling, administrators must manually monitor infrastructure and increase or
decrease server capacity.

- Auto scaling solves this problem by automatically managing ec2 instances capacity.

- handles sudden increase in application traffic.
- maintains high availability.
- Automatically replaces unhealthy instances.


### Working Process
1. Amazon CloudWatch monitors resource utilization, such as CPU utilization.
2. The scaling policy evaluates the monitored metrics.
3. When additional capacity is required, Auto Scaling launches new EC2 instances.
4. If a Load Balancer is configured, new instances are registered with its Target Group.
5. The Load Balancer starts distributing traffic to healthy instances.
6. When demand decreases, Auto Scaling terminates unnecessary instances according to the
scaling policy.


### Auto Scaling Flow

```mermaid
flowchart TD
    CW[Amazon CloudWatch - CPU Utilization] --> P[Scaling Policy]
    P --> D{Capacity adjustment needed?}
    D -->|Scale Out| UP[ASG launches EC2 instances]
    D -->|Scale In| DOWN[ASG terminates EC2 instances]
    D -->|No change| SAME[Maintain current capacity]
    UP --> REG[Register instances with Target Group]
    DOWN --> DEREG[Deregister terminated instances]
    REG --> LB[ALB routes requests to healthy instances]
    DEREG --> LB
    SAME --> LB
```

---

### Components of Auto Scaling:

#### Auto scaling group (ASG)
- An Auto Scaling group is a logical collection of EC2 instances that are managed as a single
group.

- it automatically manages instance capacity , monitors instance health and distributes
instances across configured AZs.


#### ASG Capacity Configuration
- Every Auto Scaling Group has three important capacity settings.

| Capacity | Example Purpose |
| --- | --- |
| Minimum | 2 ---- Maintain at least 2 instances. |
| Desired | 3 ---- Aim to maintain 3 instances. |
| Maximum | 6 ---- Scale up to 6 instances. |

- Traffic increases: Launch additional EC2 instances.
- Traffic decreases: Terminate unnecessary EC2 instances.
- Instance failure: Replace unhealthy EC2 instances.

---
### 2. Scaling Policy
- A Scaling Policy defines when and how Auto Scaling should increase or decrease the number
of EC2 instances.

- For example, a target tracking policy can maintain average CPU utilization near 50% by
automatically adjusting instance capacity.

---
### 3. Types of Scaling

#### A. Vertical scaling (scale up / scale down)
- Vertical scaling means increasing or decreasing the computing capacity of an existing
server.
- for ex, changing an ec2 instance from t3.micro to t3.large to increase CPU and memory
capacity.


#### B. Horizontal Scaling (Scale Out / Scale In)
- Horizontal Scaling means increasing or decreasing the number of servers to handle
application demand.
- For example, increasing the number of EC2 instances from two to five.

Scale Out: Automatically adds new EC2 instances when additional capacity is required.

Scale In: Automatically removes EC2 instances when application demand decreases.


Amazon EC2 Auto Scaling performs Horizontal Scaling.


---
### Types of Auto Scaling Policies

#### A. Target Tracking Scaling

- Automatically adjusts the number of instances to maintain a selected metric near a
specified target value.

- Example: Maintain average CPU utilization near 50%.

- When CPU utilization increases, Auto Scaling adds capacity. When CPU utilization
decreases sufficiently, it can remove capacity.

- It is commonly used for applications with changing workloads.


#### B. Step Scaling

- Adjusts the number of instances based on how much a monitored metric exceeds or falls
below an alarm threshold.

- Different levels of resource utilization can trigger different scaling adjustments.

| Average CPU Utilization | Example Scaling Action |
| --- | --- |
| Below 30% | Remove 1 instance |
| 30% – 60% | Maintain capacity |
| 60% – 80% | Add 1 instance |
| 80% and above | Add 2 instances |

- These are example rules configured using CloudWatch alarms and scaling adjustments.


#### C. Simple Scaling

- Performs a predefined scaling adjustment when a CloudWatch alarm is triggered and waits
for the configured cooldown period before another simple scaling activity.

- Example: Add one EC2 instance when CPU utilization exceeds 70% for a configured
evaluation period.


#### D. Scheduled Scaling

- Automatically adjusts capacity based on a predefined date and time.
- It is useful when application traffic follows a predictable schedule.

Example:
| Time | Desired Capacity |
| --- | --- |
| 9:00 AM | 5 instances |
| 6:00 PM | 2 instances |
| 12:00 AM | 1 instance |


#### E. Predictive Scaling

- Uses historical workload data and machine learning to predict future application
demand.
- It can launch EC2 instances before the expected increase in traffic.
Example: An e-commerce application that regularly experiences high traffic during evening
hours.


---
### CPU Utilization
Definition - CPU Utilization is the percentage of available CPU processing capacity being used
by a system to execute applications, processes and workloads during a specific period.

#### What is CPU Utilization in AWS?
- CPU Utilization is a CloudWatch metric that measures the percentage of CPU processing
capacity used by an EC2 instance. It helps monitor instance performance, identify resource
bottlenecks and trigger automatic scaling based on workload demand.
---

### Target Group
A Target Group is a collection of registered resources, such as EC2 instances, that receive
application traffic from an Elastic Load Balancer.

When a Target Group is associated with an Auto Scaling Group, newly launched EC2 instances are
automatically registered, and terminated instances are automatically deregistered.

---

## AWS Practical Lab – Application Load Balancer & Auto Scaling

### 1. Lab Objectives
- Automatically launch EC2 instances using a Launch Template.
- Distribute incoming traffic using an Application Load Balancer.
- Monitor application availability using Health Checks.
- Automatically register EC2 instances with a Target Group.
- Configure CPU-based Auto Scaling.
- Test Scale Out, Scale In and automatic instance replacement.


### Steps - 

- Step 1 – Create Launch Template

           -EC2 → Launch Templates → Create launch template.
           -Advanced network configuration → Add network interface
           -uto-assign public IP --- > Enable
           -Storage Configuration
           -Advanced Details – User Data --- add user data / script 

- Step 2 – Create Target Group

           -EC2 → Target Groups → Create target group.
           -Health Checks
           -Register Targets

- Step 3 – Create Application Load Balancer

           -EC2 → Load Balancers → Create load balancer → Application Load Balancer
           -

- Step 4 – Create Auto Scaling Group

           -EC2 → Auto Scaling Groups → Create Auto Scaling group.
           -Choose Launch Template
           -Choose Launch Template---> Minimum 1 -- Desired 2 -- Maximum 4

- Step 5 – Configure Scaling Policy

           Configuration	     Value
            Policy Type	     Target Tracking Scaling
            Policy Name	     web-cpu-scaling-policy
            Metric Type	     Average CPU Utilization
            Target Value	     50%
            Instance Warmup	 300 seconds
            Scale In      	 Enabled

- Step 6 – Verify EC2 Instances

           > sudo systemctl status nginx

- Step 7 – Verify Target Group Health

           -EC2 → Target Groups → web-target-group → Targets.

- Step 8 – Test Load Balancing

           - EC2 → Target Groups → web-target-group → Targets.

- Step 9 – Test Scale Out

- Step 10 – Test Scale In

- Step 11 – Test Automatic Instance Replacement

- Step 12 – Resource Cleanup



---------------------------------------------------------

