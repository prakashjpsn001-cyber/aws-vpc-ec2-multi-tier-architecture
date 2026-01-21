# AWS VPC + EC2 Multi-Tier Architecture (Free Tier)

## Overview
This project demonstrates a 3-tier architecture using AWS Free Tier.

### Architecture
- Web Tier (Public Subnet)
- App Tier (Private Subnet)
- DB Tier (Private Subnet)

## Architecture Diagram
User → Web → App → DB

## VPC Details
- VPC CIDR: 10.0.0.0/16

## Subnets
| Tier | Subnet Name | CIDR | AZ |
|----|----|----|----|
| Web | Public-Subnet | 10.0.1.0/24 | ap-south-1a |
| App | Private-App-Subnet | 10.0.2.0/24 | ap-south-1a |
| DB  | Private-DB-Subnet  | 10.0.3.0/24 | ap-south-1a |

## Security Groups
- Web-SG: All traffic from Internet
- App-SG: All traffic from Web-SG
- DB-SG: All traffic from App-SG

## EC2 Setup
- Windows
- Instance Type: t2.micro (Free Tier)

## 🏗 Architecture Diagram

-<img width="392" height="392" alt="architecture png" src="https://github.com/user-attachments/assets/0a2ffac2-a2b4-42c8-81bc-195a8e1f0295" />

### 📄 Project Documentation

[Project Documentation.pdf](https://github.com/user-attachments/files/24770529/Project.Documentation.pdf)

🔧 Tools Used:
- AWS VPC
- EC2
- ALB
- NAT Gateway

📌 Cost: Free Tier (₹0)


