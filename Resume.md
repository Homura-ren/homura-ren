---
Homura
Backend Engineer
mohankira07@protonmail.com
linkedin.com/in/mohankira07 | github.com/homura-ren
---

## KEY SKILLS
- Backend & API: Python, FastAPI, REST API design, Idempotency, Concurrency Control, SQLAlchemy 2.0, Alembic, pytest, CI/CD
- Database: PostgreSQL, MySQL, SQL
- Tools & DevOps: Git, GitHub Actions, Docker, Docker Compose, Linux, Bash
- Cloud & Infrastructure: AWS (EC2, RDS, Lambda), Terraform, LocalStack
- Languages: Python, Golang

---

## PROJECTS

### AWS Scalable Web Architecture (Vocal4Local Migration) (https://github.com/homura-ren/AWS-Scalable-Web-Architecture)
> AWS (Route 53, CloudFront, ALB, ASG, RDS Multi-AZ), Terraform, SOPS
- Re-architected a monolithic web app into a fault-tolerant 3-tier AWS environment using Terraform, deploying Auto Scaling Groups and Multi-AZ RDS across 2 Availability Zones.
- Isolated application and database tiers across private subnets behind AWS WAF, achieving defense-in-depth network segmentation.
- Offloaded static asset delivery to CloudFront with origin access controls and encrypted secrets management via SOPS, reducing origin compute load and securing IaC state.

### AWS Cost Hygiene & FinOps Automation (https://github.com/homura-ren/Multi-Cloud-Cost-Hygiene-Automation)
> LocalStack, Terraform, Python, GitHub Actions, AWS (EC2, EBS, S3, VPC)
- Enabled zero-cost local infrastructure testing by emulating EC2, EBS, S3, and VPC workflows with LocalStack and Terraform prior to AWS deployment.
- Reduced risk of orphaned cloud resources by building a Python janitor CLI that detects idle assets (unattached EBS, stopped EC2, unassociated EIPs) with dry-run safety and Protected-tag skip.
- Automated `terraform fmt`, `validate`, `tflint`, and dry-run janitor audits in GitHub Actions, blocking misconfigured or untagged resource changes before merge.

### RankGuard – Async Transaction Processor & Leaderboard (https://github.com/homura-ren/RankGuard)
> Python, FastAPI, PostgreSQL, SQLAlchemy 2.0, Alembic, Docker Compose, pytest
- Prevented double-spending under concurrent requests by implementing idempotency keys and row-level PostgreSQL locking (`SELECT FOR UPDATE`) in an async FastAPI service.
- Enabled multi-factor scoring (earn, spend, bonus) by implementing materialized rank computation with atomic SQLAlchemy snapshot updates.
- Automated schema migrations with Alembic across Docker Compose environments and built an integration test suite verifying race-condition safety and rollback behavior.

---

## EDUCATION
B.Tech in Computer Science and Engineering, SRKR Engineering College, Andhra Pradesh, India (2023–2027, Expected May 2027)
CGPA: 8.5/10 | Open to Relocation

## CERTIFICATIONS
- AI-Powered Cloud Engineer & AWS Cloud Fundamentals -- EduSkills Foundation
- CyberSecurity & Software Testing -- NPTEL
- Advanced SQL -- HackerRank | Google Project Management -- Coursera

## ACHIEVEMENTS
- TCS Digital Systems Engineer Offer -- Secured through competitive on-campus recruitment (Top-tier package).
- NPTEL Gold Medalist -- Cyber Security: Awarded Elite + Gold Medal certification by NPTEL/IIT in Cyber Security (Top Percentile).
