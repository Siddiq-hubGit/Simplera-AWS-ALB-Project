# Deploy a Highly Available Web Application (AWS)

**AWS Cloud Computing Internship | Task 02**
Submitted by **Abubakkar Siddiq** | Registration Number **ITSCC-B02-1070**

## Objective

Deploy a web application on two EC2 servers placed in **private subnets** in two Availability Zones, and expose it to the internet only through an **internet-facing Application Load Balancer (ALB)**. The project shows:

- Public and private subnet separation across two Availability Zones
- Servers with no public IP that accept traffic only from the load balancer
- Health checks and automatic failover when one server stops

| | |
|---|---|
| Cloud provider | Amazon Web Services (AWS) |
| Region | Asia Pacific (Mumbai) `ap-south-1` |
| Built on | 14 December 2026 |
| Full report | [Task-2_ALB_Project_Report.pdf](Task-2_ALB_Project_Report.pdf) |

## Architecture

![Architecture diagram](Task-2_Architecture-Diagram.png)

Request flow: **Internet → ALB (public subnets) → Target group → EC2 servers (private subnets)**

| Component | Details |
|---|---|
| VPC | `project Simplera 2-vpc`, CIDR `10.0.0.0/16` |
| Public subnet 1 | `10.0.0.0/20`, ap-south-1a (ALB) |
| Public subnet 2 | `10.0.16.0/20`, ap-south-1b (ALB) |
| Private subnet 1 | `10.0.128.0/20`, ap-south-1a |
| Private subnet 2 | `10.0.144.0/20`, ap-south-1b |
| Internet Gateway | `project Simplera 2-igw`, used by the public route table only |
| Load balancer | `Task2-Web-ALB`, Application, internet-facing, IPv4, 2 AZs |
| Listener | HTTP : 80, forward to target group `Task2-Web-TG` (100%) |
| Target group | `Task2-Web-TG`, HTTP : 80, target type Instance |
| Server A | `Task2-Private-Web-Server-A`, t3.micro, ap-south-1b, no public IP, serves "Backend A - Server 1" |
| Server B | `Task2-Private-Web-Server-B`, t3.micro, ap-south-1a, no public IP, serves "Backend B - Server 2" |

### Security groups

| Security group | Inbound rule | Purpose |
|---|---|---|
| `Task2-ALB-SG` | HTTP 80 from `0.0.0.0/0` | Lets users reach the ALB |
| `Task2-EC2-Web-SG` | HTTP 80 **only from `Task2-ALB-SG`** | Servers accept traffic only from the ALB |

### Health check settings (`Task2-Web-TG`)

| Setting | Value |
|---|---|
| Protocol / Port | HTTP / Traffic port (80) |
| Path | `/` |
| Healthy threshold | 5 consecutive successes |
| Unhealthy threshold | 2 consecutive failures |
| Interval | 30 seconds |
| Timeout | 5 seconds |
| Success codes | 200 |

## Prerequisites

- An AWS account with permission to create VPC, EC2 and Elastic Load Balancing resources
- A VPC with 2 public and 2 private subnets in 2 Availability Zones
- A simple web page on each server so the responding server can be identified

## ALB URL

```
http://Task2-Web-ALB-221048608.ap-south-1.elb.amazonaws.com
```

The load balancer is deleted after the project is reviewed to avoid charges, so this link will stop responding.

## Deployment steps

1. **Network:** Created the VPC with 2 public and 2 private subnets in ap-south-1a and ap-south-1b (screenshots 01, 14).
2. **Security groups:** Created `Task2-ALB-SG` (HTTP 80 from the internet) and `Task2-EC2-Web-SG` (HTTP 80 only from the ALB group) (screenshots 02, 03).
3. **Servers:** Launched two t3.micro EC2 instances in the private subnets, one per AZ, with no public IP (screenshot 04).
4. **Target group:** Created `Task2-Web-TG` and registered both servers. Set the health check (screenshots 05, 13).
5. **Load balancer:** Created `Task2-Web-ALB` as internet-facing in the two public subnets, with `Task2-ALB-SG` (screenshots 06, 15).
6. **Listener:** Added the HTTP:80 listener that forwards to `Task2-Web-TG` (screenshot 12).
7. **Distinct pages:** Each server shows its own page ("Backend A - Server 1" and "Backend B - Server 2") so the responding server is visible.

