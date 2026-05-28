# AWS Auto Scaling Group + ALB + Dockerized Application

## Project Overview

This project demonstrates a production-style AWS infrastructure using:

- Application Load Balancer (ALB)
- Auto Scaling Group (ASG)
- Launch Template
- Dockerized Application
- Private EC2 Deployment
- Multi-AZ Architecture
- Self-Healing Infrastructure
- Dynamic EC2 Scaling

The infrastructure automatically launches EC2 instances using Auto Scaling Group.  
Each EC2 instance installs Docker automatically, pulls the application image, and runs the container using bootstrap scripts.

---

# Architecture Diagram

```text
                            Internet
                                │
                                ▼
                  Application Load Balancer
                           (Public Subnets)
                                │
                                ▼
                          Target Group
                                │
                ┌───────────────┴───────────────┐
                │                               │
                ▼                               ▼
        EC2 Instance-1                  EC2 Instance-2
        Docker Container                Docker Container
         Private Subnet-A                Private Subnet-B
                │                               │
                └───────────────┬───────────────┘
                                │
                        Auto Scaling Group
                                │
                                ▼
                         Launch Template
                                │
                                ▼
                    Docker Bootstrap Script

```

---

# AWS Services Used

- VPC
- Public Subnets
- Private Subnets
- EC2
- Application Load Balancer
- Auto Scaling Group
- Launch Template
- Target Group
- Security Groups
- Internet Gateway
- NAT Gateway
- Docker

---

# Project Features

- Dynamic EC2 Creation
- Docker Automation
- Auto Scaling Infrastructure
- Self-Healing Architecture
- Multi-AZ Deployment
- Load Balancing using ALB
- Automatic Container Deployment
- High Availability
- Private EC2 Deployment

---

# Infrastructure Design

## Public Subnets

Used for:
- Application Load Balancer
- NAT Gateway

## Private Subnets

Used for:
- EC2 Instances
- Dockerized Application

---

# Launch Template Configuration

The Launch Template contains:

- AMI
- Instance Type
- Security Group
- Bootstrap Script

The bootstrap script automatically:

- Installs Docker
- Starts Docker service
- Pulls Docker image
- Runs Docker container

---

# Docker Bootstrap Script

```bash
#!/bin/bash

yum update -y

yum install docker -y

systemctl start docker
systemctl enable docker

docker run -d -p 80:80 nginx
```

---

# Auto Scaling Group Configuration

```text
Minimum Capacity : 1
Desired Capacity : 2
Maximum Capacity : 3
```

The Auto Scaling Group automatically:
- Launches new EC2 instances
- Replaces unhealthy instances
- Maintains desired capacity

---

# Load Balancing

The Application Load Balancer distributes traffic between healthy EC2 instances automatically.

Traffic Flow:

```text
Internet → ALB → Target Group → EC2 Docker Containers
```

---

# Self-Healing Demonstration

Test performed:

- One EC2 instance was terminated manually

Result:

- Auto Scaling Group automatically launched a new EC2 instance
- Docker container started automatically using Launch Template bootstrap script
- New instance registered automatically with ALB

---

# Screenshots

## VPC

![VPC](screenshots/vpc.png)

---

## Subnets

![Subnets](screenshots/subnet.png)

---

## Launch Template

![Launch Template](screenshots/launch-template.png)

---

## Auto Scaling Group

![ASG](screenshots/ASG.png)

---

## Application Load Balancer

![ALB](screenshots/ALB.png)

---

## Target Group

![Target Group](screenshots/TG.png)

---

## EC2 Instances

![EC2](screenshots/EC2.png)

---

## EC2 Instance 1

![EC2-1](screenshots/EC2-1.png)

---

## EC2 Instance 2

![EC2-2](screenshots/EC2-2.png)

---

## Docker Running

![Docker](screenshots/Docker.png)

---

# Security Design

## ALB Security Group

- HTTP 80 from Anywhere

## EC2 Security Group

- HTTP 80 from ALB Security Group
- SSH 22 from Bastion Host / My IP

---

# Learning Outcomes

- Auto Scaling Concepts
- Launch Template Automation
- Docker Bootstrap Scripts
- Dynamic Infrastructure
- High Availability
- Self-Healing Infrastructure
- ALB Traffic Distribution
- AWS Networking
- Docker Deployment on EC2

---

# Challenges Faced

## Launch Template Networking Confusion

Issue:
- Confusion about selecting subnets inside Launch Template.

Resolution:
- Subnets are selected inside Auto Scaling Group, not in Launch Template.

---

## ALB Health Check Issues

Issue:
- Instances showing unhealthy.

Resolution:
- Verified Docker container running on port 80
- Updated Security Group rules

---

## Private EC2 Access

Issue:
- Private EC2 instances had no public access.

Resolution:
- Used Bastion Host / temporary public EC2 for management access.

---

# Project Status

Completed Successfully ✅
