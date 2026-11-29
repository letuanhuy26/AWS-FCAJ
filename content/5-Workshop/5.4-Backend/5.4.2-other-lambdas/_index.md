---
title: "Label Photo OCR and Speech"
weight: 2
chapter: false
pre: " <b> 5.4.2 </b> "
---

## 1. Read a photo on the device

Open the local site and choose label-photo reading.

1. Select a clear Vietnamese label image. The current app checks file type and a 12 MiB size limit.
2. If it finds a barcode, confirm the digits before lookup.
3. Choose text mode and crop to ingredients or nutrition.
4. Start OCR and wait for Tesseract.js and the Vietnamese model.
5. Compare the transcript with the image and correct it before use.
6. Cancel an active recognition task and choose another image to check that stale output is discarded.

The first run loads OCR resources. Later runs can reuse cached assets. Device, image region and capture conditions affect recognition time.

> **Image to add LV-10**  
> Capture the original photo, selected region and editable unverified transcript. Suggested file `5-4-ocr-review.png`.

## 2. Review uncertain text

The current source places confidence 70+ into the editor. Confidence 35–69 is available as an optional uncertain draft. Very low results call for another region or photo. Confidence is the engine estimate, while package comparison remains part of the task.

Try a clear image and a curved or reflective label. Record time, recognition errors and corrections. Retain the unverified status when making a local view from the transcript.

## 3. Device speech

Keep `LABELVOICE_GOOGLE_TTS_ENABLED=false` for the local server. Read a summary or individual populated field, then test pause, resume, repeat, speed and stop.

Device playback uses the Web Speech API. The photo-transcript read button uses the device path. If no Vietnamese voice is available, check OS voice settings and try another device.

> **Image to add LV-11**  
> Capture playback controls, speed and the field being read. Suggested file `5-4-speech-controls.png`.

## 4. Optional local Google TTS

Local Google speech uses Application Default Credentials. Prepare a Google Cloud project with Text-to-Speech API and billing enabled. From the repository root in PowerShell.

```powershell
py -3 -m pip install -r backend/requirements-tts.txt
gcloud init
gcloud auth application-default login
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_GOOGLE_TTS_ENABLED = "true"
py -3 -m labelvoice.server
```

Stop the old server first. A playback action can issue `POST /v1/speech` and receive `audio/mpeg`. The player can fall back to device speech if cloud playback fails.

Production uses the Secrets Manager API-key configuration in section 5.4.3. Its limits are 4,500 UTF-8 bytes per text, 5 requests/minute and 100/day. Google requests can incur charges.

## 5. Verify photo handling

Clear the Network panel, select a photo and run OCR. Check that no image upload occurs. Product lookup sends a GTIN, while cloud speech sends the text being read.

## Checkpoint

Record results for two OCR images, device playback, and optional Google playback. Capture recovery feedback for the difficult image.

[Repository OCR and speech guide](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/backend/README.md)
