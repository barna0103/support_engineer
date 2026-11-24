# Chapter 4: Observability - logs, metrics, traces

[Back to the plan](../README.md) | Previous: [Chapter 3](../03_sql_for_support/README.md) | Next: [Chapter 5 - Incidents and RCA](../05_incidents_and_rca/README.md)

## Goal

By the end of this chapter you can explain logs, metrics and traces and when to use each, write Datadog and Google Cloud Logging queries from memory, and talk about SLIs, SLOs, error budgets and alert design at the level that job posts now expect from senior support.

## Why it matters

- OpenAI: "Configure and use advanced monitoring and alerting workflows to proactively detect customer impacting issues". "SLIs/SLOs, alert tuning, dashboard creation."
- LangChain: "logs, traces, metrics in Datadog... OpenTelemetry".
- Zact (GCP): "Cloud Logging (log queries, log-based metrics), Cloud Monitoring (alerting policies, uptime checks)... correlation IDs".
- Braintrust: "logs, metrics, and traces to get to cause rather than symptom".

Support is moving closer to SRE. Being able to say **"I built the monitor that caught it before the customer did"** is a strong senior signal.

## Time plan (2 hours)

| Step | Minutes |
|---|---|
| Read the key ideas | 30 |
| Query practice | 30 |
| Scenario: follow one request | 20 |
| AI drills | 25 |
| Interview questions | 15 |

## The big picture

```mermaid
flowchart LR
    M["Metrics<br/>numbers over time<br/>'is something wrong?'"] --> T["Traces<br/>one request across services<br/>'where is it wrong?'"]
    T --> L["Logs<br/>detailed events<br/>'why is it wrong?'"]
    L -. "trace_id / request_id" .-> T
```

Start broad with metrics, narrow with traces, explain with logs. The **request ID** (or trace ID) ties them together.

## Key ideas in plain English

**The three signals**

| Signal | What it is | Good for | Weakness |
|---|---|---|---|
| Metrics | Numbers sampled over time: request rate, error rate, latency, CPU | Spotting that something changed, alerting, trends | No detail about one request |
| Logs | Text or JSON events with timestamp, level, fields | The exact error, stack trace, customer and request IDs | Huge volume, expensive, hard to see the big picture |
| Traces | One request's path through services, as timed spans | Where time goes, which service failed | Usually sampled, needs instrumentation |

**Golden signals and RED / USE**

| Framework | For | Measures |
|---|---|---|
| Four golden signals (Google SRE) | Any service | Latency, traffic, errors, saturation |
| RED | Request-driven services | Rate, Errors, Duration |
| USE | Resources (CPU, disk, DB) | Utilisation, Saturation, Errors |

**SLI, SLO, SLA, error budget**

| Term | Plain English | Brightseat example |
|---|---|---|
| SLI (indicator) | A measured number that reflects user happiness | % of login requests that succeed in under 2 s |
| SLO (objective) | The internal target for the SLI | 99.9% over 30 days |
| SLA (agreement) | The contractual promise, with penalties | 99.5% monthly uptime, else service credits |
| Error budget | How much failure the SLO allows | 0.1% of 30 days = about 43 minutes |

- SLO is stricter than SLA so you have a warning margin.
- When the error budget is spent, teams slow down releases and fix reliability. Support data (tickets per incident) helps make that call.
- **Burn-rate alerts** fire when the budget is being used up fast ("at this rate we'll spend a month's budget in 2 days"). They are better than "error rate > 1% for 5 minutes" because they track user impact.

**Good alerts**

- Alert on **symptoms users feel** (error rate, latency), not every cause (CPU 80%).
- Every page must be **actionable** and link to a runbook.
- Too many alerts means people ignore them (alert fatigue). Tuning means fewer, better alerts.
- Support-specific monitors: per-tenant error rate for top accounts, SSO failures by tenant, failed bulk jobs, webhook delivery failures.

**Structured logging**

A useful log line is JSON with consistent fields:

