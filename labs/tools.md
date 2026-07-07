# Lab Tools

## Required

- AWS account or instructor-provided sandbox
- AWS Management Console
- AWS CLI v2
- Git
- Text editor or IDE

## Recommended

- Architecture diagramming tool
- Spreadsheet for migration wave planning and cost notes
- AWS Pricing Calculator
- AWS Well-Architected Tool

## CLI Profile

Use the named profile `c14` throughout the labs:

```bash
aws sts get-caller-identity --profile c14
```

## Cost Control

Before leaving each lab:

1. Delete temporary resources.
2. Check for NAT gateways, elastic IP addresses, load balancers, provisioned databases, and idle compute resources.
3. Record cleanup completion in your lab notes.
