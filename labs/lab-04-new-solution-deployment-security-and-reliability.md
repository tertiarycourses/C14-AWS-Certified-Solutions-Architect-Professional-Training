# Lab 04: New Solution Deployment, Security, and Reliability

## Domain

Domain 2: Design for New Solutions

## Scenario

A team is launching a new customer-facing web application. The application must be deployed repeatably, protected at the edge, encrypted, monitored, and designed for high availability.

## Objectives

- Select an appropriate deployment strategy.
- Design baseline security controls.
- Define high availability and rollback patterns.
- Include operational monitoring from the start.

## Steps

### Step 1: Define Application Requirements

1. Record expected users, traffic patterns, and availability target.
2. Identify sensitive data.
3. Identify compliance or audit requirements.
4. Define deployment frequency and rollback expectations.

### Step 2: Select a Deployment Strategy

1. Compare rolling, blue/green, canary, and immutable deployments.
2. Select one strategy for the application.
3. Identify AWS services that can support it, such as CodePipeline, CodeDeploy, Elastic Beanstalk, ECS, EKS, Lambda, or CloudFormation.
4. Document how rollback works.

### Step 3: Design Security Controls

1. Define IAM roles with least privilege.
2. Use AWS KMS for encryption where required.
3. Use AWS WAF for web protections.
4. Consider AWS Shield for DDoS protection.
5. Use Secrets Manager or Systems Manager Parameter Store for secrets.
6. Define network boundaries using subnets, security groups, and private endpoints.

### Step 4: Design Reliability

1. Place workloads across multiple Availability Zones.
2. Add load balancing where required.
3. Add health checks and auto scaling.
4. Define retry, timeout, and circuit breaker considerations.
5. Identify stateful components and their recovery patterns.

### Step 5: Add Observability

1. Define metrics, logs, and traces.
2. Create CloudWatch alarm requirements.
3. Define dashboard requirements.
4. Define incident notification paths.

### Step 6: Architecture Review

Answer:

1. What fails if one Availability Zone becomes unavailable?
2. How does deployment rollback happen?
3. Where are secrets stored?
4. Which components are public and which are private?
5. What alarms indicate customer impact?

## Deliverables

- Deployment strategy summary
- Security control list
- Reliability architecture diagram
- Monitoring and rollback checklist

## Cleanup

Delete temporary stacks, pipelines, roles, load balancers, log groups, and test application resources.
