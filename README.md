# Highly Available Web Application on AWS (EC2 + ALB + ASG)

A multi-AZ, fault-tolerant, self-healing web application deployed on **AWS (`ap-south-2` Hyderabad)** using a custom VPC, public/private subnet isolation, Zonal NAT Gateway, least-privilege security groups, Application Load Balancer (ALB), and Auto Scaling Group (ASG).

All cloud resources were validated end-to-end with proof screenshots and deleted in reverse order after testing to avoid ongoing AWS charges.


## Architecture Overview

```mermaid
flowchart TB
    User["Internet User"] --> IGW["Internet Gateway (ha-igw)"]
    IGW --> ALB["Application Load Balancer (ha-alb)"]

    subgraph VPC["ha-vpc (10.0.0.0/16)"]
        subgraph AZ1["ap-south-2a"]
            Pub1["ha-public-1 (10.0.1.0/24)"]
            NAT["Zonal NAT Gateway (ha-nat) + EIP"]
            Priv1["ha-private-1 (10.0.3.0/24)"]
            EC2A["EC2 Instance 1 (Apache httpd)"]
        end

        subgraph AZ2["ap-south-2b"]
            Pub2["ha-public-2 (10.0.2.0/24)"]
            Priv2["ha-private-2 (10.0.4.0/24)"]
            EC2B["EC2 Instance 2 (Apache httpd)"]
        end
    end

    ALB --> EC2A
    ALB --> EC2B
    EC2A --> NAT
    EC2B --> NAT
    NAT --> IGW
```


## Key Features

- **High Availability:** Spans two Availability Zones (`ap-south-2a` and `ap-south-2b`) behind an internet-facing Application Load Balancer.

- **Network Isolation:** EC2 instances run strictly inside private subnets with no public IP addresses.

- **Least-Privilege Security:** `EC2-SG` accepts HTTP port `80` **only** from `ALB-SG`, preventing direct internet access to backend servers.

- **Controlled Egress:** A Zonal NAT Gateway (`ha-nat`) lets private instances fetch updates outbound without allowing unsolicited inbound connections.

- **Self-Healing & Auto Scaling:** Auto Scaling Group (`ha-asg`) maintains `Desired: 2`, `Min: 2`, `Max: 4` and replaces terminated instances automatically.

- **Cost-Aware Teardown:** All resources — including the NAT Gateway and Elastic IP — were deleted in exact reverse order after verification.


## Infrastructure Specifications

| Component | Name / Configuration | Placement |
| :--- | :--- | :--- |
| Region | Asia Pacific (Hyderabad) | `ap-south-2` |
| VPC | `ha-vpc` (`10.0.0.0/16`, DNS hostnames enabled) | Regional |
| Public Subnets | `ha-public-1` (`10.0.1.0/24`), `ha-public-2` (`10.0.2.0/24`) | `ap-south-2a`, `ap-south-2b` |
| Private Subnets | `ha-private-1` (`10.0.3.0/24`), `ha-private-2` (`10.0.4.0/24`) | `ap-south-2a`, `ap-south-2b` |
| Internet Gateway | `ha-igw` | Attached to `ha-vpc` |
| NAT Gateway | `ha-nat` (Zonal mode + Elastic IP) | `ha-public-1` |
| Public Route Table | `ha-public-rt` (`0.0.0.0/0` -> `ha-igw`) | Public subnets |
| Private Route Table | `ha-private-rt` (`0.0.0.0/0` -> `ha-nat`) | Private subnets |
| ALB Security Group | `ALB-SG` (Inbound: HTTP `80` from `0.0.0.0/0`) | `ha-vpc` |
| EC2 Security Group | `EC2-SG` (Inbound: HTTP `80` from `ALB-SG` only) | `ha-vpc` |
| Target Group | `ha-tg` (HTTP `80`, health check `/`) | `ha-vpc` |
| Load Balancer | `ha-alb` (Internet-facing, IPv4) | Public subnets |
| Launch Template | `ha-lt` (Amazon Linux 2023, `t3.micro`, Apache) | Regional |
| Auto Scaling Group | `ha-asg` (Desired `2`, Min `2`, Max `4`, ELB health checks) | Private subnets |


