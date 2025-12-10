# AWS Cloud Architecture

[![Live Demo](https://img.shields.io/badge/Live%20Demo-View%20Portfolio-blue?style=for-the-badge)](https://shreya2430.github.io/aws-cloud-architecture/)
[![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazon-aws)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-purple?style=for-the-badge&logo=terraform)](https://www.terraform.io/)

Interactive visualization of a production-grade cloud-native application architecture built on AWS, featuring automated infrastructure provisioning, auto-scaling, and serverless workflows.

## Live Demo

**[View Interactive Architecture →](https://shreya2430.github.io/aws-cloud-architecture/)**

## About This Project

This portfolio showcases a comprehensive cloud infrastructure project built for **CSYE 6225 - Cloud Computing** at Northeastern University. The architecture demonstrates:

- **Auto-Scaling Infrastructure** - EC2 instances dynamically scale from 2-6 based on demand
- **Infrastructure as Code** - Complete AWS environment provisioned with Terraform
- **CI/CD Automation** - GitHub Actions pipeline with Packer for AMI builds
- **Serverless Architecture** - Event-driven email verification using Lambda, SNS, and DynamoDB
- **High Availability** - Multi-AZ deployment with Application Load Balancer
- **Security Best Practices** - AWS Secrets Manager, KMS encryption, IAM roles
- **Comprehensive Monitoring** - CloudWatch metrics, logs, and alarms

## Project Repositories

This architecture is implemented across three repositories:

### 1. **[Web Application](https://github.com/shreya2430/webapp)**
Spring Boot REST API with user authentication, product management, S3 integration, and email verification via SNS.

**Tech Stack:** Java, Spring Boot, PostgreSQL, AWS SDK, JUnit, Mockito

### 2. **[Infrastructure (Terraform)](https://github.com/shreya2430/infra-core)**
Complete AWS infrastructure automation: VPC, ALB, ASG, RDS (Multi-AZ), S3, CloudWatch, and Route 53.

**Tech Stack:** Terraform, AWS (EC2, RDS, S3, VPC, ALB, ASG, Route 53, ACM, CloudWatch)

### 3. **[Serverless Email Service](https://github.com/shreya2430/lambda-email-verification)**
Event-driven email verification: Lambda processes SNS events, tracks via DynamoDB, sends via SendGrid.

**Tech Stack:** Node.js, AWS Lambda, SNS, DynamoDB, SendGrid API

## Architecture Highlights
```
Users → Route 53 → ALB (SSL/TLS) → Auto Scaling Group (2-6 EC2) → RDS PostgreSQL (Multi-AZ)
                                           ↓
                                    S3 (Image Storage)
                                           ↓
                      SNS → Lambda → DynamoDB → SendGrid (Email Verification)
                                           ↓
                              CloudWatch (Monitoring & Alarms)
```

## Technologies Used

- **Backend:** Java, Spring Boot, PostgreSQL
- **Cloud Platform:** AWS (EC2, RDS, S3, VPC, ALB, ASG, Route 53, ACM, Lambda, SNS, DynamoDB, CloudWatch, Secrets Manager, KMS)
- **Infrastructure as Code:** Terraform, Packer
- **CI/CD:** GitHub Actions
- **Serverless:** AWS Lambda, Node.js
- **Monitoring:** CloudWatch, Custom Metrics
- **Testing:** JUnit, Mockito (90%+ coverage)

## Key Metrics

- **Infrastructure Provisioning:** < 15 minutes (fully automated)
- **Auto-Scaling:** 2-6 EC2 instances based on CloudWatch metrics
- **Deployment:** Zero-downtime rolling updates
- **Test Coverage:** 90%+
- **Availability:** Multi-AZ with automatic failover
- **Security:** No hardcoded credentials, encrypted at rest and in transit

## Documentation

Each repository contains comprehensive documentation:

- **[Web Application README](https://github.com/shreya2430/webapp)** - API endpoints, local setup, deployment
- **[Terraform README](https://github.com/shreya2430/infra-core)** - Infrastructure provisioning, configuration
- **[Serverless README](https://github.com/shreya2430/lambda-email-verification)** - Lambda function, email workflow

## 👤 Author

**Your Name**

- Email: wanisha.s@northeastern.edu | shreyawanisha1221@gmail.com
- LinkedIn: [linkedin.com/in/shreya-wanisha](https://www.linkedin.com/in/shreya-wanisha/)
- GitHub: [@shreya2430](https://github.com/shreya2430)

## Academic Context

Built for **CSYE 6225 - Network Structures and Cloud Computing**  
Northeastern University | Fall 2025

## License

This project is part of academic coursework and is not licensed for public use.

---

**⭐ If you find this architecture interesting, please star the repositories!**
