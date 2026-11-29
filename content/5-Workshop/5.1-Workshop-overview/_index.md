---
title: "Overview"
weight: 1
chapter: false
pre: " <b> 5.1 </b> "
---

## Users and purpose

LabelVoice helps older adults and people who struggle with small print on packaged food. It combines barcode lookup, photo OCR, and Vietnamese speech. Each field carries source and evidence information so the reader can check it against the package.

## Architecture

![LabelVoice architecture](/images/2-Proposal/labelvoice-architecture.jpg)

This diagram is shared with the Proposal. Its deployment definitions are in `infra/cdk/lib/labelvoice-production-stack.js` and `labelvoice-trial-stack.js`.

| Component | Responsibility |
| --- | --- |
| Browser PWA | Camera, barcode decoding, OCR, large text and speech controls |
| Amazon API Gateway | HTTP requests and Lambda routing |
| AWS Lambda | Web assets, product lookup and speech |
| Amazon DynamoDB | Product and negative cache, quota counters and GTIN locks |
| AWS IAM | Separate Lambda execution permissions |
| Amazon CloudWatch | API access and Lambda logs |
| CloudFormation and CDK | Infrastructure definition, synthesis and deployment |
| Amazon S3 | Temporary trial package and CDK deployment assets |
| Secrets Manager | Existing Google TTS secret when enabled |

## Three user flows

1. **Barcode lookup.** Scan or enter a GTIN. The API validates it, checks the cache and calls Open Food Facts when required. Results retain source, timestamp and field evidence.
2. **Label photo.** Select an image, crop the relevant area and review Tesseract.js output. Photos stay on the device. Recognized text remains marked unverified and can be edited.
3. **Speech.** Without cloud configuration, the browser uses an available Vietnamese device voice. Configured cloud playback goes through the speech Lambda to Google TTS. The photo-transcript read button uses the device path.

> **Image to add LV-01**  
> Capture the two primary actions, large text and read-aloud button on the LabelVoice home page. Suggested file `5-1-main-actions.png`.

## Environments

| Environment | Data and resources | Verification |
| --- | --- | --- |
| Local | Python server, synthetic fixture, optional OFF and RAM cache | Port 8080 and health API |
| AWS trial | One Lambda, HTTP API, DynamoDB, temporary S3 package | `trial` or `phone` script with fixture `000000000000` |
| AWS production | Three Lambdas, shared cache and quotas, explicitly configured OFF | CDK synth, diff, deploy and endpoint checks |

The trial uses synthetic data. Real-product lookup uses explicitly enabled local OFF or the configured production stack.

## Checkpoint

Explain where photos are processed, when text reaches a speech provider, and how missing or unverified data appears. Identify the running mode through `GET /v1/health`.

[Repository README and diagrams](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb)
