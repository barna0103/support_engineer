# Chapter 2: Escalations and Jira

[Back to the plan](../README.md) | Previous: [Chapter 1](../01_troubleshooting_method/README.md) | Next: [Chapter 3 - SQL for support](../03_sql_for_support/README.md)

## Goal

By the end of this chapter you can explain how escalations should flow, write a bug report engineering acts on the same day, and describe how you keep ownership of a customer while engineering works on the fix.

## Why it matters

- Retool: "go-to expert for our most challenging and critical customer issues".
- Cogent: "write clear, reproducible bug reports, drive fixes to resolution".
- Crusoe: "a track record of reducing escalation volume or resolution time".
- Rad AI: "represent Technical Support in Engineering triage... bringing customer impact data to prioritization decisions".

The senior signal is not "I escalate well". It is "**engineering trusts my escalations, and I make fewer of them necessary**".

## Time plan (90 minutes)

| Step | Minutes |
|---|---|
| Read the key ideas | 20 |
| Rewrite the bad bug report | 20 |
| AI role-plays | 35 |
| Interview questions | 15 |

## The big picture

```mermaid
flowchart LR
    C["Customer"] --> L1["L1<br/>known issues,<br/>how-to"]
    L1 --> L2["L2<br/>reproduce, logs,<br/>data, workarounds"]
    L2 --> L3["L3 / Escalation<br/>root cause, incidents,<br/>runbooks"]
    L3 --> E["Engineering<br/>code fix, infra,<br/>production writes"]
    E -. "fix, release notes" .-> L3
    L3 -. "runbook, KB" .-> L2
    L2 -. "macro, KB" .-> L1
```

The dotted arrows matter most. Every escalation should push knowledge back down so the next one is solved earlier.

## Key ideas in plain English

**Severity vs priority**

| Term | Means | Who decides |
|---|---|---|
| Severity | How bad the technical impact is. SEV1 = outage or data loss, SEV4 = cosmetic. | Based on impact facts |
| Priority | How soon we work on it. Considers severity, customer, contract, deadlines, workaround. | Support + engineering + product |

A cosmetic bug (low severity) can be high priority if it blocks a 50,000-seat renewal demo tomorrow. Say this in interviews: it shows business judgement.

**A typical severity matrix**

| Level | Example at Brightseat | Response |
|---|---|---|
| SEV1 | Login down for all tenants, data loss, security breach | Incident, page on-call, updates every 30 min |
| SEV2 | One major feature down, or one large tenant fully blocked, no workaround | Incident or urgent escalation, updates every 1-2 h |
| SEV3 | Feature degraded, workaround exists | Normal escalation, next sprint or patch |
| SEV4 | Cosmetic, question, feature request | Backlog |

**What a great escalation contains**

```mermaid
flowchart TD
    A["Summary<br/>one line: what, who, since when"] --> B["Impact<br/>customers, seats, revenue,<br/>deadline, workaround?"]
    B --> C["Repro steps<br/>exact, minimal, numbered"]
    C --> D["Expected vs actual"]
    D --> E["Evidence<br/>request IDs, timestamps with TZ,<br/>log links, queries, screenshots"]
    E --> F["What I ruled out"]
    F --> G["Hypothesis<br/>clearly marked as a guess"]
    G --> H["Ask<br/>what you need, by when"]
```

**Jira essentials you should be able to talk about**

| Thing | What to know |
|---|---|
| Issue types | Bug, Task, Story, Epic, Incident. Support often has its own project (e.g. `ESC`) linked to engineering bugs. |
| Workflow | Open, Triaged, In progress, In review, Done. Know who moves it at each step. |
| Links | "is caused by", "relates to", "duplicates". Link every customer ticket to the bug so you can count impact. |
| Fields | Severity, priority, affected customers, component, fix version, labels. |
| JQL | Jira's query language. Senior engineers use it for reports. |
| Zendesk / Salesforce link | One bug, many customer tickets. When the bug is fixed, notify all of them. |

JQL you should be able to write:

```text
project = ESC AND status not in (Done, Closed) AND priority in (Highest, High) ORDER BY created ASC
project = ESC AND labels = "sso" AND created >= -30d
project = ENG AND issuetype = Bug AND "Customer Count" >= 5 AND resolution = Unresolved
issue in linkedIssues("ENG-4512")
```

**Owning the customer while engineering owns the code**

- You stay the single point of contact. The customer should never have to chase.
- Set an update cadence and keep it, even when there's no news ("No change yet; engineering confirmed the cause and is testing a fix. Next update tomorrow 10:00 PT.").
- Translate both ways: customer impact into engineering priority, engineering detail into customer language.
- Do not promise dates engineering hasn't committed to.

**When engineering pushes back**

- "Works as designed": check whether the design matches the documentation and the customer's reasonable expectation. If not, it becomes a product decision: take it to the PM with impact data.
- "Can't reproduce": give them the exact environment, data shape and request IDs. Offer a screen share with the customer.
- "Not a priority": bring numbers: linked tickets, seats affected, ARR at risk, renewal dates.

## Worked example: rewrite a bad bug report

**Before** (what engineering often receives):

> Customer says reports are broken. Please fix urgently!!! Customer is very upset.

**After**:

