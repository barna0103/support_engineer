# Chapter 10: SaaS subscriptions, billing and multi-tenancy

[Back to the plan](../README.md) | Previous: [Chapter 9](../09_apis_web_and_networking/README.md) | Next: [Chapter 11 - Identity and SSO](../11_identity_sso_and_access/README.md)

## Goal

By the end of this chapter you can explain how subscription SaaS works under the hood (plans, seats, entitlements, billing, tenants), debug the typical problems of customers who buy in bulk, and talk about multi-tenancy risks like noisy neighbours and data isolation.

## Why it matters

- Your company sells subscriptions in bulk. That's a domain strength: interviewers love candidates who understand **the business behind the ticket**.
- Salesforce, Atlassian, Retool and most B2B SaaS posts mention enterprise customers, licences and admin consoles.
- Questions like "a customer says they're being overcharged" or "users can't access a feature they paid for" appear in written and role-play rounds.

## Time plan (2 hours)

| Step | Minutes |
|---|---|
| The subscription model | 25 |
| Bulk provisioning | 25 |
| Multi-tenancy | 25 |
| Scenarios | 20 |
| AI drills and interview questions | 25 |

## The big picture

```mermaid
flowchart LR
    Q["Quote / order<br/>CRM: Salesforce"] --> S["Subscription<br/>plan, seats, term,<br/>add-ons"]
    S --> E["Entitlements<br/>which features,<br/>limits, seat count"]
    E --> P["Product<br/>feature flags check<br/>entitlements at runtime"]
    S --> B["Billing<br/>Stripe, Zuora, Chargebee:<br/>invoices, proration, tax"]
    B --> F["Finance<br/>revenue, ARR"]
    P --> U["Usage<br/>seats used, API calls,<br/>storage"]
    U -. "true-up, overage" .-> B
```

Most "billing" or "access" tickets are a **mismatch between two boxes**: the order says one thing, the entitlement or the invoice says another.

## The subscription model in plain English

| Term | Meaning |
|---|---|
| Plan / tier | The package: Free, Pro, Enterprise. Sets features and limits. |
| Seat / licence | The right for one named user to use the product. Bulk deals buy thousands. |
| Entitlement | What the account is allowed to use: features, seat count, limits. The product checks it. |
| Add-on | Extra feature priced separately (often per seat). |
| Term | Monthly, annual, multi-year. |
| Proration | Partial charge or credit when changing mid-term. |
| True-up | Billing later for seats used above the purchased amount (common in education and enterprise). |
| Overage | Charge for usage above a limit (API calls, storage). |
| Co-terming | Aligning add-ons or extra seats to end on the same date as the main subscription. |
| Renewal | End of term: auto-renew, renegotiate, change seats. |
| Downgrade / churn | Fewer seats or cancellation. |
| ARR / MRR | Annual / monthly recurring revenue. Use them to express impact. |
| Reseller / partner | A third party buys and manages seats for end customers. Adds a layer to every ticket. |

**Seat models**

| Model | How it works | Typical tickets |
|---|---|---|
| Named seats | Each seat assigned to one person | "Seat limit reached", reclaiming seats from leavers |
| Concurrent seats | Max users logged in at once | "Can't log in, licence in use" |
| Usage-based | Pay for activity (API calls, active users per month) | Surprise bills, metering disputes |
| Site / unlimited | Everyone at the organisation | Defining "everyone": domains, SSO groups |

## Bulk provisioning

Customers who buy in bulk don't create users one by one. They use:

| Method | How | Common failures |
|---|---|---|
| CSV upload | Admin uploads a file | Encoding (UTF-8 BOM, Excel), duplicate emails, bad dates, file size limits, partial failures |
| SCIM | Identity provider pushes users and groups automatically | Attribute mapping, deprovisioning gaps, rate limits (Chapter 11) |
| API | Customer's script calls our API | Rate limits, pagination, retries creating duplicates |
| SIS / HRIS integration | Nightly sync from a student or HR system | Mapping changes, sync failures nobody notices |
| Domain capture / JIT | Anyone with `@district.org` gets an account on first SSO login | Seat overrun, wrong default role |

**What makes bulk different**

- Partial failure is normal: 4,688 succeed, 312 fail. Customers need a clear **error report per row**.
- Jobs are **asynchronous**: queued, processed in batches, maybe hours under peak load (back-to-school, fiscal year start).
- **Idempotency**: re-uploading the same file must not create duplicates.
- Deadlines are real: a semester start, a company-wide launch.
- **Peak seasons** are predictable. Senior support plans for them: staffing, release freezes, proactive comms.

## Multi-tenancy

One application and infrastructure serves many customers (tenants).

```mermaid
flowchart TD
    subgraph Pool["Pooled: shared everything"]
        A1["App"] --> D1["One database<br/>tenant_id on every row"]
    end
    subgraph Bridge["Bridge: shared app, separate data"]
        A2["App"] --> D2["Schema or database<br/>per tenant"]
    end
    subgraph Silo["Silo: dedicated stack"]
        A3["App for tenant X"] --> D3["DB for tenant X"]
    end
```

| Topic | Why support cares |
|---|---|
| Tenant isolation | Every query must filter by tenant. A missing filter is a **data leak**, the worst kind of SEV1. |
| Noisy neighbour | One tenant's huge import slows others on shared infrastructure. Mitigation: per-tenant rate limits, queues, fair scheduling. |
| Per-tenant configuration | Feature flags, SSO settings, region, retention. "Works for tenant A, not B" often means config. |
| Data residency | EU customers may require EU-only storage. Matters for support access too. |
| Support access | Logging in as the customer ("impersonation") must be audited, consented and least-privilege. |
| Large tenants | 50,000 seats behave differently from 50: timeouts, pagination, query plans. Test at scale. |

