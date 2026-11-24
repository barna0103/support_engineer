# Chapter 8: BigQuery and Cloud Storage

[Back to the plan](../README.md) | Previous: [Chapter 7](../07_aws_to_gcp/README.md) | Next: [Chapter 9 - APIs, web and networking](../09_apis_web_and_networking/README.md)

## Goal

By the end of this chapter you can troubleshoot the four kinds of BigQuery problem (failing, slow, expensive, permission denied), explain partitioning, clustering and slots, and debug Cloud Storage access and lifecycle issues.

## Why it matters

- WPP Media and Uber list BigQuery directly. Data and analytics SaaS companies (Snowflake, Databricks, many startups) test warehouse troubleshooting.
- Google's own BigQuery troubleshooting guide uses the method you'll learn here: classify the symptom, inspect the job, analyse metadata, apply a targeted fix.
- You use these services daily. Interviewers will go deep because your CV says so.

## Time plan (3 hours)

| Step | Minutes |
|---|---|
| BigQuery concepts | 30 |
| The four problem types | 45 |
| Cloud Storage | 30 |
| Practice queries on INFORMATION_SCHEMA | 30 |
| AI drills and interview questions | 45 |

## The big picture

```mermaid
flowchart TD
    S["BigQuery problem"] --> A{"What kind?"}
    A -- "error / failed job" --> F["Read the error reason<br/>bq show -j JOB_ID<br/>Jobs Explorer"]
    A -- "slow" --> P["Execution graph:<br/>queue time vs run time,<br/>slot contention, shuffle, skew"]
    A -- "expensive" --> C["Bytes processed:<br/>partition filters, SELECT *,<br/>INFORMATION_SCHEMA.JOBS"]
    A -- "access denied" --> I["Which principal,<br/>which permission,<br/>which level"]
```

## BigQuery concepts in plain English

| Concept | Plain English |
|---|---|
| Project > dataset > table | Dataset is like a schema. It has a **location** (US, EU, a region) that can't change. |
| Columnar storage | Data stored by column. Reading 3 columns of 100 costs ~3% of reading all. |
| Slot | A unit of compute. Queries use many slots in parallel. |
| On-demand pricing | Pay per TiB of data scanned. A shared pool of slots, with per-project limits. |
| Editions / reservations | Buy slot capacity (with autoscaling). Cost depends on slot time, not bytes. |
| Partitioning | Split a table by a date/timestamp column, ingestion time, or integer range. Queries that filter on it skip whole partitions. |
| Clustering | Sort data within partitions by up to 4 columns, e.g. `tenant_id`. Filters on them read fewer blocks. |
| `require_partition_filter` | Table option that rejects queries without a partition filter. A cost guardrail. |
| Dry run | Estimates bytes scanned without running. `bq query --dry_run`. |
| Time travel | Read a table as it was up to 7 days ago (configurable 2-7 days): `FOR SYSTEM_TIME AS OF`. |
| Snapshots and clones | Cheap point-in-time copies for safety and testing. |
| Streaming / Storage Write API | Low-latency inserts. Recently streamed rows may have DML limits for a short time. |
| External / BigLake tables | Query files in GCS (Parquet, ORC, Avro, CSV, JSON) without loading them. Closest to Athena. |
| Materialized views, BI Engine | Precomputed results and in-memory acceleration for dashboards. |

