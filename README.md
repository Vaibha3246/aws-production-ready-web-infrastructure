# aws-production-ready-web-infrastructure
Production Ready Highly Available &amp; Cost Optimized Web Infrastructure on AWS


# 🚀 AWS Production Ready Highly Available & Cost Optimized Web Infrastructure

## 📌 Project Overview

This project demonstrates the implementation of a production-ready, highly available, scalable, and cost-optimized web infrastructure on Amazon Web Services (AWS).

The infrastructure uses Amazon EC2, VPC, Application Load Balancer (ALB), Auto Scaling Group (ASG), CloudWatch, CloudWatch Agent, and Amazon SNS to automatically monitor application health, scale infrastructure based on workload, and notify administrators during critical events.

---

# 🏗️ Architecture
The following architecture shows the AWS infrastructure used in this project:

                              INTERNET
                                  │
                                  ▼
                        ┌─────────────────────┐
                        │  Application Load   │
                        │      Balancer       │
                        │        (ALB)        │
                        └──────────┬──────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │                             │
              Listener Rule 1               Listener Rule 2
                 /app/                         /email/
                    │                             │
                    ▼                             ▼
          ┌──────────────────┐          ┌──────────────────┐
          │   Target Group 1 │          │   Target Group 2 │
          │      /app        │          │      /email      │
          └────────┬─────────┘          └────────┬─────────┘
                   │                             │
                   └──────────────┬──────────────┘
                                  │
                         Auto Scaling Group
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
             ┌────────────┐              ┌────────────┐
             │ EC2 Instance│              │ EC2 Instance│
             │   Apache    │              │   Apache    │
             └────────────┘              └────────────┘
                    │                           │
                    └─────────────┬─────────────┘
                                  │
                         PRIVATE SUBNETS
                            Multi-AZ
                                  │
                           ┌──────┴──────┐
                           │     VPC     │
                           └─────────────┘


              ┌─────────────────────────────────────┐
              │          MONITORING                  │
              │                                     │
              │        Amazon CloudWatch             │
              │              │                      │
              │       ┌──────┴──────┐               │
              │       │             │               │
              │      CPU         Memory/Disk        │
              │                   Agent             │
              │       │             │               │
              │       └──────┬──────┘               │
              │              │                      │
              │      CloudWatch Alarms              │
              └──────────────┬──────────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   Amazon SNS    │
                    │      Topic      │
                    └────────┬────────┘
                             │
                             ▼
                    📧 Email Notification

---

# ☁️ AWS Services Used

- Amazon VPC
- Public & Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Amazon EC2
- Launch Template
- Application Load Balancer
- Target Group
- Auto Scaling Group
- Amazon CloudWatch
- CloudWatch Agent
- Amazon SNS
- IAM

---

# ✨ Features

- Highly Available Architecture
- Cost Optimized Infrastructure
- Public & Private Network Design
- Application Load Balancer
- Launch Template
- Auto Scaling
- Automatic Scale Out
- Automatic Scale In
- Health Checks
- CloudWatch Monitoring
- CloudWatch Agent
- Memory Monitoring
- Disk Monitoring
- CPU Monitoring
- SNS Email Notifications
- Apache Deployment using User Data
- Production Level Troubleshooting

---

# 📊 Monitoring

CloudWatch monitors:

- CPU Utilization
- Memory Utilization
- Disk Utilization
- Request Count
- Response Time

---

# 🔔 Alerts

Amazon SNS sends Email Notifications for:

- High CPU Utilization
- High Request Count
- High Response Time

---

# ⚡ Auto Scaling

Scale-Out:
- Triggered when CPU Utilization exceeds the configured threshold.

Scale-In:
- Automatically removes unnecessary instances when CPU utilization decreases, reducing infrastructure costs.

---

# 🧪 Load Testing

CPU load was generated using:

```bash
yes > /dev/null
```

This command continuously consumes CPU resources, causing CPU utilization to increase.

CloudWatch detected the high CPU utilization and automatically triggered the Auto Scaling policy.

As a result:

