---
title: "Proposal"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LabelVoice – Vietnamese Food Label Reader

## A mobile-first label reader with an AWS serverless backend

### 1. Executive Summary

Small print on food packaging can make ingredient lists and nutrition information difficult to read, especially for older adults and others who struggle with fine print. LabelVoice is an installable, mobile-first progressive web app (PWA) that presents label information in large text and reads it aloud in Vietnamese.

Users can scan or enter a barcode to look up a product in Open Food Facts, or photograph the label to recognize text directly on their device. When the lookup returns incomplete data or no match, users can still read the packaging itself and review or correct the recognized text. LabelVoice shows the source and evidence status of each field, including missing data, conflicting records, and unverified text recognized from a photo. Combining the two ways to read a label reduces dependence on the coverage of a single product database.

Amazon API Gateway and AWS Lambda serve the app, handle product lookups, and support optional cloud speech. Amazon DynamoDB caches results and tracks request quotas. AWS IAM scopes execution permissions, Amazon CloudWatch collects logs, and AWS CDK and CloudFormation define and deploy the infrastructure. The serverless design can scale with traffic, while caching reduces calls to external services.

---

### 2. Problem and Solution

#### The Problem

Ingredients, nutrition information, and warnings are often printed in small text or on curved, reflective packaging. A barcode lookup can make the information easier to find, but the online record may omit fields or differ from the package in front of the user. Users need to see where each piece of information came from and when to check the label again.

#### The Solution

1. **Look up a barcode.** Users can scan with the camera or enter a code manually. When Open Food Facts is enabled, the app shows available fields such as ingredients, nutrition, and allergen information recorded on the label.
2. **Read the package itself.** When a lookup is incomplete, users can capture or select a photo, crop to the relevant area, and review or correct the Vietnamese OCR output. The device processes the photo locally. The app marks the recognized text as unverified and keeps it separate from the source record.
3. **Check the source and listen.** The reader defaults to large text and slow speech. It highlights missing or conflicting data, and users can listen to individual fields and adjust playback speed.

The app supports side-by-side comparison with sources for each field, a local history of recent barcodes that the user can enable, and export of the displayed information as a text summary. Users can also search for personal watch phrases in available label text. A match is a text match. Users should check the physical label when a field is missing, uncertain or conflicting, especially for allergens and traces. The PWA is the current delivery scope. [PWA feature scope](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)

#### Benefits and Evaluation

- **Accessibility.** Large text and Vietnamese speech help users find and read key label information independently. Evaluate task completion, time on task, and assistance needed in user sessions.
- **Coverage when online records are incomplete.** Measure how often barcode lookup returns a matching product and how often users can recover the information they need from a label photo.
- **Clarity of information.** Check whether users can identify the source of a field and recognize unverified or conflicting data. Measure lookup latency and OCR time separately on test devices.

---

### 3. Solution Architecture

LabelVoice splits processing between the browser and a serverless backend. The diagram shows the production design, isolated trial and local development setup. Spoonacular is used for recipes in local development.

![LabelVoice architecture](/images/2-Proposal/labelvoice-architecture.jpg)

#### AWS Services Used

| Service | Function |
| --- | --- |
| Amazon API Gateway | Provides a public HTTP API over HTTPS, routes web and API requests to Lambda, and applies request throttling in production and trial. |
| AWS Lambda | Runs Site for the PWA and health checks, Product for barcode lookup, and Speech for cloud speech in production. The trial uses one Lambda with synthetic data. |
| Amazon DynamoDB | Stores cached lookup results, quota counters and short-lived GTIN locks in on-demand tables. TTL expires temporary records. |
| AWS Identity and Access Management (IAM) | Defines Lambda execution roles and scopes permissions for logs, DynamoDB and the optional speech secret as needed. |
| Amazon CloudWatch | Collects API access logs and Lambda logs in CloudWatch Logs for monitoring and troubleshooting. |
| Amazon Simple Storage Service (Amazon S3) | Stores deployment packages in the CDK bootstrap bucket for production and stages the trial Lambda ZIP in a temporary bucket. |
| AWS CloudFormation | Deploys and manages the production and trial stacks generated by AWS CDK. |
| AWS Secrets Manager (optional) | Provides the existing server-side Google Cloud Text-to-Speech API key to the Speech Lambda when a secret ARN is configured. |
| Amazon Route 53 (AGREEME reference) | Manages DNS records and routes traffic for domain names. |
| Amazon Cognito (AGREEME reference) | Handles user sign-in and identity management. |
| AWS Amplify (AGREEME reference) | Builds, deploys and hosts web applications through Amplify Hosting. |
| Amazon Bedrock (AGREEME reference) | Provides managed access to foundation models for generative AI. |