**`LIMIT` does not reduce cost** on a normal table. `SELECT * FROM big_table LIMIT 10` still scans every column of the whole table (on-demand billing charges bytes read). Use table preview, select columns, or filter partitions. (Clustered tables can sometimes stop early, but don't rely on it.)

## The four problem types

### 1. Failed jobs: common errors

| Error (reason) | Usual cause | Fix |
|---|---|---|
| `Access Denied: ... User does not have bigquery.jobs.create permission in project X` | Can read data but can't **run** jobs in that project | Grant `roles/bigquery.jobUser` on the project where the job runs |
| `Access Denied: Table X: User does not have permission to query table` | No data access | `roles/bigquery.dataViewer` on the dataset or table |
| `Not found: Dataset X was not found in location US` | Job runs in the wrong location, or typo | Run the job in the dataset's location; check project and dataset names |
| `Cannot read and write in different locations` | Joining datasets in US and EU | Copy one dataset, or use cross-region replication |
| `resourcesExceeded` / "Resources exceeded during query execution" | One worker overloaded: huge `ORDER BY` without `LIMIT`, skewed `JOIN`/`GROUP BY` key, giant `ARRAY_AGG` | Remove global sort, filter early, fix the skewed key, break into steps |
| `quotaExceeded` / `rateLimitExceeded` | Too many concurrent jobs, table updates per day, or API calls | Batch, back off and retry, spread load, request a quota increase |
| `Query exceeded limit for bytes billed` | `maximum_bytes_billed` guardrail hit | Good: guardrail worked. Add partition filters. |
| `Cannot query over table X without a filter over column(s) Y` | `require_partition_filter` | Add a filter on the partition column |
| `Invalid timestamp` / `Bad int64 value` | Dirty data in loads or casts | `SAFE_CAST`, `SAFE.PARSE_TIMESTAMP`, fix the source |
| `UPDATE or DELETE statement over table X would affect rows in the streaming buffer` | DML on rows just streamed (legacy streaming API) | Wait, or switch to the Storage Write API |
| `Concurrent update` / `Could not serialize access` | Several DML statements on the same table at once | Serialise them, use `MERGE`, retry |

The first two together are the classic: **reading data needs `dataViewer` on the data; running the query needs `jobUser` on the project that pays.**

### 2. Slow queries

```mermaid
flowchart LR
    A["Slow query"] --> B{"Where is the time?<br/>Jobs Explorer / timeline"}
    B -- "waiting to start" --> C["Slot contention or<br/>concurrency queue:<br/>reservation full"]
    B -- "running long" --> D{"Execution graph"}
    D --> E["Huge input:<br/>no partition pruning"]
    D --> F["Shuffle spill to disk:<br/>big JOIN / GROUP BY"]
    D --> G["Skew: one key<br/>has most rows"]
    D --> H["Repeated joins,<br/>non-deterministic functions,<br/>cache missed"]
```

- **Compare with a fast run** of the same query (same query hash in Jobs Explorer): did the data grow, did slots drop, did the query change?
- **Query performance insights** in the console flag slot contention, insufficient shuffle quota and data input growth.
- **Cached results** are free and fast. Non-deterministic functions (`CURRENT_TIMESTAMP()`) or changed tables skip the cache.
- **Tips**: filter early, select fewer columns, pre-aggregate before joins, put the biggest table first in joins (the optimiser usually handles it, but not always), avoid `JOIN` on a function of a column.

### 3. Expensive queries

```sql
-- Most expensive queries in this project, last 7 days
SELECT user_email, job_id, query,
       total_bytes_billed / POW(1024, 4)    AS tib_billed,
       total_slot_ms / 1000 / 3600          AS slot_hours,
       creation_time
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job_type = 'QUERY' AND state = 'DONE'
ORDER BY total_bytes_billed DESC
LIMIT 20;
```

```sql
-- Which users or service accounts drive cost, per day
SELECT DATE(creation_time) AS day, user_email,
       ROUND(SUM(total_bytes_billed) / POW(1024, 4), 2) AS tib_billed,
       COUNT(*) AS jobs
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY day, user_email
ORDER BY tib_billed DESC;
```

```sql
-- Failed jobs and their error reasons
SELECT error_result.reason, error_result.message, COUNT(*) AS n
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
  AND error_result IS NOT NULL
GROUP BY 1, 2
ORDER BY n DESC;
```

Cost levers to name in an interview: partition and cluster tables, `require_partition_filter`, `maximum_bytes_billed` per query, custom quotas per user or project, dry runs in tooling, materialized views for dashboards, moving steady workloads to reservations, and the billing export to BigQuery to see spend by label.

Also mention: a dashboard tool (Looker Studio, Tableau) refreshing every 5 minutes with `SELECT *` is a classic hidden cost.

### 4. Permission denied

Ask three questions:

1. **Who** is running it? A user, a service account, a scheduled query's owner, a Looker connection?
2. **What** permission is named in the error?
3. **Where** should it be granted: project (jobs), dataset, table, column (policy tags), row (row access policy)?

Extra layers to remember: **authorized views** (share a view without sharing the underlying table), **row-level security**, **column-level security via policy tags**, **VPC Service Controls** perimeters (error mentions "VPC Service Controls"), and **organization policies**.

## Athena habits that break in BigQuery

| Athena habit | BigQuery reality |
|---|---|
| Partitions are folders (`dt=2026-11-19/`) and `MSCK REPAIR` / partition projection | Partitions are a table property; no repair needed for native tables |
| Cost reduced by Parquet, compression, file size | Storage format is managed; cost reduced by partition pruning, clustering, fewer columns |
| `CTAS` to save results to S3 | `CREATE TABLE AS SELECT` into a dataset, or `EXPORT DATA` to GCS |
| Presto functions: `date_diff('day', a, b)`, `try_cast` | `DATE_DIFF(b, a, DAY)` (note argument order), `SAFE_CAST` |
| Workgroups for limits | Quotas, `maximum_bytes_billed`, reservations, labels |
| Strings as timestamps everywhere | Use real `TIMESTAMP` / `DATE` types; time zone conversion with `DATETIME(ts, 'America/Los_Angeles')` |

## Cloud Storage (GCS)

| Concept | Plain English | S3 equivalent |
|---|---|---|
| Bucket, object | Same idea as S3. Bucket names are global. | Bucket, object |
| Location | Region, dual-region or multi-region | Region (plus replication) |
| Storage class | Standard, Nearline (30-day min), Coldline (90-day min), Archive (365-day min). Early deletion is charged. | Standard, IA, Glacier tiers |
| Uniform bucket-level access | IAM only, no per-object ACLs. Recommended. | Bucket owner enforced / ACLs disabled |
| Signed URL | Time-limited link to read or upload one object without an account | Pre-signed URL |
| Object versioning | Keep old versions on overwrite or delete | Versioning |
| Lifecycle rules | Auto-delete or change class by age, version count | Lifecycle rules |
| Retention policy / bucket lock | Objects can't be deleted until a period has passed | Object Lock |
| Soft delete | Deleted objects recoverable for a period (default 7 days) | (versioning-based) |
| Consistency | Strongly consistent reads after writes and deletes | Strong (since 2020) |
| Pub/Sub notifications | Event when an object is created or deleted | S3 event notifications |
| CLI | `gcloud storage ls / cp / rm` (older: `gsutil`) | `aws s3` |

**Common GCS tickets**

| Symptom | Likely cause |
|---|---|
| 403 `storage.objects.get` denied | Principal lacks `roles/storage.objectViewer`; or public access prevention; or VPC Service Controls |
| Signed URL returns `SignatureDoesNotMatch` or expired | Clock skew, wrong HTTP method or headers, URL modified, expiry passed |
| Upload works, download from customer side fails | Customer firewall, wrong URL, or object not public and URL not signed |
| "Files disappeared" | Lifecycle rule deleted them; check audit logs and soft delete |
| Bill spike on Archive bucket | Early deletion fees or retrieval charges |
| CORS error in the browser | Bucket CORS config missing the origin or method |
| Daily export missing | Upstream job failed or the service account lost write permission; check job logs and audit logs |

```bash
gcloud storage ls gs://brightseat-exports/tenant-1042/2026-11-19/
gcloud storage buckets describe gs://brightseat-exports --format="yaml(lifecycle,iamConfiguration,retentionPolicy)"
gcloud storage buckets get-iam-policy gs://brightseat-exports
bq show -j --format=prettyjson brightseat-prod-data:US.bquxjob_123abc
bq query --dry_run --use_legacy_sql=false 'SELECT tenant_id FROM `brightseat-prod-data.analytics.usage_events` WHERE event_date = "2026-11-19"'
```

## Scenario: "Our usage report bill tripled"

A Brightseat customer on the analytics add-on queries their data share in BigQuery. Their finance team sees the cost triple this month.

1. Clarify: which project is billed, since when, any new dashboards or users?
2. `INFORMATION_SCHEMA.JOBS_BY_PROJECT` grouped by user and day: a Looker Studio service account appears on the 3rd, running the same query every 15 minutes.
3. The query does `SELECT *` on `usage_events` with no date filter: 2.1 TiB per run, about 200 TiB a month.
4. Fix: the dashboard query gets a date filter and only the needed columns (2.1 TiB → 18 GiB per run); suggest `require_partition_filter` on the table and `maximum_bytes_billed` for the dashboard's service account.
5. Prevent: a KB article "Connecting BI tools to your Brightseat data share", with a cost-safe example.

## Practise with your AI assistant

1. **Error message drill.** "Show me 12 realistic BigQuery and GCS error messages, one at a time. For each I'll say the likely cause, what I'd check and the fix, with exact role names where relevant. Grade me and give one follow-up question each."
2. **Slow query case.**

   ```text
   Act as a customer whose BigQuery query went from 20 seconds to 8 minutes. Give
   me facts only when I ask: execution graph details, slot usage, bytes processed,
   whether data grew, whether the reservation changed. Hide one main cause and one
   secondary cause. At the end, score my method and tell me what Google's own
   troubleshooting guide would add.
   ```

3. **Cost review.** "Here's a BigQuery query (invent a costly one with SELECT *, no partition filter, a JOIN on a function, ORDER BY without LIMIT). Find every cost and performance problem, then rewrite it. Then let me try a second one alone."
4. **Explain partitioning to a customer.** "Play a non-technical finance manager asking why their BigQuery bill is high. I explain partitioning and clustering in plain English. Tell me if you understood."

## Interview questions and answers

<details>
<summary>1. "How does BigQuery pricing work and how do you reduce cost?"</summary>

"Two models. On-demand charges per TiB scanned, so cost depends on columns read and partitions pruned. Capacity pricing (editions) charges for slots, with reservations and autoscaling. To reduce cost: partition and cluster large tables, require partition filters, select only needed columns, set `maximum_bytes_billed` and custom quotas, use dry runs, materialized views or BI Engine for dashboards, and find the top offenders with `INFORMATION_SCHEMA.JOBS`. For steady heavy workloads, a reservation is often cheaper."
</details>

<details>
<summary>2. "Partitioning vs clustering?"</summary>

"Partitioning splits a table into segments by a date, timestamp, ingestion time or integer range. A filter on that column skips whole partitions, and the dry run shows the saving up front. Clustering sorts data within partitions by up to four columns, like `tenant_id`, so filters on them read fewer blocks; the saving shows after the run. I partition by event date and cluster by the columns we filter on most, such as tenant ID."
</details>

<details>
<summary>3. "A user gets 'does not have bigquery.jobs.create permission'. They can see the table in the console. What's wrong?"</summary>

"They have data access (like `dataViewer`) but no permission to run jobs in the project they're running from. Grant `roles/bigquery.jobUser` on the billing project, or have them run the query from a project where they already have it. Seeing a table and running a query are separate permissions, on possibly different projects."
</details>

<details>
<summary>4. "A query fails with 'Resources exceeded'. What do you look at?"</summary>

"A stage that ran on too few workers. Usually an `ORDER BY` over the whole result without a `LIMIT`, a skewed `JOIN` or `GROUP BY` key (for example one huge tenant or a NULL key), or a huge `ARRAY_AGG` / `STRING_AGG`. I check the execution graph for the stage, then fix it: remove the global sort, filter or pre-aggregate earlier, handle the skewed key separately, or split the query into steps with intermediate tables."
</details>

<details>
<summary>5. "How would you find out who deleted files from a bucket?"</summary>

"Cloud Audit Logs. Data Access logs for Cloud Storage record object deletes if they're enabled, and Admin Activity logs record bucket and IAM changes. I'd also check lifecycle rules, which delete without a user action, and whether soft delete or versioning lets us recover the objects."
</details>

<details>
<summary>6. "What's the difference between a BigQuery native table and an external table on GCS?"</summary>

"Native tables store data in BigQuery's managed columnar storage: fastest, with partitioning, clustering, caching and full DML. External tables read files in GCS at query time: no loading, good for a data lake or sharing files, but slower, and performance depends on file format and layout, much like Athena. BigLake tables add fine-grained security and better performance on top of external data."
</details>

<details>
<summary>7. "A customer says yesterday's numbers changed today. Why might that happen?"</summary>

"Late-arriving data being loaded into yesterday's partition; a backfill or reprocessing job; time zone boundaries (UTC day vs their local day); deduplication running after initial load; or a definition change in a view. I'd check the table's modification history and load jobs in `INFORMATION_SCHEMA`, compare with time travel (`FOR SYSTEM_TIME AS OF`), and confirm which time zone their report uses."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| "Add `LIMIT` to reduce cost" | Filter partitions and columns. |
| Granting `bigquery.admin` to fix access | `dataViewer` + `jobUser` at the right level. |
| Ignoring dataset location | Ask about location for "not found" errors. |
| Treating BigQuery like Postgres (indexes, single-row updates) | Columnar, batch-oriented, partition/cluster-based. |

## Next

[Chapter 9 - APIs, web and networking](../09_apis_web_and_networking/README.md): when the problem is between the customer and you.
