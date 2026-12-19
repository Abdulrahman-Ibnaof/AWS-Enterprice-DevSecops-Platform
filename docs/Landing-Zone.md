# Landing Zone Design

## Organization Structure
- Root 
- Security OU
  - Log Archive Account
  - Audit Account 

- Infrastrucutre OU
  - Network Account
  - Shared Services Account

- Workloads OU
  - Production Account
  - Non-Production Account

- Sandbox OU
  - Sandbox Account

## Governance And Policies 
- Region Restriction 
- Prevent CloudTrail Disabling
- Mandatory Tagging Policy 
- Mandatory Encryption Policy 

## Identity And Access Management 
- AWS IAM Identity Center 
- Centralized Access Management
- Roll-Based Access Control (RBAC)
- Multi-Factor Authentication (MFA)

## Network Architecture 
- VPC 
- Transit Gateway 
- Production Spoke VPC 
- Non-Production Spoke VPC 
- Centralized Network Security 
- Hybrid Connectivity  

## Security And Compliance 
- AWS CloudTrail
- Security Hub
- GuardDuty 
- AWS Config 

## Logging And Monitoring 
- Centtalized Logging 
- CloudWatch Monitoring and Alarms