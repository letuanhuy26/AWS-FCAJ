---
title: "Deployment and Validation"
weight: 5
chapter: false
pre: " <b> 5.5 </b> "
---

## Choose a deployment run

Start with the trial to check HTTPS, APIs and packaged assets. Use `phone` mode for hands-on testing and Console screenshots. Production has separate provider and account checks.

| Flow | Main command | Lifetime |
| --- | --- | --- |
| Automated smoke | `bash scripts/aws_trial.sh trial` | Create, check and delete |
| Phone session | `bash scripts/aws_trial.sh phone` | Until Enter, Ctrl+C or 30 minutes |
| Production | `npx cdk deploy LabelVoiceProduction` | Persistent target-account deployment |

Follow [5.5.1 AWS Trial and Phone](5.5.1-backend-deploy/), [5.5.2 Production and PWA](5.5.2-frontend-amplify/), and [5.5.3 PWA and User Validation](5.5.3-validation/).

## Browser review runner

Tests live in `backend/tests/browser/`. The PowerShell runner expects the local server on port 8080 with OFF enabled, since some cases read real products. Configure the endpoint through section 5.4.1, then run from the repository root.

```powershell
& ./backend/tests/browser/run_reviews.ps1
```

The runner pins `@playwright/cli@0.1.24`, opens a browser for each review, and writes `.playwright-cli/review-report.json` and per-case logs. Read the prerequisites in `FEATURE_TEST_AUDIT.md` and retain current-run evidence.

## Manual validation matrix

| Area | Exercise | Record |
| --- | --- | --- |
| Input | Fixture, invalid and missing codes | Feedback, source and recovery |
| Camera | Allow, deny, close and leave page | Capture starts and stops correctly |
| OCR | Clear/difficult images, crop and cancel | Text, time and corrections |
| Speech | Play, pause, resume, repeat and speed | Physical-device pronunciation |
| Sources | Present, missing and conflicting fields | Field evidence labels |
| Extra tools | Compare, optional history, watch phrases, TXT export | Sources preserved and local data clearable |
| PWA | Install, reopen, cached OCR and offline | Online/offline behavior |
| AWS | Routes, table, quotas and logs | Environment and request evidence |

> **Image to add LV-15**  
> Capture the actual test report, commit and run time. Suggested file `5-5-test-report.png`.

## Handover record

Record commit, profile, region, environment, device and browser version. For each task, retain pass/fail, duration and observed errors. Use the repository's physical-phone and user-validation plan to add field results.

[Phone and product validation plan](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)
