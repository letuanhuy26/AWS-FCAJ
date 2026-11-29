---
title: "API Gateway, IAM and Secrets"
weight: 3
chapter: false
pre: " <b> 5.4.3 </b> "
---

## 1. Production routing

Open `infra/cdk/lib/labelvoice-production-stack.js` and find `targets`. The HTTP API uses payload format 2.0 and an auto-deployed `$default` stage.

| Route | Function | Result |
| --- | --- | --- |
| `GET /` | Site | HTML |
| `GET /{proxy+}` | Site | Allowed CSS, JavaScript, OCR model and assets |
| `GET /v1/health` | Site | Handler status, version, mode and speech flag |
| `GET /v1/products/{gtin}` | Product | Product JSON or error |
| `POST /v1/speech` | Speech | MP3 or JSON error |

The public reader has an API throttle of 10 requests/second and burst 20. Reserved concurrency is Site 8, Product 2 and Speech 1. After production deployment, compare **API Gateway → LabelVoiceProduction → Routes** with the integrations. The trial routes to one shared handler.

> **Image to add LV-12**  
> Capture production route integrations, or label a trial route capture with its environment. Suggested file `5-4-api-routes.png`.

## 2. Execution permissions

| Role | Permissions |
| --- | --- |
| Site | Write its own log group |
| Product | Get/Put/Update/Delete cache items and write its logs |
| Speech | Update speech-quota keys, write its logs, and read the configured secret ARN |

Lambda resource permissions allow API Gateway invocation scoped to the source account and API ARN. Inspect **Lambda → Configuration → Permissions** for each execution role.

## 3. Optional production Google TTS secret

Prepare an appropriate Google Cloud project. In Secrets Manager in the target region, create or select a group-managed secret. Its **Plaintext** value contains the raw API key restricted to Google Cloud Text-to-Speech, using the default Secrets Manager encryption key as described in the repository.

Copy the ARN and enter it in the Git Bash production terminal.

```bash
read -r -p "Google TTS secret ARN: " LABELVOICE_GOOGLE_TTS_SECRET_ARN
export LABELVOICE_GOOGLE_TTS_SECRET_ARN
```

Synthesize, diff and redeploy using section 5.5.2. CDK references the existing secret. Speech Lambda reads `SecretString` on the server.

An empty ARN disables cloud speech. Health reports the configuration flag. A real playback request checks provider reachability.

> **Image to add LV-13**  
> Capture the secret name and masked ARN, plus the Speech role permission. Keep the key outside the image. Suggested file `5-4-speech-secret.png`.

## 4. Logs and diagnosis

Production retains four log groups for 14 days.

| Log group | Inspect |
| --- | --- |
| `/aws/apigateway/LabelVoiceProduction` | requestId, routeKey, status and responseLength |
| `/aws/lambda/LabelVoiceSiteHandler` | Web and health failures |
| `/aws/lambda/LabelVoiceProductionHandler` | Lookup, table and provider failures |
| `/aws/lambda/LabelVoiceSpeechHandler` | Speech and secret failures |

Use the production profile and region.

```bash
MSYS_NO_PATHCONV=1 aws logs tail /aws/lambda/LabelVoiceProductionHandler \
  --since 10m --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
MSYS_NO_PATHCONV=1 aws logs tail /aws/apigateway/LabelVoiceProduction \
  --since 10m --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

For secret access failures, check ARN and Speech role. For product 503, inspect `DATA_TABLE`, OFF configuration and the matching logs. For 429, inspect quota and `Retry-After`.

> **Image to add LV-14**  
> Capture access logs with a successful request and an error status. Suggested file `5-4-cloudwatch-logs.png`.

[Production API and role definitions](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-production-stack.js)
