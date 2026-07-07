# Lab 09: Modernization Architecture and Enhancements

## Domain

Domain 4: Accelerate Workload Migration and Modernization

## Scenario

After migration, a company wants to modernize selected workloads to reduce operational burden, improve release speed, and increase resilience.

## Objectives

- Select modernization patterns for compute, data, and integration.
- Compare containers, serverless, and managed services.
- Apply event-driven architecture where appropriate.
- Plan incremental modernization using the strangler pattern.

## Steps

### Step 1: Identify Modernization Candidates

1. Review the migration portfolio from Lab 08.
2. Identify applications with high operational burden.
3. Identify components with scaling, reliability, or release bottlenecks.
4. Identify components that can be separated safely.

### Step 2: Select Compute Modernization

1. Compare ECS, EKS, Lambda, App Runner, and managed platform options.
2. Select a compute model for each candidate component.
3. Explain operational tradeoffs.
4. Identify deployment and observability changes needed.

### Step 3: Select Data Modernization

1. Compare RDS, Aurora, DynamoDB, ElastiCache, OpenSearch, Redshift, and S3 data lake patterns.
2. Identify migration tools such as AWS Database Migration Service.
3. Define data synchronization, validation, and rollback strategy.
4. Identify data access pattern changes.

### Step 4: Add Event-Driven Integration

1. Identify events that should be published.
2. Select EventBridge, SNS, SQS, Step Functions, or Kinesis where appropriate.
3. Define error handling, retries, and dead-letter queues.
4. Document observability requirements for events.

### Step 5: Plan Incremental Change

1. Use the strangler pattern to route selected functionality to new services.
2. Define API Gateway, load balancer, or routing changes.
3. Define rollback and coexistence requirements.
4. Define release milestones.

### Step 6: Review Business Impact

Answer:

1. Which modernization produces the highest operational benefit?
2. Which modernization has the highest delivery risk?
3. Which changes reduce cost?
4. Which changes improve resilience?
5. Which changes require team skill development?

## Deliverables

- Modernization candidate list
- Target architecture diagram
- Event-driven integration plan
- Incremental modernization roadmap

## Cleanup

Delete temporary queues, topics, functions, containers, databases, and integration test resources.