## Validation and failover test

| Test | Result | Screenshot |
|---|---|---|
| Both targets registered | Both **Healthy** | 05 |
| ALB URL, first response | "Backend A - Server 1" | 07 |
| ALB URL, second response | "Backend B - Server 2" | 08 |
| Server A stopped | Target shows **Unused**, Server B stays Healthy | 09 |
| ALB URL while A is stopped | "Backend B - Server 2", no downtime | 10 |
| Server A started again | Both **Healthy** again | 11 |

When Server A was stopped, the ALB stopped sending it traffic and used Server B only. After Server A was started and passed the health check (5 successes at a 30-second interval, about 2.5 minutes), it rejoined the target group.

## Troubleshooting example

After stopping Server A, the target group showed it as **Unused**. The *Health status details* column showed that the target is in the stopped state, so the cause was the stopped instance and not the web server or a security group. The ALB URL still returned Backend B, so users saw no downtime. After starting Server A and waiting for the health checks, both targets were Healthy again.

If a running target shows **Unhealthy**, check that the web server is running, that the health check path `/` returns HTTP 200, and that `Task2-EC2-Web-SG` allows port 80 from `Task2-ALB-SG`.

## Screenshots

### Network and security

**01 – VPC overview and resource map**
![01](screenshots/Task-2_01-VPC-Overview.png)

**14 – Subnets (public and private)**
![14](screenshots/Task-2_14-Subnets-Public-Private.png)

**15 – ALB network mapping**
![15](screenshots/Task-2_15-ALB-Network-Mapping.png)

**02 – ALB security group inbound rules**
![02](screenshots/Task-2_02-ALB-Security-Group.png)

**03 – EC2 security group inbound rules (source is the ALB group)**
![03](screenshots/Task-2_03-EC2-Security-Group.png)

**04 – Private web servers, no public IP**
![04](screenshots/Task-2_04-Private-Servers.png)

### Load balancer

**06 – ALB overview**
![06](screenshots/Task-2_06-ALB-Overview.png)

**12 – Listener HTTP:80 forwarding to the target group**
![12](screenshots/Task-2_12-Listener-Rules.png)

**13 – Health check settings**
![13](screenshots/Task-2_13-Health-Check-Settings.png)

**05 – Both targets Healthy**
![05](screenshots/Task-2_05-Target-Group-Health.png)

### Testing

**07 – ALB URL showing Backend A**
![07](screenshots/Task-2_07-Backend-A.png)

**08 – ALB URL showing Backend B**
![08](screenshots/Task-2_08-Backend-B.png)

**09 – Unhealthy target test: Server A stopped (Unused), Server B Healthy**
![09](screenshots/Task-2_09-Unhealthy-Target-Test.png)

**10 – Backend B responding, taken while Server A was stopped**
![10](screenshots/Task-2_10-Backend-B-While-A-Stopped.png)

**11 – Both targets Healthy again**
![11](screenshots/Task-2_11-Restored-Healthy-Targets.png)

## Repository contents

```
README.md
Task-2_ALB_Project_Report.pdf
Task-2_Architecture-Diagram.png
screenshots/   (15 screenshots, Task-2_01 to Task-2_15)
```

## Cleanup

The ALB and running servers cost money. After the instructor confirms nothing else needs checking, delete:

1. Load balancer `Task2-Web-ALB`
2. Target group `Task2-Web-TG`
3. Both EC2 instances
4. The VPC (this also removes its subnets, route tables and Internet Gateway) and the two security groups
