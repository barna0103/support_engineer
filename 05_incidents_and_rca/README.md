# Chapter 5: Incidents and RCA

[Back to the plan](../README.md) | Previous: [Chapter 4](../04_observability_and_logs/README.md) | Next: [Chapter 6 - Customer communication](../06_customer_communication/README.md)

## Goal

By the end of this chapter you can describe how a well-run incident works, play a role on a SEV1 bridge (including the customer-facing one), and write a blameless RCA or postmortem that customers and engineers both trust.

## Why it matters

- OpenAI: "Proven experience leading incident response for high-severity outages... real-time incident coordination, root cause analysis, and drive follow-ups".
- Rad AI: "lead the TS response during P1/P2 events, coordinate with Engineering on-call, run customer-facing bridges, and deliver post-incident reviews and RCAs on time".
- Cloudflare: "incident management, postmortem culture, and SLO/SLI-based reliability practices".
- Almost every senior loop has an **incident deep dive**: "Tell me about an incident you led."

## Time plan (2 hours)

| Step | Minutes |
|---|---|
| Read the key ideas | 30 |
| Walk through the incident timeline | 20 |
| Write the RCA for the scenario | 30 |
| AI bridge simulation | 25 |
| Interview questions | 15 |

## The big picture

```mermaid
flowchart LR
    A["Detect<br/>alert, tickets,<br/>customer report"] --> B["Declare<br/>severity,<br/>incident channel"]
    B --> C["Mobilise<br/>IC, tech lead,<br/>comms lead"]
    C --> D["Mitigate<br/>stop the bleeding:<br/>rollback, failover, flag"]
    D --> E["Resolve<br/>confirm recovery<br/>with data"]
    E --> F["Review<br/>blameless postmortem,<br/>action items"]
    F --> G["Follow through<br/>actions done,<br/>customers told"]
```

## Key ideas in plain English

**Incident roles**

| Role | Does | Does not |
|---|---|---|
| Incident Commander (IC) | Runs the incident: decides, delegates, keeps time, calls for help | Debug personally |
| Tech lead / ops lead | Leads the technical investigation and mitigation | Write customer updates |
| Communications lead | Status page, customer updates, internal stakeholder updates | Guess at causes |
| Customer liaison (often senior support) | Gathers customer impact, joins customer bridges, feeds tickets back to the incident | Promise ETAs the tech lead hasn't given |
| Scribe | Keeps the timeline with timestamps | - |

In support interviews, say which role you played and show you understand the others.

**Metrics to know**

| Metric | Means |
|---|---|
| MTTD | Mean time to detect: from start to someone noticing |
| MTTA | Mean time to acknowledge: from alert to a human responding |
| MTTM | Mean time to mitigate: until users stop hurting |
| MTTR | Mean time to resolve (or recover) |

Ask which one the company means by MTTR. Definitions vary.

**Golden rules during an incident**

- **Mitigate before root cause.** Roll back first, investigate after.
- **One channel, one IC.** Side conversations cause chaos.
- **Timestamps in UTC** in the timeline.
- **Communicate on a schedule**, even "no news": every 30 minutes for SEV1 is common.
- **Say what you know, not what you guess.** "We are investigating elevated login errors" beats "a database failed" if you're not sure.

**Status page update templates**

| Stage | Example |
|---|---|
| Investigating | "We are investigating reports of failed logins for some customers using SSO. Next update in 30 minutes." |
| Identified | "We have identified the cause of the SSO login failures and are deploying a fix. Password logins are not affected." |
| Monitoring | "A fix has been deployed and login success rates have returned to normal. We are monitoring." |
| Resolved | "This incident is resolved. Between 14:05 and 15:20 UTC, about 30% of SSO logins failed. A detailed report will follow within 5 business days." |

**Blameless postmortem**

Blameless means you look for **why the system allowed the mistake**, not who made it. People who fear blame hide information.

- "The engineer ran the wrong script" becomes "the script had no confirmation step and the production and staging commands looked identical".
- **5 whys** is a tool, not a ritual. Real incidents usually have several **contributing factors**, not a single root cause.

## Scenario: the bulk-provisioning outage

Tuesday, back-to-school week. Many districts upload rosters at once.

| Time (UTC) | Event |
|---|---|
| 14:00 | Release 26.11.4 deploys a change to the provisioning service's batch size |
| 14:12 | First ticket: "CSV upload stuck at 0%" |
| 14:20 | 9 more tickets, all bulk uploads. You notice the pattern in the queue. |
| 14:22 | You check Datadog: provisioning job failures up from 0.5% to 38%. Pub/Sub backlog growing. |
| 14:25 | You page on-call and propose SEV2 (one major feature, many tenants, no workaround) |
| 14:30 | Incident channel open. IC assigned. You become customer liaison. |
| 14:35 | Status page: Investigating |
| 14:48 | Tech lead sees database connection pool exhaustion in the provisioning service since 14:01 |
| 14:55 | IC decides to roll back 26.11.4 |
| 15:10 | Rollback complete. Failure rate drops. Backlog starts draining. |
| 15:40 | Backlog empty. Failed jobs re-run automatically. Status: Monitoring. |
| 16:40 | Resolved. 212 tenants affected, 1.4M user records delayed, none lost. |

**The RCA you'd write (customer-facing version)**