```json
{"ts":"2026-11-19T16:02:11Z","level":"error","service":"report-worker","env":"prod",
 "tenant_id":1042,"request_id":"7f3a9c","trace_id":"4bf92f3577b34da6","msg":"export timed out",
 "duration_ms":60012}
```

- Fields you can filter on: `service`, `tenant_id`, `request_id`, `trace_id`, `level`.
- Never log secrets, tokens or personal data. Mask emails if policy says so.

## Query cheat sheet

**Datadog log search**

```text
service:auth-service status:error env:prod
service:report-worker @tenant_id:1042 @duration_ms:>30000
@http.status_code:[500 TO 599] -service:healthcheck
"export timed out" @tenant_id:(1042 OR 2210)
@request_id:7f3a9c
```

- `@` means a custom attribute (facet). Without `@` it's a reserved attribute like `service`, `status`, `host`.
- Group by a facet in Log Analytics (for example count by `@tenant_id`) to see who is affected.

**Datadog metric queries**

```text
sum:trace.http.request.errors{service:api-gateway,env:prod}.as_rate()
p95:trace.http.request.duration{service:api-gateway} by {resource_name}
avg:system.disk.in_use{host:report-worker-*} by {host}
```

**Google Cloud Logging query language**

```text
resource.type="k8s_container"
resource.labels.namespace_name="prod"
resource.labels.container_name="auth-service"
severity>=ERROR
jsonPayload.tenant_id="1042"
timestamp>="2026-11-19T16:00:00Z" AND timestamp<"2026-11-19T17:00:00Z"
```

```text
httpRequest.status>=500 AND resource.type="http_load_balancer"
protoPayload.methodName="SetIamPolicy"          -- audit log: who changed permissions
textPayload:"connection pool exhausted"           -- ':' means "contains"
```

- Lines on separate lines are joined with AND.
- **Log-based metrics** turn a log filter into a metric you can alert on.
- **Cloud Audit Logs** answer "who changed what": Admin Activity logs are on by default; Data Access logs often must be enabled.
- Logs can be routed to BigQuery with a sink, then queried with SQL for long investigations.

**Other tools you may be asked about**

| Tool | One line |
|---|---|
| Grafana + Prometheus | Open-source dashboards and metrics. PromQL: `rate(http_requests_total{status=~"5.."}[5m])`. |
| Kibana / Elasticsearch / OpenSearch | Log search and dashboards. |
| Splunk | Enterprise log search. `index=prod service=auth level=ERROR | stats count by tenant_id`. |
| Sentry | Application errors with stack traces, grouped by issue. |
| OpenTelemetry | Vendor-neutral standard for emitting traces, metrics and logs. |
| PagerDuty / Opsgenie / incident.io | Paging, on-call, incident workflow. |
| Synthetic monitoring | Robot that runs a login or API call every minute from several regions. |
| RUM | Real user monitoring: page load and errors measured in users' browsers. |

## Scenario: follow one request

A customer sends a screenshot: "Error 500 at 16:02 when exporting." It includes `Request ID: 7f3a9c`.

```mermaid
sequenceDiagram
    participant You
    participant DDL as Datadog Logs
    participant APM as Datadog APM
    participant DB as DB metrics
    You->>DDL: @request_id:7f3a9c
    DDL-->>You: report-worker error "export timed out", trace_id 4bf9...
    You->>APM: open trace 4bf9...
    APM-->>You: 58 s in one SQL span on usage_events
    You->>DDL: "export timed out" by @tenant_id, last 24 h
    DDL-->>You: 3 tenants, all over 20k seats, starting after the 26.11.2 deploy
    You->>DB: DB CPU and slow query log
    DB-->>You: one query pattern dominating since deploy
```

What you tell the customer, engineering and your lead comes out of these four steps. You found scope, start time, the likely change and the failing component in about 10 minutes.

## Practise with your AI assistant