## Scenarios

### Scenario 1: "We bought 10,000 seats, but it says we're at our limit with 8,200 users"

| Check | Finding |
|---|---|
| Entitlement record | 10,000 seats, correct |
| Seat count query | 10,000 assigned: 8,200 active users + 1,800 seats still held by **deactivated** users |
| Cause | Deactivating a user didn't release their seat; the SIS sync deactivates instead of deleting |
| Fix now | Documented bulk seat-reclaim (with admin approval), verify with SQL |
| Prevent | Bug or product change: release seats on deactivation, or a setting; KB article; check for other tenants with the same pattern (seats held by deactivated users > 5%) |

### Scenario 2: "Teachers can't see the Analytics tab we paid for"

1. Order in CRM: Analytics add-on, 400 seats, signed 1 November.
2. Entitlement in admin: add-on missing. The order-to-entitlement sync failed for orders with a future start date.
3. Fix: billing ops re-runs provisioning for the order; confirm the tab appears for one teacher, then for all.
4. Prevent: alert when a closed-won order has no entitlement within 24 hours; tell sales ops about the start-date edge case; check other affected orders.

### Scenario 3: "Your platform is slow every weekday at 2 am"

A customer in Asia-Pacific works at that time. At 2 am PT, the nightly batch jobs of several large US tenants run on shared workers. Noisy neighbour. Short term: move their tenant's queue or stagger the US jobs. Long term: per-tenant fairness in the job scheduler. Your data: latency by hour and by tenant.

## Practise with your AI assistant

1. **Billing mismatch case.**

   ```text
   You are an enterprise customer's procurement manager. You are sure you are
   being overcharged. Hidden truth (pick one): an add-on wasn't reduced at
   renewal, a true-up for seats over the limit, proration on a mid-term upgrade,
   a reseller invoice vs a direct invoice, tax added for a new state. I am the
   senior support engineer. Give me CRM, billing and entitlement data only when I
   ask. Score my investigation and my explanation.
   ```

2. **Bulk import failure.** "Simulate a 20,000-user CSV import that partially failed. Show me the job summary and a sample of the error report. I'll diagnose the error types, prioritise them and write the customer reply. Then tell me what a senior engineer would also have spotted."
3. **Multi-tenancy interview.** "Ask me 5 questions about multi-tenant SaaS from a support angle: isolation, noisy neighbours, impersonation, data residency, large tenants. Push me for concrete examples."
4. **Business impact framing.** "Give me 5 technical issues. For each, I'll describe the impact in business terms (ARR, renewal risk, seats, deadlines) for a VP. Grade how convincing I am."

## Interview questions and answers

<details>
<summary>1. "A customer says they paid for a feature but can't use it. How do you troubleshoot?"</summary>

"Follow the chain from order to product. Check what was actually ordered in the CRM and billing system, then the entitlement record for the tenant, then whether the feature flag is on and whether the user has the right role and a seat with that add-on. The break is usually between two systems, for example an order that never created an entitlement. I fix it for the customer, then look for other accounts with the same gap and push for an alert or a fix in the sync."
</details>

<details>
<summary>2. "What's special about supporting customers who buy in bulk?"</summary>

"Scale and stakes. Provisioning is asynchronous and partial failures are normal, so error reporting has to be clear. Deadlines are fixed, like semester starts or company launches, and peaks are predictable, so I plan for them with proactive comms and release freezes. Large tenants hit limits small ones never see: timeouts, pagination, rate limits, query performance. And one issue can affect thousands of users and a big renewal, so I always frame impact in seats and ARR."
</details>

<details>
<summary>3. "What is a noisy neighbour and how do you detect it?"</summary>

"In shared infrastructure, one tenant's heavy usage slows down others. I'd detect it by breaking down latency, queue depth and resource use by tenant and looking for one tenant dominating during the slow period. Mitigations: per-tenant rate limits and quotas, separate queues or workers for large jobs, fair scheduling, or moving a very large tenant to dedicated resources."
</details>

<details>
<summary>4. "How do you handle a potential cross-tenant data exposure report?"</summary>

"As a security incident from the first minute. I don't investigate quietly. I follow the security incident process: notify security and on-call immediately, preserve evidence (screenshots, request IDs, times), limit who knows the details, and avoid further exposure, for example by disabling the feature if security agrees. Communication to customers goes through security and legal. Then a full review."
</details>

<details>
<summary>5. "When you log into a customer's account to troubleshoot, what rules do you follow?"</summary>

"Only with the customer's consent or as policy allows, only for the time needed, through the audited impersonation tool rather than shared credentials, read-only where possible, and never changing data without explicit approval. I record what I did on the ticket. Some customers, regions or data types require stricter rules, and I check before I log in."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| Treating billing tickets as "not technical" | Trace the order → entitlement → product chain. |
| Fixing one account and moving on | Look for the pattern across tenants. |
| Talking about impact in tickets only | Seats, ARR, renewals, deadlines. |
| Casual about impersonation | Consent, audit trail, least privilege. |

## Next

[Chapter 11 - Identity: SSO, SAML, OAuth, SCIM](../11_identity_sso_and_access/README.md): the cause of more enterprise P1s than almost anything else.
