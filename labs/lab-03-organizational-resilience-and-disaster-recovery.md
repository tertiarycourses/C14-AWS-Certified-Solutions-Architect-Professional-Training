# Lab 03: Organizational Resilience and Disaster Recovery

## Domain

Domain 1: Design Solutions for Organizational Complexity

## Scenario

An enterprise must create a disaster recovery strategy for several business-critical workloads. The workloads have different recovery time objectives and recovery point objectives.

## Objectives

- Match DR patterns to RTO and RPO.
- Compare backup and restore, pilot light, warm standby, and multi-site active-active.
- Design failover using Route 53 and multi-Region services.
- Include backup, testing, and operational readiness.

## Steps

### Step 1: Classify Workloads

1. Create a table with application name, business owner, criticality, RTO, and RPO.
2. Mark dependencies such as databases, file shares, queues, identity providers, and external services.
3. Identify data residency and compliance constraints.

### Step 2: Select DR Strategies

1. Choose backup and restore for low-cost, lower-criticality systems.
2. Choose pilot light when core components must be ready but scaled down.
3. Choose warm standby when reduced-capacity service must be continuously available.
4. Choose multi-site active-active for the most critical systems.
5. Document the cost and operational complexity of each choice.

### Step 3: Design Data Protection

1. Use AWS Backup for supported services.
2. Plan cross-Region backup copies where required.
3. Identify database replication options such as Amazon RDS read replicas, Aurora Global Database, or DynamoDB global tables.
4. Define backup retention and restore testing schedules.

### Step 4: Design Failover

1. Use Route 53 health checks and failover routing where appropriate.
2. Define DNS TTL values and expected failover behavior.
3. Add CloudFront, Global Accelerator, or load balancing options when they fit the scenario.
4. Document manual and automated failover steps.

### Step 5: Validate Operational Readiness

1. Create a DR runbook outline.
2. Define who declares a disaster.
3. Define communication and escalation paths.
4. Define testing frequency.
5. Define success criteria for a DR test.

### Step 6: Review SAP-C02 Style Questions

Answer:

1. Which design has the lowest cost?
2. Which design has the lowest RTO?
3. Which design has the most operational burden?
4. What service quotas or dependencies could block recovery?
5. How will the design prove that RPO is met?

## Deliverables

- Workload classification table
- DR strategy matrix
- Failover runbook outline
- Backup and restore validation plan

## Cleanup

Delete temporary backup vaults, test replication resources, sample databases, and failover test resources if created.
