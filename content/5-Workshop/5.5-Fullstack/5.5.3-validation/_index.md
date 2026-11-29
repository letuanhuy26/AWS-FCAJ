---
title: "PWA and User Validation"
weight: 3
chapter: false
pre: " <b> 5.5.3 </b> "
---

## 1. Prepare the session

Use the production HTTPS URL or an active `phone` session. Keep trial work on fixtures and sample labels. For production, choose real packages for comparison. Record phone model, OS, browser, network, installation state and source commit.

Prepare a clear image, a curved/reflective label, and a barcode missing from the current data source. Agree with participants how to stop and what observations will be recorded.

## 2. Camera and manual entry

1. Open the HTTPS site, start scanning and allow camera access.
2. Scan the sample, verify digits and look up the product.
3. Close the camera, leave the tab or background the app, checking capture stops.
4. Revoke camera permission and inspect recovery feedback.
5. Enter the barcode manually and continue.

Record focus problems, recognition time and assistance.

## 3. OCR and speech

Run OCR on both images. Record selected region, duration, errors and corrections. Check whether the participant recognizes the unverified label.

Listen through the physical phone speaker, then pause, resume and repeat. Assess Vietnamese pronunciation, numbers, nutrition units and ingredient names. Try speed and large-text controls.

> **Image to add LV-20**  
> Capture phone OCR selection/review plus the device and timing record. Suggested file `5-5-device-ocr.png`.

## 4. PWA and offline

1. Load the website online and run OCR to fetch assets.
2. Install, close and reopen the PWA from the home screen.
3. Enable airplane mode and select the prepared image.
4. Check OCR using cached resources and the available device voice.
5. Try product lookup and inspect network-required feedback.
6. Restore the connection and repeat lookup.

On desktop, inspect **Application → Manifest**, **Service Workers** and **Cache Storage**. Record physical-phone outcomes by model.

> **Image to add LV-21**  
> Capture manifest/service worker and offline lookup feedback. Suggested file `5-5-pwa-offline.png`.

## 5. Additional tools

| Feature | Action | Verify |
| --- | --- | --- |
| Compare | Choose two records available in the environment | Values and per-field sources |
| Recent history | Opt in, look up, reload, clear | Browser storage and deletion |
| Watch phrases | Add a known phrase, search, remove | Text matches and missing-text state |
| TXT summary | Export a result | Displayed fields, units, sources and evidence |
| Keyboard | Tab, Shift+Tab and Enter on desktop | Visible focus and usable primary controls |

> **Image to add LV-22**  
> Capture comparison or exported TXT with sources/evidence. Suggested file `5-5-compare-export.png`.

## 6. Record actual results

| Task | Device | Completion | Duration | Assistance or errors |
| --- | --- | --- | --- | --- |
| Scan and look up | Enter model | Pass/fail | Seconds | Observations |
| Read a label after an incomplete lookup | Enter model | Pass/fail | Seconds | OCR errors |
| Listen to ingredients | Enter model | Pass/fail | Seconds | Voice quality |
| Recognize source/unverified status | Enter model | Pass/fail | Seconds | Feedback |
| Install and reopen PWA | Enter model | Pass/fail | Seconds | Errors |
| Offline and network recovery | Enter model | Pass/fail | Seconds | Feedback |

**Checkpoint** is device-specific task evidence, supplied screenshots, and an issue list for rollout review.

[Repository phone and participant plan](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)
