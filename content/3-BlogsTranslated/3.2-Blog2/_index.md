---
title: "Uploading files directly to Amazon S3: How can we reduce backend load while keeping uploads secure?"
menuTitle: "S3 Presigned URL"
description: "Upload files directly to Amazon S3 with presigned URLs, reduce backend load, and control access without making the bucket public."
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

While learning about cloud architecture, I noticed something interesting: the backend does not have to receive all the data that users upload.

Consider an application that accepts images, videos, or PDF documents. In a traditional design, the frontend sends the file to the backend, which then forwards it to storage.

This approach is straightforward to implement. However, as file sizes and user numbers grow, the backend spends more resources simply relaying data.

Amazon S3 presigned URLs offer another way to approach this problem.

## 1. How does a presigned URL work?

A presigned URL is signed with AWS credentials and allows its holder to perform a specific Amazon S3 operation for a limited time.

The user does not need an AWS account or an AWS access key to upload a file.

The backend verifies the user's permissions, then generates a temporary upload URL using an AWS SDK.

The user can send the file directly to S3 with that URL while the bucket remains private.

## 2. Changing the upload workflow

A serverless architecture using presigned URLs can work as follows:

1. The user signs in and selects a file to upload.
2. The frontend sends a request to Amazon API Gateway with information such as the file name, type, and expected size.
3. AWS Lambda checks the user's access permissions, creates a unique object key, and generates a presigned URL using an AWS SDK.
4. The backend returns the signed URL to the frontend.
5. The frontend uses `HTTP PUT` to upload the file directly to Amazon S3.
6. Once the file is stored, an S3 Event Notification can invoke another Lambda to validate the file, process an image, or update database records.

The backend now handles authorization and coordination rather than relaying the entire file.

This also illustrates the separation between the control plane and the data plane in a cloud application.

{{< blog-figure src="images/3-Blog/3.2-Blog2/s3-presigned-url-architecture.png" alt="Traditional uploads pass file bytes through a backend. With a presigned URL, the browser obtains a signed URL from the backend and sends the file directly to a private S3 bucket with HTTP PUT." caption="Figure 2. Comparing uploads through a backend with direct uploads to Amazon S3 using a presigned URL." >}}

## 3. Are presigned URLs secure?

Presigned URLs avoid distributing AWS credentials to users, but they do not automatically make an application secure.

Here are the principles I would pay attention to:

- **Keep validity short:** Allow only enough time to complete the upload, for example five minutes for a small file. A URL can expire earlier if the credentials used to sign it are no longer valid.
- **Use unique object keys:** Combining a user ID with a UUID can reduce the risk of users overwriting each other's files.
- **Apply least privilege:** The Lambda IAM role should have access only to the bucket and prefixes it actually needs.
- **Keep the bucket private:** S3 Block Public Access does not need to be disabled to use presigned URLs.
- **Validate files after upload:** Do not fully trust the file name or `Content-Type` supplied by the frontend.

A presigned URL is not single-use by default. Anyone who holds it can continue using it until it expires.

To prevent overwrites, consider conditional writes using the `If-None-Match: *` header and an appropriate bucket policy. Include the header when signing the request and send it consistently during upload.

## 4. Common implementation issues

### CORS errors

When the frontend and S3 have different origins, the browser may block the upload request. Configure S3 CORS to allow the required origin, HTTP methods, and headers. CORS does not replace authentication or bucket access permissions.

### SignatureDoesNotMatch

This error can occur when the URL is modified or when signed headers do not match the actual request.

### Large files

For large videos or documents, presigned URLs can be combined with S3 Multipart Upload to split a file into parts and retry failed parts separately.

### Enforcing a size limit

If S3 must enforce a file size limit before accepting an upload, consider a presigned POST policy with a `content-length-range` condition. Checking only the size reported by the frontend is insufficient.

## 5. A perspective on architecture optimization

What I like about presigned URLs is not only their upload capability, but also the design approach behind them.

Instead of scaling the backend to receive ever more data, we can first look for work that does not need to pass through it.

For document management applications, e-commerce platforms, AI image processing, or video storage systems, this approach can reduce request-handling load while taking advantage of Amazon S3's scalability.

## References

- [Download and upload objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Uploading objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Conditional writes in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- [Configuring CORS for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enabling-cors-examples.html)
