---
title: "Preparation and Local Run"
weight: 2
chapter: false
pre: " <b> 5.2 </b> "
---

## 1. Prepare the tools

| Tool | Purpose | Check |
| --- | --- | --- |
| Git and Git Bash on Windows | Clone and Bash scripts | `git --version` |
| Python 3 | Server and backend tests | `py -3 --version` or `python3 --version` |
| Node.js 22+ and npm | CDK and browser smoke | `node --version`, `npm --version` |
| AWS CLI v2 | Target account access | `aws --version` |
| jq and curl in Git Bash | Trial JSON and HTTPS checks | `jq --version`, `curl --version` |
| Chromium, Chrome or Edge | Interactive and headless checks | Record the browser version |

Use official tool distributions. CDK dependencies are pinned by `infra/cdk/package-lock.json`. The Lambda definitions use Python 3.14 on ARM64. Record the Python version used locally.

## 2. Clone the source

Run PowerShell in the parent directory where you want the project.

```powershell
git clone https://github.com/nhanhqq/LabelVoice.git
Set-Location LabelVoice
git rev-parse HEAD
Get-ChildItem
```

The main directories are `backend/src/labelvoice/` for Python handlers, its `web/` subdirectory for the PWA, `backend/tests/`, `infra/cdk/`, `scripts/` and `docs/`.

> **Image to add LV-02**  
> Capture the commit and repository directories in the terminal. Suggested file `5-2-repository.png`.

## 3. Start the local site

From the repository root, use PowerShell.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_OFF_ENABLED = "false"
$env:LABELVOICE_GOOGLE_TTS_ENABLED = "false"
py -3 -m labelvoice.server
```

Or use Git Bash.

```bash
LABELVOICE_OFF_ENABLED=false LABELVOICE_GOOGLE_TTS_ENABLED=false \
PYTHONPATH=backend/src python3 -m labelvoice.server
```

Open `http://127.0.0.1:8080/`. Keep this terminal open and use a second one for checks. If the port is busy, set `LABELVOICE_PORT=8081` before restarting and update the test URLs.

## 4. Check health and the synthetic fixture

Use a second PowerShell terminal at the repository root.

```powershell
Invoke-RestMethod http://127.0.0.1:8080/v1/health
$product = Invoke-RestMethod http://127.0.0.1:8080/v1/products/000000000000
$product | ConvertTo-Json -Depth 10
curl.exe -i http://127.0.0.1:8080/v1/products/123
curl.exe -i http://127.0.0.1:8080/v1/products/4006381333931
```

Expect `mode=local-fixtures`, a `synthetic_fixture` product, HTTP 400 for `123`, and HTTP 404 with `LOCAL_DEMO_NOT_FOUND` for a valid code missing from the local catalogue.

Enter `000000000000` in the UI. The name identifies the test fixture. Missing ingredient, allergen and nutrition fields retain their evidence states in the API.

> **Image to add LV-03**  
> Capture the fixture, TEST ONLY label and health response. Suggested file `5-2-local-home.png`.

## 5. Run local checks

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -v
py -3 -m unittest discover -s scripts/finops -p "test_*.py" -v
py -3 scripts/smoke_local.py
```

Record the actual pass count and any failures. The full browser review has additional OFF and browser prerequisites, covered in section 5.5.

## 6. Prepare AWS access

In Git Bash, choose the project profile, complete its normal authentication flow and verify the identity.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
aws sts get-caller-identity --profile "$AWS_PROFILE"
(cd infra/cdk && npm ci && npm test)
```

Replace the example profile with your assigned profile. If it uses IAM Identity Center, complete SSO sign-in before STS. Later AWS deployment steps create billable resources.

**Checkpoint** is a running local site, the API cases, successful local checks, and a known AWS profile and region.

[Repository setup guide](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/README.md)