- A new EC2 instance was launched automatically.
- The new instance was registered with the Application Load Balancer.
- Health checks verified the instance before serving traffic.                       
- When CPU utilization dropped below the configured threshold, Auto Scaling automatically terminated unnecessary instances, reducing infrastructure cost.

## Auto Scaling Policies

The infrastructure automatically scales based on multiple metrics:

- CPU Utilization (>40%)
- Memory Utilization (>40%) using CloudWatch Agent

When either metric exceeds the configured threshold:

- CloudWatch Alarm is triggered
- Auto Scaling Group launches a new EC2 instance
- The new instance is automatically registered with the Application Load Balancer
- Health checks ensure the instance is ready before serving traffic

When utilization drops below the configured threshold, Auto Scaling automatically terminates unnecessary instances to optimize infrastructure cost.


### Architecture Highlights

- Multi-AZ VPC Architecture
- Public and Private Subnets
- Internet Gateway for Public Access
- NAT Gateway for Private Subnet Internet Access
- Application Load Balancer (ALB)
- Target Group with Health Checks (`/app/`)
- Launch Template for Automated EC2 Provisioning
- Auto Scaling Group for High Availability
- Apache Web Server deployed using User Data
- CloudWatch Metrics and Alarms
- CloudWatch Agent for Memory and Disk Monitoring
- Amazon SNS Email Notifications
- Automatic Scale-Out and Scale-In based on CPU Utilization
- Cost-Optimized Infrastructure Design














---

# 🚨 Production Issues & Troubleshooting

During the implementation of this project, several real-world production issues were encountered and successfully resolved.

## Issue 1: Target Group Health Check Failed

### Problem

New EC2 instances launched by Auto Scaling were continuously marked as **Unhealthy**.

### Root Cause

The Target Group health check path was configured incorrectly.

### Solution

Updated the Health Check Path to:

```text
/app/
```

---

## Issue 2: HTTP 301 Redirect

### Problem

Health Checks failed with:

```text
Health checks failed with these codes: [301]
```

### Root Cause

Apache automatically redirected:

```text
/app
```

to

```text
/app/
```

ALB expected an HTTP 200 response but received HTTP 301.

### Solution

Changed the Target Group Health Check Path from:

```text
/app
```

to

```text
/app/
```

Health checks immediately became healthy.

---

## Issue 3: Auto Scaling Infinite Replacement Loop

### Problem

Auto Scaling continuously terminated and launched EC2 instances.

### Root Cause

Instances never passed the ALB Health Check.

Auto Scaling considered every instance unhealthy and replaced it repeatedly.

### Solution

- Fixed the Health Check Path.
- Verified Apache service.
- Corrected User Data script.
- Verified Target Group configuration.

The Auto Scaling Group then stabilized successfully.

---

## Issue 4: User Data Deployment

### Problem

Application files were not deployed correctly.

### Solution

Created the application directory and deployed:

```text
/var/www/html/app/index.html
```

Apache served the application successfully.

---

## Issue 5: CloudWatch Monitoring

Configured CloudWatch and CloudWatch Agent to monitor:

- CPU Utilization
- Memory Utilization
- Disk Utilization
- Request Count
- Response Time

---

## Issue 6: SNS Notifications

Configured Amazon SNS Email Notifications for:

- CPU Utilization Alarm
- Request Count Alarm
- Response Time Alarm

Whenever a CloudWatch Alarm entered the **ALARM** state, an email notification was automatically sent.








---

# 🎯 Project Outcomes

- Successfully built a highly available web infrastructure on AWS.
- Implemented automatic horizontal scaling using Auto Scaling Groups.
- Reduced infrastructure cost through automatic scale-in.
- Implemented centralized monitoring using Amazon CloudWatch.
- Configured CloudWatch Agent for Memory and Disk monitoring.
- Implemented proactive email notifications using Amazon SNS.
- Automated Apache deployment using EC2 User Data.
- Successfully diagnosed and resolved production-level health check issues.
- Improved application availability using an Application Load Balancer.
- Designed a reusable infrastructure using Launch Templates.
