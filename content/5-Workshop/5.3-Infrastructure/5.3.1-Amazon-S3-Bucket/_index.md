---
title: "Code Packaging and Temporary S3"
weight: 1
chapter: false
pre: " <b> 5.3.1 </b> "
---

## 1. S3 in the trial

Each run of `scripts/aws_trial.sh` creates a bucket named like `labelvoice-trial-ACCOUNT-SUFFIX`. It holds `labelvoice-trial-lambda.zip`, containing the Python `labelvoice/` package and web assets, including OCR libraries.

The archive layout must support `labelvoice.aws_web_handler.handler`. The script excludes Python bytecode and `__pycache__`.

## 2. Follow the packaging steps

Read `deploy_trial` in the script.

1. Resolve the account through STS and generate a unique bucket suffix.
2. Create the bucket in the selected region.
3. Enable all four Block Public Access settings and AES256 encryption.
4. ZIP `backend/src/labelvoice`.
5. Upload the package with server-side encryption.
6. Pass `LV_LAMBDA_ASSET_BUCKET` and `LV_LAMBDA_ASSET_KEY` to CDK.
7. Synthesize the trial, create its change set and deploy `Code.fromBucket`.

Run these steps through the script in section 5.5.1. Keep a `phone` session open while inspecting the bucket.

## 3. Inspect the live package

Find the exact bucket in S3 Console. Inspect **Permissions**, **Properties** and **Objects**. In a second Git Bash terminal, use the same profile and the printed bucket name.

```bash
read -r -p "Temporary bucket name: " LV_TRIAL_BUCKET
aws s3api get-public-access-block --bucket "$LV_TRIAL_BUCKET" --profile "$AWS_PROFILE"
aws s3api get-bucket-encryption --bucket "$LV_TRIAL_BUCKET" --profile "$AWS_PROFILE"
aws s3api head-object --bucket "$LV_TRIAL_BUCKET" \
  --key labelvoice-trial-lambda.zip --profile "$AWS_PROFILE"
```

Check nonzero content length and `ServerSideEncryption=AES256`. Record the bucket name for cleanup recovery.

> **Image to add LV-05**  
> Capture the ZIP object and Block Public Access settings. Suggested files `5-3-s3-package.png` and `5-3-s3-permissions.png`.

## 4. Package lifetime

Normal trial cleanup deletes the stack, ZIP object and temporary bucket. After an abrupt interruption, check both stack and bucket in section 5.6. The script's `destroy` action handles the stack only, so an old staging bucket needs a separate check.

Production uses `Code.fromAsset` and CDK bootstrap resources to publish its assets.

## Checkpoint and recovery

| Symptom | Check |
| --- | --- |
| Missing asset variables during synth | Use the trial script or the illustrative synth block in section 5.3 |
| Lambda cannot import its module | Confirm top-level `labelvoice/` and the handler name |
| Upload fails | STS identity, bucket region and S3 permissions |
| Bucket remains | Inspect cleanup output and remaining objects, then follow section 5.6 |

[Trial packaging source](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh)
