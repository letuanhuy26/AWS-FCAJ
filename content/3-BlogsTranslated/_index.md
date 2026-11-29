---
title: "Blogs Posted"
description: "Three articles on asynchronous processing with SQS and Lambda, direct uploads with S3 presigned URLs, and RAG with Amazon Bedrock."
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

These three articles document my exploration of application design on AWS: moving tasks out of the request path, uploading files directly to S3, and building a chatbot that uses private data. Each article includes an architecture diagram and links to AWS documentation for further reading.

## [Blog 1 · Amazon SQS and AWS Lambda]({{< relref "/3-BlogsTranslated/3.1-Blog1" >}})

When a backend does not need to finish every task immediately, Amazon SQS can buffer jobs for AWS Lambda to process in the background. This article follows an AI image analysis workflow from request acceptance and Job ID creation to result storage and status checks.

**Topics:** Standard/FIFO queues, visibility timeout, dead-letter queues, partial batch responses, idempotency, and CloudWatch monitoring.

## [Blog 2 · Amazon S3 Presigned URL]({{< relref "/3-BlogsTranslated/3.2-Blog2" >}})

Instead of passing every file through the backend, an application can issue a temporary URL for direct uploads to Amazon S3. This article explains the upload workflow and the controls needed to reduce backend load while keeping the bucket private.

**Topics:** Upload authorization, URL expiration, object keys, least privilege, conditional writes, CORS, and large files.

## [Blog 3 · RAG with Amazon Bedrock Knowledge Bases]({{< relref "/3-BlogsTranslated/3.3-Blog3" >}})

A chatbot can use enterprise documents as context rather than relying only on the model's existing knowledge. This article explains document ingestion, retrieval, and answer generation, along with the factors that influence RAG quality.

**Topics:** Chunking, embeddings, vector stores, Retrieve, RetrieveAndGenerate, metadata filtering, data synchronization, and answer evaluation.
