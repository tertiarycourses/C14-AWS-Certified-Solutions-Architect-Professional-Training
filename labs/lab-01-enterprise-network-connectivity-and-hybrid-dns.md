# Lab 01: Enterprise Network Connectivity and Hybrid DNS

## Domain

Domain 1: Design Solutions for Organizational Complexity

## Scenario

An enterprise is consolidating several AWS workloads and must connect VPCs, shared services, and an on-premises data center. The architecture must support segmentation, centralized connectivity, name resolution, and future account growth.

## Objectives

- Compare VPC peering, Transit Gateway, Site-to-Site VPN, and Direct Connect.
- Design a hub-and-spoke network architecture.
- Plan hybrid DNS resolution with Route 53 Resolver.
- Identify controls for segmentation, inspection, and service endpoint access.

## Steps

### Step 1: Capture Requirements

1. List the number of accounts and VPCs.
2. Identify which VPCs need east-west connectivity.
3. Identify on-premises CIDR ranges and AWS CIDR ranges.
4. Record latency, bandwidth, availability, and encryption requirements.

### Step 2: Select Connectivity Patterns

1. Use VPC peering only for simple point-to-point connectivity.
2. Use AWS Transit Gateway for scalable hub-and-spoke routing.
3. Use Site-to-Site VPN for encrypted connectivity over the internet.
4. Use Direct Connect when predictable bandwidth and private connectivity are required.
5. Document why the selected option fits the scenario.

### Step 3: Design Transit Gateway Routing

1. Create a logical diagram with a shared network account.
2. Add a Transit Gateway in the shared network account.
3. Add route tables for production, non-production, shared services, and inspection.
4. Define attachment associations and route propagation rules.
5. Mark which routes should be blocked to preserve segmentation.

### Step 4: Plan Hybrid DNS

1. Place Route 53 Resolver inbound endpoints for on-premises queries to AWS.
2. Place Route 53 Resolver outbound endpoints for AWS queries to on-premises DNS.
3. Define forwarding rules for private domains.
4. Associate forwarding rules with the required VPCs.
5. Document failure and scaling considerations for resolver endpoints.

### Step 5: Add Security Controls

1. Identify where network inspection should occur.
2. Decide whether to use AWS Network Firewall, third-party appliances, or security groups and NACLs only.
3. Add VPC endpoints for services such as S3, DynamoDB, Systems Manager, and CloudWatch.
4. Document how private service access reduces internet exposure.

### Step 6: Validate the Design

Answer:

1. Which accounts own networking components?
2. Which routes are propagated automatically?
3. Which routes require explicit controls?
4. How does DNS work during a data center outage?
5. Which AWS service quotas must be checked?

## Deliverables

- Network architecture diagram
- Route table summary
- DNS forwarding summary
- Design tradeoff notes

## Cleanup

If any resources were created, delete test VPCs, resolver endpoints, Transit Gateway attachments, VPN connections, and temporary CloudWatch log groups.
