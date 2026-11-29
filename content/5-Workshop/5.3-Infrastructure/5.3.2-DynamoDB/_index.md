---
title: "DynamoDB, Cache and Quotas"
weight: 2
chapter: false
pre: " <b> 5.3.2 </b> "
---

## 1. Table layout

Both stacks use String partition key `pk`, `PAY_PER_REQUEST` billing, AWS-managed encryption and TTL attribute `expiresAt`. Each environment has its own table. Find physical names in the trial's `DataTableName` or production's `ProductionCacheTableName` output.

| Record | Key pattern | Purpose |
| --- | --- | --- |
| Product | `product#GTIN` | Product payload or confirmed miss |
| Lookup quota | `quota#lookup#day#YYYYMMDD` | Valid requests per UTC day |
| OFF quota | `quota#off#minute#...`, `quota#off#day#...` | External provider limits |
| Lock | `lock#off#GTIN` | Coordinate concurrent requests for one product |
| Speech quota | `quota#speech#minute#...`, `quota#speech#day#...` | Google TTS requests |

Conditional DynamoDB updates keep quota counters shared across Lambda instances.

## 2. Production defaults

| Setting | Repository value |
| --- | --- |
| Valid lookups | 100/day, configurable through `LABELVOICE_DAILY_LOOKUP_LIMIT` |
| Uncached OFF calls | 10/minute and 25/day |
| Positive cache | 7 days |
| Confirmed OFF miss cache | 6 hours |
| GTIN lock lease | 8 seconds |
| Google speech | 5/minute and 100/day |
| Speech text | Maximum 4,500 UTF-8 bytes |

A valid lookup can consume the daily lookup quota even on a cache hit. Cache hits reduce OFF requests. Daily counters reset against UTC.

TTL deletion occurs asynchronously. The handler also checks expiration when reading cache entries. [DynamoDB TTL documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)

## 3. Inspect the trial table

During a `phone` session from section 5.5.1, resolve the table.

```bash
LV_TRIAL_TABLE=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceTrial --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='DataTableName'].OutputValue | [0]" --output text)
aws dynamodb describe-table --table-name "$LV_TRIAL_TABLE" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query 'Table.{Name:TableName,Keys:KeySchema,Billing:BillingModeSummary.BillingMode}'
aws dynamodb describe-time-to-live --table-name "$LV_TRIAL_TABLE" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

In **DynamoDB → Explore table items**, inspect `product#000000000000`, seeded by the trial script. Look for the daily quota after a request. OFF is disabled in this trial.

> **Image to add LV-06**  
> Capture `pk`, TTL `expiresAt`, and fixture/quota items. Suggested file `5-3-dynamodb-items.png`.

## 4. Verify behavior with tests

From the repository root in PowerShell.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -p "test_aws_web_handler.py" -v
py -3 -m unittest discover -s backend/tests -p "test_split_handlers.py" -v
```

Read the cache, quota and concurrency cases. Record HTTP status and `Retry-After` when relevant.

**Checkpoint** is explaining cache hits, misses, HTTP 202 and 429, and identifying the correct environment table.