AWS CDK defines the LabelVoice infrastructure. The four rows marked **AGREEME reference** correspond to the reference cost table in Section 6. [LabelVoice AWS service inventory](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)

#### Component Design

- **Browser.** The PWA decodes barcodes using BarcodeDetector or ZXing and recognizes Vietnamese text with Tesseract.js. The service worker caches the app shell and previously loaded OCR assets for offline reuse. Product lookup needs a network connection. Camera frames and label photos stay in the browser. Optional barcode history stores only the code and timestamp in browser storage.
- **API and data.** API Gateway HTTP API routes web assets and health checks to Site, GTIN lookups to Product and audio requests to Speech. The Product Lambda checks the DynamoDB cache before calling Open Food Facts. The same on-demand table stores positive and negative cache records, quota counters and short-lived locks. The code defaults to 100 product lookups per day and sets separate upstream quotas of 10 per minute and 25 per day. The API is public and requires no user account.
- **Speech.** A Vietnamese device voice is used when cloud speech is disabled and for direct playback of the photo transcript. With cloud speech configured, the product-result reading flow can send text through `POST /v1/speech` to Google Cloud Text-to-Speech. The Speech Lambda checks quotas before reading the API key from Secrets Manager. Check the disclosure on each reading path, including when a photo leads to a product lookup.
- **Access and monitoring.** IAM assigns a separate role to each Lambda function. CloudWatch collects API and Lambda logs with 14-day production retention. The health route reports the handler's mode, version and speech configuration. Check the external providers separately.
- **Deployment.** AWS CDK defines separate CloudFormation stacks for production and the temporary trial. The trial serves synthetic data and stages its Lambda ZIP in a temporary S3 bucket. Production publishes its code assets via CDK bootstrap. The repository defines the stacks, and the production deployment status needs confirmation in the target AWS account. [Production stack](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-production-stack.js)

---

### 4. Technical Implementation

#### Implementation Workstreams

- **On-device reading.** Build the PWA around barcode scanning and reading text from a photo. Keep manual barcode entry available when the user denies camera permission or scanning fails.
- **Lookup and evidence display.** Validate GTINs, integrate Open Food Facts, cache results, and display source and evidence state per field. Show declared allergens and possible traces separately when the source supplies both.
- **OCR and speech.** Let users select a text region, review recognition output, read individual fields aloud, and adjust playback speed. Verify fallback to the device voice when cloud speech is unavailable.
- **Infrastructure and testing.** Check CDK configuration, API routing, IAM permissions, and quotas. Use synthetic data for trial checks, then validate the camera, OCR, Vietnamese voice, and PWA installation on physical phones.

#### Technical Requirements

- Use HTTPS for phone trials. Verify camera permissions, PWA installation, and Vietnamese voice availability on the target browsers.
- For production, verify the AWS account and region, the official Open Food Facts endpoint, a real contact address for the provider's User-Agent, required attribution and data-use terms. Record the provider review before deploying the production stack. [Open Food Facts API](https://openfoodfacts.github.io/openfoodfacts-server/api/)
- Store the optional Google Cloud Text-to-Speech key in the existing Secrets Manager secret and grant access only to the Speech role. Confirm that the disclosure appears before each reading action that can send text and that the device fallback works when available.

#### Evidence and pilot acceptance

