# Chapter 3: SQL for support investigations

[Back to the plan](../README.md) | Previous: [Chapter 2](../02_escalations_and_jira/README.md) | Next: [Chapter 4 - Observability](../04_observability_and_logs/README.md)

## Goal

By the end of this chapter you can solve the SQL questions support loops ask (live, in 10 to 15 minutes each), explain why a query is slow, and switch between Postgres (Aurora, AlloyDB, Cloud SQL), Athena and BigQuery syntax without stumbling.

## Why it matters

- Cogent, Crusoe, Cloudflare, Runway, Retool: SQL is listed outright.
- Snowflake's technical round: "SQL and live troubleshooting... built around a slow-query scenario... query lifecycle, profiles, and execution/explain plans."
- Senior support uses SQL to **find the evidence**: which tenants are affected, since when, how many records are wrong.

## Time plan (3 hours)

| Step | Minutes |
|---|---|
| Read the key ideas | 30 |
| Solve the 12 practice problems without peeking | 90 |
| Slow query and locking section | 30 |
| AI drills and interview questions | 30 |

## The practice schema

Brightseat's main tables. Every problem below uses them.

```mermaid
erDiagram
    tenants ||--o{ subscriptions : "buys"
    tenants ||--o{ users : "has"
    subscriptions ||--o{ seat_assignments : "grants"
    users ||--o{ seat_assignments : "receives"
    users ||--o{ login_events : "creates"
    tenants ||--o{ tickets : "opens"

    tenants {
        bigint tenant_id PK
        text name
        text tier
        text region
        date created_at
    }
    subscriptions {
        bigint subscription_id PK
        bigint tenant_id FK
        text plan
        int seats_purchased
        date start_date
        date end_date
        text status
    }
    users {
        bigint user_id PK
        bigint tenant_id FK
        text email
        text status
        timestamp created_at
    }
    seat_assignments {
        bigint subscription_id FK
        bigint user_id FK
        timestamp assigned_at
        timestamp revoked_at
    }
    login_events {
        bigint user_id FK
        timestamp event_time
        text result
        text method
    }
    tickets {
        bigint ticket_id PK
        bigint tenant_id FK
        text priority
        timestamp created_at
        timestamp first_response_at
        timestamp resolved_at
    }
```

## Key ideas in plain English

**The order a query is really worked out** (read queries in this order):

```mermaid
flowchart LR
    A["FROM, JOIN"] --> B["WHERE"] --> C["GROUP BY"] --> D["HAVING"] --> E["SELECT,<br/>window functions"] --> F["ORDER BY"] --> G["LIMIT"]
```

**Things that trip people up in live rounds**

- `NULL` is "unknown". `col = NULL` is never true. Use `IS NULL`. `COUNT(col)` skips NULLs.
- `LEFT JOIN` then a filter on the right table in `WHERE` turns it into an inner join. Put the filter in `ON` instead.
- A join can **multiply rows**. If a sum looks too big, check for a one-to-many join before aggregating.
- `NOT IN (subquery)` returns nothing if the subquery contains a NULL. Prefer `NOT EXISTS`.
- Integer division: `5 / 2 = 2` in Postgres. Cast first: `5::numeric / 2`, or use `SAFE_DIVIDE` in BigQuery.
- Time zones: store UTC, convert for display. Always say which zone your numbers are in.

**Window functions** (the most common "senior" SQL topic)

| Function | Plain English | Support use |
|---|---|---|
| `ROW_NUMBER() OVER (PARTITION BY x ORDER BY t DESC)` | number rows within each group | latest event per user |
| `RANK()`, `DENSE_RANK()` | ranking with ties | top tenants by tickets |
| `LAG(v) OVER (ORDER BY t)` | previous row's value | change vs last week, gaps between events |
| `SUM(v) OVER (ORDER BY t)` | running total | cumulative seats assigned |
| `COUNT(*) OVER (PARTITION BY x)` | group size on every row | share of tenant total |

**Dialect cheat sheet**

