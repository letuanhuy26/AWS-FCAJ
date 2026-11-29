---
title: "Cleanup and Verification"
weight: 6
chapter: false
pre: " <b> 5.6 </b> "
---

## 1. Finish the normal trial

The `trial` action cleans up after smoke checks. For `phone`, press Enter in the waiting terminal. Verify messages for deletion of `LabelVoiceTrial` and the temporary S3 bucket.

Record table and bucket names before ending if Console evidence is needed. Trial tables/logs use `DESTROY`; the script manages the staging bucket outside the stack.

## 2. Verify deletion

From the repository root in Git Bash, use the original profile and region.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
bash scripts/aws_trial.sh status
aws cloudformation describe-stacks --stack-name LabelVoiceTrial \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

After deletion, describe-stacks can report that the stack does not exist. The script's status action suppresses read errors, so use STS and the direct CLI call to investigate empty output.

Check S3 Console for the exact bucket and DynamoDB for the recorded trial table.

> **Image to add LV-23**  
> Capture cleanup output and Console results filtered by the trial resource names. Suggested file `5-6-trial-cleanup.png`.

## 3. Recover from interruption

Inspect the trial resources before cleanup.

```bash
aws sts get-caller-identity --profile "$AWS_PROFILE"
aws cloudformation describe-stack-resources --stack-name LabelVoiceTrial \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
bash scripts/aws_trial.sh destroy
```

The destroy action waits for stack deletion. For `DELETE_FAILED`, inspect Events and resolve permissions or dependencies before retrying.

Check the old staging bucket separately. Use its recorded exact name, inspect objects, then remove the trial ZIP and bucket.

```bash
read -r -p "Exact temporary trial bucket to remove: " LV_TRIAL_BUCKET
aws s3api list-objects-v2 --bucket "$LV_TRIAL_BUCKET" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws s3api delete-object --bucket "$LV_TRIAL_BUCKET" \
  --key labelvoice-trial-lambda.zip --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws s3api delete-bucket --bucket "$LV_TRIAL_BUCKET" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Confirm the bucket belongs to the trial using its name, contents and deployment notes. Investigate other objects before further deletion. Verify stack and bucket outcomes separately.

## 4. Retire production when required

Production enables stack termination protection and table deletion protection. Its table and logs use `RETAIN`. Save resource names, endpoint and required results before the project owner retires the environment.

Use the production profile and region from section 5.5.2.

```bash
aws cloudformation list-stack-resources --stack-name LabelVoiceProduction \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws cloudformation update-termination-protection --no-enable-termination-protection \
  --stack-name LabelVoiceProduction --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
(
  cd infra/cdk
  npx cdk destroy LabelVoiceProduction --profile "$AWS_PROFILE"
)
```

Keep the production synth environment from section 5.5.2 because CDK evaluates account/provider checks during startup. Read the selected stack before confirmation.

After deletion, retained cache and logs remain. For full retirement, select the exact table in DynamoDB Console, disable its deletion protection and delete after preserving required data. Remove the recorded LabelVoice log groups when retention is no longer needed.

The referenced secret has its own lifecycle. Check other consumers before scheduling deletion. CDK bootstrap can serve other stacks in the same account/region, so review ownership before removing its assets or resources.

Retained resources can continue to incur charges after stack deletion. [AWS DeletionPolicy reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)

> **Image to add LV-24**  
> For production retirement, capture stack status, retained/deleted resources and the final check. Suggested file `5-6-production-retained.png`.

## 5. Finish local work

Stop the local server with Ctrl+C. Clear optional history and watch phrases through the app. For a fresh PWA test, uninstall and clear site data through browser settings.

| Item | Completion evidence |
| --- | --- |
| Trial stack | Deleted, or a recorded cleanup issue |
| Trial bucket | Exact bucket checked and removed |
| Trial table/logs | Removed with the stack |
| Production | Continued operation or retirement recorded |
| Retained resources | Inventory and retention/deletion decision |
| Local/PWA | Server stopped and test storage managed |

Complete the workshop with recorded task results and a clear owner and lifecycle state for remaining resources.