The repository records local backend, CDK and browser checks. The remaining acceptance work includes testing on physical phones, checking whether participants can read labels independently, validating provider behavior and collecting the billing inputs in Section 6. Use an HTTPS trial with synthetic data for initial device checks. [Local test audit](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/FEATURE_TEST_AUDIT.md) · [Phone and product validation plan](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)

| Acceptance item | Evidence to record |
| --- | --- |
| Barcode and fallback | On each target phone, test camera permission, manual entry, a known barcode, a missing record and an interrupted connection. Record device, browser, task completion and errors. |
| OCR and accessibility | Compare recognized text with clear and difficult physical labels. Test first download and cached offline OCR, large text, keyboard or assistive navigation, and Vietnamese speech controls. Record latency, corrections and assistance needed. |
| Data and operating readiness | Verify source labels, handling of unknown or conflicting fields, opt-in local storage, speech disclosure and quotas. Record pilot resource use, cleanup evidence and decisions before approving longer operation. |

---

### 5. Planned Timeline and Milestones

The proposed **12-week** schedule has six phases. Close each phase after checking the corresponding implementation or validation evidence.

| Period | Milestone |
| --- | --- |
| Weeks 1–2 | Define the target users, core label-reading flow, and accessibility evaluation criteria. |
| Weeks 3–4 | Build the PWA and implement manual and camera-based barcode lookup. |
| Weeks 5–6 | Integrate Open Food Facts and display the source and evidence state of individual fields. |
| Weeks 7–8 | Complete the label-photo flow, OCR review, speech playback, and options for incomplete lookups. |
| Weeks 9–10 | Check the AWS trial stack with synthetic data, including routing, caching, quotas, and logging. |
| Weeks 11–12 | Validate on physical phones and with target users, review production prerequisites, and hand over operating instructions. |

Record the actual trial dates and monitoring period at pilot kickoff.

---

### 6. Budget Estimation

#### Infrastructure Costs (per month)

The table below shows the reference estimate for the earlier AGREEME project. See **Unit prices and calculation details** below for the LabelVoice estimate.

| Service | Monthly Cost (USD) | 12-Month Cost (USD) |
| --- | ---: | ---: |
| Amazon S3 | $1.80 | $21.60 |
| Amazon API Gateway | $0.05 | $0.60 |
| Amazon DynamoDB | $4.02 | $48.24 |
| AWS Secrets Manager | $1.08 | $12.96 |
| Amazon Route 53 | $2.04 | $24.48 |
| Amazon Cognito | $1.00 | $12.00 |
| AWS Amplify | $16.25 | $195.00 |
| Amazon CloudWatch | $0.53 | $6.36 |
| Amazon Bedrock | $1.13 | $13.56 |
| Amazon Lambda | $0.01 | $0.12 |
| **Total** | **$27.91/month** | **$334.92/12 months** |

