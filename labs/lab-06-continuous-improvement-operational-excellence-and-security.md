# Lab 06: Continuous Improvement: Operational Excellence and Security

## Domain

Domain 3: Continuous Improvement for Existing Solutions

## Scenario

An existing AWS workload is running in production, but the operations team has limited visibility and inconsistent security findings. The business wants measurable improvements without a full rebuild.

## Objectives

- Improve monitoring, alerting, and operational automation.
- Improve security posture using AWS security services.
- Create an incident response and remediation plan.
- Prioritize changes by risk and business value.

## Steps

### Step 1: Assess Current Operations

1. List existing metrics, logs, dashboards, and alarms.
2. Identify missing service-level indicators.
3. Review manual operational tasks.
4. Identify incident response gaps.

### Step 2: Improve Observability

1. Add CloudWatch metrics and alarms for critical components.
2. Add structured logging where possible.
3. Consider AWS X-Ray or OpenTelemetry for tracing.
4. Define dashboards for application health, infrastructure health, and business health.

### Step 3: Add Operational Automation

1. Use Systems Manager for patching, inventory, and run commands.
2. Define runbooks for common incidents.
3. Automate repeated remediation steps where appropriate.
4. Identify approval points for high-risk automation.

### Step 4: Improve Security Posture

1. Enable or review GuardDuty findings.
2. Enable or review Security Hub controls.
3. Use IAM Access Analyzer for unintended access.
4. Use AWS Config rules for configuration drift.
5. Review secrets storage and key management.

### Step 5: Prioritize Remediation

1. Classify findings by severity and exploitability.
2. Identify quick wins.
3. Identify changes requiring downtime or stakeholder approval.
4. Create a 30-day improvement plan.

### Step 6: Review Tradeoffs

Answer:

1. Which issues create the highest business risk?
2. Which findings can be remediated automatically?
3. Which controls are detective versus preventive?
4. Which metrics prove the workload is healthier?
5. What should be reviewed monthly?

## Deliverables

- Operations gap assessment
- Security findings summary
- Improvement backlog
- 30-day remediation plan

## Cleanup

Remove temporary dashboards, test alarms, sample automation documents, and any demonstration resources.
