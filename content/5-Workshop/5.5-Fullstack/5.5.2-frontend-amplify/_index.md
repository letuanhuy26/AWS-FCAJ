---
title: "Deploy Production and the PWA"
weight: 2
chapter: false
pre: " <b> 5.5.2 </b> "
---

## 1. Review the production design

The production PWA is served by Site Lambda through API Gateway on the API's origin. CDK packages `backend/src/labelvoice/web/` with the Lambda source and defines three separate functions plus the protected cache table.

Prepare the target deployment profile, region, real OFF contact email and provider-use review. Cloud speech can remain disabled for the first run.

## 2. Configure the target and provider

From the repository root in Git Bash.

```bash
export AWS_PROFILE=labelvoice-production
export LV_AWS_REGION=ap-southeast-1
aws sts get-caller-identity --profile "$AWS_PROFILE"
read -r -p "Expected 12-digit production account ID: " LABELVOICE_EXPECTED_AWS_ACCOUNT
export LABELVOICE_EXPECTED_AWS_ACCOUNT
export CDK_DEFAULT_ACCOUNT="$(aws sts get-caller-identity --profile "$AWS_PROFILE" --query Account --output text)"
export CDK_DEFAULT_REGION="$LV_AWS_REGION"
export LV_BUILD_TRIAL_STACK=false
export LV_BUILD_PRODUCTION_STACK=true
export LABELVOICE_OFF_ENABLED=true
read -r -p "Real project contact email: " LABELVOICE_OFF_CONTACT_EMAIL
export LABELVOICE_OFF_CONTACT_EMAIL
export LABELVOICE_OFF_BASE_URL=https://world.openfoodfacts.org
```

Compare the reported account with the intended destination. The repository checks the credential account, CDK account and expected account.

After reviewing OFF usage and attribution, set the repository's operator confirmation. Add the optional speech secret ARN from section 5.4.3 before synthesis if needed.

```bash
export LABELVOICE_OFF_PRODUCTION_APPROVED=true
```

## 3. Synthesize, inspect and deploy

```bash
(
  cd infra/cdk
  npm ci
  npm test
  npx cdk synth LabelVoiceProduction --strict
  npx cdk bootstrap "aws://$CDK_DEFAULT_ACCOUNT/$LV_AWS_REGION" --profile "$AWS_PROFILE"
  npx cdk diff LabelVoiceProduction --profile "$AWS_PROFILE"
  npx cdk deploy LabelVoiceProduction --profile "$AWS_PROFILE"
)
```

Read the diff before approving deployment, especially IAM changes and table replacement. Bootstrap prepares CDK asset publication resources in the account and region. Production resources persist after the command exits.

> **Image to add LV-18**  
> Capture CDK diff, CloudFormation completion and production Outputs. Suggested file `5-5-production-stack.png`.

## 4. Verify the endpoint

In the same Git Bash terminal.

```bash
LV_PRODUCTION_URL=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceProduction --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='ProductionWebsiteUrl'].OutputValue | [0]" --output text)
echo "$LV_PRODUCTION_URL"
curl -i "$LV_PRODUCTION_URL/v1/health"
curl --silent --show-error --dump-header - --output /dev/null "$LV_PRODUCTION_URL/"
```

Expect health mode `aws-production` and a speech flag matching configuration. Open the site and look up a barcode from a real package. Check the source and returned information, then inspect same-origin asset/API requests.

Read one field. Check device speech when cloud speech is disabled, or the speech request and Lambda logs when enabled. Apply section 5.4 recovery steps for 202, 429 and 503.

## 5. Install the PWA

On supported Android browsers use **Install app** or **Add to Home screen**. On iPhone, open Safari and choose **Share → Add to Home Screen**.

After loading assets, reopen the app and test cached UI/OCR plus the offline-lookup feedback. Product, health and speech requests use the network. Follow section 5.5.3 for the validation tasks.

> **Image to add LV-19**  
> Capture installation, the home-screen icon and standalone app window. Suggested file `5-5-pwa-install.png`.

## 6. Update a version

Commit changes, rerun tests, synthesize, inspect diff and deploy the same stack. Check new assets in Network and reload after service-worker update. Record commit and update time.

**Checkpoint** is a production URL, correct three-function routing and permissions, source-bearing lookup, configured speech and PWA results.

[Repository production guide](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/README.md)
