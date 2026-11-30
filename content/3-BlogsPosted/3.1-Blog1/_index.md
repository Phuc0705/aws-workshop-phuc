---
title: "Order Confirmation Emails Worked on My Machine, Silent for Customers"
date: 2026-11-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

{{< asset-image src="images/blogs/blog-ses.jpg" alt="Order emails with Amazon SES: working locally does not mean customers receive them" >}}

> **Original AWS Study Group Post:** [View on Facebook](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2353316268766665&hoisted_section_header_type=recently_seen&locale=vi_VN)

Funny story from our capstone project: I finished writing the order confirmation email function, tested it with my own email, and the HTML invoice landed immediately. I proudly showed the team. A teammate placed a test order with their email—and nothing arrived. No backend crash, no syntax bug. After scratching my head, it clicked: **every new AWS account starts Amazon SES in Sandbox mode**.

In Sandbox mode, SES only delivers to verified identities (and mailbox simulator addresses), capped at 200 emails per day. My email worked because I had already verified it; my teammate's was unverified. For our demo, we pre-verified our test recipient addresses in **SES Identities**, while real customer delivery requires requesting **Production Access**.

One great tip from AWS's official blog: test **bounce**, **complaint**, and **unsubscribe** handling *before* requesting production access, and describe your exact use case clearly (transactional vs. marketing, how you collect addresses, how you suppress bad addresses) to protect sender reputation.

To capture bounce events, SES publishes to **Amazon SNS** either per verified identity or via a **Configuration Set** with an SNS event destination. Key gotchas to remember: pass `ConfigurationSetName` in every send call, keep the SNS topic in the same Region as SES, and grant SES publish permission in the SNS topic access policy.

Finally, always wrap `sendOrderEmail()` in an isolated `try/catch` inside the order creation flow: even if SES fails or is restricted, the customer's order is safely persisted in MongoDB.

### References

- Configure SNS Notifications for SES: https://docs.aws.amazon.com/ses/latest/dg/configure-sns-notifications.html
- Move from Sandbox to Production in Amazon SES: https://aws.amazon.com/blogs/messaging-and-targeting/how-large-senders-can-move-from-sandbox-to-production-using-amazon-ses
- Set Up Bounce and Complaint Notifications: https://aws.amazon.com/blogs/messaging-and-targeting/amazon-ses-set-up-notifications-for-bounces-and-complaints

`#AWS` `#AmazonSES` `#SNS` `#BackendDev` `#CloudComputing`
