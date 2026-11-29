---
title: "AWS Cloud Mastery Series #3 — Security Pillar"
draft: true
weight: 1
chapter: false
pre: " <b> 4.5. </b> "
---

**November 29, 2026, 08:30–12:00**  
26th floor of Bitexco Financial Tower, Ho Chi Minh City

## Security Pillar workshop outline

The workshop uses the AWS Well-Architected Security Pillar to connect the shared responsibility model with least privilege, zero trust and defense in depth. The agenda groups implementation decisions into five areas and closes with scenario discussion and Q&A.

| Area | Questions and services covered |
| --- | --- |
| Identity and access | Choose between IAM users, roles and policies. Use IAM Identity Center for single sign-on and permission sets, enforce MFA, rotate credentials where needed, and review access with IAM Access Analyzer. |
| Detection and monitoring | Review activity in CloudTrail, analyze findings in GuardDuty and Security Hub, and retain network, load balancer and S3 access logs. Keep detection rules in a reviewable, version-controlled form. |
| Infrastructure protection | Segment workloads, distinguish security groups from network ACLs, and evaluate AWS WAF, Shield and Network Firewall at the relevant layers. |
| Data protection | Encrypt stored data and network traffic, manage keys through AWS KMS, and select Secrets Manager or Systems Manager Parameter Store for secrets and configuration. |
| Incident response | Prepare playbooks for exposed IAM credentials and accidentally public S3 buckets. Identify response steps to automate with Lambda and Step Functions. |

## Applying the material

A project review can start with IAM Access Analyzer findings and security group rules, then verify encryption settings for S3, RDS and DynamoDB. GuardDuty findings and Security Hub views centralize security signals. Team members can run a tabletop exercise involving exposed credentials or storage, practice the documented response, and update the playbook afterward.

Define access early and agree on who responds to each alert. Restricting permissions and placing independent controls at several layers can reduce the scope of an incident.
