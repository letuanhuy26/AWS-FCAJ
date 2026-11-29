---
title: "Week 11 — Planned RAG integration and SageMaker practice"
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

## Focus

Connect hybrid search to question answering, practice SAM deployment, prepare data and evaluate XGBoost on SageMaker, and explore coding assistants in VS Code.

## Planned schedule

| Day | Activity | From | To | Reading and labs |
| --- | --- | --- | --- | --- |
| 2 | Trace how relevant source passages reach the model, then design a chat flow that uses them to support answers. | 30/11/2026 | 30/11/2026 | [RAG paper](https://arxiv.org/pdf/2005.11401)<br>[AWS RAG overview](https://aws.amazon.com/what-is/retrieval-augmented-generation/) |
| 3 | Run the sample frontend and test requests in Postman. Use SAM to build the Lambda and API Gateway backend, test ride-time and photo-processing features, then clean up. | 01/12/2026 | 01/12/2026 | [Lab 26 — Frontend and API Gateway](https://000135.awsfcaj.com/en/1-front-end-deployment/)<br>[Lab 27 — AWS SAM](https://000066.awsfcaj.com/vi/1-introduce/) |
| 4 | At Immersion Day, prepare and export a dataset with SageMaker Data Wrangler. Work through training, tuning, deployment and evaluation for XGBoost. | 02/12/2026 | 02/12/2026 |  |
| 5 | Build test cases from the collected documents and compare answers with retrieved passages. Record cases where retrieval misses evidence or brings back unrelated context. | 03/12/2026 | 03/12/2026 | [AWS RAG overview](https://aws.amazon.com/what-is/retrieval-augmented-generation/)<br>[RAG paper](https://arxiv.org/pdf/2005.11401) |
| 6 | Review AWS Toolkit installation and authentication in VS Code, then identify coding tasks supported by Amazon Q and the lab's CodeWhisperer material. | 04/12/2026 | 04/12/2026 | [Lab 29 — AWS Toolkit](https://000087.awsfcaj.com/vi/1-introduce/) |
| 7 | Review the test cases and distinguish retrieval quality, answer generation and SageMaker model evaluation. | 05/12/2026 | 05/12/2026 | [AWS RAG overview](https://aws.amazon.com/what-is/retrieval-augmented-generation/) |

## Expected outcomes

Expected outputs include a RAG flow whose sources can be checked, a tested SAM stack and notes on XGBoost evaluation and VS Code tooling.
