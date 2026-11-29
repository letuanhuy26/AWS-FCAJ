---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

This workshop takes LabelVoice from a local Python website to a temporary HTTPS deployment on AWS, then examines the production configuration. The mobile-first PWA helps older adults read food labels with large text and Vietnamese speech.

The instructions follow commit `ac13457658214a346d6437fe648685a0287fbfbb`. Run PowerShell blocks on Windows and Bash blocks in Git Bash from the LabelVoice repository root. Check the current directory with `pwd` after switching terminals.

## Learning outcomes

- Run the website and Python API at `http://127.0.0.1:8080/`.
- Scan or enter a barcode, read label photos with Tesseract.js, and listen to individual fields.
- Recognize source information, missing fields, and unverified OCR text.
- Inspect the three production Lambdas, DynamoDB cache, IAM roles, and CloudWatch logs.
- Run the HTTPS trial, check the PWA, and verify removal of temporary resources.

## Workshop route

| Section | Activity | Checkpoint |
| --- | --- | --- |
| [5.1 Overview](5.1-Workshop-overview/) | Users and processing flows | Explain device and AWS responsibilities |
| [5.2 Preparation and local run](5.2-Prerequiste/) | Tools, clone, Python server and API | Open the local site and synthetic record |
| [5.3 AWS infrastructure](5.3-Infrastructure/) | CDK, S3 package and DynamoDB | Identify resources for each environment |
| [5.4 Processing and integration](5.4-Backend/) | Lookup, OCR, speech, API and permissions | Exercise success and recovery paths |
| [5.5 Deployment and validation](5.5-Fullstack/) | Trial, physical phone and production | Record results for each environment |
| [5.6 Cleanup](5.6-Cleanup/) | Trial stack, S3 and retained resources | Verify cleanup in CLI and Console |

## Add screenshots

Each **Image to add** box gives an identifier, the expected capture, and a suggested filename. Save supplied images under `static/images/5-Workshop/labelvoice/` in the workshop website and replace the note with Markdown.

```markdown
![Description of the screenshot](/images/5-Workshop/labelvoice/5-2-local-home.png)
```

Capture the action and its visible result. For AWS Console images, include the service name and resource status. Mask API keys, tokens, and account details before publishing.

## Source material

- [LabelVoice repository](https://github.com/nhanhqq/LabelVoice)
- [Current PWA scope](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)
- [AWS service inventory](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)