| Task | Postgres (Aurora, AlloyDB) | Athena (Trino) | BigQuery |
|---|---|---|---|
| Truncate to day | `date_trunc('day', ts)` | `date_trunc('day', ts)` | `TIMESTAMP_TRUNC(ts, DAY)` or `DATE(ts)` |
| Truncate to week | `date_trunc('week', ts)` (Monday) | `date_trunc('week', ts)` (Monday) | `DATE_TRUNC(DATE(ts), WEEK(MONDAY))` |
| Difference in minutes | `EXTRACT(EPOCH FROM b - a) / 60` | `date_diff('minute', a, b)` | `TIMESTAMP_DIFF(b, a, MINUTE)` |
| Now | `now()` | `current_timestamp` | `CURRENT_TIMESTAMP()` |
| Interval | `now() - interval '7 days'` | `current_timestamp - interval '7' day` | `TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)` |
| Safe cast | none built in (use `CASE` or regex) | `try_cast(x AS integer)` | `SAFE_CAST(x AS INT64)` |
| Safe divide | `a / NULLIF(b, 0)` | `a / NULLIF(b, 0)` | `SAFE_DIVIDE(a, b)` |
| String contains | `col ILIKE '%x%'` | `lower(col) LIKE '%x%'` | `CONTAINS_SUBSTR(col, 'x')` or `LOWER(col) LIKE` |
| JSON field | `payload->>'plan'` | `json_extract_scalar(payload, '$.plan')` | `JSON_VALUE(payload, '$.plan')` |
| Approx distinct | (extension) | `approx_distinct(x)` | `APPROX_COUNT_DISTINCT(x)` |
| Keep first row per group | `DISTINCT ON (x)` or `ROW_NUMBER` | `ROW_NUMBER` | `QUALIFY ROW_NUMBER() OVER (...) = 1` |

## Practice problems

Write each query before opening the answer. Postgres syntax unless stated. Say your assumptions out loud, as you would in the interview.

<details>
<summary>1. Tenants with more assigned seats than purchased (over-allocation).</summary>

```sql
SELECT t.tenant_id, t.name,
       SUM(s.seats_purchased)            AS purchased,
       COUNT(sa.user_id)                 AS assigned
FROM tenants t
JOIN subscriptions s     ON s.tenant_id = t.tenant_id AND s.status = 'active'
LEFT JOIN seat_assignments sa
       ON sa.subscription_id = s.subscription_id AND sa.revoked_at IS NULL
GROUP BY t.tenant_id, t.name
HAVING COUNT(sa.user_id) > SUM(s.seats_purchased);
```

Trap: `SUM(s.seats_purchased)` is multiplied by the number of assignment rows because of the join. Correct version aggregates each side first:

```sql
WITH purchased AS (
  SELECT tenant_id, SUM(seats_purchased) AS purchased
  FROM subscriptions WHERE status = 'active' GROUP BY tenant_id
), assigned AS (
  SELECT s.tenant_id, COUNT(*) AS assigned
  FROM seat_assignments sa
  JOIN subscriptions s ON s.subscription_id = sa.subscription_id
  WHERE sa.revoked_at IS NULL AND s.status = 'active'
  GROUP BY s.tenant_id
)
SELECT p.tenant_id, p.purchased, COALESCE(a.assigned, 0) AS assigned
FROM purchased p LEFT JOIN assigned a USING (tenant_id)
WHERE COALESCE(a.assigned, 0) > p.purchased;
```

Saying "I'm aggregating before joining to avoid fan-out" is exactly what a senior interviewer wants to hear.
</details>

<details>
<summary>2. Active users who have no seat assigned.</summary>

```sql
SELECT u.user_id, u.email, u.tenant_id
FROM users u
WHERE u.status = 'active'
  AND NOT EXISTS (
    SELECT 1 FROM seat_assignments sa
    WHERE sa.user_id = u.user_id AND sa.revoked_at IS NULL
  );
```

`NOT EXISTS` is safe with NULLs and usually well optimised. A `LEFT JOIN ... WHERE sa.user_id IS NULL` also works.
</details>

<details>
<summary>3. Each user's most recent login, with method and result.</summary>

```sql
SELECT user_id, event_time, method, result
FROM (
  SELECT le.*,
         ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY event_time DESC) AS rn
  FROM login_events le
) x
WHERE rn = 1;
```

BigQuery: `SELECT * FROM login_events QUALIFY ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY event_time DESC) = 1`.
</details>

<details>
<summary>4. Login failure rate per hour for the last 24 hours, to find when an outage started.</summary>

