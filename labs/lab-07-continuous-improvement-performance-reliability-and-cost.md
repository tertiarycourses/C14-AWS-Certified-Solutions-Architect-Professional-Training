# Lab 07: Continuous Improvement: Performance, Reliability, and Cost

## Domain

Domain 3: Continuous Improvement for Existing Solutions

## Scenario

A production workload is stable but expensive and occasionally slow during peak periods. The company wants improvements that do not create unnecessary migration risk.

## Objectives

- Identify performance bottlenecks.
- Improve reliability and fault tolerance.
- Use cost tools to find optimization opportunities.
- Recommend changes with clear tradeoffs.

## Steps

### Step 1: Review the Existing Architecture

1. Draw the current architecture.
2. Identify compute, storage, database, network, and third-party dependencies.
3. Identify current scaling and failover mechanisms.
4. Record known incidents and performance issues.

### Step 2: Analyze Performance

1. Review CloudWatch metrics for CPU, memory, latency, queue depth, and database load.
2. Identify slow database queries or saturation points.
3. Identify cache hit ratios where caching is used.
4. Identify synchronous dependencies that create user-facing latency.

### Step 3: Improve Reliability

1. Check whether critical components span multiple Availability Zones.
2. Review backup and restore procedures.
3. Review auto scaling and health checks.
4. Identify single points of failure.
5. Recommend failover or isolation improvements.

### Step 4: Analyze Cost

1. Use Cost Explorer to identify top services.
2. Use Trusted Advisor to identify common optimization opportunities.
3. Use Compute Optimizer for rightsizing.
4. Identify idle resources, overprovisioned resources, and expensive data transfer.
5. Review commitment options such as Savings Plans and Reserved Instances.

### Step 5: Prioritize Improvements

1. Create a list of proposed changes.
2. Score each change by impact, cost, risk, and effort.
3. Mark changes as immediate, short-term, or long-term.
4. Define validation metrics for each change.

### Step 6: Defend the Recommendation

Answer:

1. Which change improves performance fastest?
2. Which change reduces cost fastest?
3. Which change creates the most risk?
4. Which change improves reliability without increasing cost significantly?
5. How will success be measured?

## Deliverables

- Current architecture review
- Performance bottleneck summary
- Cost optimization summary
- Prioritized improvement roadmap

## Cleanup

Remove temporary reports, test alarms, sample resources, and analysis artifacts that are not required after the lab.
