# Chapter 1: Troubleshooting method

[Back to the plan](../README.md) | Previous: [Chapter 0](../00_role_and_market/README.md) | Next: [Chapter 2 - Escalations and Jira](../02_escalations_and_jira/README.md)

## Goal

By the end of this chapter you can take any vague problem ("it's slow", "it's broken", "users can't log in") and walk through it **out loud** in a clear structure. This is the single most tested skill in a support loop.

## Why it matters

- Every post asks for "expert troubleshooting" or "structured debugging".
- Datadog runs "a live environment with 5 things broken". Stripe runs "a troubleshooting simulation". Snowflake asks "how would you troubleshoot a slow query?"
- You already troubleshoot well. The gap is usually **narrating** it: interviewers can only score what they hear.

## Time plan (2 hours)

| Step | Minutes |
|---|---|
| Read the key ideas | 25 |
| Work the three scenarios out loud | 45 |
| Two AI role-plays | 40 |
| Interview questions | 10 |

## The big picture

```mermaid
flowchart TD
    A["1. Clarify<br/>what exactly, who, since when,<br/>what changed, how bad"] --> B["2. Scope the impact<br/>one user, one tenant,<br/>one region, everyone"]
    B --> C["3. Mitigate if it hurts<br/>workaround, rollback,<br/>escalate early"]
    C --> D["4. Form hypotheses<br/>most likely and<br/>cheapest to test first"]
    D --> E["5. Test one thing at a time<br/>logs, metrics, data,<br/>reproduce"]
    E --> F{"Root cause<br/>confirmed?"}
    F -- "no" --> D
    F -- "yes" --> G["6. Fix and verify<br/>with the customer"]
    G --> H["7. Prevent<br/>bug, runbook, monitor,<br/>KB, product feedback"]
```

## Key ideas in plain English

**The five clarifying questions** (ask them before you touch anything)

| Question | Why |
|---|---|
| What exactly happens? Error text, screenshot, request ID. | "Broken" is not a symptom. |
| Who is affected? One user, one tenant, all tenants, one region? | Scope decides severity and where the fault lives. |
| Since when? Did it ever work? | Gives you a time window for logs, deploys and changes. |
| What changed? Deploy, config, data, customer side, browser? | Most incidents follow a change. |
| How bad is it? Blocked, degraded, cosmetic? Deadline? | Sets priority and whether to mitigate first. |

**Divide and conquer.** Picture the request path and cut it in half until you find the broken piece.

```mermaid
flowchart LR
    U["User / browser<br/>or customer's code"] --> N["Network, DNS,<br/>proxy, VPN"]
    N --> L["Load balancer,<br/>CDN, WAF"]
    L --> G["API gateway,<br/>auth"]
    G --> S["Application<br/>service"]
    S --> D["Database,<br/>cache, queue"]
    S --> X["Third-party<br/>APIs"]
```

- Does it work from **another browser, network or user**? Then it is on the client side.
- Is there a **request ID in our logs**? If not, the request never reached us.
- Did the **service log an error**, or did it time out waiting for the database or a third party?

**Isolate variables.** Your QA background is gold here: change one thing at a time, compare a working case with a broken one.

| Compare | Example |
|---|---|
| Working user vs failing user | Same tenant, different role? Permission issue. |
| Working tenant vs failing tenant | Different plan, region, feature flag, data size? |
| Before vs after | Deploy at 14:02, errors from 14:05. |
| Our side vs their side | Our logs show 200 OK. Their proxy shows a timeout. |

**Mitigate first when it hurts.** If customers are down, a workaround or rollback now beats a perfect root cause in 3 hours. Say it out loud in interviews: "Before I dig deeper, I'd check whether we can restore service with a rollback or a feature flag."

**Correlation is not cause.** Two things at the same time is a lead, not a proof. Confirm by reproducing, or by showing the mechanism in logs.

**Know when to escalate.** Escalate when you have exhausted your access, the impact is large, or the time box has run out. Escalate *with* evidence: what you checked, what you ruled out, your best hypothesis.

## Worked scenarios

Practise each out loud with a timer: 5 minutes per scenario.

### Scenario 1: "Login is broken" (vague, urgent)