```sql
SELECT date_trunc('hour', event_time)                         AS hour_utc,
       COUNT(*)                                               AS attempts,
       COUNT(*) FILTER (WHERE result = 'failure')             AS failures,
       ROUND(100.0 * COUNT(*) FILTER (WHERE result = 'failure') / COUNT(*), 1) AS failure_pct
FROM login_events
WHERE event_time >= now() - interval '24 hours'
GROUP BY 1
ORDER BY 1;
```

Athena and BigQuery don't support `FILTER`. Use `SUM(CASE WHEN result = 'failure' THEN 1 ELSE 0 END)` or BigQuery's `COUNTIF(result = 'failure')`.
</details>

<details>
<summary>5. Tenants whose failed SSO logins in the last hour are more than 3 times their normal hourly average over the past 7 days.</summary>

```sql
WITH hourly AS (
  SELECT u.tenant_id, date_trunc('hour', le.event_time) AS hr, COUNT(*) AS fails
  FROM login_events le JOIN users u USING (user_id)
  WHERE le.method = 'sso' AND le.result = 'failure'
    AND le.event_time >= now() - interval '7 days'
  GROUP BY 1, 2
), baseline AS (
  SELECT tenant_id, AVG(fails) AS avg_fails
  FROM hourly WHERE hr < date_trunc('hour', now()) - interval '1 hour'
  GROUP BY 1
)
SELECT h.tenant_id, h.fails, ROUND(b.avg_fails, 1) AS avg_fails
FROM hourly h JOIN baseline b USING (tenant_id)
WHERE h.hr = date_trunc('hour', now()) - interval '1 hour'
  AND h.fails > 3 * b.avg_fails;
```

Mention the caveat: hours with zero failures are missing from `hourly`, so the average is biased upward. A calendar of hours (`generate_series`) fixes that. That kind of caveat is a senior signal.
</details>

<details>
<summary>6. Week-over-week change in tickets per tenant tier.</summary>

```sql
WITH weekly AS (
  SELECT t.tier, date_trunc('week', k.created_at) AS wk, COUNT(*) AS tickets
  FROM tickets k JOIN tenants t USING (tenant_id)
  GROUP BY 1, 2
)
SELECT tier, wk, tickets,
       tickets - LAG(tickets) OVER (PARTITION BY tier ORDER BY wk) AS change
FROM weekly
ORDER BY tier, wk;
```
</details>

<details>
<summary>7. Median and p90 first-response time in minutes per priority, last 30 days.</summary>

```sql
SELECT priority,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY EXTRACT(EPOCH FROM first_response_at - created_at)/60) AS p50_min,
       percentile_cont(0.9) WITHIN GROUP (ORDER BY EXTRACT(EPOCH FROM first_response_at - created_at)/60) AS p90_min
FROM tickets
WHERE created_at >= now() - interval '30 days' AND first_response_at IS NOT NULL
GROUP BY priority;
```

BigQuery: `APPROX_QUANTILES(TIMESTAMP_DIFF(first_response_at, created_at, MINUTE), 100)[OFFSET(90)]`. Athena: `approx_percentile(x, 0.9)`.
Say why: averages hide the long tail; p90 shows the customers who waited.
Also flag that excluding unanswered tickets flatters the number.
</details>

<details>
<summary>8. Duplicate users: same email (case-insensitive) in the same tenant.</summary>

```sql
SELECT tenant_id, lower(trim(email)) AS email_norm, COUNT(*) AS n,
       array_agg(user_id ORDER BY created_at) AS user_ids
FROM users
GROUP BY 1, 2
HAVING COUNT(*) > 1;
```

This is the classic bulk-import bug. `array_agg` (BigQuery: `ARRAY_AGG`) shows which records to merge.
</details>

<details>
<summary>9. Subscriptions expiring in the next 30 days for tenants with an open P1 ticket (renewal risk).</summary>

```sql
SELECT s.tenant_id, t.name, s.plan, s.end_date, s.seats_purchased
FROM subscriptions s
JOIN tenants t USING (tenant_id)
WHERE s.status = 'active'
  AND s.end_date BETWEEN current_date AND current_date + 30
  AND EXISTS (
    SELECT 1 FROM tickets k
    WHERE k.tenant_id = s.tenant_id AND k.priority = 'P1' AND k.resolved_at IS NULL
  )
ORDER BY s.end_date;
```

This is the query that gets the account team's attention.
</details>

