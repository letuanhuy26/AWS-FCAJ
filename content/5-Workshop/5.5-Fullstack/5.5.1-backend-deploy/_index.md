---
title: "Deploy the AWS Trial"
weight: 1
chapter: false
pre: " <b> 5.5.1 </b> "
---

## 1. Check prerequisites

Open Git Bash at the LabelVoice root. Install CDK dependencies as in section 5.2, then choose the trial profile and region.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
export LV_BUILD_TRIAL_STACK=true
export LV_BUILD_PRODUCTION_STACK=false
aws sts get-caller-identity --profile "$AWS_PROFILE"
node --version
jq --version
curl --version
```

On Windows, point to an installed Chromium-family browser using a Git Bash path. Adjust this Edge example to your installation.

```bash
export LV_BROWSER_BIN="$(cygpath -m '/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe')"
test -x "$LV_BROWSER_BIN" && echo "Browser path ready"
bash scripts/aws_trial.sh status
```

If Node is absent from Git Bash PATH, set `LV_NODE_DIR` to its binary directory. Inspect any existing `LabelVoiceTrial` before a new run. The script stops while that stack exists.

## 2. Run the automated smoke

```bash
bash scripts/aws_trial.sh trial
```

The script resolves the account, creates a private S3 code bucket, synthesizes the template, checks a CREATE change set against 18 allowed resources, deploys, seeds the fixture, runs HTTP and browser checks, and cleans up through an exit trap. Resources are billable while they exist.

| Check | Expected result |
| --- | --- |
| `/`, `/styles.css`, `/app.js` | HTTP 200 and expected asset markers |
| `/v1/health` | `mode=aws-synthetic-trial` |
| Fixture product | HTTP 200, `synthetic_fixture` |
| Product `123` | HTTP 400, `INVALID_GTIN` |
| Product `4006381333931` | HTTP 404, `LOCAL_DEMO_NOT_FOUND` |
| Home page headers | Expected Content-Security-Policy |
| Exit | Stack and temporary bucket deletion messages |

The script returns a failure code if checks or cleanup fail.

> **Image to add LV-16**  
> Capture PASS lines and cleanup results. Suggested file `5-5-trial-smoke.png`.

## 3. Keep a live endpoint for phone testing

Use an interactive terminal.

```bash
bash scripts/aws_trial.sh phone
```

After smoke checks, the script prints an HTTPS URL and waits. Open it on the phone for fixture lookup, camera, OCR and PWA installation. Inspect AWS resources and capture Console images during this session.

Enter, Ctrl+C or the 30-minute timeout starts cleanup. Keep the terminal open during testing. The trial disables OFF and Google TTS and uses synthetic data. Use a sample label for camera/OCR tasks.

> **Image to add LV-17**  
> Capture CloudFormation `CREATE_COMPLETE`, API output and the phone page. Suggested files `5-5-trial-outputs.png` and `5-5-phone-preview.png`.

## 4. Check from a second terminal

Select the same profile and region in a second Git Bash terminal.

```bash
LV_TRIAL_URL=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceTrial --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue | [0]" --output text)
curl -i "$LV_TRIAL_URL/v1/health"
curl -i "$LV_TRIAL_URL/v1/products/000000000000"
```

Return to the phone terminal, press Enter and verify both deletion messages.

## 5. Troubleshooting

| Symptom | Check |
| --- | --- |
| Missing browser, jq or Node | Correct PATH or `LV_BROWSER_BIN` |
| STS failure | Refresh the selected profile session |
| Change set fails allowlist | Compare source commit, script and generated template |
| Stack creation failure | Inspect FAILED resource events |
| Smoke failure | Read response bodies, Lambda logs and browser output |
| Cleanup unconfirmed | Complete section 5.6 before another run |

**Checkpoint** is recorded smoke and phone results, with temporary-resource deletion verified.

[Trial script source](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh)