A Brightseat Enterprise customer (a university, 30,000 seats) emails: "Nobody can log in. Fix ASAP."

| Step | What you say |
|---|---|
| Clarify | "Is it every user or some? Password login or SSO? What do they see: an error page, a spinner, a loop back to the login page? When did it start?" Customer: SSO users, since 08:00, error at their identity provider. |
| Scope | "Is it only this tenant? I'd check our status page, Datadog login error rate across tenants, and other SSO tickets in the last hour." Only this tenant. |
| Mitigate | "Can admins still log in with password as a break-glass? If so, they are not fully blocked while we dig." |
| Hypotheses | Most likely first: (1) their IdP signing certificate rotated, (2) a SAML config change on their side or ours, (3) clock skew. |
| Test | "I'd pull a failed SAML response from our auth logs and check the signature error. Then compare the certificate fingerprint we store with their IdP metadata." Fingerprint mismatch: their certificate was rotated this morning. |
| Fix and verify | Customer admin uploads the new certificate (or we update it per policy). Test login with one user, then confirm with the customer. |
| Prevent | KB article on certificate rotation. Ask product for an expiry warning email 30 days before a stored IdP certificate expires. |

### Scenario 2: "The dashboard is slow" (performance)

A district admin says the usage dashboard takes 40 seconds to load. It used to take 3.

1. **Clarify**: which dashboard, all date ranges or only "last 12 months", since when, every admin or one? Answer: since Monday, every admin in this tenant, worst for long ranges.
2. **Scope**: other tenants fine. This tenant had a bulk import of 40,000 new seats on Sunday.
3. **Hypothesis**: the query behind the dashboard scales with data size. The tenant crossed a size where it no longer uses an index well, or the cache stopped working.
4. **Test**: in Datadog APM, open a slow trace for this tenant. 37 of 40 seconds are one database span. Copy the query, run `EXPLAIN ANALYZE` on a read replica: a sequential scan on `usage_events` for this tenant.
5. **Mitigate**: tell the customer that shorter ranges work now. Ask engineering whether a missing index on `(tenant_id, event_date)` is safe to add.
6. **Prevent**: a load test with a 50,000-seat tenant before release. Alert on p95 dashboard latency per tenant tier.

### Scenario 3: "Some users didn't get their licences" (data, partial)

After a bulk upload of 5,000 users, 312 users show "no licence assigned".

1. **Clarify**: which file, when, any error report from the upload, are the 312 random or similar?
2. **Pattern**: compare a working and a failing user. All 312 have an email with a `+` sign or an uppercase domain.
3. **Hypothesis**: the CSV importer normalises emails differently from the licence service.
4. **Test**: reproduce in staging with three test users: plain, with `+`, with uppercase. Only the plain one gets a licence. Bug confirmed.
5. **Fix for the customer now**: run the documented re-assignment script for the 312 users (with approval), verify the count with SQL.
6. **Prevent**: Jira bug with repro steps, a test case added to the import suite. Your QA instinct is the story.

## Practise with your AI assistant

1. **Live break-fix simulation.**

   ```text
   You are a customer of a B2B SaaS product and also the "environment". I am the
   senior support engineer. Invent a realistic problem with ONE hidden root cause
   (pick from: SSO, API rate limit, DNS, database index, bad deploy, expired token,
   timezone bug, permissions). Start with a vague complaint. Only reveal a fact
   when I ask the right question or say which log/metric I check. Do not hint.
   When I state the root cause and fix, tell me if I was right, then score me 1-5
   on: clarifying questions, scoping, hypothesis order, mitigation, communication.
   ```

2. **Five things broken.** "Simulate a Datadog-style interview: a web app with 5 independent faults (for example a wrong env var, a full disk, a bad DNS record, a service not running, a permission error). I play the engineer. You act as the customer and the terminal. Answer my commands with realistic output. Track which faults I found and how long each took."
3. **Narration coach.** "I'll describe how I troubleshot a real issue at work: (paste). Rewrite it as a 2-minute spoken answer using: clarify, scope, mitigate, hypothesise, test, fix, prevent. Point out any step I skipped."
4. **Hypothesis drill.** "Give me 10 one-line symptoms from a SaaS product. For each, I'll give my top 3 hypotheses in order. Tell me if my order is sensible and what I missed."