<details>
<summary>10. Gaps: users who haven't logged in for 30+ days but still hold a paid seat (seat waste).</summary>

```sql
SELECT u.tenant_id, u.user_id, u.email, MAX(le.event_time) AS last_login
FROM users u
JOIN seat_assignments sa ON sa.user_id = u.user_id AND sa.revoked_at IS NULL
LEFT JOIN login_events le ON le.user_id = u.user_id AND le.result = 'success'
GROUP BY u.tenant_id, u.user_id, u.email
HAVING MAX(le.event_time) < now() - interval '30 days' OR MAX(le.event_time) IS NULL;
```
</details>

<details>
<summary>11. Running total of seats assigned per tenant per day during a bulk rollout.</summary>

```sql
WITH daily AS (
  SELECT s.tenant_id, date_trunc('day', sa.assigned_at) AS d, COUNT(*) AS assigned
  FROM seat_assignments sa JOIN subscriptions s USING (subscription_id)
  GROUP BY 1, 2
)
SELECT tenant_id, d, assigned,
       SUM(assigned) OVER (PARTITION BY tenant_id ORDER BY d) AS cumulative
FROM daily;
```
</details>

<details>
<summary>12. Athena to BigQuery: translate this Athena query.</summary>

Athena:

```sql
SELECT date_trunc('day', from_iso8601_timestamp(ts)) AS day,
       count_if(status >= 500) AS errors,
       approx_percentile(latency_ms, 0.95) AS p95
FROM logs.api_requests
WHERE dt >= '2026-11-01'
GROUP BY 1 ORDER BY 1;
```

BigQuery:

```sql
SELECT DATE(request_time) AS day,
       COUNTIF(status >= 500) AS errors,
       APPROX_QUANTILES(latency_ms, 100)[OFFSET(95)] AS p95
FROM `brightseat-prod.logs.api_requests`
WHERE DATE(request_time) >= '2026-11-01'
GROUP BY day ORDER BY day;
```

Talking points: in the migration, the ISO string `ts` became a real `TIMESTAMP` column, `request_time`, and the table is partitioned on it. Athena's `dt` partition (Hive style in S3) becomes a partitioned column in BigQuery. In both, filtering on the partition is what keeps cost down. Chapter 8 goes deeper.
</details>

## Slow queries, indexes and locks (Postgres / Aurora / AlloyDB)

**Reading a plan**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM usage_events WHERE tenant_id = 1042 AND event_date >= '2026-10-01';
```

| You see | Means | Usual fix |
|---|---|---|
| `Seq Scan` on a big table with a selective filter | no usable index | index on the filter columns, e.g. `(tenant_id, event_date)` |
| `rows=10` estimated vs `rows=2,000,000` actual | stale statistics | `ANALYZE table` |
| `Nested Loop` with a huge outer side | bad join plan, often from bad estimates | statistics, index on the join key |
| `Sort Method: external merge Disk` | sort spilled to disk | more `work_mem`, or an index that gives the order |
| Fast in staging, slow in prod | data size or skew differs | test with production-like volume |

- **Index basics**: a B-tree index on `(tenant_id, event_date)` helps `WHERE tenant_id = ? AND event_date >= ?`. It does not help `WHERE event_date >= ?` alone (leftmost column rule).
- Functions on columns block index use: `WHERE lower(email) = ...` needs an index on `lower(email)`.
- Indexes speed reads and slow writes. Don't suggest "add an index to everything".

**Locks and connections**

```sql
-- What is running right now, longest first
SELECT pid, now() - query_start AS runtime, state, wait_event_type, left(query, 80)
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY runtime DESC;

-- Who is blocking whom
SELECT pid, pg_blocking_pids(pid) AS blocked_by, left(query, 80)
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

- "Too many connections" or "connection pool exhausted": app leaks connections, a slow query holds them, or traffic spiked. Check `pg_stat_activity` counts by state, and use a pooler (PgBouncer, or the built-in pooling of your platform).
- **Replica lag**: a read from a replica may not see a write that just happened. Classic support symptom: "I saved it but it doesn't show". Check replica lag metrics.
- **Production safety**: investigate on a read replica. Any write goes through change control, a reviewed script, a backup or transaction, and a row-count check (`BEGIN; UPDATE ...; -- check count; COMMIT;`).

