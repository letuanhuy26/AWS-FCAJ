---
title: "From enterprise documents to an AI chatbot: Building RAG with Amazon Bedrock Knowledge Bases"
menuTitle: "RAG with Amazon Bedrock"
description: "Understand RAG with Amazon Bedrock Knowledge Bases, from document ingestion and vector search to answer generation, citations, and evaluation."
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

A large language model can answer many questions. But what happens when we ask about an organization's internal procedures, a recently updated document, or a specialized dataset?

The model may not know the answer, rely on outdated knowledge, or produce information that sounds plausible but is incorrect.

This is one reason Retrieval-Augmented Generation (RAG) is worth exploring for generative AI applications.

In this article, I explore how Amazon Bedrock Knowledge Bases supports RAG and what to consider when building an AI chatbot that uses private data.

## 1. How does RAG differ from a conventional chatbot?

In a conventional LLM chatbot, the user's question is sent directly to the model to generate an answer.

RAG adds an information retrieval step before generation.

For example, when an employee asks about leave policies, the system finds relevant passages in HR documents and supplies them to the LLM as context for its answer.

Instead of retraining the model whenever documents change, we can update the data source and synchronize the knowledge base.

Amazon Bedrock Knowledge Bases helps manage document processing, embedding generation, indexing, and retrieval. This article illustrates an S3 data source with a vector store such as Amazon OpenSearch Serverless; it is one implementation, rather than a requirement for every RAG system.

## 2. What is inside a RAG architecture on AWS?

The architecture can be divided into two separate workflows.

### Workflow one: Data ingestion

1. PDF, TXT, or other supported documents are stored in Amazon S3.
2. Amazon Bedrock Knowledge Bases ingests them through a synchronization process.
3. The documents are parsed and split into smaller passages called chunks.
4. An embedding model converts each chunk into a vector representing its meaning.
5. The vectors and associated information are indexed in a vector store, such as Amazon OpenSearch Serverless.

### Workflow two: Retrieval and generation

1. A user submits a question through the chatbot interface.
2. The backend calls Amazon Bedrock Knowledge Bases.
3. The system retrieves relevant document chunks from the vector store.
4. The question and retrieved context are supplied to a foundation model.
5. The model generates an answer using the retrieved information, with source citations returned by an API that supports them.

These workflows do not have to run at the same time. Documents can be processed in advance, while retrieval happens when a user asks a question.

{{< blog-figure src="images/3-Blog/3.3-Blog3/bedrock-rag-architecture.png" alt="S3 documents are parsed, chunked, embedded, and indexed in a vector store. At query time, a knowledge base retrieves context and a foundation model produces an answer with source citations." caption="Figure 3. The two RAG workflows: document ingestion and indexing; context retrieval and answer generation." >}}

## 3. How do Retrieve and RetrieveAndGenerate differ?

Two useful APIs for this knowledge base workflow are `Retrieve` and `RetrieveAndGenerate`.

### Retrieve

This API returns relevant content found in the knowledge base. Developers can manage the next steps themselves, such as reranking, context processing, prompt design, or choosing a model for generation.

### RetrieveAndGenerate

This API combines retrieval and answer generation in one operation. It is useful when building a RAG application with fewer components to manage directly.

I would consider `Retrieve` for research projects or systems that need more control over the RAG pipeline. `RetrieveAndGenerate` is worth considering when the goal is to build a document question-answering application quickly.

## 4. What affects answer quality?

Adding documents to a knowledge base does not guarantee that a chatbot will answer correctly.

### Chunking strategy

Very small chunks can lose context. Very large chunks may introduce irrelevant information into the prompt.

### Embedding model

The embedding model's ability to represent meaning affects retrieval, particularly for Vietnamese documents or specialized terminology.

### Metadata filtering

Attributes such as document type, department, or update time can narrow the search scope. The backend must apply trusted authorization rules so that users cannot retrieve documents they are not permitted to access.

### Data synchronization

When documents in S3 change, synchronize the data source so that the knowledge base reflects the updated content.

Source citations do not guarantee that an answer is correct. The system still needs evaluation for retrieval relevance, answer accuracy, and faithfulness to its sources.

## 5. Cost and potential applications

RAG costs can come from several components: data storage, embedding generation, the vector store, and foundation model token usage.

For a small project, I would choose a suitable model, limit the amount of context, and monitor vector store costs instead of automatically selecting the most powerful configuration.

Potential applications include chatbots that help students find study materials, enterprise knowledge assistants, customer support systems, and research assistants.

## 6. Conclusion

Amazon Bedrock Knowledge Bases reduces the infrastructure work involved in building a RAG application on AWS.

However, the quality of an AI system depends on more than the strength of its LLM. Data organization, retrieval strategy, access control, and answer evaluation matter just as much.

A useful chatbot does not have to know everything. It needs to find the right information and answer based on what it finds.

## References

- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Retrieving information from a knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-retrieval.html)
- [Content chunking strategies](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-chunking.html)
- [Synchronizing data with a knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html)
- [Querying a knowledge base and generating responses](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve-generate.html)