## Interview questions and answers

<details>
<summary>1. "A customer says the application is slow. How do you approach it?"</summary>

"First I clarify: which page or API, for whom, since when, and how slow compared with normal. Then I scope it: one user, one tenant or everyone, one region? I check our status page and dashboards for a wider problem. If it's widespread and severe I'd raise an incident before deep-diving. To find the cause I follow the request path: browser timing or HAR file for front-end time, APM traces for where server time goes (app code, database, a third-party call), then the specific span, for example a slow query I'd run `EXPLAIN` on. I compare with a fast tenant and look at recent changes: deploys, data growth, config. I'd give the customer a workaround if there is one, an ETA for the next update, and after the fix make sure there is a monitor or test so it doesn't come back."
</details>

<details>
<summary>2. "How do you troubleshoot an issue you can't reproduce?"</summary>

"Collect evidence from the moment it happened: exact timestamps with time zone, request IDs, user IDs, browser and network, screenshots, HAR files. Search logs and traces around those times. Look for what's different about the affected cases: tenant, region, data, feature flags, time of day. Check for intermittent causes: one bad node behind a load balancer, race conditions, rate limits, cache expiry, retries. If needed, add temporary logging or ask the customer to capture the next occurrence. I tell the customer honestly what we know, what we're doing to catch it, and when I'll update them."
</details>

<details>
<summary>3. "When do you escalate to engineering?"</summary>

"When the issue needs access or knowledge I don't have, such as a code change, a production write or an internal service; when the impact is high enough that the time box has run out; or when I've confirmed a bug. I escalate with a package: impact and urgency, exact repro steps or the evidence, what I've ruled out, my hypothesis, logs and request IDs. I don't escalate just to get rid of a ticket, and I don't sit on a SEV1 to look clever."
</details>

<details>
<summary>4. "Everything looks fine on our side but the customer insists it's broken. What do you do?"</summary>

"I believe the customer until the evidence says otherwise. 'Fine on our side' often means 'fine in the place I looked'. I get one concrete failing example with a timestamp and check whether that request reached us. If it didn't, the problem is between them and us: DNS, firewall, proxy, VPN, an allowlist, or an expired certificate on their side. I can show them our side with a `curl` test or our logs, and offer a call with their network team. I stay collaborative: the goal is to fix it, not to win."
</details>

<details>
<summary>5. "How do you prioritise between several urgent issues?"</summary>

"By impact and urgency: how many customers, how blocked, revenue or contract risk, and whether it's getting worse. A spreading outage beats a single blocked user. A blocked enterprise go-live with a deadline beats a cosmetic bug. I acknowledge everyone quickly so nobody is left in silence, hand off or ask for help if two things are both critical, and tell my lead about the trade-off I'm making."
</details>

<details>
<summary>6. "Tell me about the hardest technical problem you've solved."</summary>

Use a story from your bank (Chapter 16). It must show: a vague start, your hypotheses, a dead end you backed out of, the evidence that cracked it, the fix, and what you changed so it couldn't happen again. Give numbers: customers affected, time to resolve, tickets prevented.
</details>

<details>
<summary>7. "What's your approach when you have no idea where to start?"</summary>

"Start with what changed and with the request path. I write down the facts I'm sure of, draw the path the request takes, and check the cheapest, most likely places first: status page, recent deploys, error rate dashboards, the logs for one failing request. I time-box myself, and if I'm stuck after that I pull in a teammate or the owning engineer with what I've already ruled out. Not knowing is fine. Wandering without a plan is not."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| Jumping to a fix before asking anything | Ask 2-3 clarifying questions first, every time. |
| "Clear your cache" as a first answer | Collect evidence before guessing. |
| Silence while thinking | Think out loud: "I'm checking X because Y." |
| Changing several things at once | One change, check, next. |
| Forgetting the customer while debugging | Mention when you'd send an update. |
| Stopping at the fix | Always end with prevention. |

## Next

[Chapter 2 - Escalations and Jira](../02_escalations_and_jira/README.md): how to hand a problem to engineering so it gets fixed, and how to own it while they do.
