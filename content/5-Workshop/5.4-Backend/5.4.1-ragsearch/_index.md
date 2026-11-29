---
title: "Barcode Lookup and Evidence"
weight: 1
chapter: false
pre: " <b> 5.4.1 </b> "
---

## 1. Validate the input

Open the local site and try the following codes.

| Code | Purpose | Local result with OFF disabled |
| --- | --- | --- |
| `000000000000` | Synthetic fixture | Test product displayed |
| `123` | Invalid length | UI feedback and HTTP 400 |
| `4006381333931` | Valid checksum, outside the fixture | HTTP 404 `LOCAL_DEMO_NOT_FOUND` |

GTINs remain strings to preserve leading zeros. Bare numeric input supports EAN-8, UPC-A and EAN-13. The UPC-E helper requires symbology metadata to expand into UPC-A. Camera scanning uses BarcodeDetector with bundled ZXing fallback.

Deny camera permission and continue through manual input. Close the camera panel or leave the page to check that capture stops.

> **Image to add LV-08**  
> Capture a successful lookup and invalid-code feedback. Suggested file `5-4-lookup-validation.png`.

## 2. Enable local Open Food Facts

Stop the server with Ctrl+C. From the repository root in PowerShell, enter the real project contact.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_OFF_ENABLED = "true"
$env:LABELVOICE_OFF_CONTACT_EMAIL = Read-Host "Project contact email"
$env:LABELVOICE_OFF_BASE_URL = "https://world.openfoodfacts.net"
py -3 -m labelvoice.server
```

The `.net` staging host is the adapter default. For an intentional local check against the production catalogue, review provider usage and attribution requirements, set `LABELVOICE_OFF_BASE_URL` to `https://world.openfoodfacts.org`, and restart. The contact appears in the User-Agent.

Use the exact barcode on a package and check the returned name and variant. Switch to label-photo reading when a product or field is missing. Local cache and limits are held in RAM and reset on restart. AWS shares state through DynamoDB.

## 3. Inspect field evidence

In browser **Developer Tools → Network**, select the product request and open **Response**. Inspect `value`, `evidence_state`, `source_refs`, optional `observed_at`, and `warnings` within `fields`.

| State or warning | Meaning |
| --- | --- |
| `PRESENT` | A source supplies a value |
| `MAY_CONTAIN` | The source records a possible-trace warning |
| `UNKNOWN` | Evidence is missing |
| `CONFLICT` | Sources or package variants disagree |
| `OCR_UNVERIFIED` | Device-recognized text requires review |

Read declared allergens and possible traces separately. Missing fields retain their missing state. Conflicts retain alternative values for comparison with the package.

> **Image to add LV-09**  
> Capture an OFF source, a missing field and the matching JSON. If demonstrating a conflict through tests, label it as test data. Suggested file `5-4-source-evidence.png`.

## 4. AWS HTTP responses

| HTTP | Meaning | Recovery |
| --- | --- | --- |
| 200 | Record available | Show fields and sources |
| 202 `LOOKUP_PENDING` | Another request is resolving the GTIN | Wait using `Retry-After` |
| 400 `INVALID_GTIN` | Invalid code | Correct the digits |
| 404 | No record in the current environment | Read the package photo |
| 429 | Quota reached | Show the wait and offer OCR |
| 503 | Source unavailable | Retry later or use a photo |

## 5. Run source tests

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -p "test_off_adapter.py" -v
py -3 -m unittest discover -s backend/tests -p "test_local_service.py" -v
```

Inspect source resolution, missing-record and allergen cases. Save results with the tested commit.

[Lookup and evidence source](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice)
