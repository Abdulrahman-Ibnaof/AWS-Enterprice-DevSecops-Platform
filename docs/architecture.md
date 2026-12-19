# Architecture Overview

Goal: Build an enterprice-style AWS platform with security,automation, and observability.

Traffic flows through WAF and the Application Load Balancer to ECS, with data in RDS. 

## Architecture Components

- VPC, Pubilc and privet subnets 
- AWS WAF 
- Application Loadbalancer 
- Amazon ECS with Fargate 
- Amazon RDS for PostgreSQL
- Amazon CloudWatch 
- AWS CloudTrail 
- AWS IAM 
- AWS Codepipeline 
- Amazon S3 

## Cloud Foundation and Governance
- AWS Organizations
- AWS Control Tower
- AWS IAM Identity Center 
- Server Control Policies (SCPs)
- AWS Config
