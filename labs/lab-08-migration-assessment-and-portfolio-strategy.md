# Lab 08: Migration Assessment and Portfolio Strategy

## Domain

Domain 4: Accelerate Workload Migration and Modernization

## Scenario

An organization plans to migrate a portfolio of applications to AWS. Leadership needs a migration plan that balances speed, risk, dependency, cost, and modernization opportunity.

## Objectives

- Perform a migration readiness assessment.
- Classify applications using migration strategies.
- Map dependencies and migration waves.
- Create a migration decision record.

## Steps

### Step 1: Gather Portfolio Data

1. List applications, owners, environments, and business criticality.
2. Record servers, databases, storage, network dependencies, and integrations.
3. Record operating systems, middleware, runtime versions, and licensing constraints.
4. Identify compliance and data residency requirements.

### Step 2: Assess Migration Readiness

1. Identify business drivers for migration.
2. Identify technical blockers.
3. Identify skills and operational readiness gaps.
4. Identify tools such as Migration Evaluator, AWS Application Discovery Service, and Migration Hub.

### Step 3: Choose Migration Strategies

1. Classify each workload as rehost, replatform, refactor, relocate, repurchase, retain, or retire.
2. Explain the reason for each classification.
3. Identify modernization candidates.
4. Identify workloads that should not move immediately.

### Step 4: Map Dependencies

1. Identify upstream and downstream systems.
2. Identify shared databases, file systems, authentication systems, and network dependencies.
3. Group applications that must migrate together.
4. Mark dependencies that require temporary hybrid connectivity.

### Step 5: Build Migration Waves

1. Start with lower-risk pilot workloads.
2. Group workloads by dependency and business timing.
3. Define cutover windows and rollback options.
4. Include data migration and validation activities.

### Step 6: Review the Plan

Answer:

1. Which workloads are quick wins?
2. Which workloads carry the highest migration risk?
3. Which dependencies could delay cutover?
4. Which workloads should be modernized rather than simply migrated?
5. Which success metrics should be tracked?

## Deliverables

- Portfolio assessment table
- Migration strategy matrix
- Dependency map
- Migration wave plan

## Cleanup

Delete sample discovery data, temporary spreadsheets, and test migration resources if created.
