---
title: "AWS Cost Optimization — How to Save Costs on AWS"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

{{< asset-image src="images/blogs/blog-cost-optimization.jpg" alt="AWS Cost Optimization and FinOps Automation Architecture" >}}

> **Original AWS Study Group Post:** [View on Facebook](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2352451235519835&hoisted_section_header_type=recently_seen&locale=vi_VN)

Ever wondered why your AWS bill keeps growing even with very low traffic? Often the culprit isn't user load—it's idle EC2/RDS instances running 24/7, unattached EBS volumes, forgotten NAT Gateways or Load Balancers, oversized instances, or indefinite CloudWatch Logs retention.

### 1. FinOps & Visibility Tools

Following the three **FinOps** phases (**Inform → Optimize → Operate**), AWS provides core visibility services:
- **AWS Cost Explorer:** Break down spend by service, Region, account, or tag.
- **AWS Budgets:** Configure threshold alerts (e.g., 50%, 80%, 100%)—remembering that budgets alert rather than hard-stop billing unless paired with Budget Actions.
- **AWS Cost Anomaly Detection:** Machine-learning alerts for sudden spend spikes.

### 2. Rightsizing & Deduplicated Savings

- **AWS Compute Optimizer:** Evaluates CPU, Memory, Network, and Disk I/O peaks to recommend right-sized instances.
- **AWS Cost Optimization Hub:** Aggregates and deduplicates savings recommendations (downsizing, stopping idle resources, deleting unused volumes, upgrading instance generations, and Savings Plans / Reserved Instances).

### 3. Practical Savings & Automation Workflow

- **Compute / Storage / Networking:** Rightsize before committing to Savings Plans; apply S3 Lifecycle policies and CloudWatch Log retention; minimize NAT Gateway & Cross-AZ transfers; use S3/DynamoDB Gateway Endpoints and **Cost Allocation Tags** (`Project`, `Owner`, `Environment`, `CostCenter`).
- **Automation:** Pair **Amazon EventBridge Scheduler** + **AWS Step Functions** + **AWS Lambda** (with **Amazon SNS** alerts and **IAM / CloudWatch / CloudTrail** governance) to schedule dev environments (~50 hrs/week instead of 168 hrs/week). Always require approval gates before modifying production resources.

### References

- AWS Cost Optimization Hub: https://docs.aws.amazon.com/cost-management/latest/userguide/cost-optimization-hub.html
- AWS Cost Explorer: https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
- AWS Budgets: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
- AWS Compute Optimizer: https://aws.amazon.com/compute-optimizer/
- Instance Scheduler on AWS: https://docs.aws.amazon.com/solutions/latest/instance-scheduler-on-aws/solution-overview.html
- AWS Pricing Calculator: https://calculator.aws/

`#AWS` `#FinOps` `#CostOptimization` `#AWSBilling` `#CloudFinancialManagement` `#CloudComputing` `#CloudArchitecture` `#WellArchitected`
