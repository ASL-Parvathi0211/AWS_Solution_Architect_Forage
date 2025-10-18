AWS Solutions Architect Virtual Experience Program (Forage – March 2025)

This project was part of the AWS APAC Solutions Architecture Virtual Experience on Forage, where I designed a scalable, cost-efficient, and highly available hosting architecture for a client experiencing performance and reliability issues during rapid growth.

🧩 Project Overview

Scenario:
A startup, Fastier, was running a React + Flask + PostgreSQL application on a single EC2 instance. They faced slow response times, downtime during deployments, and lacked a disaster recovery plan.

Objective:
As a Solutions Architect, my goal was to design a new AWS architecture that improves performance, enables scalability, and minimizes downtime—while staying cost-conscious.

🏗️ Proposed AWS Architecture

Core AWS Services:

Elastic Beanstalk – Simplifies deployment and management with built-in auto-scaling and Blue/Green deployments
Elastic Load Balancing (ELB) – Distributes incoming traffic across multiple EC2 instances
Amazon RDS (PostgreSQL) – Managed, scalable database with automated backups and high availability
Amazon S3 – Used for backups and static content storage
AWS CodePipeline – Automates CI/CD workflows for zero-downtime deployments
Amazon Route 53 – DNS management integrated with ELB for seamless routing
Multi-AZ Deployment – Optional redundancy for higher fault tolerance

⚙️ Architecture Goals

Eliminate downtime during deployments with Blue/Green strategy
Handle traffic spikes through auto-scaling
Strengthen data reliability via RDS and S3 backups
Simplify and automate deployments with CodePipeline
Keep infrastructure cost-efficient and modular for future scaling

💰 Cost Considerations

Fixed costs: RDS instance, EC2 baseline capacity
Variable costs: Load balancer traffic, S3 storage, pipeline runs
Pricing Estimation: Conducted using the AWS Pricing Calculator

📧 Deliverable

A client-facing proposal and email explaining:
The architecture design and each AWS component
How the system scales to meet user demand
How monthly costs may vary depending on usage

🚀 Key Takeaways

Designed an end-to-end cloud architecture using core AWS services
Learned to communicate technical designs in plain, client-friendly language
Reinforced best practices in scalability, cost optimization, and high availability
Keywords: AWS, Elastic Beanstalk, EC2, RDS, S3, CodePipeline, Route 53, Architecture Design, CI/CD, Auto Scaling, Blue/Green Deployment, Cloud Solutions, Forage