```text
Summary: Usage report CSV export returns 504 for tenants with >20k seats (since release 26.11.2)

Impact
- 3 Enterprise tenants confirmed (T-1042, T-2210, T-0877), 91k seats total, ~$410k ARR
- T-1042 needs the report for a board meeting Thu 21 Nov 09:00 PT
- Workaround: export per school (smaller ranges) works, but takes the admin ~2 h

Steps to reproduce (staging, tenant T-STG-50K, 50k seats)
1. Log in as tenant admin
2. Reports > Usage > range "Last 12 months" > Export CSV
3. Wait

Expected: CSV downloads in < 60 s (worked in 26.11.1)
Actual: 504 Gateway Timeout after 60 s

Evidence
- Datadog trace (prod, T-1042): https://... request_id=7f3a..., 2026-11-19 16:02 UTC
- 58 s of 60 s spent in span `report-worker.build_csv` -> query on usage_events
- EXPLAIN ANALYZE (read replica): seq scan on usage_events, 41M rows
- Release 26.11.2 changed the report query (ENG-4471)

Ruled out
- Not a network issue: same result from the office and from a GCE VM
- Small tenants (<5k seats) export in 4 s

Hypothesis (unconfirmed)
- ENG-4471 dropped the tenant_id filter from the inner query, so the index is not used

Ask
- Triage today; fix or rollback of ENG-4471 before Thu 09:00 PT if possible
- Linked tickets: ZD-88121, ZD-88140, ZD-88152
```

Why it works: impact in business terms, a deadline, a repro on staging, evidence links, a clear line between fact and guess, and a specific ask.

## Practise with your AI assistant

1. **Grade my bug report.** "You are a senior backend engineer who is tired of vague support escalations. Here is my bug report: (paste). Grade it 1-5 for: summary, impact, repro, evidence, separation of fact and hypothesis, clear ask. Tell me the first question you would have to ask me, which means I left it out."
2. **Engineering pushback role-play.**

   ```text
   You are an engineering manager. I am escalating a bug that affects 3 enterprise
   customers. Push back realistically: first say "works as designed", then "we
   can't reproduce", then "it's not on the roadmap this quarter". I must keep the
   relationship good and get a commitment. After the conversation, score me on
   evidence, business framing, collaboration and outcome.
   ```

3. **Severity drill.** "Give me 12 short incident descriptions from a B2B SaaS. For each I'll assign severity and priority and say why. Correct me where a reasonable support org would disagree."
4. **JQL drill.** "Give me 8 reporting questions a support lead might ask about Jira (open escalations by age, bugs with the most linked tickets, etc.). I'll write the JQL. Check my syntax."
5. **Escalation reduction plan.** "Here is our escalation data for last quarter: (paste or invent). Find the top 3 drivers and propose one action each that would cut escalations, with how I'd measure it."

## Interview questions and answers

<details>
<summary>1. "What makes a good escalation to engineering?"</summary>

"It answers every question the engineer would ask before they ask it. Impact in numbers and a deadline. Exact repro steps, ideally on staging. Expected versus actual. Evidence: request IDs, timestamps with time zone, logs and traces. What I already ruled out. My hypothesis, clearly labelled as a guess. And a specific ask. My QA background helps: I write repro steps the way a test case is written."
</details>

<details>
<summary>2. "How do you decide severity?"</summary>

"By impact facts: how many customers and users, how blocked they are, whether there's a workaround, whether data or security is involved, and whether it's getting worse. Then priority adds business context: contract SLAs, renewals, deadlines. I'd rather over-call severity early and downgrade than under-call a growing outage."
</details>

<details>
<summary>3. "Engineering says the bug is low priority, but your customer is furious. What do you do?"</summary>

"First, check whether I've given engineering the full picture. Often they don't see the impact. I bring data: how many tickets are linked, seats and ARR affected, renewal dates, the cost of the workaround. If it's still low priority after that, it's a fair business decision and I take it to the customer honestly: what we know, the workaround, and how they can follow the fix. Meanwhile I try to reduce the pain: a script, a better workaround, a KB article. If I think the decision is wrong, I escalate it through my manager and the PM with the data. I don't go around engineering."
</details>

<details>
<summary>4. "How do you keep a customer informed during a long escalation?"</summary>

"I agree a cadence with them, for example daily at 10:00 PT for a SEV2, and I keep it even when there's no change. Each update says what we know, what we're doing, what they can do meanwhile and when the next update is. I never give a fix date engineering hasn't committed to. When it's fixed, I confirm with them that it works in their environment before I close."
</details>

<details>
<summary>5. "How have you reduced escalations?"</summary>

Give a real example with numbers. Pattern: "I tagged and counted escalations for a quarter, found that X% came from one area, then (wrote a runbook / built a diagnostic script / trained L2 / got a product fix). Escalations in that area dropped from A to B per month." If you have no exact number, give an honest estimate and say how you would measure it.
</details>

<details>
<summary>6. "A bug you escalated was closed as 'cannot reproduce'. What now?"</summary>

"I find out what they tried, and compare it with the customer's environment: data size, tenant settings, feature flags, browser, region, timing. I try to reproduce it myself in staging with matching data. If I can't, I collect more evidence from the next occurrence, such as a HAR file, debug logging or a screen recording, or I set up a live session with the customer and the engineer together. I reopen it with the new evidence, not with 'customer says it's still broken'."
</details>

<details>
<summary>7. "What's the difference between a workaround and a fix, and when do you accept a workaround?"</summary>

"A workaround restores the customer's ability to work. A fix removes the cause. A workaround is fine as a first step if it's safe, documented and the customer agrees. But the escalation stays open until the fix ships, or until product decides explicitly not to fix it, and I record that decision."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| "I escalate and wait." | "I stay the owner and drive it to closure." |
| Blaming engineering | Show partnership: you make their job easier. |
| "Customer is upset" as the impact | Numbers: seats, ARR, deadline, workaround cost. |
| No learning loop | Mention runbooks, KB, training, product feedback. |

## Next

[Chapter 3 - SQL for support investigations](../03_sql_for_support/README.md): find the evidence yourself.
