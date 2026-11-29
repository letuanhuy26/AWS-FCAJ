---
title: "CDK Infrastructure and Data"
weight: 3
chapter: false
pre: " <b> 5.3 </b> "
---

## Objective

Inspect the infrastructure definitions before deployment. CDK synthesizes CloudFormation templates, and CloudFormation manages the resources. LabelVoice defines trial and production stacks separately.

## 1. Inspect the files

| File | Inspect |
| --- | --- |
| `infra/cdk/bin/labelvoice.js` | Account, region, stack switches and production account checks |
| `infra/cdk/lib/labelvoice-trial-stack.js` | TrialData, TrialHandler, HTTP API and logs |
| `infra/cdk/lib/labelvoice-production-stack.js` | ProductionCache, three Lambdas, routes and quotas |
| `infra/cdk/test/production.test.js` | Template and handler permission checks |
| `scripts/aws_trial.sh` | ZIP, S3, change set, smoke and cleanup |

## 2. Compare environments

| Property | Trial | Production |
| --- | --- | --- |
| Stack | `LabelVoiceTrial` | `LabelVoiceProduction` |
| Functions | One `LabelVoiceTrialHandler` | Separate Site, Product and Speech |
| Product data | Synthetic fixture | Configured Open Food Facts |
| Table | TrialData, on-demand and TTL | ProductionCache, on-demand and TTL |
| Stack deletion | Table and logs use `DESTROY` | Table and logs use `RETAIN` |
| Protection | Short-lived trial | Table deletion and stack termination protection |
| Code | Script-created temporary S3 ZIP | CDK-published asset |
| Lifetime | Cleanup at script exit | Operated until deliberately retired |

## 3. Inspect a synthesized template

From the repository root in Git Bash, run the installed CDK tests.

```bash
(cd infra/cdk && npm test)
```

Use illustrative values to synthesize a trial template for inspection.

```bash
(
  export CDK_DEFAULT_ACCOUNT=111111111111
  export LV_AWS_REGION=ap-southeast-1
  export LV_BUILD_TRIAL_STACK=true
  export LV_BUILD_PRODUCTION_STACK=false
  export LV_LAMBDA_ASSET_BUCKET=labelvoice-template-example
  export LV_LAMBDA_ASSET_KEY=labelvoice-trial-lambda.zip
  cd infra/cdk
  npx cdk synth LabelVoiceTrial --strict --quiet
)
```

Open `infra/cdk/cdk.out/LabelVoiceTrial.template.json`. These account and bucket values are for template inspection. The deployment script supplies actual values during the trial.

> **Image to add LV-04**  
> Capture the generated template showing Lambda, DynamoDB and API Gateway resource types. Suggested file `5-3-cdk-template.png`.

## 4. Inspect the deployed trial

During the phone session in section 5.5.1, open **CloudFormation → LabelVoiceTrial** and inspect **Resources**, **Outputs** and **Events**. Record the API URL, physical table name and temporary bucket. CloudFormation generates physical names from the CDK constructs.

Continue with [S3 packaging](5.3.1-Amazon-S3-Bucket/) and [DynamoDB and quotas](5.3.2-DynamoDB/).

[AWS CDK CLI reference](https://docs.aws.amazon.com/cdk/v2/guide/cli.html)
