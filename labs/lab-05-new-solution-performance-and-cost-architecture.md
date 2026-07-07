# Lab 05: New Solution Performance and Cost Architecture

## Domain

Domain 2: Design for New Solutions

## Scenario

A new workload must process unpredictable traffic while keeping latency low and cost under control. The team needs guidance on service selection, scaling, caching, and pricing models.

## Objectives

- Select purpose-built AWS services for performance and cost.
- Compare compute, database, storage, and integration options.
- Design scaling, caching, and asynchronous processing.
- Estimate cost tradeoffs.

## Steps

### Step 1: Build the Workload Profile

1. Record request volume, peak traffic, latency targets, and data size.
2. Identify read-heavy and write-heavy parts of the workload.
3. Identify synchronous and asynchronous operations.
4. Identify data lifecycle and retention requirements.

### Step 2: Select Compute Options

1. Compare Amazon EC2, Auto Scaling groups, ECS, EKS, Lambda, and managed platform services.
2. Choose the best fit for the workload.
3. Explain operational overhead and scaling behavior.
4. Identify pricing options such as On-Demand, Savings Plans, Reserved Instances, and Spot.

### Step 3: Select Data Services

1. Compare Amazon RDS, Aurora, DynamoDB, OpenSearch, Redshift, S3, and ElastiCache.
2. Match data access patterns to services.
3. Decide where caching is useful.
4. Identify backup, replication, and performance options.

### Step 4: Add Asynchronous Patterns

1. Use SQS for decoupling and buffering.
2. Use SNS for pub/sub notifications.
3. Use EventBridge for event routing.
4. Define retry and dead-letter queue behavior.

### Step 5: Estimate Cost

1. Identify the main cost drivers.
2. Estimate compute, storage, database, data transfer, and support costs.
3. Identify ways to reduce cost without violating requirements.
4. Record tradeoffs such as reserved capacity versus flexibility.

### Step 6: Review the Design

Answer:

1. Which service choice reduces operational overhead?
2. Which component is most likely to become a bottleneck?
3. Where can caching reduce cost and latency?
4. Which data transfers could become expensive?
5. What cost controls should be applied from day one?

## Deliverables

- Service selection matrix
- Scaling and caching design
- Cost driver summary
- Final architecture recommendation

## Cleanup

Delete temporary compute, database, queue, topic, cache, and storage resources created during the lab.
