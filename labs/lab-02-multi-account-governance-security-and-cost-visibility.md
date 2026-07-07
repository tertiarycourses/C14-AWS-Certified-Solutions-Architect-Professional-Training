# Lab 02: Multi-Account Governance, Security, and Cost Visibility

## Domain

Domain 1: Design Solutions for Organizational Complexity

## Scenario

A company needs a landing zone that separates production, development, security, logging, and shared services. The solution must enforce preventive controls, centralize identity, collect security signals, and give finance visibility into spend.

## Objectives

- Design an AWS Organizations structure.
- Apply governance using service control policies.
- Plan centralized identity with IAM Identity Center.
- Centralize logging, security tooling, and cost visibility.

## Steps

### Step 1: Define the Organization Structure

1. Create a proposed organizational unit structure.
2. Include production, non-production, security, logging, shared services, and sandbox areas.
3. Identify which accounts are mandatory.
4. Identify which accounts are optional for the scenario.

### Step 2: Select Landing Zone Controls

1. Decide whether AWS Control Tower is appropriate.
2. List required guardrails or preventive controls.
3. Draft SCP intent statements, such as blocking public S3 access exceptions or restricting Regions.
4. Record exceptions that may require approval workflows.

### Step 3: Plan Identity and Access

1. Choose IAM Identity Center as the workforce access entry point.
2. Define permission sets for administrators, developers, auditors, and read-only finance users.
3. Map user groups to accounts and OUs.
4. Document where break-glass access is stored and monitored.

### Step 4: Centralize Security Signals

1. Select a delegated administrator account for security services.
2. Include AWS Security Hub, GuardDuty, IAM Access Analyzer, AWS Config, and CloudTrail.
3. Define where logs are stored.
4. Define who can read and who can write to the log archive.

### Step 5: Build Cost Visibility

1. Define mandatory tags such as `CostCenter`, `Application`, `Environment`, and `Owner`.
2. Enable cost allocation tags.
3. Plan AWS Budgets alerts.
4. Use Cost Explorer and Compute Optimizer for review.
5. Document how chargeback or showback will work.

### Step 6: Review Tradeoffs

Answer:

1. Which controls are preventive?
2. Which controls are detective?
3. Which accounts should be isolated from workload teams?
4. Which SCPs could accidentally block operations?
5. How will exceptions be managed?

## Deliverables

- OU and account structure
- Identity and permission set matrix
- Security tooling plan
- Cost visibility plan

## Cleanup

Remove temporary IAM users, test budgets, sample policies, and any sandbox resources created during the lab.
