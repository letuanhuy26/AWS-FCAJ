---
title: "Week 12 — Planned RAG migration and operational validation"
weight: 2
chapter: false
pre: " <b> 1.12. </b> "
---

## Focus

Plan the RAG setup with RDS for PostgreSQL, pgvector and Bedrock. Define infrastructure in Terraform and prepare governance and monitoring controls.

## Planned schedule

| Day | Activity | From | To | Reading and labs |
| --- | --- | --- | --- | --- |
| 2 | Map documents, embeddings and text indexes to PostgreSQL with pgvector. Identify which component will call Bedrock to generate answers. | 07/12/2026 | 07/12/2026 | [Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)<br>[pgvector](https://github.com/pgvector/pgvector)<br>[Amazon Bedrock](https://aws.amazon.com/bedrock/) |
| 3 | In Labs 30–32, restrict Regions, EC2 instance types and EBS settings with IAM. Enable VPC Flow Logs to inspect traffic and build a sample Grafana view of AWS metrics. | 08/12/2026 | 09/12/2026 | [Lab 30 — IAM governance](https://000064.awsfcaj.com/vi/1-preparation/)<br>[Lab 31 — VPC Flow Logs](https://000074.awsfcaj.com/vi/1-introduce/)<br>[Lab 32 — Grafana](https://000029.awsfcaj.com/vi/1-introduce/) |
| 5 | Declare the RAG resources in Terraform and inspect the plan before applying it. Check connectivity, retrieval and model calls once the environment is available. | 10/12/2026 | 10/12/2026 | [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)<br>[Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/) |
| 6 | Use Lab 33 to practice metric expressions, Logs Insights and metric filters. Set up alarms and a dashboard for post-deployment checks. | 11/12/2026 | 11/12/2026 | [Lab 33 — CloudWatch](https://000036.awsfcaj.com/vi/1-introduce/) |
| 7 | Review the IAM permissions needed to constrain resource creation during testing. | 12/12/2026 | 12/12/2026 | [Lab 30](https://000064.awsfcaj.com/vi/1-preparation/) |
| 7 | Review Terraform changes, sample RAG answers and monitoring signals before deciding whether migration can proceed. | 12/12/2026 | 12/12/2026 | [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)<br>[Lab 33](https://000036.awsfcaj.com/vi/1-introduce/) |

## Expected outcomes

The planned milestones validate retrieval and model calls, clarify provisioning permissions, and identify when to consult Flow Logs, Grafana and CloudWatch.
