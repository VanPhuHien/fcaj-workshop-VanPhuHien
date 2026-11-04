---
title: "Week 2 Worklog"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives

* Learn about and practice managing identities, users, groups and Access Keys using AWS IAM.
* Understand how to use AWS Support and the budgeting and cost tracking tools.
* Learn about the AWS networking architecture with Amazon VPC, Subnet, Route Table and the network connectivity components.
* Distinguish the network security mechanisms and the connectivity options between a VPC, on-premises networks and the Internet.
* Practice building a Custom VPC, deploying Public/Private Subnets and establishing SSH connections between EC2 Instances.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Practice creating a User Group for administrators and assigning the `AdministratorAccess` permission.<br>- Create an IAM User and add it to the created group.<br>- Configure the password and require a password change at the first login; create an Access Key and Secret Access Key for CLI/SDK operations.<br>- Practice safely deactivating and deleting Access Keys.<br>- Learn how to troubleshoot account authentication issues and payment method errors; practice submitting activation requests.<br>- Create a Support Case and experience the live Chat support channel. | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/> |
| 3 | - Set up a monthly/quarterly Cost Budget and configure email alerts when costs reach 80% of the budget.<br>- Learn about the Reservation Instances (RI) / Savings Plans Budget to track utilization and coverage.<br>- Practice cleaning up and deleting budgets that are no longer needed.<br>- Learn about the four AWS Support plans: Basic, Developer, Business and Enterprise.<br>- Distinguish the types of Support Requests: Account & Billing, Service Limit Increase and Technical Support.<br>- Learn the process of changing the Support plan in the AWS Support Console. | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html><br><https://aws.amazon.com/premiumsupport/plans/> |
| 4 | - Learn about Amazon VPC and the virtual networking model on the AWS Cloud.<br>- Research the CIDR ranges from `/16` to `/28` and how a VPC spans multiple Availability Zones.<br>- Distinguish Public Subnets and Private Subnets; learn about the five IP addresses AWS reserves in each subnet.<br>- Learn about Route Tables, the Local route, Elastic Network Interfaces, Private IP, Public IP and Elastic IP.<br>- Research the roles of the Internet Gateway, NAT Gateway/NAT Instance and VPC Endpoints. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> |
| 5 | - Learn about Security Groups and Network ACLs (NACL), comparing the Stateful/Stateless mechanisms, their scope of application and traffic filtering rules.<br>- Learn about VPC Flow Logs for capturing IP traffic and exporting logs to CloudWatch Logs or S3.<br>- Research VPC Peering and AWS Transit Gateway for connecting multiple VPCs.<br>- Learn about Hybrid Network connectivity solutions: Site-to-Site VPN, Client VPN and Direct Connect.<br>- Learn about Elastic Load Balancing, including ALB, NLB, CLB and Gateway Load Balancer. | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html><br><https://docs.aws.amazon.com/elasticloadbalancing/> |
| 6 | - Create a Custom VPC with the `10.10.0.0/16` IP range and observe the VPC Resource Map.<br>- Create four Subnets, including two Public Subnets and two Private Subnets, across the `us-east-1a` and `us-east-1b` Availability Zones.<br>- Enable Auto-assign Public IPv4 Address for the Public Subnets.<br>- Create an Internet Gateway, attach it to the VPC and configure a public Route Table with a `0.0.0.0/0` route pointing to the IGW.<br>- Create a Public Security Group and a Private Security Group with appropriate SSH/ICMP rules.<br>- Launch a Public EC2 with a Public IP and a Private EC2 with only a Private IP.<br>- Connect via SSH from the local machine to the Public EC2, then SSH hop into the Private EC2.<br>- Test Internet connectivity from the Public EC2 and connectivity to the Private EC2; confirm the Private EC2 has no Internet access because there is no NAT Gateway yet.<br>- Consolidate and finalize the Week 2 worklog report. | 16/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/working-with-vpcs.html><br><https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/> |

### Week 2 Achievements

* Practiced creating an IAM User Group, assigning administrator permissions and creating an IAM User that belongs to the group.
* Learned how to configure user passwords, create Access Keys and manage the Access Key lifecycle by deactivating or deleting them when no longer in use.
* Got familiar with the process of creating Support Cases and the types of AWS support requests.
* Learned how to set up a Cost Budget, configure email alerts and understand budgets for tracking Reservation Instances/Savings Plans.
* Understood the basic components of Amazon VPC such as CIDR Block, Availability Zone, Public/Private Subnet, Route Table, ENI and the types of IP addresses.
* Understood the roles of the Internet Gateway, NAT Gateway/NAT Instance and VPC Endpoints in network connectivity.
* Distinguished Security Groups from Network ACLs, and learned about VPC Flow Logs, VPC Peering, Transit Gateway, Hybrid Network solutions and Elastic Load Balancing.
* Practiced creating a Custom VPC `10.10.0.0/16`, dividing the four Subnets across two Availability Zones and configuring the Internet Gateway together with a Route Table for the Public Subnets.
* Deployed a Public EC2 and a Private EC2 with the corresponding Security Groups.
* Connected via SSH from the local machine to the Public EC2 and practiced SSH hopping from the Public EC2 to the Private EC2.
* Tested network connectivity between the servers and confirmed the Private EC2 cannot access the Internet without a configured NAT Gateway.