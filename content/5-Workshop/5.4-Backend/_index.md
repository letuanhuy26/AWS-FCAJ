---
title: "Lookup, OCR and Speech"
weight: 4
chapter: false
pre: " <b> 5.4 </b> "
---

## Objective

Connect the user flow to the source files. LabelVoice uses Python server handlers and browser JavaScript. API Gateway routes requests to three production Lambdas.

| Production function | Python handler | Responsibility |
| --- | --- | --- |
| `LabelVoiceSiteHandler` | `labelvoice.aws_site_handler.handler` | Web assets, OCR libraries and health |
| `LabelVoiceProductionHandler` | `labelvoice.aws_product_handler.handler` | Lookup, cache and quotas |
| `LabelVoiceSpeechHandler` | `labelvoice.aws_speech_handler.handler` | Configured Google TTS |

## Practice sequence

1. [Lookup and evidence](5.4.1-ragsearch/) covers validation, OFF, missing data and conflicts.
2. [OCR and speech](5.4.2-other-lambdas/) covers photo selection, transcript review and audio controls.
3. [API, IAM and secrets](5.4.3-api-secrets/) connects routes, permissions and logs.

## Source map

| File | Inspect |
| --- | --- |
| `gtin.py` | Barcode format and check digit |
| `off.py`, `evidence.py` | Provider adapter and field evidence |
| `aws_web_handler.py` | Shared cache, quota and trial logic |
| `web/app.js`, `web/features.js` | UI, camera, OCR, comparison and export |
| `web/speech.js` | Device and cloud playback, error recovery |
| `google_tts.py` | Speech provider integration |
| `web/sw.js` | App-shell and OCR asset cache |

Use fixture `000000000000` for the default flow and AWS trial. Follow section 5.4.1 to enable real OFF data locally with a project contact email. Record environment and source in captured results.

> **Image to add LV-07**  
> Capture the three production functions after production deployment. For trial-only work, capture `LabelVoiceTrialHandler` and label the environment. Suggested file `5-4-lambda-functions.png`.

## Checkpoint

Complete a barcode lookup, photo-reading action and playback. Identify source and evidence state, then check invalid input, denied camera access and missing Vietnamese voice.

[Handler source directory](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice)
