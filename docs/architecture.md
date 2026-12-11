# Gonar — proposed AWS architecture

Gonar is designed on AWS to process national-scale satellite imagery every few days, refresh forecasts automatically and serve them to dashboards and APIs.

## Request flow

1. Satellite + weather
2. Amazon S3
3. AWS Batch
4. SageMaker AI
5. AWS Lambda
6. DynamoDB
7. API Gateway
8. Bedrock brief

## Services

### Amazon SageMaker AI

**Role:** Train and host yield models

Trains crop-yield models fine-tuned on Nigerian smallholder patterns and evaluates them against historical yields and survey data before each season.

### AWS Batch

**Role:** Process satellite imagery

Runs large imagery jobs that mask clouds and compute crop condition indices for every district on each satellite pass.

### Amazon S3

**Role:** Store imagery and indices

Holds processed satellite tiles, weather grids and historical yields, versioned so every forecast is reproducible.

### AWS Lambda

**Role:** Refresh forecasts and alerts

Triggers forecast updates when new imagery or weather data arrive and sends alerts for watched districts.

### Amazon API Gateway

**Role:** Serve the forecast API

Exposes forecasts and alerts to lenders, exporters and platforms with keys, quotas and per-query metering.

### Amazon DynamoDB

**Role:** Keep forecasts and watchlists

Stores district forecasts, alerts, watchlists and analyst sign-offs for fast reads.

### Amazon Bedrock

**Role:** Draft season briefs

Drafts plain-language season briefs from published forecasts, always reviewed by an analyst before release.

## Principles

- **Reproducible forecasts** — Versioned inputs mean any forecast can be traced and explained.
- **Uncertainty included** — Every number comes with its range.
- **National scale, on demand** — Processing scales with each satellite pass.

## Safeguards

- **Analysts sign off** — Published forecasts and briefs are reviewed by an analyst before release.
- **Ranges, not promises** — Every forecast shows its uncertainty, wider early in the season.
- **Areas, not farmers** — Forecasts are for districts and crops, never for scoring individual farmers.
- **Secure access** — API keys, role-based access and audit logs for every customer.

## MVP scope

We start with two staple crops across one state. Gonar forecasts district yields through the season, sends risk alerts, and we compare the forecasts with harvest surveys at the end.

- Crop condition by district
- Yield forecasts for two crops
- Dry-spell and flood alerts
- Weekly season dashboard
- End-of-season accuracy report
