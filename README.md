# AwsSimpleArchitecture
Designed and Deployed Simple Custom VPC Architecture in AWS

Project Overview
Designed and deployed a custom AWS networking architecture including public and private subnets, an Application Load Balancer, and a secure EC2 web server.

Architecture
Internet -> Application Load Balancer (Public Subnet) -> EC2 Instance (Private Subnet)

Technologies used
Amazon VPC, Public Subnet, Private Subnet, Internet Gateway, Route Tables, Security Group, Application Load Balancer, EC2 (Amazon Linux), Nginx.

Security Design
EC2 deployed in private subnet
No Direct public access to EC2
Security Group allows HTTP & HTTPS from ALB
Internet traffic restricted to Load Balancer.

Key Learnings
Importance of route table association.
Debugging 503 errors from ALB.
Target Group health check configuration.
Security group referencing.
