# Learner Guide: C14 AWS Certified Solutions Architect Professional Training

## Overview

This learner guide supports a 4-day AWS Certified Solutions Architect Professional course. The labs are mapped to the SAP-C02 exam guide domains so learners practise architecture decisions across organizational complexity, new solution design, continuous improvement, migration, and modernization.

The goal is not only to know AWS services, but to explain why a design is secure, reliable, performant, cost-aware, and operationally manageable.

## Learning Outcomes

By the end of the course, learners will be able to:

1. Design network, identity, governance, security, and cost controls for complex AWS organizations.
2. Select resilient architectures that meet RTO, RPO, compliance, performance, and cost requirements.
3. Improve existing AWS workloads using Well-Architected review principles.
4. Plan migrations and modernization paths using AWS migration and managed service patterns.
5. Defend architecture tradeoffs in a SAP-C02-style scenario.

## Course Flow

### Day 1: Organizational Complexity

Complete Labs 01 to 03.

Focus on multi-account architecture, hybrid connectivity, centralized control, resilience, disaster recovery, and organization-wide visibility.

### Day 2: Design for New Solutions

Complete Labs 04 and 05.

Focus on deployment strategy, security controls, reliability, performance, and cost for new workloads.

### Day 3: Continuous Improvement

Complete Labs 06 and 07.

Focus on improving existing workloads through monitoring, automation, security posture management, performance tuning, reliability improvements, and cost optimization.

### Day 4: Migration, Modernization, and Capstone

Complete Labs 08 to 10.

Focus on migration assessment, migration wave planning, modernization options, and an end-to-end architecture readiness review.

## Environment Setup

### Step 1: Confirm AWS Access

1. Sign in to the AWS Management Console.
2. Confirm that the account is approved for training use.
3. Confirm the Region selected by your instructor.
4. Avoid using production accounts or personal accounts with sensitive workloads.

### Step 2: Install or Verify AWS CLI v2

Run:

```bash
aws --version
```

Expected result: AWS CLI version 2.x.

### Step 3: Configure a Named Profile

Run:

```bash
aws configure --profile c14
```

Enter the access key, secret key, default Region, and output format provided for the lab environment.

Verify:

```bash
aws sts get-caller-identity --profile c14
```

### Step 4: Use a Consistent Naming Standard

Use the following naming pattern for lab resources:

```text
c14-lab<lab-number>-<resource-purpose>-<initials>
```

Example:

```text
c14-lab01-tgw-jt
```

### Step 5: Prepare a Lab Notes File

Create a notes file for every lab with this structure:

```markdown
# Lab Notes

## Requirement

## Services Used

## Architecture Decision

## Tradeoffs

## Cost and Security Notes

## Cleanup Completed
```

## Domain Study Path

### Domain 1: Design Solutions for Organizational Complexity

Study checklist:

1. Compare VPC peering, Transit Gateway, VPN, and Direct Connect.
2. Explain centralized and distributed network inspection patterns.
3. Design multi-account governance with AWS Organizations and SCPs.
4. Apply centralized logging, identity, security, and cost controls.
5. Match DR strategies to RTO and RPO targets.

Recommended labs: 01, 02, 03.

### Domain 2: Design for New Solutions

Study checklist:

1. Select deployment strategies such as blue/green, rolling, canary, and immutable.
2. Design IAM, encryption, network, and edge protection controls.
3. Choose services that meet availability and performance requirements.
4. Compare scaling, caching, queueing, and replication patterns.
5. Estimate cost tradeoffs for compute, storage, database, and network choices.

Recommended labs: 04, 05.

### Domain 3: Continuous Improvement for Existing Solutions

Study checklist:

1. Use monitoring and observability to identify workload weaknesses.
2. Improve security posture using AWS native security services.
3. Improve reliability through fault isolation, failover, and recovery automation.
4. Improve performance using scaling, caching, database tuning, and service selection.
5. Use cost tools to rightsize and remove waste.

Recommended labs: 06, 07.

### Domain 4: Accelerate Workload Migration and Modernization

Study checklist:

1. Assess current applications, data stores, dependencies, and operational constraints.
2. Choose migration strategies such as rehost, replatform, refactor, relocate, retain, retire, and repurchase.
3. Plan migration waves based on dependency, risk, and business value.
4. Select modernization options using containers, serverless, event-driven integration, and managed databases.
5. Define cutover, rollback, validation, and operational readiness plans.

Recommended labs: 08, 09, 10.

## Lab Reporting Template

For each lab, submit:

1. Architecture diagram or written architecture summary.
2. List of AWS services selected.
3. Key design decisions and alternatives rejected.
4. Security, reliability, performance, operational, and cost considerations.
5. Cleanup evidence or confirmation.

## Cleanup Checklist

At the end of every lab:

1. Delete temporary compute resources.
2. Remove unused load balancers, NAT gateways, and elastic IP addresses.
3. Empty and delete temporary S3 buckets where permitted.
4. Remove temporary IAM roles, policies, and access keys created for the lab.
5. Delete temporary CloudWatch log groups if no longer needed.
6. Confirm no unexpected resources remain in Cost Explorer or the billing dashboard.

## References

- [AWS Certified Solutions Architect - Professional SAP-C02 Exam Guide](https://docs.aws.amazon.com/pdfs/aws-certification/latest/solutions-architect-professional-02/solutions-architect-professional-02.pdf)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Course Registration](https://www.tertiarycourses.com.sg/aws-certified-solutions-architect-professional-training.html)