[AGREEME estimate in AWS Pricing Calculator](https://calculator.aws/#/estimate?id=6af211cf355aa8c5fdea086c5c93f422e7345f19)

#### Cost Optimization Measures

- **On-device OCR and speech.** Run Tesseract OCR in the browser and use the device's speech synthesis when available. Price the optional Google Cloud voice separately.
- **Caching.** Cache product hits and misses in DynamoDB to reduce repeat provider calls. Cache the PWA shell and downloaded OCR assets with the service worker to reduce repeat transfers.
- **Usage limits.** Use on-demand DynamoDB, ARM64 Lambda, API throttling, reserved concurrency and application quotas to manage demand during the pilot.
- **Log retention and trial cleanup.** Retain production logs for 14 days. Confirm that the temporary trial stack and S3 artifacts are removed after phone testing.

#### Budget Control

- **Monitoring.** Assign a billing owner. Configure actual and forecast alerts in AWS Budgets, and review usage in Cost Explorer or a billing export. Review Google Cloud billing if cloud speech is enabled. [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- **Approval.** Use pilot measurements to forecast low, expected and peak usage. Add AWS production and trial charges, verify account allowances, credits and applicable support and taxes, then add Google Cloud and approved delivery costs to calculate the project total.

<details>
<summary>Unit prices and calculation details</summary>

The public rates below are in USD for **Asia Pacific (Singapore), `ap-southeast-1`**, the CDK default region, checked on **29 November 2026**. [AWS Pricing Calculator](https://calculator.aws/)

##### Production costs

| Cost item | Public unit rate in Singapore | What to size or measure |
| --- | --- | --- |
| API Gateway HTTP API | $1.25 per million billable request units in the first tier | Count page, static asset, health, product and speech traffic. Use billed request units for pricing and track response bytes separately for egress. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonApiGateway/current/ap-southeast-1/index.json) |
| AWS Lambda ARM64 | $0.20 per million invocations and $0.0000133334 per GB-second in the first compute tier | Site, Product and Speech each use 256 MiB. Multiply each function's invocation count by its average billed duration in seconds and 0.25 GB, then sum the GB-seconds. Reserved concurrency limits simultaneous executions. The stack specifies no provisioned concurrency. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/ap-southeast-1/index.json) |
| DynamoDB Standard on demand | $0.1425 per million read request units (RRU), $0.71 per million write request units (WRU), $0.285 per GB-month at the paid storage tier | Size the product and negative caches, lookup and speech quota counters, and GTIN locks. Reads depend on item size and consistency. Writes include counter updates, locks and cache writes, so measure consumed units for cache hits, misses, throttles and conditional failures. Confirm eligibility for the published storage allowance at the account level. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonDynamoDB/current/ap-southeast-1/index.json) |
| CloudWatch Logs | $0.70 per GB for standard ingestion at the applicable first-tier rates, $0.03 per GB-month for log storage | Track ingested bytes and stored GB-month across one API log group and three Lambda log groups. The production retention is 14 days. Add bytes scanned by Logs Insights at $0.007 per GB if used, and price any added alarms, custom metrics or dashboards. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/ap-southeast-1/index.json) |
| Internet data transfer out | $0.12 per GB in the first paid Singapore tier after the applicable shared allowance | Measure cold and cached visits separately. The Site Lambda returns the PWA, OCR engine and Vietnamese model through API Gateway. Also count JSON and optional MP3 responses. Use transferred bytes and verify the remaining account allowance before calculating billable GB. [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/#Additional_Charges) · [AWS data transfer price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/ap-southeast-1/index.json) |
| S3 deployment assets | Standard storage starts at $0.025 per GB-month. PUT/COPY/POST/LIST are $0.005 per 1,000 and GET and most other requests are $0.0004 per 1,000. | In production, include CDK bootstrap and asset publishing, package uploads/downloads and retained ZIP versions. Allocate a share if the bootstrap bucket is shared. Photos are processed in the browser. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/ap-southeast-1/index.json) · [CDK bootstrapping](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html) |
| IAM, AWS CDK and CloudFormation | No separate service fee for the execution roles, CDK tooling or CloudFormation's use of native AWS resource types in these stacks | Carry the cost of the resources created and the deployment assets in their own rows. [IAM pricing FAQ](https://aws.amazon.com/iam/faqs/) · [CloudFormation pricing](https://aws.amazon.com/cloudformation/pricing/) |

**Reproducible partial estimate.** Reuse the repository's illustrative inputs of 100,000 monthly requests and 250 ms of average billed Lambda duration. Treat those requests as 100,000 billable HTTP API units and assume one Lambda invocation each for this example. At the current 256 MiB setting, that gives 6,250 GB-seconds. API Gateway request charges are $0.125, Lambda requests are $0.020, and Lambda execution is about $0.0833. Together they are **about $0.23 per month or $0.69 for three identical months** before allowances, credits and taxes. This subtotal prices the request and compute meters only. Measure DynamoDB, CloudWatch, transfer and deployment assets before totaling production. The repository's earlier 128 MiB scenario predates the split production stack. [Scenario inputs](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/finops/ASSUMPTIONS.md)