```text
Incident report: delayed bulk user provisioning, 19 Nov 2026

Summary
Between 14:01 and 15:40 UTC, bulk user uploads were delayed or failed for 212
customers. No data was lost. All affected uploads were automatically retried and
completed by 15:40 UTC.

Impact
- 38% of provisioning jobs failed on first attempt during the window
- Users in affected uploads could not log in until their upload completed
- Password resets, logins for existing users and other features were not affected

Root cause
A release at 14:00 UTC increased the number of records processed in parallel.
Under the high back-to-school load, this used up the available database
connections, and new provisioning jobs failed to start.

Detection and response
Our support team identified the pattern from incoming tickets at 14:20 and
escalated at 14:25. We rolled back the release at 14:55; service recovered by
15:10 and the backlog cleared by 15:40.

What we are doing to prevent this
1. Load-test provisioning at peak-season volume before every release to this service (done)
2. Alert on provisioning failure rate above 5% for 5 minutes (done)
3. Cap database connections per job worker (in progress, due 6 Dec)
4. Pause non-urgent releases to provisioning during back-to-school weeks (policy updated)

We apologise for the disruption during a critical week for your organisation.
```

**The internal postmortem adds**

- Detailed timeline with every decision and who made it.
- Contributing factors: no load test at peak volume; no alert on job failure rate (support detected it, not monitoring, so MTTD was 20 minutes); release scheduled during peak season.
- What went well: support spotted the pattern fast; rollback was quick.
- Action items with **an owner and a due date each**, tracked in Jira.

Notice the support story here: **you detected it from tickets before monitoring did**, and you pushed for the alert that closes that gap. That is a great interview story.

## Practise with your AI assistant

1. **SEV1 bridge simulation.**

   ```text
   Run a live incident simulation. You play: the monitoring system, an on-call
   engineer, an anxious VP of Customer Success, and a large customer on a bridge.
   I am the senior support engineer acting as customer liaison and, when asked,
   incident commander. Feed me events every turn with UTC timestamps. Interrupt me
   with stakeholder pressure ("What's the ETA?", "Is data lost?"). At the end, score
   me on: severity call, mitigation-first thinking, communication cadence,
   accuracy (no guessing), and stakeholder handling.
   ```

2. **Write the update.** "Give me 5 moments in an incident with the known facts. For each, I write a status page update in under 60 words. Critique for accuracy, tone, and whether I promised anything I can't keep."
3. **Blameless rewrite.** "Here are 6 sentences from a postmortem that blame people (invent them). I'll rewrite each in a blameless way that names the system gap. Grade my rewrites."
4. **RCA review.** "Here's an RCA I wrote: (paste). Review it as a skeptical enterprise customer's IT director. What would make you lose trust? What's missing?"
5. **Incident deep dive interview.** "Interview me about an incident I led. Ask: what happened, my role, the timeline, how I communicated, what I'd do differently, what changed after. Dig into details like a senior SRE would, to check that I was really there."

## Interview questions and answers

<details>
<summary>1. "Walk me through an incident you led or played a key role in."</summary>

Structure: context (what, when, how bad) → your role → how it was detected → key decisions with timestamps → how you communicated → resolution → the RCA and the action items you owned → result (for example "no repeat in 6 months", "detection time down from 20 to 3 minutes"). Keep it under 3 minutes and be ready for deep follow-ups. Use the scenario above as a template, filled with your real incident.
</details>

<details>
<summary>2. "What do you do in the first 15 minutes of a suspected outage?"</summary>

"Confirm it's real and how wide: dashboards, status page, other tickets, a quick test myself. Declare an incident with a proposed severity rather than waiting. Get the right people: page on-call, make sure there's an IC. Open one channel. Get the first status page update out quickly, even if it only says we're investigating. Start collecting customer impact: which tenants, which top accounts. And push for mitigation options early: what changed, can we roll it back?"
</details>

<details>
<summary>3. "What does blameless mean, and why does it matter?"</summary>

"It means we assume people acted reasonably with the information and tools they had, and look for the system gaps that let the mistake happen or cause harm. It matters because if people fear blame, they hide details and we never fix the real causes. Blameless doesn't mean no accountability: action items have owners and dates."
</details>

<details>
<summary>4. "A customer demands the root cause while the incident is still going on. What do you say?"</summary>

"I acknowledge the impact and tell them what we know for sure, what we're doing, and when the next update is. I don't speculate on the cause during the incident, because early theories are often wrong, and a wrong cause in writing damages trust. I commit to a full report by a specific date, and I make sure it is delivered on that date."
</details>

<details>
<summary>5. "What's the difference between a root cause and a contributing factor?"</summary>

"The root cause is the underlying condition that, if removed, prevents this kind of incident. Contributing factors made it worse or more likely: missing alerts, no load test, a release during peak time. Complex incidents usually have several, and a good postmortem fixes the important ones, not only the trigger."
</details>

<details>
<summary>6. "How do you make sure postmortem action items actually get done?"</summary>

"Each one goes into Jira with an owner, a due date and a link to the postmortem. Someone reviews them weekly or in an operations review, and overdue items are escalated. I prefer fewer, high-impact actions over a long wish list. When an action is done, I tell the affected customers, which also builds trust."
</details>

<details>
<summary>7. "What would you change about how incidents are run at your company?"</summary>

Have a real, constructive answer. Examples: support should be able to declare incidents directly; a customer-liaison role so engineers aren't interrupted; templates for status updates; a ticket-volume anomaly alert; faster customer-facing RCAs (e.g. within 5 business days). Show you've thought about the process, not just taken part.
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| "I found the root cause" before mentioning mitigation | Mitigate first, then root cause. |
| Blaming a person or team | System gaps and contributing factors. |
| Guessing causes to customers | Facts only, plus the next update time. |
| No follow-through | Action items with owners, dates and customer notification. |

## Next

[Chapter 6 - Customer and executive communication](../06_customer_communication/README.md): the written exercise many candidates underestimate.
