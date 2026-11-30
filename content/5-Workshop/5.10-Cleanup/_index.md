---
title: "Clean up resources"
date: 2026-11-29
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

## Avoid ongoing charges

Before deleting anything, export or back up data that must be retained. Do not delete a shared or production database without its owner's approval.

1. Stop the application and terminate the workshop EC2 instance when it is no longer needed.
2. Disassociate and release the Elastic IP if it will not be reused.
3. Empty the workshop S3 bucket, then delete the bucket. Confirm it contains no retained product images.
4. Remove the MongoDB Atlas IP access-list entry if the instance has been removed and the address is no longer needed.
5. After dependent resources are removed, delete the unused security group, route table, subnet, and Internet Gateway/VPC.
6. Detach and delete the workshop IAM role only after no EC2 instance or workload uses it. Remove SES identities only if they were created solely for this workshop.
7. Review AWS Budgets, Billing, and Cost Explorer for remaining resources and usage.

AWS Budgets alerts do not automatically stop resources. Recheck the console after cleanup; keep only resources required for continued operation.