1. **Query translation drill.** "Give me 10 investigation questions (e.g. 'all 5xx errors for tenant 1042 in the last hour from the API gateway'). I'll write each as a Datadog log query and as a Google Cloud Logging query. Correct my syntax."
2. **Dashboard detective.**

   ```text
   Describe a Datadog dashboard for a SaaS API during an incident: request rate,
   error rate, p95 latency per endpoint, DB connections, CPU, deploy markers. Give
   me the numbers as text, one time slice at a time. I'll say what I conclude and
   what I'd look at next. Hide one root cause (e.g. a deploy, a noisy tenant, a
   DB connection limit, a third-party slowdown). Score my reasoning at the end.
   ```

3. **Design an SLO.** "I'm the senior support engineer for a bulk-provisioning feature (CSV upload of up to 50,000 users). Interview me: what SLIs would I choose, what SLO target, what alerts, what dashboard. Push back on anything vague."
4. **Alert review.** "Here are 8 alerts our team gets (invent realistic ones, some noisy, some missing runbooks). I'll decide keep / tune / delete / add for each. Then critique my decisions like an SRE lead."

## Interview questions and answers

<details>
<summary>1. "Explain logs, metrics and traces, and when you'd use each."</summary>

"Metrics tell me something is wrong and when it started: error rate jumped at 14:05. Traces tell me where: 90% of the time is in the database span of the report service. Logs tell me why: the exact error, stack trace and which tenant. I go metrics, then traces, then logs, and I use the request or trace ID to jump between them."
</details>

<details>
<summary>2. "What's the difference between an SLI, SLO and SLA?"</summary>

"An SLI is the measurement, like the percentage of successful logins under 2 seconds. An SLO is our internal target for it, like 99.9% over 30 days. An SLA is the contract with the customer, usually looser, like 99.5% with service credits if we miss it. The gap between SLO and 100% is the error budget, which helps decide when to stop shipping features and fix reliability."
</details>

<details>
<summary>3. "How would you know about a problem before the customer tells you?"</summary>

"Monitors on symptoms customers feel: error rates and latency per key endpoint, ideally per large tenant; synthetic checks for login and core flows from several regions; alerts on failed background jobs like bulk imports; and anomaly detection on ticket volume by category. I've built (or would build) a support dashboard with top accounts' error rates so we can reach out proactively. A proactive 'we noticed and are on it' email builds a lot of trust."
</details>

<details>
<summary>4. "What makes a good alert?"</summary>

"It fires on user impact, it's actionable, it has a clear owner and a runbook link, and it rarely fires falsely. If people ignore an alert, it is worse than no alert. I prefer SLO burn-rate alerts to raw thresholds, and I review alerts after every incident: did one fire, was it early enough, was it noisy?"
</details>

<details>
<summary>5. "A customer sends a request ID. Walk me through what you do."</summary>

"Search the logs for that request ID in the time window to find the service and error. From there, open the linked trace to see the whole path and where it failed or slowed down. Then I widen out: same error in the last 24 hours, grouped by tenant, to know if it's one customer or many, and compare with deploy markers to see what changed. That gives me scope, start time and a likely cause before I reply."
</details>

<details>
<summary>6. "How did monitoring change when you moved from AWS to GCP?"</summary>

Answer from your own experience. Useful points: CloudWatch Logs and Metrics became Cloud Logging and Cloud Monitoring (Datadog may have stayed as the single pane); CloudTrail became Cloud Audit Logs; log field names and resource labels changed, so saved searches, monitors and runbooks had to be rewritten; there was a period of running both, where comparing the two was a source of confusion. Say what you personally did, for example "I rebuilt our support saved views and updated 30 runbooks".
</details>

<details>
<summary>7. "Average latency is fine but customers complain. Why?"</summary>

"The average hides the tail. Look at p95 and p99, and split by tenant, endpoint and region. Often one large tenant or one endpoint is slow while the average stays flat because most traffic is fast."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| "I check the logs" with no method | Metrics, then traces, then logs, linked by request ID. |
| Alerting on CPU for everything | Alert on user-facing symptoms, with runbooks. |
| Not knowing SLO vs SLA | Learn the table above by heart. |
| Ignoring time zones in log searches | Always say UTC, and convert the customer's time. |

## Next

[Chapter 5 - Incidents and RCA](../05_incidents_and_rca/README.md): when the dashboard turns red.
