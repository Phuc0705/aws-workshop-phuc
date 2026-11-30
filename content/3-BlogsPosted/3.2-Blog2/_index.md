---
title: "We Closed Port 22 and Still Accessed EC2 Smoothly"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

{{< asset-image src="images/blogs/blog-ssm.jpg" alt="Accessing EC2 without opening port 22 using AWS Systems Manager Session Manager" >}}

> **Original AWS Study Group Post:** [View on Facebook](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2352733262158299&hoisted_section_header_type=recently_seen&locale=vi_VN)

Early in our 5-person capstone project, we shared a single EC2 `.pem` key in our group chat and left Security Group port 22 open to `0.0.0.0/0` "for demo convenience." That quickly felt risky and messy whenever someone switched laptops.

Switching to **AWS Systems Manager Session Manager** flipped the connection model: instead of exposing inbound SSH port 22, the **SSM Agent** on EC2 initiates an outbound HTTPS (port 443) connection to Systems Manager endpoints. No inbound port 22, no bastion host, and no `.pem` files to distribute.

The one catch I hit first: EC2 must have an **IAM Instance Profile** with `AmazonSSMManagedInstanceCore` attached. Once attached, access control is managed purely through IAM policies, session activity is audited in **CloudTrail**, and terminal I/O can be streamed to **S3** or **CloudWatch Logs**.

Two important notes from the AWS docs:
1. Command/output logging does **not** apply to SSH tunneling (`AWS-StartSSHSession`) or port-forwarding sessions.
2. For EC2 instances in private subnets, ensure outbound reachability to SSM endpoints via a **NAT Gateway** or **VPC Interface Endpoints**.

### References

- AWS Systems Manager Session Manager: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html
- Logging Session Activity: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html
- Enable SSH Connections through Session Manager: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html

`#AWS` `#SystemsManager` `#EC2` `#CloudSecurity` `#DevOps`
