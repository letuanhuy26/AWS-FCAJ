---
title: "Week 10 — Hybrid search, CI/CD and serverless observability"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

## Focus

Design combined retrieval, connect the frontend to AWS services, and learn to observe an automated deployment.

## Activity log

| Day | Activity | From | To | Reading and labs |
| --- | --- | --- | --- | --- |
| 2 | Describe what keyword and vector retrievers each return and how the backend combines their candidates. | 23/11/2026 | 24/11/2026 | [Hybrid search paper](https://arxiv.org/pdf/2408.09236)<br>[OpenSearch hybrid search](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 3 | In Lab 22, trigger a Lambda image resize with an S3 event. Write results to DynamoDB, review the execution role and clean up after testing. | 24/11/2026 | 24/11/2026 | [Lab 22](https://000078.awsfcaj.com/en/1-introduce/) |
| 4 | In Lab 23, connect sample frontend operations to DynamoDB through API Gateway and Lambda. Configure CORS and verify reads, writes and deletes using Postman and the UI. | 25/11/2026 | 25/11/2026 | [Lab 23](https://000079.awsfcaj.com/en/1-introduce/) |
| 5 | Agree on the workshop workflow, review the architecture and instructions, and use a demo to gather feedback and close remaining gaps. | 26/11/2026 | 26/11/2026 | [Workshop guide]({{< relref "/5-Workshop" >}}) |
| 6 | In Labs 24–25, build source-driven delivery pipelines for the frontend and AWS SAM backend. Verify a deployment and use CloudWatch logs, metrics and alarms together with X-Ray traces to investigate failures. | 27/11/2026 | 27/11/2026 | [Lab 24 — CodePipeline](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25 — CloudWatch and X-Ray](https://000085.awsfcaj.com/en/1-preparation/) |
| 7 | Run an exact-term query and a reworded one, then note where each retrieval approach provides useful results. | 28/11/2026 | 28/11/2026 | [OpenSearch hybrid search](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 7 | Review the pipeline execution and identify the logs and trace needed to follow a failing request. | 28/11/2026 | 28/11/2026 | [Lab 24](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25](https://000085.awsfcaj.com/en/1-preparation/) |

## Weekly outcomes

The labs connected S3, Lambda, DynamoDB and API Gateway with CORS. Following a commit through CodePipeline, CloudWatch and X-Ray provided a troubleshooting workflow. The team also completed the workshop.
