# Lab 10: Capstone: SAP-C02 Enterprise Architecture Readiness

## Domain

Capstone across all SAP-C02 domains

## Scenario

You are the lead solutions architect for a global enterprise. The company needs a target AWS architecture that supports multi-account governance, hybrid connectivity, secure application delivery, resilience, cost visibility, migration, and modernization.

## Objectives

- Produce an end-to-end enterprise architecture recommendation.
- Map decisions to SAP-C02 domains.
- Defend tradeoffs using Well-Architected principles.
- Create a final readiness checklist.

## Steps

### Step 1: Read the Case Study

Create a case study with:

1. Three business units.
2. Production and non-production workloads.
3. Hybrid connectivity requirements.
4. One critical customer-facing application.
5. One legacy application to migrate.
6. Cost visibility requirements.
7. Security and compliance requirements.

### Step 2: Design the AWS Organization

1. Define organizational units and accounts.
2. Define identity and permission strategy.
3. Define governance controls and SCP intent.
4. Define logging, audit, and security administration.

### Step 3: Design Network and Security

1. Define VPC structure and connectivity.
2. Define hybrid network connectivity.
3. Define DNS resolution.
4. Define edge security, network inspection, and private service access.
5. Define encryption and secrets management.

### Step 4: Design Application Architecture

1. Select compute, database, storage, and integration services.
2. Define deployment strategy.
3. Define scalability and performance patterns.
4. Define monitoring and incident response.
5. Define cost controls.

### Step 5: Design Resilience and DR

1. Classify workloads by RTO and RPO.
2. Select DR strategies.
3. Define backup and recovery testing.
4. Define failover and rollback runbooks.

### Step 6: Design Migration and Modernization

1. Classify the legacy application using migration strategies.
2. Define migration waves and dependencies.
3. Define modernization candidates.
4. Define cutover and validation plans.

### Step 7: Prepare an Architecture Defense

For each major decision, answer:

1. What requirement does this satisfy?
2. What alternatives were considered?
3. Why is this option better for the scenario?
4. What are the cost, security, reliability, performance, and operational tradeoffs?
5. What would change if the requirement changed?

### Step 8: Complete the Readiness Checklist

Confirm that your final solution addresses:

1. Organizational complexity.
2. New solution design.
3. Continuous improvement.
4. Migration and modernization.
5. Well-Architected tradeoffs.
6. Cost controls.
7. Security controls.
8. Operational ownership.

## Deliverables

- Final architecture diagram
- Domain mapping table
- Architecture decision record
- Migration and modernization plan
- SAP-C02 readiness checklist

## Cleanup

Delete all temporary AWS resources created during the course. Confirm there are no unexpected charges from NAT gateways, elastic IP addresses, load balancers, provisioned databases, or idle compute resources.