## Practise with your AI assistant

1. **Live SQL round.**

   ```text
   You are interviewing me for a Senior Support Engineer role. Use this schema:
   (paste the tables from this chapter). Ask me one SQL question at a time,
   starting medium and getting harder (joins, NOT EXISTS, window functions,
   percentiles, fan-out traps). I write the query. You check it for correctness,
   NULL handling, performance and dialect, and ask one follow-up like a real
   interviewer would ("what if a user has two subscriptions?").
   ```

2. **Explain plan coach.** "Show me a realistic Postgres `EXPLAIN ANALYZE` output for a slow query on a 50M-row table. Ask me what's wrong and how I'd fix it. Then give me a second, harder one with a bad row estimate."
3. **Dialect drill.** "Give me 8 Postgres queries. I'll rewrite each in BigQuery and in Athena. Point out every dialect mistake."
4. **Investigation story.** "Here is a real investigation I did with SQL: (paste). Turn it into a 90-second interview answer showing the business question, the query logic, the trap I avoided and the result."

## Interview questions and answers

<details>
<summary>1. "What is the difference between WHERE and HAVING?"</summary>

`WHERE` filters rows before grouping. `HAVING` filters groups after aggregation. "Tenants with more than 100 tickets" needs `HAVING COUNT(*) > 100`.
</details>

<details>
<summary>2. "INNER vs LEFT JOIN, and a common mistake with LEFT JOIN?"</summary>

Inner keeps only matching rows. Left keeps all rows from the left table, with NULLs where there's no match. The mistake: filtering the right table in `WHERE` (e.g. `WHERE sa.revoked_at IS NULL`) removes the unmatched rows and turns it back into an inner join. Put that condition in the `ON` clause.
</details>

<details>
<summary>3. "A query that ran in 2 seconds now takes 2 minutes. How do you investigate?"</summary>

"Check what changed: data volume, a deploy that changed the query, statistics, or load on the database. Run `EXPLAIN ANALYZE` on a replica and compare with the old plan if we have it. Look for sequential scans on large tables, big gaps between estimated and actual rows, spills to disk. Check `pg_stat_activity` for locks or contention at the same time. Fixes range from `ANALYZE` to an index to rewriting the query, and I'd test on a replica before suggesting anything for production."
</details>

<details>
<summary>4. "How do you safely fix bad data in production?"</summary>

"I don't do it ad hoc. I write the `SELECT` that finds exactly the affected rows and confirm the count with the customer impact I expect. I write the fix as a reviewed script, peer-reviewed and approved under change control. I back up the affected rows, run it in a transaction, check the row count before committing, and verify afterwards. I record what was changed and why on the ticket."
</details>

<details>
<summary>5. "What's an index and when wouldn't you add one?"</summary>

An index is a sorted lookup structure that lets the database find rows without scanning the whole table. It speeds reads on the indexed columns but slows writes and uses storage. I wouldn't add one on a small table, a column with few distinct values used alone, or a write-heavy table where it isn't needed. Column order matters for composite indexes.
</details>

<details>
<summary>6. "What's the difference between Athena and BigQuery from a support point of view?"</summary>

Both are serverless SQL and both can bill by data scanned. Athena (Trino) queries files in S3 through the Glue catalog, so file format, partition layout and small files drive performance. BigQuery stores data in its own columnar format (it can also query GCS as external tables). You tune it with partitioning and clustering, and capacity is in slots, on demand or reserved. Error messages, quotas and date functions differ. In a migration, partition filters and timestamp handling are where most query bugs appear.
</details>

<details>
<summary>7. "Why use percentiles instead of averages for response time?"</summary>

Averages hide the tail. If 90% of tickets get a reply in 10 minutes and 10% wait 2 days, the average looks acceptable while hundreds of customers had a bad experience. p50 shows the typical case, p90 or p95 shows the bad cases.
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| Writing silently | State assumptions: "I assume one active subscription per tenant; if not I'd..." |
| Not checking the result | "I'd sanity-check the count against the dashboard." |
| `SELECT *` on a huge table in BigQuery or Athena | Select only the needed columns, filter partitions. |
| Running writes casually in production | Talk about replicas, transactions and change control. |

## Next

[Chapter 4 - Observability: logs, metrics, traces](../04_observability_and_logs/README.md): the other half of your evidence.
