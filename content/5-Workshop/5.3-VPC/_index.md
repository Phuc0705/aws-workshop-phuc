---
title: "Create the VPC and public subnet"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## Create the network

1. In the VPC console, create a VPC with IPv4 CIDR `10.0.0.0/16`.
2. Create a public subnet in the selected Availability Zone. Choose a non-overlapping subnet CIDR inside the VPC (for example, `10.0.1.0/24`).
3. Create and attach an Internet Gateway to the VPC.
4. Create a route table, add `0.0.0.0/0` pointing to the Internet Gateway, associate the route table with the public subnet, and enable public IPv4 assignment if needed.
5. Create a security group for the web server. Allow inbound TCP 80 and 443 from the required client range. Do **not** add inbound TCP 22; administration will use SSM.

The public subnet and Internet Gateway provide the network path for the public web endpoint and the instance's outbound service access. Attach an Elastic IP to the instance in Step 6 so its address remains stable for the MongoDB Atlas allowlist.

> **TODO-ẢNH: Chụp VPC, Public Subnet, Internet Gateway, default route and Security Group showing only inbound 80/443.**
