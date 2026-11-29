---
title: "When the backend does not need to do everything immediately: Amazon SQS and AWS Lambda"
menuTitle: "SQS and Lambda"
description: "Design an asynchronous backend with Amazon SQS and AWS Lambda, including retries, dead-letter queues, partial batch responses, and monitoring."
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Imagine building an application where users upload images and an AI service analyzes their contents.

If the backend waits for the entire analysis to finish before responding, the user's waiting time depends directly on the AI model's processing speed. As traffic increases, the backend may also become overloaded.

This problem led me to explore a common AWS design: combining Amazon Simple Queue Service (SQS) with AWS Lambda for asynchronous processing.

## 1. Why does the system need a queue?

Amazon SQS is a managed message queue service that lets application components communicate without having to process work at the same time.

Instead of immediately performing a task, the backend can put information about it into a queue and acknowledge that the request has been accepted.

SQS offers two main queue types:

- **Standard Queue:** Suitable for high-throughput systems that do not require strict message ordering.
- **FIFO Queue:** Suitable for workflows that require ordered processing within each message group and support for deduplicating message submissions.

What I find useful is that a queue does not make an individual AI task run faster. It helps the system manage its workload when request volumes spike.

## 2. Designing an architecture with SQS and Lambda

Suppose the system needs to analyze an image after the user has successfully uploaded it.

The workflow can be designed as follows:

1. The user submits an image analysis request through Amazon API Gateway.
2. A producer Lambda receives the request, creates a Job ID, stores its initial status in Amazon DynamoDB, and sends a message containing the Job ID and the image's Amazon S3 location to SQS.
3. The API returns `HTTP 202 Accepted` with the Job ID.
4. A Lambda Event Source Mapping polls SQS and invokes a worker Lambda to process the messages.
5. The worker reads the image from Amazon S3, calls the AI service, and stores the result in Amazon DynamoDB.
6. The user checks the status and retrieves the result through a status API using the Job ID. The API must verify that the user is authorized to access that job.

If thousands of requests arrive at once, their messages can wait in the queue and be processed at a rate the system can support.

The component accepting requests and the component performing the work no longer need to wait directly for each other to finish.

{{< blog-figure src="images/3-Blog/3.1-Blog1/sqs-lambda-architecture.png" alt="A client submits a job through API Gateway and a producer Lambda to SQS. A worker reads an image from S3, calls AI, and stores the result in DynamoDB, with a dead-letter queue and a status API." caption="Figure 1. Asynchronous image processing with Amazon SQS, AWS Lambda, Amazon S3, and Amazon DynamoDB." >}}

## 3. What happens when Lambda processing fails?

This is the most important part to consider before using this architecture in a real system.

### Visibility Timeout

When Lambda receives a message, SQS temporarily hides it from other consumers for the visibility timeout. Lambda deletes the messages when the entire batch is processed successfully. If processing fails, messages can become visible again when that period ends.

AWS recommends setting the visibility timeout to at least six times the function timeout, plus the batching window if one is configured.

### Dead-Letter Queue (DLQ)

A message with invalid data may fail repeatedly. A redrive policy on the SQS source queue can move the message to a dead-letter queue after it exceeds the `maxReceiveCount` threshold. This is an SQS queue configuration, separate from the DLQ used for asynchronous Lambda invocations.

### Partial Batch Response

Lambda may receive multiple messages in one invocation. Retrying the entire batch when only one message fails wastes resources.

Enable `ReportBatchItemFailures` on the Event Source Mapping and have the worker return a `batchItemFailures` list containing the failed message IDs. With a FIFO queue, stop after the first failure and return both failed and unprocessed messages to preserve their ordering.

### Idempotency

The same message can be processed more than once. Worker logic must therefore ensure that repeating a task does not cause unwanted effects, such as duplicate records or charging a customer twice.

## 4. Metrics to monitor

When deploying this system, I would prioritize the following Amazon CloudWatch metrics:

- `ApproximateNumberOfMessagesVisible`: Messages waiting to be processed.
- `ApproximateAgeOfOldestMessage`: The age of the oldest unprocessed message.
- **Lambda Errors:** Function invocations that result in errors.
- **Lambda Throttles:** Invocation requests that are throttled.

Worker concurrency can also be limited to avoid opening too many connections to a database or AI service at once.

## 5. Conclusion

SQS and Lambda are worth considering for image processing, email delivery, report generation, and background AI tasks.

My main takeaway is that every request does not need an immediate final result. Separating request acceptance from task processing can make a backend more stable, flexible, and easier to scale.

## References

- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Creating and configuring an SQS event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)
- [Handling errors and partial batch responses](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)
- [Configuring scaling behavior for SQS event source mappings](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html)