## Repository Structure

```text
aws-ha-webapp/
├── README.md
├── docs/
│   └── cleanup-checklist.md
├── scripts/
│   └── user-data.sh
└── screenshots/
    ├── 01-vpc-resource-map.jpg
    ├── 02-route-tables-and-sgs.jpg
    ├── 03-alb-and-target-group.jpg
    ├── 04-asg-instances.jpg
    ├── 05-load-balancing-proof-1.jpeg
    ├── 05-load-balancing-proof-2.jpeg
    └── 06-self-healing-proof.jpg
```


## Bootstrap Script (`scripts/user-data.sh`)

Used inside Launch Template `ha-lt` to install and start Apache on Amazon Linux 2023 and return each server's hostname:

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Healthy from $(hostname -f)</h1>" > /var/www/html/index.html
```


## Proof of Implementation & Validation


### 1. VPC & Network Topology

Custom `ha-vpc` with 2 public subnets, 2 private subnets, route tables, Internet Gateway (`ha-igw`), and Zonal NAT Gateway (`ha-nat`).

![VPC Resource Map](./screenshots/01-vpc-resource-map.jpg)


### 2. Least-Privilege Security Groups

`EC2-SG` restricts inbound HTTP traffic (port `80`) strictly to requests originating from `ALB-SG`.

![EC2 Security Group Inbound Rules](./screenshots/02-route-tables-and-sgs.jpg)


### 3. Target Group Health Checks

Both private EC2 instances registered in `ha-tg` and passing HTTP health checks across `ap-south-2a` and `ap-south-2b`.

![ALB Target Group Healthy](./screenshots/03-alb-and-target-group.jpg)


### 4. Auto Scaling Group Configuration

`ha-asg` running Desired `2` instances (`Min: 2`, `Max: 4`) distributed across both Availability Zones.

![Auto Scaling Group Instances](./screenshots/04-asg-instances.jpg)


### 5. Load Balancing Verification

Refreshing `http://<alb-dns-name>` alternates between two private EC2 instances (`ip-10-0-3-114` and `ip-10-0-4-179`), confirming live traffic distribution.

![Load Balancing Proof 1](./screenshots/05-load-balancing-proof-1.jpeg)

![Load Balancing Proof 2](./screenshots/05-load-balancing-proof-2.jpeg)


### 6. Self-Healing Verification

Manually terminating an EC2 instance triggered `ha-asg` to detect the failure and launch a replacement instance automatically.

![Self-Healing Activity Log](./screenshots/06-self-healing-proof.jpg)


## Reverse-Order Teardown Checklist

All resources were deleted in reverse order immediately after capturing proof (full checklist in [docs/cleanup-checklist.md](./docs/cleanup-checklist.md)):

1. Auto Scaling Group (`ha-asg`)
2. Launch Template (`ha-lt`)
3. Application Load Balancer (`ha-alb`)
4. Target Group (`ha-tg`)
5. NAT Gateway (`ha-nat`) — waited until `Deleted`
6. Elastic IP — released unattached IP
7. Internet Gateway (`ha-igw`) — detached and deleted
8. VPC (`ha-vpc`)


## Key Design Decisions

- **Zonal vs. Regional NAT Gateway:** Chose **Zonal** mode in `ha-public-1` for this lab because Regional NAT bills per active AZ (2x hourly rate across two AZs). In production requiring strict cross-AZ resilience, deploy one NAT Gateway per AZ or Regional NAT.

- **Amazon Linux 2023:** Used AL2023 with `dnf` instead of Amazon Linux 2 (end of standard support: June 30, 2026).

- **Security Group Chaining:** Referencing `ALB-SG` directly inside `EC2-SG` eliminates hard-coded IP rules as instances scale or get replaced.