In a local run of the Site handler with gzip enabled, the OCR engine and Vietnamese model returned 2,204,518 bytes combined. At the first paid transfer tier, 1,000 such downloads would cost about $0.25 for those two response bodies. Use pilot network measurements for the complete page, repeated visits and audio.

##### Optional voice and the temporary trial

| Cost item | Rate and calculation basis |
| --- | --- |
| AWS Secrets Manager | With cloud voice enabled, allocate $0.40 per secret-month and $0.05 per 10,000 API calls. The production Speech handler reads the existing secret after admitting a request under the speech quotas. Count the actual secret API calls and include the attributable storage time even when an active secret is idle. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSSecretsManager/current/ap-southeast-1/index.json) |
| Google Cloud Text-to-Speech | The adapter selects `vi-VN-Neural2-A`. Price the characters sent to Google at $16 per million billable characters at the published Neural2 rate. Verify any Google allowance separately. The code limits speech to 5 attempts per minute, 100 per UTC day, and 4,500 UTF-8 bytes per request. These controls count requests and bytes. Google bills characters. Include speech Lambda, quota writes, secret reads and audio egress in the AWS rows. [Google pricing](https://cloud.google.com/text-to-speech/pricing) · [Speech adapter](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice/google_tts.py) |
| Temporary HTTPS trial | Estimate per run using HTTP requests, one 128 MiB ARM64 Lambda, DynamoDB on demand, API and Lambda logs, egress, and S3 storage and requests for the temporary ZIP. Trial retention is 3 days for API logs and 7 days for Lambda logs. The interactive phone test has a 30-minute automatic cleanup trigger. Include setup and cleanup time and verify that the stack, ZIP and bucket have been removed after the run. [Trial stack](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-trial-stack.js) · [Trial script](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh) |

Budget the delivery of PWA and OCR assets in the AWS rows. Check Open Food Facts usage terms, attribution and usage limits before production. Record device loan or purchase costs, network costs and any approved participant expenses in the delivery budget. Use measured monthly traffic for longer-term forecasts.

</details>

---

### 7. Risk Assessment

| Risk | Mitigation |
| --- | --- |
| Blur, glare, or curved packaging causes OCR errors. | Let users recrop, retake the photo, or edit the text. Keep OCR output marked as unverified. |
| Open Food Facts has missing information or differs from the physical label. | Show source and evidence state per field. Identify missing or conflicting data and let users read the physical label from a photo. |
| The browser denies camera access or lacks a Vietnamese voice. | Keep manual entry and large text available. Verify the camera and voice on physical devices and offer cloud speech when configured. |
| External providers are slow, unavailable, or rate-limited. | Use caching, request limits, and CloudWatch logs. Offer the label-photo flow when lookup is unavailable. |
| Cloud speech sends text to an external provider. | Process the photo on the device, disclose the transfer at playback, and send only the text to be read. Keep the provider key on the server. |
| Traffic spikes, repeated asset downloads or voice usage increase costs. | Review usage by route and provider, monitor billed units, retain request throttling and quotas, and assign an operator to review alerts and disable optional speech when needed. |
| Device support or label coverage limits rollout. | Test named Android and iOS devices with real packaging and target users. Record completion, errors and assistance before making accessibility or coverage claims. |

---

### 8. Expected Outcomes

- **User outcome.** The pilot evaluates whether older adults and others who struggle with small print can look up and read label details independently, listen in Vietnamese and tell when to check the package.
- **Technical outcome.** The PWA supports barcode lookup and Vietnamese OCR, with a path to read the label when online data is incomplete. CDK defines separate AWS production and trial configurations with scoped permissions, request quotas, and logging.
- **Validation outcome.** Physical-phone and user trials capture task completion, OCR quality, and speech intelligibility before assessing rollout readiness.

#### Technical References

- [LabelVoice source code and deployment guide](https://github.com/nhanhqq/LabelVoice)
- [PWA feature scope](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)
- [AWS service inventory and architecture roles](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)
- [Phone and product validation plan](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)

Repository references require access to the LabelVoice repository.
