---
title: "Week 3 Worklog"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

* Deploy a NAT Gateway and the EC2 Instance Connect Endpoint (EICE) solution to manage secure connections for servers in a Private Subnet.
* Learn about and build a Hybrid DNS architecture combined between On-Premises and Amazon Route 53 Resolver with AWS Managed Microsoft Active Directory.
* Research the characteristics, working mechanisms and limits of VPC Peering Connection in the AWS network model.
* Practice setting up VPC Peering, routing between two separate VPCs and configuring the Cross-Peer DNS resolution feature.
* Practice using CloudFormation Templates to automate the provisioning of lab infrastructure and to clean up resources afterwards.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn how to allocate an Elastic IP (EIP) and create a NAT Gateway in a Public Subnet.<br>- Configure the Route Table for the Private Subnet to point to the NAT Gateway so that instances inside can make secure outbound connections to the Internet.<br>- Learn about the EC2 Instance Connect Endpoint (EICE) solution that enables SSH/RDP connections to Private servers without a Public IP or Bastion Host.<br>- Configure the Security Group for EICE and test a successful connection to the EC2 instance in the Private Subnet. | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html><br><https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-using-eice.html> |
| 3 | - Research an overview of the Hybrid DNS architecture between On-Premises and Amazon Route 53 Resolver.<br>- Create a Key Pair to retrieve the administrator password for connecting via Remote Desktop to the Windows server.<br>- Provision the network infrastructure, Remote Desktop Gateway (RDGW) and AWS Managed Microsoft Active Directory using a CloudFormation Template.<br>- Connect via Remote Desktop to the RDGW Windows Host. | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-routing-explanation.html><br><https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_getting_started.html> |
| 4 | - Learn the roles of the Outbound Endpoint, Inbound Endpoint and Route 53 Resolver Rules in the Hybrid DNS model.<br>- Create a Route 53 Outbound Endpoint across 2 Availability Zones and configure a Resolver Rule (Forwarding) to forward domain name queries to AWS Managed AD.<br>- Create a Route 53 Inbound Endpoint that allows the On-Premises systems to send queries to resolve hosted zones on Route 53.<br>- Log in to the RDGW Host, verify the DNS resolution results (nslookup) and test ping connectivity to a simulated On-Premises domain name.<br>- Clean up the Hybrid DNS lab resources (Inbound/Outbound Endpoints, Resolver Rules, AWS Managed AD and the CloudFormation Stack). | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-getting-started.html> |
| 5 | - Research the VPC Peering Connection concept, the characteristics of direct private connectivity and the non-transitive limitation.<br>- Use CloudFormation Stacks to provision 2 separate VPCs, My VPC and HG VPC, ensuring the IP ranges do not overlap.<br>- Create a Security Group and launch 2 EC2 Instances across the 2 VPCs, testing SSH connectivity via MobaXterm and Internet ping capability.<br>- Configure a Network ACL on HG VPC to tighten security, allowing only My VPC's IP range to connect. | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html> |
| 6 | - Initiate a VPC Peering connection from My VPC to HG VPC and accept the connection request.<br>- Configure the Route Tables in both VPCs to point the peer VPC's CIDR through the Peering Connection target.<br>- Enable the Cross-Peer DNS resolution feature in both directions to translate Public DNS queries into Private IPs over the AWS internal network.<br>- Test ping connectivity via Private IP and verify domain name resolution between the 2 EC2 Instances in the 2 VPCs.<br>- Clean up all the VPC Peering lab resources (Terminate EC2, delete the Peering Connection, Security Groups and CloudFormation Stacks).<br>- Consolidate the Week 3 worklog report. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-routing.html> |

### Week 3 Achievements

* Successfully allocated an Elastic IP and set up a NAT Gateway to allow EC2 instances in a Private Subnet to access the outbound Internet securely.
* Tested the EC2 Instance Connect Endpoint (EICE) solution, which supports direct SSH/RDP access to Private EC2 instances without a Public IP or Bastion Host.
* Understood the Hybrid DNS model and how Amazon Route 53 Resolver works with Inbound/Outbound Endpoints and Resolver Rules.
* Deployed CloudFormation Templates to automatically provision network infrastructure, an RDGW Host and AWS Managed Microsoft Active Directory.
* Verified domain name resolution successfully with `nslookup` and tested simulated pings between AWS and the On-Premises environment.
* Understood the working principles of VPC Peering Connection, including privacy, high performance and the non-transitive routing limitation.
* Created a VPC Peering connection between two different VPCs, configured bidirectional Route Tables and applied a Network ACL to tighten access by IP range.
* Successfully enabled the Cross-Peer DNS resolution feature, allowing domain names to be resolved to internal Private IPs through the Peering Connection.
* Became proficient in automating with CloudFormation and thoroughly cleaned up all lab resources after practice to avoid incurring costs.