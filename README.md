# YouTube Trending Data Pipeline on AWS

A personal data engineering project. It collects YouTube trending data, cleans it, checks its quality and prepares it for analytics, using a bronze, silver and gold (medallion) layout on AWS.

![YouTube Trending Data Pipeline architecture](docs/architecture.png)

## What it does

1. **Ingest.** Raw data lands in an S3 bronze bucket. Sources are the Kaggle YouTube trending dataset (CSV and category JSON for 10 regions) and the YouTube Data API.
2. **Catalog.** A Glue crawler registers the raw data in the Glue Data Catalog.
3. **Clean.** A Glue PySpark job and a Lambda convert raw files into cleaned Parquet in the silver bucket.
4. **Check.** A data quality Lambda validates the silver data.
5. **Aggregate.** A Glue job builds business tables in the gold bucket (trending, channel and category analytics).
   Orchestration runs through AWS Step Functions with EventBridge scheduling, and Amazon SNS sends failure and success alerts.
6. **Query.** Athena and QuickSight read the tables.

## Data

- Kaggle YouTube trending dataset: statistics CSVs and category JSON files for CA, DE, FR, GB, IN, JP, KR, MX, RU and US.
- YouTube Data API v3: trending videos pulled by a Lambda function.

The data files are not stored in this repo. Download the dataset from Kaggle and upload it to your own bronze bucket.

## Repo layout

```
.
├── data_quality/
│   └── dq_lambda.py                         Data quality checks
├── glue_jobs/
│   ├── bronze_to_silver_statistics.py       Cleaning job (PySpark)
│   └── silver_to_gold_analytics.py          Aggregation job (PySpark)
├── lambdas/
│   ├── json_to_parquet/
│   │   └── lambda_function.py               JSON to Parquet conversion
│   └── youtube_api_ingestion/
│       └── lambda_function.py               YouTube API to bronze
├── Athena_Gold_SQL/                         Athena query screenshots
├── docs/
│   └── architecture.png
└── README.md

```

## Tech stack

Amazon S3, AWS Lambda, AWS Glue (Crawler, Data Catalog, PySpark jobs), Amazon Athena, Amazon EventBridge, AWS Step Functions, Amazon SNS, Amazon CloudWatch, AWS IAM, Amazon QuickSight, Python, PySpark, awswrangler, Parquet.

## Design choices

- **Medallion layers.** Bronze keeps raw data untouched, silver holds cleaned and typed data, gold holds business tables. A bad transform never destroys the source.
- **Parquet with Hive-style partitions.** Files are stored as `region=XX/` folders. Athena reads only the partitions a query needs, which cuts scan cost and time.
- **One region casing rule.** S3 keys are case-sensitive, so regions are stored in uppercase everywhere (`region=US`, not `region=us`).
- **Least-privilege IAM.** One role per service. Each role gets only the actions and S3 paths it needs. Bucket permissions (`ListBucket`) are kept separate from object permissions (`GetObject`, `PutObject`, `DeleteObject`).
- **No secrets in code.** The YouTube API key is read from a Lambda environment variable.

## Athena queries on the gold layer

- The gold database yt8_pipeline_gold has three partitioned tables: trending_analytics, channel_analytics and category_analytics. These queries run on them in Athena.

- **Trending analytics: top 10 days by total views in the US**
sql

SELECT region, trending_date_parsed, total_videos, total_views,
       avg_views_per_video, avg_engagement_rate, unique_channels
FROM trending_analytics
WHERE region = 'US'
ORDER BY total_views DESC
LIMIT 10;

Trending analytics query

The query filters on the region partition, so Athena scanned only 7.60 KB and finished in 414 ms.

- **Channel analytics: top 10 channels in India**

**sql**

SELECT channel_title, region, total_views, times_trending,
       avg_engagement_rate, rank_in_region
FROM channel_analytics
WHERE region = 'IN'
  AND rank_in_region <= 10
ORDER BY rank_in_region;

Channel analytics query

Channels are ranked inside each region, so the top 10 for one region needs no sorting at query time. T-Series ranks first in India.

- **Category analytics: top 20 category and region pairs by views**

**sql**

SELECT category_name, region,
       SUM(video_count) AS total_videos,
       SUM(total_views) AS total_views,
       AVG(avg_engagement_rate) AS avg_engagement,
       AVG(view_share_pct) AS avg_view_share
FROM category_analytics
GROUP BY category_name, region
ORDER BY total_views DESC
LIMIT 20;

Category analytics query

This query reads all partitions and still finished in 668 ms, scanning 123.06 KB. Entertainment in India has the most views.

## Lessons learned

- **Mixed folder layouts break crawlers.** Raw CSVs, API JSON in `date=/hour=` folders and region folders in both upper and lowercase under one prefix made the crawler create 39 small tables with no partitions. Exclude patterns and one casing rule brought it down to 2 tables with 20 partitions (10 regions across 2 datasets).
- **Trailing spaces in Glue job parameter names.** `--bronze_table ` is not the same key as `--bronze_table`. The job failed with a missing-argument error until the spaces were removed.
- **Catalog entries outlive your fixes.** The crawler updates existing tables instead of rebuilding them, so old tables had to be deleted from the catalog before a clean re-crawl.
- **Overwrite needs delete permission.** awswrangler's `overwrite` mode deletes old files before writing. The Lambda failed with `AccessDenied` until `s3:DeleteObject` was added, scoped to that dataset's folder only.
- **Back up and dry-run before deleting.** Extra files were copied to a backup bucket and the counts were checked against an `--dryrun` preview first.

## Setup

1. Create S3 buckets for bronze, silver, gold, scripts and Athena query results.
2. Upload the Kaggle files to the bronze bucket using `region=XX/` folders (uppercase region codes).
3. Create the Glue databases and the crawler, with exclude patterns for any API output folders.
4. Create the Lambdas and set their environment variables (names below).
5. Create the Glue jobs and set their job parameters (names below).
6. Query the results in Athena.

### Environment variables (Lambda)

| Name | Purpose |
|------|---------|
| `YOUTUBE_API_KEY` | YouTube Data API v3 key (set in the Lambda configuration only) |
| `SILVER_BUCKET` | Target bucket for cleaned Parquet |
| `GLUE_DB_SILVER` | Glue database for silver tables |

### Job parameters (Glue)

`--bronze_database`, `--bronze_table`, `--silver_bucket`, `--silver_database`, `--silver_table`

Parameter names must match exactly, with no trailing spaces.

## Author

Built by Rama as a personal learning project.